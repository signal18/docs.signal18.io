---
title: "Migrating from PostgreSQL to MariaDB"
taxonomy:
    category: docs
---

## 11.14.1 What the PostgreSQL feed does

> **Available since:** replication-manager **4.0.1**. Enterprise plugin `repl-postgresql-mariadb-cdc` (binary `replplugin-postgresql`).

A MariaDB cluster can receive, continuously, the rows of chosen tables of a **PostgreSQL** cluster. Both clusters are monitored by the same replication-manager. This is the base of a **migration from PostgreSQL to MariaDB**: the MariaDB copy is loaded once, then kept up to date with every change committed on PostgreSQL, until you move your application to MariaDB. It can also simply keep a MariaDB copy of PostgreSQL data for reporting.

How it works, in one paragraph: the feed uses PostgreSQL's own **logical decoding** with the standard `pgoutput` output plugin, through a **publication** and a **replication slot**. It never puts a trigger on your tables and never writes into your PostgreSQL tables. It loads the existing rows from the snapshot the slot exports when it is created, then streams the changes from that exact point: no gap, no overlap. Every change is applied to MariaDB (InnoDB) in its source transaction's order, and the PostgreSQL WAL is acknowledged only once MariaDB has committed it.

The feed is built on the same CDC core as every other replication-manager CDC plugin (see [Change Data Capture](/plugins/cdc)): same checkpoints, same position handling, same states, same dashboard row.

