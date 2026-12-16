---
title: Plugin Interface (4.0)
taxonomy:
    category: docs
---

## 11.1.1 Plugin interface (4.0)

> **Available since:** replication-manager **4.0.1**. Embedded signature and licence rules: **4.0.3**.

In 4.0, replication-manager is a core plus plugins. The core monitors, elects, fails over and keeps the state machines. Every capability around it sits behind **one interface per family**: a link between two servers, a monitored product, a check, an archive, a snapshot, an orchestrator, a router.

Each family works the same way:

- **One interface.** The core, the GUI, the API and MCP call the interface, never a backend directly.
- **Several implementations.** Some are built into the binary. Others are separate programs: signed, delivered, and run by replication-manager.
- **A manifest.** A plugin says what it is: its name, its tier (free or enterprise), what it can do, and the settings it needs. The GUI draws its forms from the manifest. An action a plugin does not declare is hidden or refused.
- **A wire version.** An external plugin speaks a numbered contract. replication-manager runs only the plugins built for the wire it speaks.
- **Its own off switch and its own states.** A refused or failing plugin opens a state. A plugin call has a deadline: it does not hold the monitoring loop.

Adding a backend means implementing the interface. It does not mean a new code path in the core.

---

## 11.1.2 The families

| Family | Interface | What it does | Built in | External (separate signed program) | Wire version |
|---|---|---|---|---|---|
| **Replication and CDC links** | `ReplicationPlugin` (one `Replication` per link) | Every link of a topology: start, stop, copy, apply, position, change source, promote, bootstrap | Native replication: MariaDB, MySQL, MySQL to MariaDB, PostgreSQL, ColumnStore | CDC plugins, `repl-<source>-<target>-cdc` (binary `replplugin-<name>` also accepted) | 3 |
| **Monitors** | `Monitor`; for apps, `AppProductMonitor` | The per-tick check of every monitored object: version, role, status values, findings, graphs | `monitor_rdbms`, `monitor_cdc`, and product monitors for apps: Valkey / Redis, Memcached, Elasticsearch, Kafka, RabbitMQ, ClickHouse, PHP, Manticore, RustFS | None yet | none (in-process) |
| **Checks: log, workload, security, score, schema, config** | Log plugin wire (JSON on stdin, JSON on stdout) | Findings and score checks from what replication-manager already observed | `errorlog`, `sqlerrorlog`, `slowlog`, `auditlog`, `config-system-tables`, the enterprise advisory plugins | `plugin-*` | 4 |
| **Archives** | Archive plugin wire (one JSON request per operation) | Where backups go once they leave the backup directory: push, list, restore, forget, purge, size | restic on a local path, SFTP or S3 | `archiveplugin-*` | 1 |
| **Volume snapshots** | Snapshot plugin contract (action argument, `REPMAN_SNAPSHOT_*` environment, tab-separated output) | Take, list, delete and roll back (snapback) a snapshot of a database's data volume | `zfs`, `lvm`, `script` (your own program) | `snapshotplugin-*` | 1 |
| **Orchestrators** | `Orchestrator` | Provision, start, stop and remove database, proxy and app services; nodes, storage, secrets | OpenSVC, Kubernetes, on-premise (SSH), localhost, SlapOS, Proxmox | None | none (in-process) |
| **Routing (proxies)** | `DatabaseProxy` | Route clients to the right server and follow failovers | MaxScale, HAProxy, ProxySQL, the MariaDB shard proxy, MyProxy, Consul, external | None | none (in-process) |

The wire versions are those of 4.0.1 to 4.0.4. The 3.1 line speaks replication wire 2: a replication plugin built for one line does not run on the other.

### Replication and CDC links

A **link type is a plugin**. A replication of a cluster is one instance of it: a source, a target server and settings. A cluster with three MariaDB channels and one feed into DuckDB has four links of two plugins. Failover, switchover, rejoin, reseed and bootstrap call the interface. A failover only uses the links whose plugin can promote and change source, so never a CDC feed.

