---
title: "PostgreSQL Topologies"
taxonomy:
    category: docs
---

Since 3.1.43, PostgreSQL servers are monitored as a cluster like MariaDB and MySQL servers, with their own switchover, failover and rejoin path: nothing is borrowed from the MariaDB statements. A PostgreSQL cluster is declared by one of three topology flags; the servers are the cluster's databases (on Cloud18 they are deployed from the PostgreSQL templates and sized by `prov-db-*`, never as apps).

## 4.4.14.1 The three topologies

| Topology | Flag | What it is |
| -------- | ---- | ---------- |
| Active-passive | `replication-active-passive` | One instance, no replication; the orchestrator restarts or moves it (failover placement, DRBD data volume on OpenSVC). See [Active-Passive Topology](/architecture/topologies/active-passive). |
| WAL streaming | `replication-master-slave-pg-stream` | A primary and physical standbys seeded by `pg_basebackup`, following the WAL. The role of a standby is armed by the jobs sidecar and applied at start, on any orchestrator that can restart the server. |
| Logical replication | `replication-master-slave-pg-logical` | A publisher followed by subscribers (publication / subscription, pglogical for DDL when `replication-pg-logical-ddl` is on). Subscribers are never in recovery: they are full read-write servers that only receive the published changes. |

The replicated members of a WAL streaming or logical cluster each live on one agent with their own data volume on the cluster's data pool (`prov-db-volume-data`): they never move with a failover, replication-manager promotes another member instead. Only the active-passive instance moves, on its DRBD volume.

With no primary known (a start, a reload), the primary is the server the standbys' WAL receivers or the subscribers' subscriptions name (4.0.1). WAL senders and replication slots alone designate nothing: a `pg_receivewal`, a `pg_recvlogical`, the slot of a CDC feed or an unused slot.

## 4.4.14.2 Switchover, failover and rejoin

Measured on the Cloud18 preprod cluster with traffic on, every step through the API, health confirmed after each:

| Step | WAL streaming | Logical replication |
| ---- | ------------- | ------------------- |
| Switchover | 26–31 s: the primary is restarted as a standby of the promoted one (PostgreSQL cannot demote a running primary) | 2–3 s: the publisher is frozen with `default_transaction_read_only`, the subscriber promoted, the old publisher subscribes |
| Failover | 8 s: the most advanced standby is promoted, the others repointed | 8 s: the subscriber drops its subscription and publishes |
| Rejoin of the former primary | by `pg_rewind` (data kept), full copy when it cannot | re-subscribes without copy; writes taken after a failover are reported, not reconciled |
| What moves the routes | HAProxy leader and readers, ProxySQL writer and reader hostgroups, as for MariaDB | same |

## 4.4.14.3 What is available on PostgreSQL compared with MariaDB

✓ tested, ◐ partial, ✗ not available.

| Area | MariaDB | PostgreSQL |
| ---- | ------- | ---------- |
| Topology discovery, lag, replica state, health alerts | ✓ | ✓ |
| Processlist, variables, tables and sizes | ✓ | ✓ (processlist from `pg_stat_activity`, a mapped subset of variables) |
| Slow log, query digest, performance schema | ✓ | ✗ |
| Transaction log archive (binlog copy / WAL archive), PITR | ✓ | ◐ WAL archive shipped to replication-manager with `backup-binlogs`; PITR restore planned; no scan/flashback (no binary log) |
| Switchover, failover, rejoin | ✓ | ✓ WAL streaming and logical |
| Semi-sync, GTID, delayed and multi-source replicas | ✓ | ✗ (no equivalent) |
| Logical and physical backups with progress | mysqldump, mydumper, mariabackup, xtrabackup | `pg_dumpall`, `pg_basebackup` |
| Restore and reseed from a backup | ✓ | ✓ physical restore (`pg_basebackup` tar, then standby of the primary), logical restore of the primary; logical subscribers re-copied at the snapshot of a new slot |
| Scheduled optimize and analyze | ✓ | ✓ `vacuumdb --analyze` |
| HAProxy, traffic marker, write heartbeat | ✓ | ✓ |
| ProxySQL | ✓ | ✓ ProxySQL 3: `pgsql_servers`, `pgsql_users`, `pgsql_query_rules`, read/write split, verified through two switchovers |
| MaxScale, Spider | ✓ | ✗ |
| Provisioned and sized by the plan (Cloud18) | ✓ database path | ✓ database path: deployed from the PostgreSQL template, sized by `prov-db-*` (the app plan only initialises them), rolling restart and definition refresh tested |
| Resource usage graphs (cgroup, disk, network) | ✓ | ✓ |
| Internal metrics graphs (engine status series, workload, replication) | ✓ | ✓ workload, WAL and vacuum sections from `pg_stat_*`, the same Graphs page |
| Wait metrics graphed next to consumption (quota throttling, CPU, IO and memory pressure; semi-synchronous acknowledgment wait) | ✓ | ✓ the cgroup waits, the same sensor; no semi-sync on PostgreSQL |
| Sysbench through the proxy | ✓ | ✓ |
| Users and grants audit, security score | ✓ | ✗ |
| Database and user auto-created for linked apps | ✓ | ✓ |

## 4.4.14.4 A CDC feed from PostgreSQL into MariaDB (4.0.1, enterprise)

