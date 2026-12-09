---
title: Configuration Guide
taxonomy:
    category: docs
---

## 10.3.4.1 Configuration Guide

All configurator settings are per-cluster (set under the `[cluster-name]` section or in `[DEFAULT]`).

---

## 10.3.4.2 Database Resource Settings

These settings describe the hardware allocated to each database service. The configurator uses them to size buffer pools, log files, thread counts, and IOPS capacity automatically.

##### `prov-db-memory`

| | |
|---|---|
| Description | Total memory in MiB allocated to the database service. The configurator distributes this across engines according to `prov-db-memory-shared-pct`. |
| Type | String |
| Default | `"256"` |
| Example | `"4096"` |

##### `prov-db-memory-shared-pct`

| | |
|---|---|
| Description | How `prov-db-memory` is split across shared global buffers. Comma-separated `engine:percent` pairs. The `threads` key reserves a share for per-thread buffers (sized by `prov-db-memory-threaded-pct`). |
| Type | String |
| Default | `"threads:10,innodb:45,myisam:4,aria:8,rocksdb:1,tokudb:0,s3:1,archive:1,querycache:0,tidesdb:1,pfs:4,fscache:20,columnstore:20,duckdb:10"` |

**ColumnStore, DuckDB and S3 next to InnoDB** (4.0.1): one database service can carry the
analytic engines with InnoDB, on the official `mariadb` image with the tags `mcs,s3,duckdb`: the
engines bundle (`prov-db-docker-engines-bundle`, on by default) fetches the three engines of the
image's exact MariaDB release from MariaDB's repository when the service starts (once per
release, kept in the service's volume). ColumnStore comes with its cluster manager (CMAPI) and
its own processes, which the database container starts before the server and stops after it,
saving ColumnStore's block map so its tables survive a stop or a move to another node; a
`columnstore` topology (a UM and PMs joining it) works the same way on the official image. If
ColumnStore cannot be fetched or started, the server starts without it and the server shows the
warning WARN0369 (the engine of a tag is not loaded) instead of staying down. Packages exist for
ColumnStore on 11.8.9, 12.3.4 and 13.1.2, for DuckDB on 12.3.4 only, for S3 on all of them. The
S3 engine also needs an S3 provider with long-lived keys (`prov-db-s3-provider`). The former
image `signal18/mariadb-columnstore`, which ships ColumnStore itself, still works.
ColumnStore and DuckDB allocate memory outside every MariaDB buffer, and their own defaults
(ColumnStore up to 85% of the container, DuckDB up to 80% of the RAM in older plugins) next to
InnoDB's 45% end in an OOM. The `columnstore` and `duckdb` shares size them:

- a share counts only when the engine is loaded (tag `mcs`, tag `duckdb`), and is taken from the
  `innodb` share, which never goes below 10% (shares that would take it lower are scaled down
  together): the total, `fscache` included, does not change;
- ColumnStore: one third of its share for its block cache, two thirds for joins and aggregations
  (also each session's limit before a disk join, `columnstore_um_mem_limit`), unless sized in MB
  (below);
- DuckDB: its whole share is `duckdb_memory_limit`, and `duckdb_max_threads` is
  `prov-db-cpu-cores`.

Example, `prov-db-memory` 16 GB with the default shares and the tags `mcs,duckdb,s3`:

| | Share | Size |
| --- | --- | --- |
| InnoDB buffer pool | 15% (45 - 20 - 10) | 2432 MB |
| ColumnStore block cache | 1/3 of 20% | 1024 MB |
| ColumnStore joins and aggregations | 2/3 of 20% | 2048 MB |
| DuckDB | 10% | 1536 MB |
| File system cache | 20% | not allocated |

Without the two tags the server keeps InnoDB at 45%. A cluster whose
`prov-db-memory-shared-pct` was set before these shares existed has neither: the engines keep
their own sizing until the shares are added. ColumnStore's part is applied to `Columnstore.xml`
at each start of the server.

**ColumnStore memory in MB** (4.0.1): `prov-db-columnstore-block-cache-mb` sets the block cache
(`NumBlocksPct` in `Columnstore.xml`) and `prov-db-columnstore-um-mem-mb` the join and aggregation
memory (`TotalUmMemory` and `columnstore_um_mem_limit`), in MB, in place of their part of the
`columnstore` share; 0 (the default) keeps the share's split. Use them to give ColumnStore a
profile the split cannot, e.g. on a 16 GB server a 10 GB block cache and 4 GB for joins. They
count only with the `mcs` tag, apply at the next restart of the server, and are set in the GUI
(cluster configuration, orchestrator database settings) or through
`/api/clusters/{name}/settings/actions/set/prov-db-columnstore-block-cache-mb/10240`. The
`columnstore` share is still taken from InnoDB's: set it to 1 when both sizes are given. The
server's memory check counts both: when the global buffers, ColumnStore included, reach
`prov-db-memory`, the server shows WARN0322.

**ColumnStore on disk** (4.0.1): `prov-db-columnstore-disk-aggregation` and
`prov-db-columnstore-disk-join` let an aggregation or a join larger than the
join and aggregation memory go on in temporary files under `/var/lib/columnstore/tmp`, on the
ColumnStore volume, instead of waiting for memory or failing with MCS-2001 ("Join or subselect
exceeds memory limit"). Disk join is on by default. Disk aggregation is **off** by default: in our
tests a large `GROUP BY` that spilled to disk returned wrong totals with no error, and a refused
query is better than a false result. ColumnStore's own default is off for both. Changes apply at
the next restart of the server. Note: when a query is killed
while ColumnStore is short of memory, ColumnStore may keep that memory, and every following
query fails with MCS-2001 until the server restarts.

**The Aria page cache floor** (4.0.1): Aria holds every internal on-disk temporary table, the one
a large `GROUP BY` or `DISTINCT` goes on in once it outgrows `tmp_table_size`. Whatever the `aria`
share, `aria_pagecache_buffer_size` is never below max(2 x `tmp_table_size`, 1 GB), capped at 25%
of `prov-db-memory` (a power of two), so such a query does not crawl through a page cache of a few
hundred MB (measured: a 21-million-group aggregation took 4000 s with 128 MB, about 400 s with
enough cache). A larger `aria` share is kept; replication-manager logs when the floor applies.

**TidesDB** (tag `tidesdb`, since 3.1.44): the tag deploys `engine_tidesdb.cnf`, which loads the
TideSQL plugin (`ha_tidesdb.so`, with `plugin-maturity=beta`, which it requires) and sizes it
from the plan:

| Variable | Value |
| --- | --- |
| `tidesdb_block_cache_size` | the `tidesdb` share of `prov-db-memory-shared-pct` (raise it from the default 1, taking from `innodb`, when the engine holds data) |
| `tidesdb_memtable_write_buffer_size` | a quarter of the block cache, between 64 and 256 MB |
| `tidesdb_flush_threads` | `prov-db-cpu-cores` / 4, at least 1 |
| `tidesdb_compaction_threads` | `prov-db-cpu-cores` / 2, at least 2 |
| `tidesdb_data_home_dir` | `/var/lib/mysql/.system/tidesdb`, on the database volume (the plugin's default sits next to the datadir, outside the volume) |
| `tidesdb_memtable_sync_mode` | `FULL`: every commit synced |
| `tidesdb_log_level` | `WARN` (the plugin's default `TRACE` writes everything) |

The database image must ship the plugin (built with MariaDB Foundry or TidesDB's installer;
it is not in the official MariaDB images). Physical backups (mariabackup) do not cover TidesDB
tables: use logical backups. Tables can be moved to the engine with the storage engine switch
(7.2.3.6).

##### `prov-db-memory-threaded-pct`

| | |
|---|---|
| Description | How the `threads` share from `prov-db-memory-shared-pct` is split across per-connection thread buffers. |
| Type | String |
| Default | `"tmp:70,join:20,sort:10"` |

##### `prov-db-disk-size`

| | |
|---|---|
| Description | Disk space in GiB for the database data volume. |
| Type | String |
| Default | `"20"` |

##### `prov-db-disk-iops`

| | |
|---|---|
| Description | Provisioned random IOPS for the database disk. Used to size `innodb_io_capacity` (set to IOPS/3) and `innodb_io_capacity_max` (set to IOPS). |
| Type | String |
| Default | `"300"` |

##### `prov-db-disk-iops-latency`

| | |
|---|---|
| Description | Average disk I/O latency in seconds. Used with `prov-db-disk-iops` to calculate the optimal number of InnoDB write I/O threads (`innodb_write_io_threads = latency × iops`). |
| Type | String |
| Default | `"0.002"` |

##### `prov-db-cpu-cores`

| | |
|---|---|
| Description | Number of CPU cores available to the database service. Sets `thread_pool_size` and `innodb_read_io_threads`. |
| Type | String |
| Default | `"1"` |

---

## 10.3.4.3 Tag Settings

##### `prov-db-tags`

| | |
|---|---|
| Description | Comma-separated list of compliance tags applied to all database servers in this cluster. Each tag activates one or more ruleset fragments in the compliance module. |
| Type | String |
| Default | `"semisync,row,innodb,noquerycache,threadpool,slow,pfs,docker,linux,readonly,diskmonitor,sqlerror,compressbinlog"` |
| Example | `"innodb,semisync,row,slow,pfs,ssl,threadpool,noquerycache"` |

##### `prov-proxy-tags`

| | |
|---|---|
| Description | Comma-separated list of compliance tags applied to proxy servers (ProxySQL, HAProxy, MaxScale). |
| Type | String |
| Default | `""` |

---

## 10.3.4.4 Config Preservation

##### `prov-db-config-preserve`

| | |
|---|---|
| Description | Include the three-layer override files (`01_preserved.cnf`, `02_delta.cnf`, `03_agreed.cnf`) in the generated `config.tar.gz`. Set to `false` to generate a clean config from tags only (useful for resetting a server to a known-good state). |
| Type | Boolean |
| Default | `true` |

##### `prov-db-config-preserve-vars`

| | |
|---|---|
| Description | Semicolon-separated list of variable names or `name=value` pairs to hard-code into `01_preserved.cnf` on every regeneration. Values listed here survive all tag changes and config updates. |
| Type | String |
| Default | `""` |
| Example | `"innodb_data_home_dir=/var/lib/mysql;max_connections=1000"` |

---

## 10.3.4.5 Compliance Module Override

##### `prov-db-compliance`

| | |
|---|---|
| Description | Path to a custom compliance module JSON file for database configuration. If unset, replication-manager uses the embedded `moduleset_mariadb.svc.mrm.db.json`. |
| Type | String |
| Default | `""` (use embedded module) |
| Example | `"/etc/replication-manager/custom_db_module.json"` |

##### `prov-proxy-compliance`

| | |
|---|---|
| Description | Path to a custom compliance module JSON file for proxy configuration. |
| Type | String |
| Default | `""` (use embedded module) |

---

## 10.3.4.6 Replication and Domain

##### `prov-db-expire-log-days`

| | |
|---|---|
| Description | Value for `expire_logs_days` in the generated configuration. |
| Type | Integer |
| Default | `5` |

##### `prov-db-max-connections`

| | |
|---|---|
| Description | Value for `max_connections` in the generated configuration. |
| Type | Integer |
| Default | `1000` |

##### `prov-domain`

| | |
|---|---|
| Description | MariaDB replication domain ID. Used to avoid conflicts in multi-source setups. If set to `"0"` and the cluster has a `master-conn` (multi-source), the domain is calculated automatically from a CRC32 of the cluster name. |
| Type | String |
| Default | `"0"` |

---

## 10.3.4.7 Binary Distribution

##### `prov-db-binary-in-tarball`

| | |
|---|---|
| Description | Bundle the MariaDB/MySQL binary tarball inside `config.tar.gz` for air-gapped environments. Requires `prov-db-binary-tarball-name` to be set. |
| Type | Boolean |
| Default | `false` |

##### `prov-db-binary-tarball-name`

| | |
|---|---|
| Description | Filename of the binary tarball to bundle. The tarball is fetched from the URL returned by the `GetTarballUrl` lookup before being included. |
| Type | String |
| Default | `"mysql-8.0.17-macos10.14-x86_64.tar.gz"` |

---

## 10.3.4.8 Start Behavior

##### `prov-db-start-fetch-config`

| | |
|---|---|
| Description | When `true`, replication-manager signals each server to re-fetch the config archive on the next start (the `start` script checks `/need-config-fetch` and downloads a fresh `config.tar.gz`). Set to `false` to suppress config fetching — the database starts with whatever config files are already on disk. |
| Type | Boolean |
| Default | `true` |

---

## 10.3.4.9 Bootstrap Scripts

##### `prov-db-bootstrap-script`

| | |
|---|---|
| Description | Path to a custom shell script run on the database host at first bootstrap (after the config archive is unpacked). If unset, the built-in bootstrap script for the target OS/package layout is used. |
| Type | String |
| Default | `""` |

##### `prov-proxy-bootstrap-script`

| | |
|---|---|
| Description | Path to a custom shell script run on proxy hosts at first bootstrap. |
| Type | String |
| Default | `""` |

---

## 10.3.4.10 Security

##### `api-credentials-secure-config`

| | |
|---|---|
| Description | Require a valid JWT Bearer token to download `config.tar.gz` from the `/api/clusters/{name}/servers/{host}/{port}/config` endpoint. When `false` (default), the endpoint is open so init containers can bootstrap without pre-provisioned credentials. |
| Type | Boolean |
| Default | `false` |

---

## 10.3.4.11 Proxy Resources

##### `prov-proxy-memory`

| | |
|---|---|
| Description | Memory in MiB allocated to proxy service containers. |
| Type | String |
| Default | `"256"` |

##### `prov-proxy-cpu-cores`

| | |
|---|---|
| Description | CPU cores allocated to proxy service containers. |
| Type | String |
| Default | `"1"` |

##### `prov-proxy-disk-size`

| | |
|---|---|
| Description | Disk in GiB for proxy service containers. |
| Type | String |
| Default | `"2"` |
