---
title: Plugins
taxonomy:
    category: docs
---
### Chapter 11

# Plugins

In replication-manager 4.0, **every capability is a plugin behind one interface per family**: replication and CDC links, monitors of databases and apps, log, workload, security, score, schema and config checks, archives, volume snapshots, orchestrators and routing. The core monitors, elects and fails over; the plugins do the rest. Start with **[Plugin Interface (4.0)](/plugins/plugin-interface)**: the families, their interfaces and wire versions, how plugins are delivered and signed, and the licence rules. Live copies of your data in other engines and products: **[Change Data Capture (CDC)](/plugins/cdc)**, and **[Migrating from PostgreSQL to MariaDB](/plugins/postgresql-migration)**.

![replication-manager 4.0: the core and its plugin families](replication-manager-v4-plugins.jpg)

*The core runs the monitoring of many clusters from one replication-manager, under its ACL (users, roles and grants on every cluster), with its MCP server for AI assistants (same logins and ACL as the API), and its own benchmark and regression tests (sysbench, regression tests, split-brain simulator). In each cluster, one monitor per app (databases, PHP, Redis / Valkey, Memcached, Manticore, Elasticsearch, Kafka, RabbitMQ, RustFS, ClickHouse), several side by side. Every monitor follows its app's status, its system metrics and its app status, and applies the plan capping and the dynamic capping; each app carries its configurator (its moduleset and tags). The plugin families feed it from above (configuration, secrets, orchestrators) and use it from below (analysis, replication and CDC links, proxies, snapshots, backups, alerting). Green: open source; blue: enterprise; yellow frame: new in 4.0; dashed: candidate.*

| Family | Built in (free) | Free plugins | Enterprise plugins |
|---|---|---|---|
| Replication and CDC links | Native MariaDB, MySQL, PostgreSQL, ColumnStore replication | CDC to MariaDB, ColumnStore, PostgreSQL (table copy), Manticore, Memcached, Elasticsearch, RabbitMQ | CDC to DuckDB, ClickHouse, Kafka, Valkey, S3, Parquet files; PostgreSQL index mode; PostgreSQL into MariaDB |
| Monitors | Databases, CDC links, app products (Valkey / Redis, Memcached, Elasticsearch, Kafka, RabbitMQ, ClickHouse, PHP, Manticore, RustFS) | — | — |
| Checks (log family, since 3.1.24) | `errorlog`, `slowlog`, `auditlog`, config checks, advisory plugins | Workload, security, score, schema plugins | — |
| Archives | restic local, SFTP, S3 | — | Plakar, Proxmox Backup Server |
| Volume snapshots | ZFS, LVM, your own script | — | Storage arrays (preview) |
| Orchestrators, routing | OpenSVC, Kubernetes, on-premise, localhost, SlapOS, Proxmox; MaxScale, HAProxy, ProxySQL and more | — | — |

Enterprise plugins start only with a licence of the instance: paid (valid or expired) or a test licence still running. What you paid for stays yours.

### Log plugins (since 3.1.24)

> **Available since:** replication-manager **v3.1.24**

The log family ships three tiers of plugins:

| Tier | Who can use it | Requires | Examples |
|---|---|---|---|
| **Static** | Everyone | Nothing — bundled in the binary | `errorlog`, `slowlog`, `auditlog` |
| **Community** | Registered instances | Free registration | All workload, security, score and schema plugins |
| **Enterprise** | Every instance (data refreshed on paid plans) | Built into the binary | `enterprise-security`, `enterprise-replication`, `enterprise-workload`, `enterprise-compliance` |

**Community plugins** are the primary tier of external plugins. They are distributed to registered instances and serve a dual purpose: they bring real monitoring value to users and they help signal18 understand how replication-manager is deployed in the field — workload patterns, security posture, topology shapes — so we can improve the product and focus roadmap investment where it matters most.

Registering your instance is free and takes less than two minutes. Benefits include community plugins, configuration backup and restore, cluster role sharing, direct chat with the Signal18 team and partners, and Cloud18 marketplace access. See [Registration & SSO](/installation/registration) in the Getting Started guide for the full details, GitLab object mapping, secret storage model, and team management.

**Archive plugins** (since v3.1.45) keep a cluster's backups out of the backup directory: restic on a local folder, SFTP or S3 for everyone, plakar and Proxmox Backup Server as signed enterprise plugins. See [Archive Plugins](archive-plugins).

**Enterprise advisory plugins** are built into the binary and run on every instance. On **paid plans** (Support, Partner), the Signal18 back office pushes frequent updates — no new release required. On the **free plan** the embedded defaults are used, refreshed only with each new release.

Enterprise advisory plugins cover four areas:

| Plugin | Scope | What it does |
|---|---|---|
| `enterprise-security` | CVE advisories (~500) | Surfaces all known MariaDB/MySQL CVEs from NIST NVD + GitHub security issues |
| `enterprise-replication` | Replication bugs (~20) | Tracks critical MDEV replication issues (MDEV-20821, MDEV-28310, MDEV-19577) |
| `enterprise-workload` | Crash/performance bugs (~260) | CRITICAL/HIGH severity crash, deadlock, optimizer regression, memory leak bugs |
| `enterprise-compliance` | Configuration compliance | Detects updated compliance modulesets and manages the approval workflow |

Advisory findings auto-resolve when the affected server or tool is upgraded past the fix version.

Enterprise plugins also provide **configurator helpers**:

- **Tag content viewer** — shows the config file content for each tag in the Database and Proxy Configurator, with documentation links to MariaDB KB, MySQL docs, and community blogs (755 variables, 154 blog references from Percona, jfg-mysql, MySQL On ARM, Petrunia, Marko Makela, and 15 other sources)
- **Compliance diff** — shows what changed between the previous and new compliance before or after accepting an update
