---
title: "Change Data Capture (CDC)"
taxonomy:
    category: docs
---

## 11.13.1 What the CDC is

> **Available since:** replication-manager **4.0.1**

The **CDC** (change data capture) of replication-manager keeps live copies of your data in other engines and other products, from the database's own change log:

- from a **MariaDB** source, it reads the **binary log** (row events, from a GTID);
- from a **PostgreSQL** source, it reads the **WAL by logical decoding** (`pgoutput`, a publication and a replication slot), see [Migrating from PostgreSQL to MariaDB](/plugins/postgresql-migration).

There is no ETL job to schedule, no batch window and **no trigger on your tables**. replication-manager only reads the source: `SELECT`s, a consistent snapshot, and the change log. It never changes a source table, a setting or a replication link of the source (see [what it may create on a PostgreSQL source](/plugins/postgresql-migration#11-14-3-what-the-feed-creates-on-postgresql), always with your opt-in).

Typical uses:

- an **analytic copy** of production tables in a column store (ColumnStore, DuckDB, ClickHouse, S3, Parquet files), kept a few seconds behind;
- a **denormalized table** (orders joined with their lines, customers and items) kept up to date for reporting, search or caching;
- the **same rows in another product**: a search index (Manticore, Elasticsearch), a cache (Valkey / Redis, Memcached), a message stream (Kafka, RabbitMQ);
- a **migration** between engines: PostgreSQL to MariaDB, or MariaDB tables copied into PostgreSQL.

A CDC link is asynchronous. It is not a high-availability replica: a failover never promotes it and never repoints it. When the **source** cluster fails over, the link follows the source's new master by itself (see [11.13.6](#11-13-6-what-happens-when)).

---

## 11.13.2 The replication plugin model

In replication-manager 4.0 every link between two servers is a **replication plugin** behind one interface (see [Plugin Interface (4.0)](/plugins/plugin-interface)). A link type is a plugin, named `repl-<source>-<target>-<type>`:

- `native`: the engine replicates by itself and replication-manager drives it (MariaDB, MySQL, PostgreSQL streaming or logical replication);
- `cdc`: replication-manager's plugin reads the source's log and writes the destination.

Every CDC plugin is built on one shared **CDC core** (open source, in the replication-manager repository, `cluster/replplugin/cdc`). The core does the capture, the checkpoints, the initial load, the position and the status; a plugin adds only what is specific to its destination (how to make a table and how to apply a batch of changes) or to its source (how to read its log). A destination therefore behaves the same way, whatever product it is.

Each CDC link runs as **its own process**, started and supervised by replication-manager. It receives its settings in a TOML file and its passwords in its environment, never on its command line. It is restarted with a backoff when it stops, and it does not hold the monitoring loop.

### What the core does, what a plugin does

![The CDC core of replication-manager 4.0: sources, the core's steps, destinations](/images/cdc-core.svg)

A CDC plugin is a small program, one per kind of link (`repl-mariadb-duckdb-cdc`, `repl-postgresql-mariadb-cdc`...). replication-manager starts one process of it per index. Its `main()` only hands objects to the core: `cdc.Main(destination)`, or `cdc.MainSource(destination, source)` when the source is not a MariaDB binary log. Everything else is the core's code, the same for every plugin.

- A **destination** does three things: say whether it can hold a table, create that table in its engine, and write the tables of a checkpoint into its engine. A checkpoint holds every table changed in its period: the core calls the destination once per table, all in one transaction when the destination keeps its position.
- A **source** (only for a non-MariaDB source, PostgreSQL today) does two things: read its engine's log, and hand the core rows, transaction ends and its position. A MariaDB source needs no source plugin: the core reads the binary log itself.

| Step | CDC core | Source plugin | Destination plugin |
|---|---|---|---|
| Tables (DDL) | describes each source table (columns, primary key, options), adds the index's partitions | PostgreSQL: describes its tables from its catalog, types mapped | creates its table from that description, or refuses it with the reason |
| Initial load | MariaDB: one consistent snapshot (table by primary-key ranges, index: its query), or the parent's split dump (`init = "backup"`) | PostgreSQL: reads the slot's exported snapshot | receives the rows like any checkpoint |
| Capture | MariaDB: reads the binary log from the GTID; cuts periods at transaction ends | PostgreSQL: reads pgoutput from the slot | - |
| Stream elements | numbers each element (`wire.Manifest`): the schema element first, init parts, micro checkpoints (keys to delete, rows to load), and a DDL element of its own when a DDL hits a carried table (no checkpoint mixes rows from before and after it); pauses the capture above the bound | - | - |
| Transport (optional) | local disk queue by default; or S3 between two replication-manager instances (one captures, the other applies) | - | - |
| Conversion | one encoder: format `columns`, `json`, `msgpack`, `avro`; payload `row` or `event` | converts its engine's types | writes what the encoder gives |
| Apply | in order, one transaction per checkpoint when the destination keeps its position; index mode re-reads the changed keys on the source; a DDL element goes to the destination's `MapDDL` | - | writes each table of the checkpoint its own way (one `Apply` call per table); optional `MapDDL` (none implements it yet: the index pauses) |
| Accumulation | optional InnoDB staging on the destination's server, merged each period | - | receives the merged rows in one batch |
| Position | `state.json`, `applied.json`; restarts from them | gives its own position (LSN) | optional: keeps the position in its own transaction (InnoDB, PostgreSQL) |
| Status | one status line per period; replication-manager raises the states | its own conditions (retained WAL) | its apply errors |

#### Who calls whom

| Caller | Called | Calls |
|---|---|---|
| replication-manager | the plugin binary | starts it with its TOML (`-config`); `-create` at an analytic child's seed; `-drop` to remove a feed's source objects; `-wire` to check the version; reads its status JSON lines |
| the core | the destination | `Refuse(table)`, `Create(table)`, `Session()`, `Apply(table)` once per table of the checkpoint; optional `Truncate`, `Position` / `SavePosition` |
| the core | the source | `Prepare(sink)`, `Run(sink)`; optional `Drop` |
| the source | the core (its sink) | `Table`, `Load`, `LoadTableDone`, `FinishLoad`, `Insert`, `Update`, `Delete`, `Truncate`, `Commit(position, time)`; `Applied` (what the destination committed), `SetOwned`, `SetSource` (retained WAL) |

The destinations InnoDB, ColumnStore, Elasticsearch, Manticore, Memcached, RabbitMQ and PostgreSQL are implemented in the open source core package, and their plugin only holds the `main()`. The enterprise plugins import the core at a tag.

### Free and enterprise plugins

Every plugin has a tier:

- **free** plugins run on every replication-manager. The public ones (MariaDB/InnoDB, ColumnStore, Manticore, Memcached, Elasticsearch, RabbitMQ, PostgreSQL table copy) are open source, in the replication-manager repository;
- **enterprise** plugins are separate signed binaries. They are delivered through the instance's pull repository to a **registered instance whose plan includes the enterprise plugins**, and they start only when the instance holds a licence for its own identity. See [Plugin Interface (4.0)](/plugins/plugin-interface#11-1-3-how-a-plugin-reaches-an-instance) and [Registration](/installation/registration).

When an enterprise plugin is missing or not granted, nothing is written in another engine instead: the link or the index is refused with the reason (state **ERR00132**), and the GUI shows the engine greyed with that reason.

---

## 11.13.3 The plugins delivered today

The list below is the set delivered with replication-manager 4.0, the same on Linux amd64 and arm64. "App" means an app of the cluster (a product deployed and monitored by replication-manager), named in the index's **Target app**.

| Plugin | Source → destination | Modes | Tier |
|---|---|---|---|
| `repl-mariadb-mariadb-cdc` (binary `replplugin-innodb`) | MariaDB → MariaDB: InnoDB, Aria, RocksDB (MyRocks), TidesDB | table, index | free |
| `repl-mariadb-columnstore-cdc` (binary `replplugin-columnstore`) | MariaDB → MariaDB ColumnStore | table, index | free |
| `repl-mariadb-postgresql-cdc` (public binary `replplugin-postgres`) | MariaDB → PostgreSQL | table: free; index: enterprise build | free / enterprise |
| `repl-mariadb-manticore-cdc` | MariaDB → Manticore app (real-time tables) | index | free |
| `repl-mariadb-memcached-cdc` | MariaDB → Memcached app(s) | index | free |
| `repl-mariadb-elasticsearch-cdc` | MariaDB → Elasticsearch app | index | free |
| `repl-mariadb-rabbitmq-cdc` | MariaDB → RabbitMQ app (an exchange) | index | free |
| `repl-mariadb-duckdb-cdc` (binary `replplugin-duckdb`) | MariaDB → MariaDB DuckDB engine | table, index | enterprise |
| `repl-mariadb-s3-cdc` | MariaDB → MariaDB S3 engine (one S3 table per partition), and packed Aria (`aria-packed`) | table, index | enterprise |
| `repl-mariadb-clickhouse-cdc` | MariaDB → ClickHouse app (`ReplacingMergeTree`) | table, index | enterprise |
| `repl-mariadb-kafka-cdc` | MariaDB → Kafka app (a topic) | index | enterprise |
| `repl-mariadb-valkey-cdc` | MariaDB → Valkey / Redis app | index | enterprise |
| `repl-mariadb-s3files-cdc` | MariaDB → Parquet files in an S3-compatible bucket | table, index | enterprise, **preview** |
| `repl-postgresql-mariadb-cdc` (binary `replplugin-postgresql`) | PostgreSQL → MariaDB (InnoDB) | table copy (the feed) | enterprise |

Notes:

- The value formats `json` and `columns` are free; `msgpack` and `avro` come with the enterprise plugins ([formats](/architecture/topologies/staging#format-and-payload-of-what-is-written)).
- The **Parquet files** destination is a preview in 4.0.1: buckets with their own keys only, no compaction of the change files yet, no Delta Lake, Iceberg or Azure Blob yet.
- A short name is accepted wherever a plugin is named (`innodb`, `columnstore`, `duckdb`, `s3`, `postgres`, `postgresql`...).

Engine by engine (layout, reload, special settings), see [Staging Cluster](/architecture/topologies/staging): [ColumnStore](/architecture/topologies/staging#a-columnstore-index-since-4-0-1), [DuckDB](/architecture/topologies/staging#a-duckdb-index-since-4-0-1-enterprise), [Manticore, Valkey, Memcached](/architecture/topologies/staging#an-index-into-an-app-manticore-valkey-memcached-since-4-0-1), [ClickHouse](/architecture/topologies/staging#an-index-into-clickhouse-since-4-0-1-enterprise), [Parquet files](/architecture/topologies/staging#an-index-as-parquet-files-in-a-bucket-since-4-0-1-enterprise-preview), [S3 engine](/architecture/topologies/staging#the-s3-engine-of-a-child-on-the-cloud18-storage-since-4-0-1), [packed Aria](/architecture/topologies/staging#a-packed-aria-index-since-4-0-1-enterprise).

---

## 11.13.4 Where the copies live: the analytic child, its indexes, and the feed

A MariaDB source is read into a **child cluster**: a cluster of the same replication-manager created from the parent (**Provision > New Child Cluster**, API `POST /api/clusters/{parent}/actions/create-child`, MCP `cluster-create-child`; see [Staging Cluster](/architecture/topologies/staging#creating-a-staging-or-a-child-cluster-since-3-1-44)). A child whose **Destination Plugin** (`replication-plugin-destination`) is set is an **analytic child**: it receives CDC copies instead of, or beside, native replication.

What the child receives is a list of **indexes**. An index is one unit of CDC: one source, one destination table (or app object), its own process, its own position.

### Table mode: a copy of tables

An index in **table mode** copies the source's tables as they are (`tables = ["sales.orders", "logs.*"]`), each into the child's schema under its own name (or another name for a single table). Each table needs a row key: its primary key, else a unique key of NOT NULL columns. Generated and BIT columns are refused.

The child's own **Copied Tables** (`replication-plugin-tables`) are the same idea at the seed: the chosen tables are converted to the destination engine on the child after the parent's backup is restored, and fed by the CDC; the other tables keep replicating natively.

### Index mode: a denormalizing query

An index in **index mode** keeps the **result of a query** up to date in one table, for example:

```sql
SELECT o.o_id, o.o_w_id, l.ol_number, c.c_id, c.c_name, i.i_id, i.i_name, l.ol_amount, o.o_entry_d
FROM tpcc.orders o
JOIN tpcc.order_line l ON l.ol_o_id = o.o_id AND l.ol_w_id = o.o_w_id
JOIN tpcc.customer c ON c.c_id = o.o_c_id AND c.c_w_id = o.o_w_id
JOIN tpcc.item i ON i.i_id = l.ol_i_id
```

- The query is run on the **source**. Use inner joins, name every table with its schema, and return the **primary key columns of every table read**, each under one name. A key column equal to a returned one by a join condition (`a.x = b.y`) need not be returned twice.
- replication-manager reads the query's tables and keys from the query itself: nothing is declared per table.
- When a row of any table of the query changes (an order line, but also a customer renamed or an item deleted), the rows of the index it reaches are computed again by the same query restricted to the changed keys, and replaced. A row that no longer matches the join is deleted.
- An index carries a **document id** (`replication_manager_doc_id`), a 64-bit number computed from its primary key, the same in every engine (see [the document id](/architecture/topologies/staging#the-document-id-of-an-index-since-4-0-1)).

**Copy or stream.** A table-mode copy is written with the binary log on: the child's own replicas follow it. An index-mode index is a stream into one server, written with `sql_log_bin=0`, so it never reaches the child's binary log; each server that keeps the index has its own link (the link's account needs `SUPER` or `BINLOG ADMIN`). The DuckDB engine is always written out of the binary log, so a DuckDB child has one server.

### Several destinations side by side

Each index names its **Target engine** (and its **Target app** for a product), so one child can hold InnoDB, S3 and DuckDB indexes and feed a Manticore, a Kafka and a Valkey app at the same time. Each index is its own process with its own binary log reader on the source: a slow or failing index never delays another one, at the cost of one binlog reader on the source per index.

### The PostgreSQL feed

A **PostgreSQL** source is read the other way round: a MariaDB cluster declares a **feed** from a PostgreSQL cluster of the same replication-manager (**Settings > High Availability > CDC Feed**). See [Migrating from PostgreSQL to MariaDB](/plugins/postgresql-migration).

### Between two replication-manager instances

The changes of table-mode indexes can also cross from one replication-manager to another through an S3 bucket: the source cluster **publishes** (`replication-plugin-publish-*`), the destination cluster **feeds** from it (`replication-plugin-feed-s3-*`), both in **Settings > High Availability > S3 CDC Stream**. Each side shows the other as a link row; the status is in `GET /api/clusters/{cluster}/replication-plugin-stream` and MCP `get-cluster-replication-plugin-status`.

---

## 11.13.5 How it works

### Requirements on a MariaDB source

The source is the parent's master by default (`replication-plugin-source = "master"`, followed after a failover or a switchover), or a dedicated replica (`host:port`). It is checked every tick and refused (**ERR00130**, nothing changed on the source) when:

- `log_bin` is OFF;
- `binlog_format` is not `ROW`;
- `binlog_row_image` is not `FULL`;
- `log_slave_updates` is OFF on a replica used as source;
- it has no GTID.

### Initial load

Before the first change is applied, each index is filled once from a **consistent snapshot** of the source:

1. The GTID position is read, then the snapshot is opened (`START TRANSACTION WITH CONSISTENT SNAPSHOT`, REPEATABLE READ). Transactions committed between the two are both in the rows read and in the changes that follow; applying them again gives the same rows, so nothing is missed.
2. **Parallel readers.** With `replication-plugin-threads` above 1 (default 2, at most 16 readers), several sessions read the source at once, all opened on one point of the binary log: replication-manager's source user runs `BACKUP STAGE START` and `BACKUP STAGE BLOCK_COMMIT` (commits wait a few milliseconds, never more than 5 seconds), opens every snapshot, reads the GTID and ends the stage. This needs the `BACKUP` privilege (MariaDB 10.5+, `RELOAD` before). The work is split by ranges of the driving table's primary key.
3. Without that privilege, or with one thread, one session reads the source in **one streamed SELECT**, spooled to replication-manager's disk in parts while they wait to be written (bounded by `replication-plugin-spool-max-gb`).
4. The rows are written in **parts** of `replication-plugin-restore-batch-gb` (1 GB by default), by several writers on the destination.

A table-mode index can instead be loaded from the parent's last **logical backup** (index setting `init = "backup"`, a mydumper or split mysqldump folder): no read on the source at all. A backup older than the index's position is refused.

### Capture, checkpoints and position

- The plugin reads the source's binary log from its GTID. Changes are grouped in **checkpoints**: a checkpoint closes at a transaction's end, every `replication-plugin-checkpoint-interval` seconds (10) or at 64 MB of row events. A source transaction is never split across two checkpoints.
- Each checkpoint is applied in order. An update is applied as a delete of its key and an insert of its new row, so applying a checkpoint twice gives the same table.
- The **position** (the GTID applied, or the LSN for a PostgreSQL source) is kept by the plugin, and in the destination itself for a transactional destination: on InnoDB it is written in `replication_manager_schema.cdc_position` in the same transaction as the rows. A restart resumes from it: nothing lost, nothing applied twice.
- The capture is bounded: it pauses while the checkpoints not yet applied exceed `replication-plugin-max-pending-mb`. One source transaction larger than that bound stops the plugin with the reason (**WARN0242**) rather than growing without limit.

### Apply and merge interval

- A **row engine** (InnoDB, Aria, RocksDB, TidesDB) and the apps apply each checkpoint as it comes.
- A **column store** (ColumnStore, DuckDB, S3, packed Aria) never applies row by row: the changes collect in an InnoDB **staging** table, where several changes of one key collapse into its last state, and are **merged** into the destination in bulk (the changed keys deleted, the rows bulk-loaded). The **merge interval** sets how often: 0 (the default) means every 60 seconds for a column store; set it per index (0 to 86400 seconds) or for the whole child (`replication-plugin-merge-interval`). Hourly merges (3600) cost far less on a large column-store table, while the other indexes stay live.
- When a merge takes longer than its interval, the period tunes itself up to twice the average merge duration, never above `merge-interval-max` (3600 by default). **WARN0375** says when an index cannot keep up even at that bound.
- The **delay** of a link is "now" minus the source commit time of the oldest transaction not yet applied (0 when nothing waits). Past the cluster's `failover-max-slave-delay` the row shows the link late, as for a native replica.

### Reload without downtime: versions

**Reload Index** (the index's row menu, or `POST /api/clusters/{cluster}/replication-plugin-index-actions/reload/{index}`) builds a **new version** of the index's table beside the live one:

1. The live table keeps answering queries and keeps receiving the changes during the whole reload.
2. The new version is loaded from a new snapshot, then catches up with the stream.
3. Once it has caught up, it is switched in by **one `RENAME TABLE`** (all the tables of the index at once; `EXCHANGE TABLES` on ClickHouse, a distributed table switch on Manticore, a new generation on Parquet files). The old version is dropped after the next change applied.

A failed or interrupted reload drops its new version and starts again; the live version is never touched. A reload needs room for a second copy: when the target's disk is short, the build waits with **WARN0378**. Turning `replication-plugin-reload-shadow` off reloads in place instead (the table is emptied, then filled again). A reload is never resumed half way: a plugin stopped during a build (restart, crash) drops the partial version and builds it again; the live version keeps serving.

Some reloads cannot be built beside the live table and run in place: the index's tables are gone from the child, its source lost the position it needs (purged binary logs), or the store lost the index (an app restarted without persistence).

### Per-index settings

In **Settings > High Availability > Analytic Child > Indexes** (or `[[<cluster>.replication-plugin-index]]` in the cluster configuration, or the API below):

| Setting | Default | What it does |
|---|---|---|
| `name` | | Lower-case letters, digits, `-` and `_` |
| `mode` | `index` | `index` (a query, `sql`) or `table` (the tables of `tables`) |
| `sql` | | The denormalizing query (index mode) |
| `tables` | | `schema.table` or `schema.*` (table mode) |
| `slave-schema`, `slave-table` | | Where the result is written on the child (or the app's database or table) |
| `init` | `select` | `select` (a consistent snapshot); `backup` (table mode: the parent's last logical backup) |
| `range-step` | 10000 | Rows per range read by a parallel reader |
| `max-keys-per-batch` | 0 (10000) | Changed keys one recompute of the query is restricted to; more are split |
| `target-engine` | the plugin's (InnoDB) | `InnoDB`, `Aria`, `RocksDB`, `TidesDB`, `columnstore`, `duckdb`, `s3`, `aria-packed`, `s3files`, or an app: `manticore`, `valkey`, `memcached`, `elasticsearch`, `kafka`, `rabbitmq`, `clickhouse` |
| `target-app` | | The app written into, for an app engine |
| `partition-column`, `partition-period`, `partitions-ahead`, `partition-purge-after-days` | none | RANGE partitioning by day, week, month, year, ranges of ids, or a fixed width; partitions kept ahead (0: 3); purge of old partitions (0: off) |
| `merge-interval`, `merge-interval-max` | the child's | See above |
| `shadow-reload-engine` | empty | Load a new version in another engine (for example InnoDB), then convert it to the target engine before the switch |
| `sort-key` | empty | Column stores: sort each part of a new version by these columns (better compression) |
| `doc-id` | on for a new index | The 64-bit document id column |
| `slice` | 0 | Several indexes into one table (each its own slice) |
| `views` | none | Generated parallel aggregate views |
| `target-format`, `target-payload`, `target-name`, `target-ttl`, `target-routing-key`, `target-schema-registry`, `target-vnodes` | per destination | How rows are encoded and where they go in an app (see [formats](/architecture/topologies/staging#format-and-payload-of-what-is-written)) |

A value a destination does not take is refused when the index is saved, with the reason. Changing an index's definition (its query, its tables, its engine, its format) makes it a new index, filled again by its initial load.

### Child settings

The child's own settings, in **Settings > High Availability > Analytic Child** (each one is a cluster setting, changed live from the GUI, or through the API with `POST /api/clusters/{cluster}/settings/actions/set/{setting}/{value}`, and `.../settings/actions/switch/{setting}` for an on/off setting):

| Setting | Default | What it does |
|---|---|---|
| `replication-plugin-destination` | empty (off) | The child's destination plugin; empty: not an analytic child |
| `replication-plugin-tables` | empty | Tables converted and fed at the seed (`schema.table` or `schema.*`) |
| `replication-plugin-source` | `master` | The parent's master (followed after a failover), or `host:port` of a dedicated replica |
| `replication-plugin-checkpoint-interval` | 10 | Seconds of binary log per checkpoint |
| `replication-plugin-merge-interval` | 0 | Seconds between merges of the staging; 0: each checkpoint on a row engine, every 60 s on a column store |
| `replication-plugin-merge-interval-max` | 3600 | Longest merge period the self-tuning may reach |
| `replication-plugin-threads` | 2 | Readers and writers of an initial load (1 to 64; at most 16 readers) |
| `replication-plugin-threads-max` | 0 | Cap of the self-tuning concurrency (0: four times the threads, at most 64) |
| `replication-plugin-restore-batch-gb` | 1 | Size of one part of an initial load (0.01 to 4) |
| `replication-plugin-spool-max-gb` | 64 | Disk a single-session initial load may spool on replication-manager |
| `replication-plugin-max-pending-mb` | 0 | Checkpoints held before the capture pauses (0: the larger of 1024 and threads × 512) |
| `replication-plugin-init-writer-memory-mb` | 0 | Memory the writers of an initial load may take on the target (0: an eighth of the database memory) |
| `replication-plugin-reload-shadow` | true | Reloads build a new version beside the live table; false: in place |
| `replication-plugin-index-pk-only` | true | A new index table gets its primary key only (changes of joined tables resolved on the source) |
| `replication-plugin-load-pk-order` | true | Each partition of a new version loaded in primary-key order |
| `replication-plugin-load-pk-rebuild` | false | Also rebuild each InnoDB partition before the switch |
| `replication-plugin-init-lanes` | true | Parallel readers read lanes of the driving key at once |
| `replication-plugin-sort-key-memory-mb` | 256 | Memory of the sort by `sort-key` |
| `replication-plugin-rocksdb-commit-rows` | 1000 | MyRocks version loads commit every this many rows |
| `replication-plugin-columnstore-versions` | true | ColumnStore reloads as versions |
| `replication-plugin-columnstore-cpimport` | false | Load ColumnStore versions with `cpimport` on the database node |
| `replication-plugin-s3-compression` | `zlib` | Compression of the tables moved to the S3 engine (`zlib` or `none`) |
| `replication-plugin-pack-threads` | 0 | Partitions packed (packed Aria) or published (S3) at once (0: the threads) |
| `replication-plugin-rebuild-threads` | 1 | Partitions rebuilt at once on the live index (S3, packed Aria) |
| `replication-plugin-ddl-timeout` | 0 | Deadline of a long statement on the target (0: 30 min a rebuild, 10 min a load table's preparation) |
| `replication-plugin-switch-timeout` | 0 | Deadline of a version's switch (0: 600 s) |
| `replication-plugin-stall-timeout` | 600 | Window after which a link with work and no progress raises WARN0372 (0: never) |
| `replication-plugin-manticore-per-partition` | true | One Manticore real-time table per partition |
| `replication-plugin-manticore-rt-mem-limit` | 0 | Manticore `rt_mem_limit` in MB (0: computed from the app's memory) |
| `replication-plugin-s3files-s3-provider`, `-bucket`, `-prefix` | empty | Where Parquet-file indexes are written; an empty provider switches them off |

Instance setting: `plugin-upgrade` (`auto` by default) decides when a running CDC plugin restarts on a newly delivered build. With `auto` it restarts cleanly at its checkpoint, once no initial load, rebuild or restore would be lost (**CINF0044** while it waits).

### API and MCP

| Action | REST API | MCP tool | Grant |
|---|---|---|---|
| List the indexes and which are ready | `GET /api/clusters/{cluster}/replication-plugin-index-list` | `list-cluster-analytic-indexes` | cluster-settings |
| Add or replace an index | `POST /api/clusters/{cluster}/replication-plugin-index-actions/put` (JSON body: the index) | `cluster-set-analytic-index` (name, sql, schema, table, max keys per batch) | cluster-settings |
| Remove an index (its table stays on the child) | `POST /api/clusters/{cluster}/replication-plugin-index-actions/remove/{index}` | `cluster-remove-analytic-index` | cluster-settings |
| Reload an index | `POST /api/clusters/{cluster}/replication-plugin-index-actions/reload/{index}` | | cluster-replication |
| S3 stream status | `GET /api/clusters/{cluster}/replication-plugin-stream` | `get-cluster-replication-plugin-status` | cluster-settings |
| Restart an S3 stream from zero | `POST /api/clusters/{cluster}/replication-plugin-actions/reset-stream/{stream}` | `cluster-reset-replication-stream` | cluster-replication |
| Every replication of a server, with its plugin | | `get-database-replication` | |
| Create a child (analytic copies with `destination`, `tables`) | `POST /api/clusters/{parent}/actions/create-child` | `cluster-create-child` | cluster-replication |

The MCP tool `cluster-set-analytic-index` covers the index mode's query; the other index settings are set through the GUI or the REST API. When the list of indexes is written in a configuration file, it is read-only from the API (409, "pinned").

---

## 11.13.6 What happens when...

| Event | What the CDC does |
|---|---|
| The plugin or replication-manager restarts, or is killed | The link resumes from its position. An initial load or a reload in progress is not resumed half way: its version is dropped and built again; a live index keeps serving meanwhile. |
| The **source cluster fails over** or switches over | With `replication-plugin-source = master`, every link is rewritten to the new master and resumes from its GTID there, without a new initial load (MariaDB GTIDs are the same on every server of the cluster). A dedicated replica as source that is lost pauses the link (**ERR00131**); it never moves to another server by itself. |
| The **destination** child restarts | The link waits, then catches up from its position. |
| A **DDL** on a source table (`ALTER`, `RENAME`, `DROP`) | From a MariaDB source, the destination is never altered automatically. A table of the child's copied tables keeps its old structure (**WARN0341**). An index whose source table changed is paused with the DDL as the reason (**WARN0243**): reload it to build it with the new structure. From a PostgreSQL source with **Capture DDL** on, the column changes are applied to MariaDB at their place in the stream, and any other change pauses only its table (see the [migration page](/plugins/postgresql-migration)). |
| A **TRUNCATE** on a MariaDB source table | It is a DDL in the binary log: handled as above. (A PostgreSQL source streams `TRUNCATE` as a change, see the [migration page](/plugins/postgresql-migration).) |
| The source's binary logs needed by a link are **purged** | The link cannot resume from its position: it stops with **ERR00140** and waits. **Reload Index** rebuilds it in place (a new initial load). |
| An index is **removed and added again** | It is a new index: filled again by its initial load. |
| The destination is too slow | The capture pauses at `replication-plugin-max-pending-mb`; **WARN0372** names the index and its pace when nothing progresses over a `replication-plugin-stall-timeout` window, or the backlog would take more than six windows. |

---

## 11.13.7 Monitoring

Each CDC link is a row of the servers table: a **SLAVE** row under the master it writes (an app's row for an app), named after the source and the plugin (`db1 (elasticsearch-cdc)`, `<PostgreSQL host> (postgresql-feed)`), with its capture and apply as the IO and SQL threads, its delay and its position. The child's dashboard lists each index with its state (init pending, ready), its versions, its merge interval and last merge.

| State | Level | Meaning | What to do |
|---|---|---|---|
| **CINF0017** | info | The plugin runs: GTID captured and applied, MB waiting, lag, counts | Nothing |
| **CINF0030** | info | The staging was merged into the destination | Nothing |
| **CINF0031** | info | At a child's seed, the destination plugin is making the chosen tables | Wait |
| **CINF0040** | info | PostgreSQL feed: WAL kept for it by its slot and the bound; initial load progress | Nothing |
| **CINF0044** | info | A new build of a running plugin is installed; its restart waits until nothing would be lost | Nothing, or stop and start the link |
| **WARN0242** | warning | The plugin stopped, with the reason; restart with backoff | Read the reason (a refused index definition, a transaction too large, an old plugin build) |
| **WARN0243** | warning | An apply fails and is retried; also an index paused by a DDL | Fix the target (space, rights), or reload the paused index |
| **WARN0340** | warning | At the seed, a table stays as it is (not converted), with the reason | Give the table a primary key, or accept native replication for it |
| **WARN0341** | warning | A DDL on the source is not applied to the destination | Apply it on the destination out of the binary log, or seed the child again |
| **WARN0352** | warning | A link changed by replication-manager is not running (stopped, or an index reloading) | Start it, or wait for the reload |
| **WARN0353** | warning | A merge is late | Check the destination's load and merge duration |
| **WARN0360** | warning | PostgreSQL feed: a warning about the source | See the [migration page](/plugins/postgresql-migration#11-14-8-monitoring-the-feed) |
| **WARN0369** | warning | An engine the index needs is not loaded on the child yet | A rolling restart of the child's databases loads it |
| **WARN0372** | warning | No progress, or a backlog that will take too long | Look at the destination's processlist and load |
| **WARN0375** | warning | An index cannot keep up with its merges | Raise `merge-interval-max`, or lighten the destination |
| **WARN0376** | warning | Two keys give the same document id (rare) | Match these rows by key, not by id |
| **WARN0378** | warning | A new version waits for free disk space on the target | Free space on the target |
| **WARN0379**, **WARN0380** | warning | A shared front (slices) or a parallel view could not be made | Fix the reason given; the index itself is untouched |
| **WARN0383** | warning | `cpimport` cannot run; ColumnStore versions use LOAD DATA | Fix the node, or turn `replication-plugin-columnstore-cpimport` off |
| **WARN0385** | warning | A version was not sorted whole by its sort key | Raise the sort memory, or lower the part size |
| **WARN0386**, **WARN0387** | warning | An app that holds an index (a cache, a search store) evicted or lost part or all of it; a lost index is loaded again from its source | Give the app more memory, or persistence |
| **ERR00130** | error | The source is refused (binary log, format, row image, GTID) | Fix the source's configuration (replication-manager never changes it) |
| **ERR00131** | error | The source cluster or dedicated replica is lost | Bring it back, or set `replication-plugin-source` |
| **ERR00132** | error | The plugin does not run: missing, not signed, or enterprise without a licence | Install or license it ([Plugin Interface](/plugins/plugin-interface)) |
| **ERR00140** | error | A link waits for a new initial load: its source can no longer give the changes from its position (purged binary logs, a PostgreSQL slot dropped or lost) | **Reload Index**, or **New Initial Load** for a PostgreSQL feed |

---

## 11.13.8 Limits and known gaps

- **Asynchronous.** A copy is a few seconds behind its source (the checkpoint interval, plus the merge interval on a column store). It is not a failover candidate.
- **One reader per index.** Each index has its own binary log reader on the source: many indexes mean many binlog readers.
- **DDL from a MariaDB source is not replayed.** A structure change on the source pauses the indexes it touches (reload them) and leaves copied tables in their old structure (WARN0341). A PostgreSQL source carries its column changes when its plugin's setting `replication-plugin-capture-ddl` is on.
- **Index mode needs a well-formed query:** inner joins, every table's primary key returned; a table joined twice, two result columns of one name, or a missing key column is refused with the reason.
- **Tables need a key:** a primary key, or a unique key of NOT NULL columns. Generated, invisible and BIT columns are refused by DuckDB and table mode.
- **A reload doubles the disk** of the index while both versions exist.
- **Exact per-change events** (one message per source row event, without a join) are not available: Kafka, RabbitMQ, Valkey and changelog tables receive the **last state of each document per checkpoint**.
- **Parquet files** (preview): no compaction yet; after 20,000 checkpoints in one generation the index asks for a reload.
- **ClickHouse:** `partition-purge-after-days` is refused.
- **No built-in data comparison** between a source and its copies. Compare them yourself (row counts, checksums, aggregates) when it matters.
- **Sources:** a MariaDB binary log (read with MariaDB GTIDs) and PostgreSQL logical decoding. A MySQL or Percona source is not a CDC source.

Design notes for developers: `doc/implementation/cluster/CDC_CORE.md`, `CDC_SOURCES.md`, `CDC_S3_STREAM.md`, `CDC_POSTGRESQL_DESTINATION.md` and `REPLICATION_INTERFACE.md` in the replication-manager repository.