**What it is not.** The feed is one-way (PostgreSQL to MariaDB). It does not convert your application, your SQL, your stored procedures, your views or your sequences. It does not compare the two databases for you, and it does not move your application: replication-manager keeps the copy current, **moving the application is your step** ([11.14.11](#11-14-11-moving-the-application)).

---

## 11.14.2 Prerequisites

### On PostgreSQL

| Requirement | Why | Checked |
|---|---|---|
| PostgreSQL **12 or later** | Logical decoding with `pgoutput` and an exported snapshot | Refused below 12 |
| `wal_level = logical` | Logical decoding needs it; changing it needs a restart of PostgreSQL | Refused otherwise |
| The PostgreSQL cluster's monitoring user (its `db-servers-credential`) has **`REPLICATION`** (or is superuser) and can `SELECT` the carried tables | The feed opens a replication connection and reads the tables in the snapshot | Refused without `REPLICATION` |
| Room for **one more replication slot and one more WAL sender** (`max_replication_slots`, `max_wal_senders`) | The feed holds one slot and one walsender connection | By PostgreSQL itself |
| `max_slot_wal_keep_size` set (PostgreSQL 13+) | Bounds the WAL a slot can keep while the feed is down | Warning (WARN0360) when unset |
| Each carried table has a **primary key** | Each row is applied by its key | Refused otherwise |
| Each table's **replica identity** is `DEFAULT` (the primary key) or `FULL` | An update or delete must carry the key | Refused otherwise |
| Tables are plain tables, **not partitioned tables** | Partitioned tables are not carried yet | Refused |

replication-manager never changes any of these settings on PostgreSQL: they are your choice and your restart.

**Replica identity and large values.** With `REPLICA IDENTITY DEFAULT`, PostgreSQL does not send an unchanged large (TOASTed) value in an update. When that happens the feed stops on that table and names the fix: `ALTER TABLE ... REPLICA IDENTITY FULL` on PostgreSQL. It never writes a row without its value. Tables with large text, JSON or bytea values that are updated without changing them are good candidates for `FULL`.

### On MariaDB

- A MariaDB cluster of the same replication-manager. The feed writes into its **master** with that cluster's monitoring user, which needs the right to create databases and tables and to write them.
- An instance whose plan grants the enterprise plugins, and the plugin delivered (see [Plugin Interface](/plugins/plugin-interface#11-1-3-how-a-plugin-reaches-an-instance)). Without it the feed is refused with **ERR00132**, saying why.
- `local_infile` is not required: large parts are loaded with `LOAD DATA LOCAL` when the server allows it, else with `INSERT`s.

---

## 11.14.3 What the feed creates on PostgreSQL

The feed uses two objects on the source, both named **`repman_<MariaDB cluster name>`** (lower case; any character other than a letter or a digit becomes `_`; at most 63 characters):

- a **publication** of the carried tables: `CREATE PUBLICATION repman_<cluster> FOR TABLE ... WITH (publish = 'insert, update, delete, truncate')`;
- a **logical replication slot** using `pgoutput`, created with an exported snapshot; on PostgreSQL 17 it is a **failover slot** (`FAILOVER true`, see [11.14.10](#11-14-10-a-failover-of-the-postgresql-cluster));
- only when you allow the feed to carry schema changes: the DDL capture (an event trigger and the table `replication_manager_schema.ddl_log`), see [11.14.12](#11-14-12-schema-changes).

**They are created only when you allow it.** The setting **Create Publication and Slot** (`replication-plugin-feed-create-source-objects`) is **off by default**, because creating them is a change of your database. When it is off and an object is missing, the feed does not start and its state gives you the exact statement to run yourself (or to have your DBA run). Note that PostgreSQL only lets the owner of the tables (or a superuser) put them in a publication.

Rules the feed follows on the source:

- A publication of that name that the feed did not create must already publish insert, update and delete and carry the tables; it is never altered. If it does not publish `truncate`, the feed warns (WARN0360): a `TRUNCATE` on PostgreSQL would then not empty the MariaDB table.
- A slot of that name that the feed did not create is refused, never dropped or reused.
- Your other slots and publications are never touched.
- Every statement the feed runs on PostgreSQL is logged by replication-manager, once, as it ran.

---

## 11.14.4 Setting up the feed

On the **MariaDB** cluster: **Settings > High Availability > CDC Feed**.

| GUI | Setting | Default | What it does |
|---|---|---|---|
| Source Cluster | `replication-plugin-feed-source-cluster` | empty | The PostgreSQL cluster to read from. Empty: no feed (the off switch) |
| Source Database | `replication-plugin-feed-database` | empty | The PostgreSQL database (logical decoding reads one database) |
| Carried Tables | `replication-plugin-feed-tables` | empty | `schema.table` or `schema.*`, comma separated |
| Create Publication and Slot | `replication-plugin-feed-create-source-objects` | false | Allow the feed to create its publication and slot |
| Retained WAL Bound (MB) | `replication-plugin-feed-retained-max` | 10240 | The most WAL the slot may keep on PostgreSQL, see [11.14.9](#11-14-9-the-wal-bound) |
| Feed Running | `replication-plugin-feed-enabled` | true | Start or stop the feed; stopped, its position, slot and publication are kept |

Each setting can also be set through the API: `POST /api/clusters/{cluster}/settings/actions/set/{setting}/{value}` (and `.../settings/actions/switch/{setting}` for the two on/off settings), or in the cluster's configuration file.

Typical order:

1. On PostgreSQL: `wal_level = logical` (restart), `max_slot_wal_keep_size`, `REPLICATION` for the monitoring user, primary keys and replica identities checked.
2. On the MariaDB cluster: set **Source Database** and **Carried Tables**, then **Create Publication and Slot** (or create the publication yourself), then **Source Cluster**. The feed starts at the next monitoring tick.
3. Watch the feed's row and its states (below) until the initial load ends.

The feed's checkpoint interval is the MariaDB cluster's `replication-plugin-checkpoint-interval` (10 seconds by default).

---

## 11.14.5 The initial load

1. The feed checks the source (version, `wal_level`, `REPLICATION`), then describes each carried table from the PostgreSQL catalog and maps each column's type ([11.14.7](#11-14-7-type-mapping)). **If any table cannot be carried, the feed does not start**: its state lists every refused table with the reason. Fix the table, or remove it from **Carried Tables**.
2. It checks or creates the publication, then creates the slot. The slot **exports a snapshot**, which the feed imports at once into a `REPEATABLE READ READ ONLY` transaction.
3. It makes each table on MariaDB:
   - each PostgreSQL **schema becomes a MariaDB database** of the same name (created when missing), each table keeps its name;
   - `ENGINE=InnoDB`, `DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_nopad_bin`, the columns in the source's order with their NULL / NOT NULL, and the source's **primary key**;
   - a MariaDB table of the same name and the **same columns** is emptied and reused; a table of the same name with **other columns** is refused, never dropped.
4. It reads each table in the snapshot and writes the rows to MariaDB through the CDC core's checkpoints. The state **CINF0040** shows the initial load's progress.
5. The load ends at the slot's consistent point, which is exactly where the stream starts.

What is **not** created on MariaDB: secondary indexes, foreign keys, `CHECK` and `UNIQUE` constraints other than the primary key, column defaults, `AUTO_INCREMENT`, sequences, views, functions, procedures, triggers, users and grants. Add what your application needs on MariaDB yourself (indexes can be added while the feed runs; see the note on [schema changes](#11-14-12-schema-changes) for columns).

**Collation.** Every string column is `utf8mb4` with the binary no-pad collation `utf8mb4_nopad_bin`: comparisons are byte by byte, case-sensitive, and trailing spaces count, so two keys distinct on PostgreSQL never collide on MariaDB. If your application relies on case-insensitive comparison on MariaDB, change the collation of those columns after reviewing that no key would collide.

---

## 11.14.6 Continuous sync

- **Inserts, updates and deletes** are applied in their transactions. An update that changes the primary key deletes the old row and writes the new one.
- **TRUNCATE** of a carried table (with `CASCADE` too) is streamed: the MariaDB table is emptied inside the same checkpoint transaction, before the rows written after it.
- **Position.** The position is a PostgreSQL **LSN**, stored on MariaDB with the rows (`replication_manager_schema.cdc_position`), in the same transaction. The slot is acknowledged only up to what MariaDB committed; when nothing is waiting, the feed also acknowledges the keepalive position, so an idle feed does not hold WAL.
- **Restart.** A stopped, killed or restarted feed (or replication-manager) resumes from that LSN: a transaction whose commit is before it is skipped, nothing is applied twice and nothing is lost.
- **Replicas of the MariaDB cluster.** The feed's writes are a copy, written with the binary log on: the MariaDB cluster's own replicas follow them by native replication.
- **Delay.** The feed's delay is "now" minus the PostgreSQL commit time of the oldest transaction not yet applied on MariaDB (0 when nothing waits).

---

## 11.14.7 Type mapping

Each PostgreSQL type maps to exactly one MariaDB type with a checked conversion. **Nothing is converted silently**: a type without a faithful equivalent refuses its table at the start, and a value MariaDB cannot hold stops the feed with the table and the column. If MariaDB would change a value while loading it (a load warning: truncated, refused, converted), the checkpoint is rolled back and the feed stops with the warning.

| PostgreSQL | MariaDB | Notes |
|---|---|---|
| `smallint`, `integer`, `bigint` (`serial`, `bigserial`, identity) | `SMALLINT`, `INT`, `BIGINT` | No `AUTO_INCREMENT`: the values come from PostgreSQL |
| `numeric(p,s)` | `DECIMAL(p,s)` | p ≤ 65, s ≤ 38; a negative scale is refused |
| `numeric` (no precision) | `DECIMAL(65,30)` | Each value checked: at most 35 integer and 30 fractional digits; `NaN` and infinity stop the feed |
| `real`, `double precision` | `FLOAT`, `DOUBLE` | `NaN` and infinity stop the feed |
| `boolean` | `TINYINT(1)` | 1 / 0 |
| `text`, `character varying` | `LONGTEXT`; `VARCHAR(n)` up to 16383, `LONGTEXT` above | |
| `text` in a primary key | `VARCHAR(768)` | A longer key value stops the feed (InnoDB's key length) |
| `character(n)` | `CHAR(n)` up to 255, `VARCHAR(n)` above | |
| `bytea` | `LONGBLOB` (`VARBINARY(3072)` in a primary key) | |
| `uuid` | `CHAR(36)` | Not MariaDB's `UUID` type, which refuses UUID versions PostgreSQL accepts |
| `json`, `jsonb` | `JSON` | Refused in a primary key |
| `date` | `DATE` | Infinity, BC dates and years over 9999 stop the feed |
| `timestamp(p)` | `DATETIME(p)` (6 when not declared) | Same limits |
| `timestamp(p) with time zone` | `DATETIME(p)`, in **UTC** | The feed's PostgreSQL sessions run in UTC |
| `time(p)` | `TIME(p)` | |
| arrays (any element type) | `JSON` array | Numbers, booleans, strings, `null`; nested for several dimensions; refused in a primary key |
| enum types | `ENUM('...')` | A label added on PostgreSQL after the start stops the feed, or pauses the table when schema changes are carried (rebuild it) |
| `inet`, `cidr` | `VARCHAR(49)` | As text |
| `macaddr` | `CHAR(17)` | As text |

**Refused** (the table is refused, with the reason): `time with time zone`, `interval`, `money` (it depends on `lc_monetary`: use `numeric`), domains, composite types, range and multirange types, and any type not in the table above. Generated columns are not sent by logical decoding and are not carried.

---

## 11.14.8 Monitoring the feed

In the dashboard the feed is a **SLAVE** row under the MariaDB master, named `<PostgreSQL master host> (postgresql-feed)`: its IO thread is the capture, its SQL thread the apply, its delay as above, its position the LSN applied (the details also show the LSN read).

| State | What it says | What to do |
|---|---|---|
| **CINF0040** | The WAL the slot keeps on PostgreSQL for the feed, and the bound; the initial load's progress | Nothing |
| **CINF0017** | The feed runs: positions captured and applied, waiting MB, delay, counts | Nothing |
| **WARN0360** | A warning about the source: `max_slot_wal_keep_size` unset; the slot at 80% of its bound or more; a slot over the bound that the feed did not create; no failover slot (before PostgreSQL 17); `synchronized_standby_slots` unset; a publication without `truncate` | Read the reason; most are PostgreSQL settings to review |
| **WARN0242** | The feed stopped (a refused table, a schema change, a value MariaDB cannot hold, a missing publication or slot...), with the reason; it is restarted with a backoff | Fix the reason given |
| **WARN0243** | An apply on MariaDB fails and is retried | Fix MariaDB (space, rights) |
| **ERR00140** | The feed waits for a **new initial load**: its slot is gone (dropped at the bound, lost by PostgreSQL, missing after a failover), or its position is past a failover fork | **New Initial Load** |
| **ERR00131**, **ERR00132** | The source cluster is not found, is not PostgreSQL, or the plugin cannot run (missing, enterprise not granted) | Fix the setting or the delivery |

The feed is also visible through the replication interface as a link of kind `cdc` (MCP `get-database-replication` on the MariaDB master).

---

## 11.14.9 The WAL bound

A replication slot makes PostgreSQL keep WAL until the feed has applied it.

- **During the initial load**, WAL piles up: the slot is created before the load, and nothing is consumed from it until the load ends. This is where the bound matters most.
- **Once streaming**, the feed releases WAL as MariaDB commits, and what waits inside the feed is capped by size (`replication-plugin-max-pending-mb`: the capture pauses above it). Retained WAL grows again only if the feed stops or falls far behind.

The feed protects your source in both cases:

- Every 30 seconds the feed reads the WAL its slot retains and the slot's `wal_status`, shown in **CINF0040**.
- From **80%** of `replication-plugin-feed-retained-max` (10240 MB by default): **WARN0360**.
- **Above the bound**: the feed closes its stream, **drops its own slot** (`pg_drop_replication_slot`, logged), and stops with **ERR00140**. It then needs a new initial load. A slot over the bound that the feed did not create is never dropped: WARN0360 says so.
- A slot that PostgreSQL itself invalidated (`wal_status = lost`, because of `max_slot_wal_keep_size`) or that disappeared: **ERR00140** too.
- **While the feed is not running at all** (stopped, replication-manager down), only PostgreSQL's `max_slot_wal_keep_size` bounds the slot. That is why its absence is a warning: set it.

---

## 11.14.10 A failover of the PostgreSQL cluster

The feed always reads the PostgreSQL cluster's **current primary**: after a failover or a switchover of the PostgreSQL cluster, replication-manager points the feed at the new primary and restarts it. Whether it resumes depends on the slot:

- **PostgreSQL 17 with slot synchronization.** The slot is created as a failover slot. When the standbys synchronize slots (`sync_replication_slots = on`, `hot_standby_feedback = on`, `primary_slot_name`, a `dbname` in `primary_conninfo`: your configuration, never changed by the feed), the promoted standby already has the slot and the feed **resumes from its position**, without a new initial load. Set `synchronized_standby_slots` on the primary as well: the feed then never receives a change that the standbys have not received yet (WARN0360 warns when it is unset).
- **Before 17, or a standby that does not synchronize slots.** The new primary has no slot: the feed stops with **ERR00140**, naming the failover (the timelines), the new primary and why the slot is missing, and needs a new initial load. WARN0360 warns about this in advance.
- **A fork.** If the feed had applied changes that the promoted standby never received (asynchronous standby), its position is past the point where the new timeline starts: it refuses to resume (**ERR00140**), because those rows exist on MariaDB only. A new initial load rebuilds a consistent copy. A source with another system identifier (another cluster) is refused too.
- **After a switchover**, the feed's old slot stays on the former primary, now a standby, and prevents the new slot from being synchronized there. Drop it on that standby (`SELECT pg_drop_replication_slot('repman_<cluster>');`) so that the next failover keeps the feed. The feed never connects to the standbys, so it does not drop it itself.

---

## 11.14.11 Moving the application

replication-manager keeps the MariaDB copy current; **it does not decide when the copy is complete enough, and it does not move the application.** There is no built-in consistency check between PostgreSQL and MariaDB before the move, and no orchestrated cut-over yet: these are your steps. A checklist:

1. **Prepare MariaDB for the application:** secondary indexes, constraints, defaults, `AUTO_INCREMENT` or sequences starting above the highest values copied, views, routines, users and grants. Convert and test the application's SQL against MariaDB (a staging copy of the application is the safe way).
2. **Compare the data** while the feed runs: row counts per table, then checksums or aggregates over key ranges, on both sides. Remember that the feed is a few seconds behind.
3. **Stop the writes on PostgreSQL** (your application, or `default_transaction_read_only` for the application's users).
4. **Wait until the feed has applied everything:** its delay is 0 and nothing waits (0 MB waiting in CINF0017). The feed's row shows the LSN it applied, which you can set against PostgreSQL's (`SELECT pg_current_wal_lsn();`); PostgreSQL's own LSN may stay a little ahead, as it also counts WAL of tables the feed does not carry.
5. **Compare again** if you need certainty, then point the application at MariaDB (through your proxy, its routes are managed by replication-manager as for any MariaDB cluster).
6. **Stop the feed** (**Feed Running** off), then remove it ([11.14.13](#11-14-13-rebuilding-and-removing-the-feed)).

There is no reverse feed (MariaDB back to PostgreSQL) today: plan your rollback accordingly, for example by keeping PostgreSQL untouched and read-only until you are confident.

---

## 11.14.12 Schema changes

PostgreSQL's logical decoding carries **no DDL**. The feed can carry the schema changes of the carried tables itself, if you allow it. This is part of the enterprise PostgreSQL feed plugin: the translation of a PostgreSQL schema change into a MariaDB one is enterprise, and the public CDC core only carries the change (a MariaDB destination without that edition pauses the table instead).

### Allowing it: the setting Capture DDL

The setting **`replication-plugin-capture-ddl`** belongs to the PostgreSQL feed plugin. Find it in **Settings → High Availability → Replication Plugins**, under the PostgreSQL feed. It is **off by default**, because turning it on installs objects in your PostgreSQL database:

- the schema `replication_manager_schema`, with a table `ddl_log`;
- a function `replication_manager_schema.log_ddl()`;
- two event triggers, `replication_manager_log_ddl` and `replication_manager_log_ddl_drop`, which write each DDL statement of the database into `ddl_log`.

This is the same DDL capture that replication-manager uses for its own PostgreSQL logical replication. When it is already installed (a PostgreSQL cluster in logical replication), the feed uses it as it is.

The setting is read when the feed starts: after turning it on (or off) while the feed runs, stop and start the feed (its replication link) for it to apply. Creating an event trigger needs a **superuser**. If the feed's user is not one, the feed warns (WARN0360) and runs as before. Your DBA can then install the capture and turn the setting on.

The feed adds `ddl_log` to its own publication. A publication you manage yourself is never changed: the warning gives the `ALTER PUBLICATION ... ADD TABLE replication_manager_schema.ddl_log` to run.

When the feed owns the log, it keeps it small: above 1000 rows already applied, the oldest are deleted down to the last 500, and each delete is logged.

### What is carried

Each DDL statement reaches the feed in the stream, at its exact place, also inside a transaction. A DDL that is rolled back never arrives. The feed applies on MariaDB:

| On PostgreSQL | On MariaDB |
|---|---|
| `ADD COLUMN` (nullable, or with a default) | `ADD COLUMN` with the mapped type ([11.14.7](#11-14-7-type-mapping)); the rows already in the table get the default's value, exactly as PostgreSQL shows it |
| `DROP COLUMN` | `DROP COLUMN` |
| `RENAME COLUMN` (primary key columns too) | `RENAME COLUMN` |
| `ALTER COLUMN ... TYPE` without `USING`, within one family, wider or narrower: `smallint`/`integer`/`bigint`, `varchar`/`text`, `numeric`, `timestamp` or `time` of one kind | `MODIFY COLUMN` with the new mapped type, in a strict session: PostgreSQL only logs a narrowing every value fitted, and a value that does not fit on MariaDB is an error that pauses the table, never a truncation |
| `ALTER COLUMN ... DROP NOT NULL` | the column allows NULL |
| `SET`/`DROP DEFAULT`, `SET NOT NULL`, constraints other than the primary key, indexes, storage settings, owner | nothing: no row and no column changes |

Each change is checked against the MariaDB table first, so applying the same change twice after a crash gives the same table.

### What pauses a table

Any other change of a carried table **pauses that table only**:

- `DROP TABLE`, or renaming the table;
- a primary key added, or a primary key column dropped;
- a type change with `USING` (the values rewritten outside the log), or across type families (`integer` to `text`, `real` to `double precision`, ...);
- a change MariaDB refuses in its strict mode (a value that does not fit the new type there): the pause gives MariaDB's error;
- a `serial`, identity or generated column added, or a default that PostgreSQL computed for every row (a volatile default: those values are not in its log);
- `SET UNLOGGED`, `REPLICA IDENTITY NOTHING` or `USING INDEX`;
- a label added to the enum type of a carried column;
- a column change made inside a function or a `DO` block, which the feed cannot read (it shows when the table's next change arrives).

A paused table keeps its rows on MariaDB but receives no more changes; the other tables go on. The state **WARN0243** gives the table, the exact statement and the reason. A **New Initial Load** ([11.14.13](#11-14-13-rebuilding-and-removing-the-feed)) clears the pause: the tables the feed created are made again from the source's current columns and types, then reloaded (a table it did not create is emptied, as before). The source is never touched. Dropping a table the feed created also removes what you added to it on MariaDB (an index, a grant, rows of your own): add those again after a rejoin, or keep them in another table.

A type change MariaDB applies with `MODIFY COLUMN` rewrites the whole table: on a large table the feed's changes wait for it to finish (the feed is delayed, nothing is lost).

A **new table** created on PostgreSQL that matches **Carried Tables** is not carried automatically: the feed warns (WARN0360), and a new initial load carries it.

### Turning it off

Switched off, the feed carries no schema change and installs nothing. The capture is shared: it stays **active** while at least one consumer wants it (the PostgreSQL logical replication of that cluster, or another feed with this setting on), and is **disabled** (its event triggers disabled: nothing is logged) when none does. A setting never removes its objects. The feed then works as before: a changed table stops the feed ("schema drift"). Apply the same change on MariaDB, with the columns in the same order, and the feed resumes; or rebuild the feed. The feed's **Drop Source Objects** action removes what the feed installed (the event triggers, the log, its function and its schema), unless another publication carries the log.

---

## 11.14.13 Rebuilding and removing the feed

**New Initial Load** (Settings > CDC Feed, or `POST /api/clusters/{cluster}/replication-plugin-actions/reinit/postgresql`, grant `cluster-replication`): the feed stops, its position and pending checkpoints are removed, and it starts again with a new initial load. **The MariaDB tables are emptied, then copied again** from a new snapshot: during that time they are incomplete. What the feed created on PostgreSQL is kept and replaced by the new load.

**Removing the feed:**

1. Turn **Feed Running** off (`replication-plugin-feed-enabled = false`). The feed stops; its position, slot and publication stay. While it is stopped, the slot keeps WAL on PostgreSQL (bounded only by `max_slot_wal_keep_size`): do not leave it stopped for long.
2. **Drop Slot and Publication on Source** (`POST /api/clusters/{cluster}/replication-plugin-actions/drop-source-objects/postgresql`, grant `cluster-replication`): drops the slot and the publication **that the feed created**, nothing else. It is refused while the feed runs. The statements run are returned and logged.
3. Empty **Source Cluster**. The MariaDB tables stay as they are: they are now ordinary MariaDB tables.

If you created the publication yourself, drop it yourself (`DROP PUBLICATION ...`).

---

## 11.14.14 Limits

- **One-way, one PostgreSQL database per MariaDB cluster.** No reverse feed, no bidirectional sync.
- **No built-in comparison** of the two databases and **no orchestrated cut-over**: moving the application is the operator's step ([11.14.11](#11-14-11-moving-the-application)).
- **Schema objects** other than tables, columns and primary keys are not created on MariaDB; **DDL is not carried**.
- **Partitioned tables** are not carried yet; tables without a primary key are refused.
- **Types** without a faithful MariaDB equivalent are refused, never approximated (see the table above).
- **InnoDB only** as destination of the feed.
- **A failover of PostgreSQL** keeps the feed only with PostgreSQL 17 failover slots synchronized to the standby; otherwise a new initial load follows.
- **A new initial load empties the MariaDB tables** while they are copied again.

Design notes for developers: `doc/implementation/cluster/CDC_SOURCES.md` in the replication-manager repository (the capture source contract of the CDC core, which the PostgreSQL plugin implements).
