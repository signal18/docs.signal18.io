---
title: Scripts
taxonomy:
    category: docs
---

## 10.2.5.1 Overview

replication-manager uses scripts at various stages of the provisioning lifecycle and for event-driven hooks. Scripts are either:

- **Built-in provisioning scripts** — served via HTTP, selected automatically by orchestrator type and DB tags (`rpm`, `package`, default=debian)
- **Pre and post scripts** — user-defined, run before and after each orchestrator action (provision, start, stop, restart...) of a database, a proxy, an app or a host
- **On-premise SSH scripts** — custom overrides for the built-in provisioning scripts

All provisioning scripts receive environment variables from `GetSshEnv()` — see [Environment Variables](../../02.configurator/04.distributions#10353-environment-variables-for-ssh-scripts) for the full list.

---

## 10.2.5.2 Built-In Database Provisioning Scripts

Served at `/static/configurator/onpremise/...`, selected by tags:

| Script | Tags | Purpose | Custom override |
|---|---|---|---|
| `repository/debian/mariadb/bootstrap` | *(default)* | First-time provisioning: wipe datadir, install packages, init | — |
| `repository/debian/mariadb/start` | *(default)* | Restart: conditional config fetch, start service | `onpremise-ssh-start-db-script` |
| `repository/debian/mariadb/upgrade` | *(default)* | Version upgrade: update repo, pin version, install, mariadb-upgrade | `onpremise-ssh-upgrade-db-script` |
| `repository/redhat/mariadb/bootstrap` | `rpm` | First-time provisioning (yum/dnf) | — |
| `repository/redhat/mariadb/start` | `rpm` | Restart (yum/dnf) | `onpremise-ssh-start-db-script` |
| `repository/redhat/mariadb/upgrade` | `rpm` | Version upgrade (yum/dnf) | `onpremise-ssh-upgrade-db-script` |
| `package/linux/mariadb/bootstrap` | `package` | First-time provisioning (binary tarball) | — |
| `package/linux/mariadb/start` | `package` | Restart (binary tarball) | `onpremise-ssh-start-db-script` |
| `repository/debian/mysql/bootstrap` | *(MySQL)* | MySQL first-time provisioning (apt) | — |
| `repository/debian/mysql/start` | *(MySQL)* | MySQL restart (apt) | — |

---

## 10.2.5.3 Built-In Proxy Provisioning Scripts

| Script | Tags | Purpose |
|---|---|---|
| `repository/debian/proxysql/bootstrap` | *(default)* | ProxySQL first-time provisioning (apt) |
| `repository/debian/proxysql/start` | *(default)* | ProxySQL restart (apt) |
| `repository/redhat/proxysql/bootstrap` | `rpm` | ProxySQL first-time provisioning (yum) |
| `repository/redhat/proxysql/start` | `rpm` | ProxySQL restart (yum) |
| `package/linux/proxysql/bootstrap` | `package` | ProxySQL first-time provisioning (tarball) |
| `package/linux/proxysql/start` | `package` | ProxySQL restart (tarball) |

---

## 10.2.5.4 Container and Maintenance Scripts

| Script | Purpose |
|---|---|
| `opensvc/bootstrap` | OpenSVC init container bootstrap |
| `init/dbjobs_new` | Maintenance job dispatcher (embedded in config tarball). Handles backups, log shipping, config refresh, script upgrades. |
| `bin/replication-manager-cli` | CLI binary, served to nodes, auto-upgraded on start |

---

## 10.2.5.5 Pre and Post Scripts Around the Orchestrator Actions

Your own programs, run on the replication-manager host **before** and **after** each action replication-manager asks of the orchestrator, whatever the orchestrator (OpenSVC, Kubernetes, on-premise, Proxmox, OpenStack, script, localhost). An empty key runs nothing.

```
prov-<type>-<action>-pre-script
prov-<type>-<action>-post-script
```

| Type | Actions |
|---|---|
| `db` | `provision`, `unprovision`, `start`, `stop`, `restart`, `freeze`, `unfreeze`, `update-config`, `upgrade` |
| `proxy` | `provision`, `unprovision`, `start`, `stop` |
| `app` | `provision`, `unprovision`, `start`, `stop`, `restart`, `update-config`, `reload` |
| `host` | `provision`, `unprovision`, `start`, `stop`, `reboot` (the VM under a database server or a proxy) |

Example: `prov-db-stop-pre-script = "/etc/replication-manager/scripts/drain.sh"` runs before every stop of a database server.

**Arguments**: `host port user cluster` (an app or a host: no user). The credentials are never on the command line.

**Environment**: the variables of every replication-manager script (`REPLICATION_MANAGER_URL`, `REPLICATION_MANAGER_USER`, `REPLICATION_MANAGER_PASSWORD`, `REPLICATION_MANAGER_CLUSTER_NAME`), plus:

| Variable | Value |
|---|---|
| `REPLICATION_MANAGER_ACTION` | the action: `stop`, `provision`... |
| `REPLICATION_MANAGER_KIND` | `database`, `proxy`, `app`, `host` |
| `REPLICATION_MANAGER_PHASE` | `pre` or `post` |
| `REPLICATION_MANAGER_ACTION_STATUS` | post-script only: `success` or `failure` of the action |
| `REPLICATION_MANAGER_ORCHESTRATOR`, `REPLICATION_MANAGER_ORCHESTRATOR_TYPE` | the cluster's orchestrator |
| `REPLICATION_MANAGER_SERVER_HOST`, `REPLICATION_MANAGER_SERVER_PORT`, `REPLICATION_MANAGER_SERVER_NAME`, `REPLICATION_MANAGER_SERVER_ID` | the service |
| `REPLICATION_MANAGER_DB_USER`, `REPLICATION_MANAGER_DB_PASSWORD` | a database server (and the host under it) |
| `REPLICATION_MANAGER_PROXY_USER`, `REPLICATION_MANAGER_PROXY_PASSWORD` | a proxy (and the host under it) |
| `REPLICATION_MANAGER_NODE` | an app: the node of the instance, empty for all |

**When a script fails** (a non-zero exit, or killed at its timeout):

- a **pre-script** failure cancels the action: nothing is done, the action answers an error, and the state **ERR00153** stays open on the server until the script succeeds there again (or its key is emptied);
- a **post-script** failure undoes nothing: the action stays done, and the state **WARN0393** stays open on the server until the script succeeds there again (or its key is emptied).

The post-script runs after the action whatever its result (`REPLICATION_MANAGER_ACTION_STATUS`). An orchestrator that has no such action (a freeze on Kubernetes) runs it as a no-op: both scripts still run, they may be your own freeze. An action that is not possible at all on the orchestrator (an app on an orchestrator without apps) runs the pre-script and no post-script.

**A pre-script is a veto, everywhere**: a failing pre-script cancels the action on every path that asks for it, a PostgreSQL switchover's stop of the old primary, a volume snapshot, a rolling restart and a cluster stop included. The failover of a dead primary stops nothing and is never blocked.

**"After" is after the orchestrator answered**: OpenSVC and Kubernetes accept a stop or a start and return; the database goes down or up afterwards. A post-script that needs the database down (to unmount a volume) or up waits for it itself.

**Logs**: the command line of each run is logged in the orchestrator log (`log-level-orchestrator`), so you can replay it; its output is logged line by line, standard error as warnings. Every secret of its environment is masked in the log and in the states.

**Timeout**: a third of `prov-orchestrator-script-timeout` (default 600 s), the whole of it for `provision` and `unprovision`; the script and its children are killed at the deadline.

**Nesting**: a restart or an upgrade that replication-manager runs as a stop then a start runs the stop and start scripts inside its own: `restart-pre`, `stop-pre`, stop, `stop-post`, `start-pre`, start, `start-post`, `restart-post`.

**Who sets them**: a script is a program of the replication-manager host, so the keys are set in the configuration file, or from the GUI (Configs, Databases / Proxies / Apps, Provisioning, Action Scripts) by a user with the global settings grant only. The value is an absolute path to an executable, or empty. A key set in the configuration file under `/etc` cannot be changed from the GUI or the API. The former command-line flags (`--prov-db-start-script`...) are gone: the former names are read from the configuration files only.

Out of scope: the failover and switchover scripts (`failover-pre-script`, `failover-post-script`, below) and the scripts that replace an action in the cluster action workflow (`prov-db-action-script`, `prov-proxy-action-script`, `prov-app-action-script`).

#### Former names

The former hook keys are read for good as the post-script of their action:

| Former key | Read as |
|---|---|
| `prov-db-bootstrap-script` | `prov-db-provision-post-script` |
| `prov-db-cleanup-script` | `prov-db-unprovision-post-script` |
| `prov-db-start-script` | `prov-db-start-post-script` |
| `prov-db-stop-script` | `prov-db-stop-post-script` |
| `prov-proxy-bootstrap-script` | `prov-proxy-provision-post-script` |
| `prov-proxy-cleanup-script` | `prov-proxy-unprovision-post-script` |
| `prov-proxy-start-script` | `prov-proxy-start-post-script` |
| `prov-proxy-stop-script` | `prov-proxy-stop-post-script` |

When both the former and the new key are set, the new key wins. A script set under its former name keeps the arguments it always had, `host port user password cluster` (the password fourth, masked in the log), so an existing script keeps working (a warning is logged once per key); move it to the new key and read the password from `REPLICATION_MANAGER_DB_PASSWORD` (`REPLICATION_MANAGER_PROXY_PASSWORD`) to take it off the command line. The provision post-script now runs once the provisioning is done (the former bootstrap script started while it was still running).

---

## 10.2.5.6 On-Premise SSH Script Overrides

These override the built-in provisioning scripts with custom paths. When set, the configurator uses the custom script instead of the tag-selected default.

##### `onpremise-ssh-start-db-script`

| | |
|---|---|
| Description | Custom database start script (replaces built-in start) |
| Type | String |
| Default | `""` (auto-select by tags) |

##### `onpremise-ssh-upgrade-db-script`

| | |
|---|---|
| Description | Custom database upgrade script (replaces built-in upgrade) |
| Type | String |
| Default | `""` (auto-select by tags) |

##### `onpremise-ssh-db-job-script`

| | |
|---|---|
| Description | Custom maintenance jobs script (replaces built-in dbjobs) |
| Type | String |
| Default | `""` (auto-select) |

##### `onpremise-ssh-start-proxy-script`

| | |
|---|---|
| Description | Custom proxy start script |
| Type | String |
| Default | `""` (auto-select by tags) |

##### `onpremise-ssh-stop-proxy-script`

| | |
|---|---|
| Description | Custom proxy stop script |
| Type | String |
| Default | `""` (auto-select by tags) |

---

## 10.2.5.7 Failover and Replication Hook Scripts

##### `failover-pre-script`

Called before failover starts.

| Arg | Value |
|---|---|
| `$1` | Old master hostname |
| `$2` | New master hostname |
| `$3` | Old master port |
| `$4` | New master port |
| `$5` | Old master MaxScale server name |
| `$6` | New master MaxScale server name |
| `$7` | Failover type (`failover` or `switchover`) |

##### `failover-post-script`

Called after failover completes. Same arguments as `failover-pre-script`.

##### `autorejoin-script`

Called when a failed server rejoins the cluster.

| Arg | Value |
|---|---|
| `$1` | Rejoining server hostname |
| `$2` | Master hostname |
| `$3` | Rejoining server port |
| `$4` | Master port |

##### `replication-error-script`

Called on replication error (broken replication, excessive lag).

| Arg | Value |
|---|---|
| `$1` | Server URL (`host:port`) |
| `$2` | Previous server state |
| `$3` | Current server state |

##### `arbitration-failed-master-script`

Called when the arbitrator detects a failed master.

| Arg | Value |
|---|---|
| `$1` | Failed master hostname |
| `$2` | Failed master port |

---

## 10.2.5.8 Monitoring Hook Scripts

##### `monitoring-open-state-script`

Called when a warning or error state is opened.

| Arg | Value |
|---|---|
| `$1` | Cluster name |
| `$2` | Server URL |
| `$3` | Error key (e.g. `WARN0042`, `ERR00012`) |

##### `monitoring-close-state-script`

Called when a warning or error state is resolved. Same arguments as `monitoring-open-state-script`.

##### `db-servers-state-change-script`

Called when a database server changes state.

| Arg | Value |
|---|---|
| `$1` | Cluster name |
| `$2` | Server hostname |
| `$3` | Server port |
| `$4` | New state |
| `$5` | Old state |

##### `proxy-servers-change-state-script`

Called when a proxy server changes state.

| Arg | Value |
|---|---|
| `$1` | Cluster name |
| `$2` | Proxy hostname |
| `$3` | Proxy port |
| `$4` | New state |
| `$5` | Old state |
| `$6` | Master state |

##### `monitoring-schema-change-script` (3.1)

Called when a table schema change is detected during the monitoring loop. The column diff is piped to **stdin** in unified format.

| Arg | Value |
|---|---|
| `$1` | Cluster name |
| `$2` | Server URL |
| `$3` | Schema name |
| `$4` | Table name |
| `$5` | Change type: `new`, `altered`, or `dropped` |

**Stdin** receives a column diff:
```
--- mydb.users (before)
+++ mydb.users (after)
- email varchar(50) NOT NULL
+ email varchar(255) NOT NULL
+ phone varchar(20) DEFAULT NULL
```

| Change type | Diff content |
|---|---|
| `new` | All columns as `+` additions |
| `altered` | Before/after diff of changed, added, and dropped columns |
| `dropped` | All columns as `-` removals |

First-time cache population on startup does not trigger the script.

##### `monitoring-long-query-script`

Registered in config but **not currently called** in the codebase. Reserved for future use.

##### `monitoring-variable-change-script` (3.1)

Called when a server variable changes over time (temporal detection). Requires `monitoring-variable-change = true`. The variable diff is piped to **stdin**.

This is distinct from `monitoring-variable-diff` which compares master vs slaves (spatial drift). This hook detects when someone runs `SET GLOBAL` on any server.

| Arg | Value |
|---|---|
| `$1` | Cluster name |
| `$2` | Server URL |

**Stdin** receives a variable diff:
```
--- db1:3306 (before)
+++ db1:3306 (after)
- max_connections = 500
+ max_connections = 1000
- innodb_buffer_pool_size = 4G
+ innodb_buffer_pool_size = 8G
```

First monitoring cycle snapshots variables without diffing (no flood on startup). Runs on the 30-heartbeat cycle.

---

## 10.2.5.9 Alert and Backup Hook Scripts

##### `alert-script`

Called when an alert is triggered.

| Arg | Value |
|---|---|
| `$1` | Cluster name |
| `$2` | Host that triggered the alert |
| `$3` | Previous state |
| `$4` | Current state |

##### `backup-save-script`

Called before a backup starts.

| Arg | Value |
|---|---|
| `$1` | Server hostname |
| `$2` | Master hostname |
| `$3` | Server port |
| `$4` | Master port |
| `$5` | Database user |
| `$6` | Database password |
| `$7` | Cluster name |
| `$8` | Destination file path |

##### `backup-load-script`

Called before a restore starts. Same arguments as `backup-save-script` (without `$8` destination).

##### `backup-logical-post-script`

Called after a logical backup completes.

| Arg | Value |
|---|---|
| `$1` | Cluster name |
| `$2` | Server hostname |
| `$3` | Server port |
| `$4` | Backup file path |

##### `backup-physical-post-script`

Called after a physical backup completes. Same arguments as `backup-logical-post-script`.

##### `binlog-copy-script`

Called when a binlog is archived to backup storage.

| Arg | Value |
|---|---|
| `$1` | Cluster name |
| `$2` | Server hostname |
| `$3` | Server port |
| `$4` | SSH port |
| `$5` | Binary log directory |
| `$6` | Backup destination directory |
| `$7` | Binlog filename |

##### `binlog-rotation-script`

Called when a binlog is rotated on the server.

| Arg | Value |
|---|---|
| `$1` | Cluster name |
| `$2` | Server hostname |
| `$3` | Server port |
| `$4` | Current binary log file |
| `$5` | Previous binary log file |
| `$6` | Oldest binary log file |

---

## 10.2.5.10 Staging Scripts

##### `topology-staging-refresh-script`

Called when a staging cluster is refreshed from its parent. Receives no positional arguments — uses environment variables from `GetExecEnv()`.

##### `topology-staging-post-detach-script`

Called after a staging cluster detaches from its parent. Uses environment variables from `GetExecEnv()`.

| Arg | Value |
|---|---|
| `$1` | Cluster name |
| `$2` | Server hostname |
| `$3` | Server port |
| `$4` | New state |
| `$5` | Old state |
| `$6` | Database user |
| `$7` | Database password |

---

## 10.2.5.11 Cloud and DNS Scripts

| Config key | When called |
|---|---|
| `cloud18-domain-add-script` | DNS record creation for new instance |
| `cloud18-domain-drop-script` | DNS record removal on unprovision |
| `cloud18-sales-subscription-script` | New subscription event |
| `cloud18-sales-subscription-validate-script` | Subscription validation |
| `cloud18-sales-unsubscribe-script` | Unsubscription event |