Available from replication-manager 4.0.1, enterprise plugin `repl-postgresql-mariadb-cdc` (binary `replplugin-postgresql`). A MariaDB cluster receives the changes of chosen tables of a PostgreSQL cluster monitored by the same replication-manager: a migration path, or a MariaDB copy of PostgreSQL data for reporting.

**How it works.** Logical decoding (`pgoutput`) through a publication and a replication slot named `repman_<destination cluster>`, never triggers on your tables. The initial load reads the snapshot the slot exports at its creation, then the stream starts at the slot's consistent point: no gap, no overlap. Inserts, updates (a change of primary key included), deletes and `TRUNCATE` are applied in their transactions; the position (an LSN) is stored in the destination with the rows (`replication_manager_schema.cdc_position`), and the slot is acknowledged only up to what MariaDB committed. A stopped, killed or restarted feed (or replication-manager) resumes from that position, nothing lost and nothing applied twice.

**Set it up** on the MariaDB cluster, Settings, High Availability, CDC Feed (or the settings API):

| Setting | Since | What it does |
| ------- | ----- | ------------ |
| `replication-plugin-feed-source-cluster` | 4.0.1 | The PostgreSQL cluster to read from; empty switches the feed off |
| `replication-plugin-feed-enabled` | 4.0.1 | Start or stop the feed; its position and its slot are kept while stopped |
| `replication-plugin-feed-database` | 4.0.1 | The PostgreSQL database |
| `replication-plugin-feed-tables` | 4.0.1 | `schema.table` list (comma separated); each PostgreSQL schema becomes a MariaDB database |
| `replication-plugin-feed-create-source-objects` | 4.0.1 | Allow the feed to create its publication and slot on the source (off by default: without it the feed says which statement to run) |
| `replication-plugin-feed-retained-max` | 4.0.1 | MB of WAL the slot may keep on the source (10240); warning from 80%, above it the feed drops its own slot to protect the source's disk and needs a new initial load |

The source needs `wal_level=logical` and a user with `REPLICATION`. Each table needs a primary key and `REPLICA IDENTITY DEFAULT` or `FULL`. Tables are created on MariaDB from the PostgreSQL description; a MariaDB table of the same name with other columns is refused, never dropped.

**Types.** smallint, integer, bigint, numeric (DECIMAL), real, double, boolean (TINYINT(1)), text, varchar, char, date, time, timestamp, timestamptz (DATETIME in UTC), json and jsonb (JSON), bytea (LONGBLOB), uuid (CHAR(36)), arrays (a JSON array), enums, inet, cidr, macaddr. Any other type (interval, money, ranges, composite, time with time zone...) refuses its table at the start, with the reason in the feed's state. A value MariaDB cannot hold (NaN, infinity, a BC date) stops the feed with the table and column; a row the destination would change on load stops it too: never a silent conversion.

**In the dashboard** the feed is a SLAVE row under the MariaDB master, named `<PostgreSQL master host> (postgresql-feed)`: its IO and SQL threads, its delay and its position (the LSN applied). States: CINF0040 (WAL kept by the slot and its bound, the initial load's progress), WARN0360 (a warning about the source), ERR00140 (the feed waits for a new initial load, with the reason). Its menu stops, starts, or rebuilds it (a new initial load); "Drop Slot and Publication on Source" removes only what the feed created.

**A failover of the PostgreSQL cluster.** The feed follows the source cluster's new primary.
- PostgreSQL 17: the slot is created as a failover slot. When the standbys synchronize slots (`sync_replication_slots = on`, `hot_standby_feedback = on`, `primary_slot_name`, a `dbname` in `primary_conninfo`), the promoted standby has the slot and the feed resumes from its position. Setting `synchronized_standby_slots` on the primary keeps the feed from receiving changes a standby has not received yet.
- Before 17, or a standby that does not synchronize slots: the new primary has no slot, the feed stops with ERR00140 naming the failover, and needs a new initial load (its rebuild).
- If the feed had applied changes that the promoted standby never received (asynchronous replication), it refuses to resume (ERR00140): those rows are on MariaDB only, a new initial load rebuilds a consistent copy.
- After a switchover, the feed's old slot stays on the former primary (now a standby) and keeps the new slot from being synchronized there: drop it on that standby (`SELECT pg_drop_replication_slot('repman_<cluster>')`) so that the next failover keeps the feed.
WARN0360 warns in advance when the source keeps no slot across a failover.

## 4.4.14.5 Configuration

##### `replication-master-slave-pg-stream` (3.1)

| Item | Value |
| ---- | ----- |
| Description | The cluster's servers are PostgreSQL, a primary and WAL streaming standbys |
| Type | boolean |
| Default Value | false |

##### `replication-master-slave-pg-logical` (3.1)

| Item | Value |
| ---- | ----- |
| Description | The cluster's servers are PostgreSQL, a publisher and logical subscribers |
| Type | boolean |
| Default Value | false |

##### `replication-pg-logical-ddl` (3.1)

| Item | Value |
| ---- | ----- |
| Description | Replicate DDL on a logical cluster through pglogical |
| Type | boolean |
| Default Value | true |

The database credentials, proxies, backups and the Graphs page are configured as for MariaDB; see [Databases](/architecture/configuration-guide/databases) and [Apps](/provisioning/apps) for the Cloud18 templates (`postgres`, `postgres-standby`, `postgres-peer`).
