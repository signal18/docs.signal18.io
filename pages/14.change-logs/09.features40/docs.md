---
title: 4.0 Features
taxonomy:
    category: docs
---

### 14.9.0.1 Features

The 4.0 line starts with 4.0.1 (11 December 2026); there is no 4.0.0 release. This page covers 4.0.1 to 4.0.4. Each release's full notes are in the replication-manager `CHANGELOG.md` and on its GitHub release page.

#### 14.9.0.1.1 The plugin interface

* **Version 4.0.1 - Every capability is a plugin behind one interface per family**: replication and CDC links, monitors of databases and apps, log checks (workload, security, score, schema, config), archives, volume snapshots, orchestrators and routing. The core monitors, elects and fails over; each family has one interface, built-in implementations and, for some families, signed external plugins with a manifest and a wire version (log 4, replication 3, archive 1, snapshot 1). [See documentation](/plugins/plugin-interface)

* **Version 4.0.1 - One build**: a single server binary; `-osc` and `-pro` are links to it, and the flavour follows the name it is started by.

#### 14.9.0.1.2 Replication and CDC plugins

* **Version 4.0.1 - Replication plugin interface**: every replication link of a server is a `Replication` object of its plugin, with its source and target cluster and server. Built-in native plugins: MariaDB and MySQL binlog replication (with Galera and Group Replication), MySQL to MariaDB, ColumnStore, PostgreSQL streaming and logical replication. The statements and their order are unchanged; failover keeps its promotion order. [See documentation](/plugins/plugin-interface)

* **Version 4.0.1 - CDC to analytic children and indexes**: a child cluster receives its parent's changes through a CDC plugin, as a table copy or as a denormalized index. Destinations: MariaDB, ColumnStore, PostgreSQL, ClickHouse, DuckDB, S3, and search, cache and stream apps (Manticore, Elasticsearch, Valkey, Memcached, Kafka, RabbitMQ). Init and reload streams, versions of an index, S3 transport. Capture from PostgreSQL into MariaDB. Free and enterprise plugins are listed on the plugin interface page. [See documentation](/architecture/topologies/staging)

* **Version 4.0.1 - CDC to Parquet files in a bucket (enterprise, preview)**: an index or a table copy with target engine `s3files` is written as Parquet files into an S3-compatible bucket, made visible by a manifest written after its files, read merge-on-read by DuckDB or a lakehouse tool. Settings `replication-plugin-s3files-s3-provider` (empty: off), `-bucket`, `-prefix`. Preview: no compaction of the checkpoint files yet. [See documentation](/architecture/topologies/staging)

* **Version 4.0.1 - Engines bundle**: S3, DuckDB, Spider, TidesDB and ColumnStore engines on MariaDB's official images.

#### 14.9.0.1.3 Apps and monitors

* **Version 4.0.1 - One app model**: an app's configuration is a section of the cluster configuration. Database engines can run as apps (PostgreSQL primary, standby and peer templates).

* **Version 4.0.1 - Product monitors for apps**: `app-monitor-mode` selects a product monitor that checks the app itself instead of its port: Valkey / Redis, Memcached, Elasticsearch, Kafka, RabbitMQ, ClickHouse, PHP, Manticore, RustFS. It replaces `prov-app-configurator`; a template that still uses `config.provAppConfigurator` keeps working. Per-cluster off switch `monitor-app-product`. [See documentation](/provisioning/apps)

* **Version 4.0.1 - One monitor scheduler**: databases, proxies and apps are checked from the cluster tick (WARN0377).

#### 14.9.0.1.4 Orchestrators

* **Version 4.0.1 - Orchestrator interface**: OpenSVC, Kubernetes, on-premise (SSH), localhost, SlapOS and Proxmox are backends of one `Orchestrator` interface. [See documentation](/provisioning/orchestrators)

* **Version 4.0.1 - Proxmox VE backend**: stop, start, reboot and status of the VM under a database server, and an optional host step in a rolling upgrade. Off by default.

* **Version 4.0.1 - On-premise SSH settings** in the API and the GUI.

* **Version 4.0.1 - Cluster action workflow** (states CINF0043, ERR00143, ERR00144).

#### 14.9.0.1.5 Plugin signature and licence

* **Version 4.0.3 - Embedded plugin signature**: every plugin binary carries its own Ed25519 signature, with its name, family, wire version and build version. replication-manager runs a plugin of any official build of the same wire; an unsigned, tampered, misnamed or wrong-wire plugin is refused with WARN0206. No `.sig` file is written any more. A plugin built before is still accepted through the `.sig` its release shipped. [See documentation](/plugins/plugin-interface)

* **Version 4.0.3 - Enterprise plugins by subscription**: no official image or package holds an enterprise plugin binary; the signed binaries are delivered through the `-pull` repository to the instances whose plan includes them.

* **Version 4.0.3 - Commercial plugins need a licence of the instance**: an enterprise replication, archive or snapshot plugin starts only with a Cloud18 licence of the instance: paid (valid or expired: what was paid is kept for life) or a test licence still running. Otherwise it is not started, nothing is deleted, and GWARN031 says why. When a test licence ends, a running plugin stops within a minute (ERR00132 on a replication link, its position kept) and starts again when a licence arrives. Free plugins never depend on a licence. [See documentation](/installation/registration)