Names follow `repl-<source>-<target>-<type>`. The type is `native` (the engine replicates; replication-manager drives it) or `cdc` (replication-manager reads the source's log and applies it).

| Plugin | Type | Tier |
|---|---|---|
| `repl-mariadb-mariadb-native`, `repl-mysql-mysql-native`, `repl-mysql-mariadb-native` | native, built in | free |
| `repl-postgresql-postgresql-native`, `repl-columnstore-columnstore-native` | native, built in | free |
| `repl-mariadb-mariadb-cdc` (InnoDB and other MariaDB engines), `repl-mariadb-columnstore-cdc` | cdc | free |
| `repl-mariadb-postgresql-cdc` | cdc | free for table copy; the index mode is enterprise |
| `repl-mariadb-manticore-cdc`, `repl-mariadb-memcached-cdc`, `repl-mariadb-elasticsearch-cdc`, `repl-mariadb-rabbitmq-cdc` | cdc | free |
| `repl-mariadb-duckdb-cdc`, `repl-mariadb-clickhouse-cdc`, `repl-mariadb-kafka-cdc`, `repl-mariadb-valkey-cdc` | cdc | enterprise |
| `repl-mariadb-s3-cdc` (S3 tables, by partition), `repl-mariadb-s3files-cdc` (Parquet files, preview) | cdc | enterprise |
| `repl-postgresql-mariadb-cdc` (PostgreSQL logical decoding into MariaDB) | cdc | enterprise |

A CDC plugin is a long-running process per link, started and supervised by replication-manager. It receives its settings in its TOML and its passwords in its environment, never on its command line. What the CDC does, its modes, settings and states: [Change Data Capture (CDC)](/plugins/cdc). How to use the indexes of a child cluster: [Staging Cluster](/architecture/topologies/staging). From PostgreSQL into MariaDB: [Migrating from PostgreSQL to MariaDB](/plugins/postgresql-migration).

### Monitors

`Monitor` is what every monitored object answers: its kind, identity, version, role, status values and its per-tick check. Capabilities are separate small interfaces, asked before use: replication links, failover candidate, backup, backends, routes. Only a database server (`monitor_rdbms`) is a failover candidate.

An app gets a product monitor from its `app-monitor-mode` (`redis`, `memcached`, `elasticsearch`, `kafka`, `rabbitmq`, `clickhouse`, `php`, `manticore`, `rustfs`). The product check replaces the plain port probe, so the app keeps one state. Off switches: `app-monitor-mode = "port"` per app, `monitor-app-product = false` per cluster. Monitors run inside replication-manager, each under the cluster's timeout. See [Application Templates](/provisioning/apps).

### Checks (log family)

Workload, security, score, schema and config checks share one contract: a JSON request on standard input, a JSON response on standard output, one process per evaluation. The finding's severity sends it to its view: `SECURITY` to Security, `WORKLOAD` to Workload, `SCHEMA` to Schema. Config findings go to the Config view, never to the HA view. Details: [Log Plugin Architecture](/plugins/architecture).

### Archives

A cluster has a list of archives, each made from an archive plugin. Built in: `archive-restic-local`, `archive-restic-sftp`, `archive-restic-s3` (free). External: `archive-plakar-local`, `archive-plakar-s3`, `archive-pbs` (Proxmox Backup Server), all enterprise. See [Archive Plugins](/plugins/archive-plugins).

### Volume snapshots

Built in: `zfs` and `lvm` run on the database host; `script` runs your own program (`backup-snapshot-script`) for every action. External: `snapshotplugin-array`, enterprise, for storage arrays. It is a preview: it has not been validated on a real array. The arrays it targets are listed under [Registration](/installation/registration). Only snapshots named `repman-<time>` are pruned or deleted by replication-manager; others are listed and can be rolled back to, never removed.

### Orchestrators and routing

The orchestrators and the proxies are interfaces too, with every backend built in. Provisioning still runs your own scripts where you set them (see [Orchestrators](/provisioning/orchestrators)).

---

## 11.1.3 How a plugin reaches an instance

| Kind | Where it comes from | Who gets it |
|---|---|---|
| **Built in** | The replication-manager binary | Every instance, registered or not |
| **Free external** | The official plugin set of the release line, delivered through the instance's pull repository (`-pull`) | Registered instances, free plan included |
| **Enterprise external** | The same pull repository, from the enterprise part of the official set | Instances whose plan includes the enterprise plugins (see [Registration](/installation/registration) for plans and the test licence); an air-gapped seat loads its licence package with `license-pull` |

- Registration is free. It creates the instance's pull repository. See [Registration & SSO](/installation/registration).
- At each pull, replication-manager checks every plugin file **before** it copies it. A refused file is not copied.
- A refused pulled file, while the installed copy is still valid: the installed copy keeps running, and the instance shows **GWARN033**. A plugin with no valid copy: every cluster shows **WARN0206** with the reason.
- The official images and packages never contain an enterprise plugin binary. The release build checks it and fails otherwise.

### A new build of a running plugin

A delivered plugin replaces the installed one at once, even while it runs: the new file is written next to it, then renamed over it. A plugin run at each check (a monitoring or log check) uses the new build at its next run.

A plugin that runs all the time, such as a replication or CDC link, keeps running its old build until it restarts. The global setting **Plugin Upgrade** (`plugin-upgrade`, an instance setting) decides when it restarts on the new build:

| Mode | What a running plugin does |
|---|---|
| **auto** (default) | It restarts on the new build by itself. It stops cleanly at its checkpoint and starts again from that position: the link and its position do not change. |
| **restart** | It keeps its build until its next restart: a crash, a change of its settings, or a stop and start of the link. |
| **request** | Planned: an operator chooses when. Not available yet. |

With **auto**, a plugin restarts on a new build only when:

- the new build speaks the same wire version as this replication-manager. A build of another wire, or one too old to say its wire, waits for a restart by hand;
- no work would be lost. The restart waits while an index is loading or being rebuilt, or while a restore feeds the plugin.

While a plugin waits, the cluster shows **CINF0044** with the plugin, the new build and what it waits for. The plugin log records each upgrade with the old and the new build (checksum, size, date). The plugin's own log names the build at each start.


---

## 11.1.4 The embedded signature and the official key

Since 4.0.3 (and 3.1.55), the signature is **inside the plugin binary**. There is no `.sig` file beside it.

- The signature covers the binary, the plugin's **name**, its **family** and its **wire version**. It cannot be moved to another plugin or another binary.
- It is Ed25519, made with the official Signal18 key. Every official build ships the public key in `<ShareDir>/plugins/plugin-signing.pub`. Its SHA-256 fingerprint is `a8281c2e2c2cadf0d4d9bc9566c94887f7850030a8a1328d38cda7c4353e250e`.
- Before a plugin is copied or run, replication-manager checks, in order: a signature is present; it verifies with the key; the signed name is the file's name; the signed family and wire are the ones this replication-manager speaks. Any failure refuses the plugin (**WARN0206** with the reason).
- So a plugin runs on every release of the same wire, whatever build made it.
- A plugin built before the embedded signature is still accepted when the detached `.sig` of the installed release verifies it. This transition ends with the next release line (4.1) at the latest.
- A build from source without the official key signs with a local key. Its instance refuses every delivered plugin and shows **GWARN032**. Run an official build, or point `plugin-signing-public-key` at the official key, to receive delivered plugins.

The signature proves who built the plugin. It does not grant the right to run it: the licence does.

---

## 11.1.5 Enterprise plugins need a licence of the instance

An enterprise plugin (enterprise replication, archive and snapshot plugins) **starts only when the instance holds a licence for its own identity**:

| Licence the instance holds | Enterprise plugins |
|---|---|
| A paid licence, still valid | Start |
| A paid licence, **expired** | Start: what was paid is kept |
| A test licence, still running | Start |
| A test licence that ended | Do not start |
| No licence, or a licence of another instance | Do not start |

- The licence is read at start and after each pull: the signed `license.json` and `license.sig` of the pull repository, or a seat's licence package. No setting is needed.
- When an enterprise plugin cannot start, nothing is deleted. The dashboard shows **GWARN031** with the plugins concerned and the reason. They start by themselves, without a restart, when a licence arrives.
- When a test licence ends, the running enterprise plugins stop within a minute. A replication link is stopped and kept as it is; **ERR00132** says why. It resumes when a licence arrives.
- A copied plugin does not start on another instance: the licence names the instance.
- **Free plugins never depend on a licence.**

On 3.1, the built-in `enterprise-*` advisory plugins follow the same rule. On 4.0 they run on every instance; their advisory data is refreshed on paid plans only (see [Enterprise Plugins](/plugins/enterprise-plugins)).

---

## 11.1.6 Paid once, for life

- A paid licence that ends stops one thing only: **new plugins and updates**.
- Everything already delivered keeps working: the plugins, monitoring, failover, arbitration.
- A later test licence never replaces a paid one: the instance keeps the licence that grants the most.
- What you paid for is what existed during your contract, on your plugin wire version. Plugins built afterwards, or built for a newer wire of a newer replication-manager, come with a renewed licence.

The full rules, and what each plan includes, are on the [Registration](/installation/registration) page.

---

## 11.1.7 Writing a plugin

- **A check (log family):** a static Go binary that reads a `wire.Request` on stdin and writes a `wire.Response` on stdout. Start with [Developing Plugins](/plugins/developer).
- **A replication, archive or snapshot plugin:** each family's contract is in the replication-manager repository: `cluster/replplugin/wire`, `cluster/archiveplugin/wire`, and `share/scripts/volume_snapshot.sh` for snapshots. The design notes are under `doc/implementation/cluster/` (`REPLICATION_INTERFACE.md`, `BACKUP_ARCHIVE_PLUGINS.md`, `VOLUME_SNAPSHOTS.md`, `PLUGIN_EMBEDDED_SIGNATURE.md`).
- **Signing your own plugin:** generate a key pair with `replication-manager plugin-keygen`, sign with `replication-manager plugin-sign --plugin-private-key <key> <binary>`, and set `plugin-signing-public-key` to your public key. That instance then accepts plugins signed with your key only: it refuses the official delivered set.
- Not an option: a plugin built for another wire version. Rebuild it against the wire of the release that runs it.