* **Version 4.0.3 - Air-gapped seats keep their plugins across a package upgrade**: the `.sig` files of a licence package are kept in the data directory (`licence-sigs`).

* **Version 4.0.4 - Every built plugin is published**: the replication and archive plugins missing from the 4.0.3 published set are delivered; a release can no longer ship a partial set.

* **Version 4.0.4 - GWARN032 and GWARN033**: GWARN032 when the plugin signing key in use is not the official key; GWARN033 when a pulled plugin file is refused while its installed copy still verifies and keeps running.

* **Version 4.0.4 - Licence plugin through `-pull` accepted again**: since 4.0.3 it was refused as unsigned.

#### 14.9.0.1.6 Arbitration and high availability

* **Version 4.0.3 - Arbitration stays unlocked on its release line**: once switched on with a support or partner plan, arbitration stays on whatever happens next on the 4.0 line: the end of the licence, a plan change, a re-registration, a restart, an upgrade. The end of a licence no longer makes the failover ignore the arbitrator or pause the standby's monitoring. The two instances of a pair are unlocked together. [See documentation](/architecture/arbitration)

* **Version 4.0.3 - A standby keeps its Cloud18 registration after a restart**, and each instance of a pair renews only its own git token.

* **Version 4.0.4 - No stop on a nil master during a split brain**: the minority fail-safe detached the master while the tick read it; the whole process could stop, and with it the standby's failover. The tick now drops the detached master between its phases.

* **Version 4.0.3 - On-premise SSH checks are bounded**: a host that accepts the connection and never answers no longer stops the monitoring tick. Connect, handshake and authentication follow `db-servers-connect-timeout`, each command `db-servers-exec-timeout`, its output is capped at 64 KiB.

* **Version 4.0.1 - A panic in one monitoring tick ends that tick only**: the cluster keeps being monitored and ERR00145 says so.

* **Version 4.0.1 - Election on MySQL and Percona with GTID**: replicas are ranked by executed progress on the master's own GTID identities; an ignored server is no donor of the GTID reference; progress survives a relay-log reset.

* **Version 4.0.1 - Rejoin of an asynchronous old master by flashback**: the rewind replays the binary log under guards; lost events holding DDL or statement-format DML are never flashed back; lost transactions are kept for the operator, never replayed automatically. Switch `autorejoin-async-flashback-drop-binlog`.

* **Version 4.0.1 - Failover on a named replication channel** applies the candidate's whole relay log before promotion.

* **Version 4.0.1 - First master of a cluster**: with no master known, discovery designates the master from its replicas' replication status; a lone server is not made master without proof.

* **Version 4.0.1 - ERR00092 is always an error** (topology differs from the target), and ERR00010 (no replica) names the action: bootstrap replication or rejoin a server.

#### 14.9.0.1.7 Security

* **Version 4.0.1 and 4.0.2 - API authorization**: authorization checks added on several cluster routes. Users without a grant on a cluster now get HTTP 403 on routes they could read before. See the 4.0.2 upgrade notes for the grants each route needs.

* **Version 4.0.1 - Hardened alert webhooks**: Slack and Mattermost webhooks go through one client that connects only to allowed addresses, checks every redirect, has a timeout, and never logs the webhook URL. New server setting `alert-webhook-allowed-networks`. [See documentation](/alerting/configuration-guide)

* **Version 4.0.1 - Login follows the stored password of the person's account**, never a grant.

#### 14.9.0.1.8 Backups, archives and snapshots

* **Version 4.0.1 - Volume snapshots**: take, list, delete and roll back (snapback) a database server's data volume with ZFS or LVM, or your own script; external snapshot plugins with their own settings and secrets. [See documentation](/plugins/plugin-interface)

* **Version 4.0.1 - Encrypted backups seed children**: staging, child and index-mode child clusters seed from a parent whose logical backups are encrypted; a restore never takes an older plaintext backup over a newer encrypted one.

* **Version 4.0.3 - Restic task queue no longer freezes**: a snapshot list over 64 KB blocked every later archive task. Every restic command now runs under `backup-restic-timeout`.

* **Version 4.0.4 - A physical backup is completed only when the backup tool reports success.**

#### 14.9.0.1.9 Alerting

* **Version 4.0.1 - Alert channels behind one interface**: a bounded queue and one worker per channel; new Prometheus Alertmanager and Telegram channels; WARN0362 (drops) and WARN0363 (failures). [See documentation](/alerting/configuration-guide)

#### 14.9.0.1.10 Configuration and operations

* **Version 4.0.1 - Servers added or removed through the GUI or the API are kept** in the dynamic configuration and reach the peers through the configuration git (`db-servers-hosts-added`). Adding or removing a server never changes the topology target. A server of the system list cannot be removed through the API.

* **Version 4.0.1 - A reload saves first**: `settings/actions/reload` writes a pending configuration change through the config-sync gate before reloading.

* **Version 4.0.1 - A deleted cluster's name can be used again at once.**

* **Version 4.0.4 - A fresh package starts without a cluster section**: the `[Default]` section is the cluster `default` again.

* **Version 4.0.4 - Legacy configuration key names are migrated** to their current name on save.

* **Version 4.0.4 - Cloud18 registration and login**: a clear "URI not available" message for a domain that belongs to someone else; an account whose realm token has no subject takes it from the ID token.
