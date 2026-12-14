---
title: Log Plugin Architecture
taxonomy:
    category: docs
---

## 11.2.1 Log plugin architecture

> **Available since:** replication-manager **v3.1.24**. Log wire version **4** in 3.1.56 and 4.0.

This page describes the **log family** of the [plugin interface](/plugins/plugin-interface): the workload, security, score, schema and config checks. The other families (replication and CDC links, monitors, archives, volume snapshots, orchestrators, routing) have their own interfaces, described on the [Plugin Interface (4.0)](/plugins/plugin-interface) page.

A log plugin reads what replication-manager has already observed and returns findings. On each evaluation an enabled plugin receives a snapshot of the monitored server as JSON on its standard input, and writes findings and score checks as JSON on its standard output.

Log plugins come in three kinds:

| Kind | Implementation | Availability | Examples |
|---|---|---|---|
| **Built in** | In-process Go functions, no subprocess | Every instance, no registration | `errorlog`, `sqlerrorlog`, `slowlog`, `auditlog`, `config-system-tables`, the `enterprise-*` advisory plugins |
| **Free external** | Signed binaries, `plugin-*` | Delivered to registered instances (free plan included) | The workload, security, score and schema plugins |
| **Licence** | Signed binary, `plugin-licence` | One per seat, delivered with the licence | `plugin-licence` |

The built-in `enterprise-*` advisory plugins run on every instance. Their advisory data is refreshed on paid plans; the free plan uses the data embedded in the release. See [Enterprise Plugins](/plugins/enterprise-plugins).

---

## 11.2.2 Lifecycle — External Plugins

```
Monitor tick (every monitoring-ticker seconds)
│
├─ for each server in cluster
│     │
│     └─ for each enabled external plugin
│           │
│           ├─ Build wire.Request JSON (server snapshot)
│           ├─ exec plugin binary  ←── stdin: JSON Request
│           │                      ──► stdout: JSON Response
│           ├─ Decode wire.Response
│           ├─ Append findings → the state machine of their domain (security, workload, schema, config)
│           └─ Append score_checks → SecurityScore
│
└─ SecurityStateMachine.GetOpenStates()
       └─ feed remediation engine, alerts, dashboard
```

Plugins are **stateless** and **ephemeral**: a new process is spawned for every evaluation and exits after writing one JSON response. State across ticks must be kept by replication-manager itself (state machines, Graphite metrics).

---

## 11.2.3 Wire Protocol — JSON stdin/stdout

All plugins share the types defined in `cluster/logplugin/plugins/wire/wire.go`.

### 11.2.3.1 Request

One JSON object written to the plugin's stdin before it starts reading:

| Field | Go type | Description |
|---|---|---|
| `server_url` | `string` | `host:port` of the monitored server |
| `server_version` | `ServerVersion` | Parsed version: `flavor`, `major`, `minor`, `release` |
| `server_variables` | `map[string]string` | Full `SHOW GLOBAL VARIABLES` snapshot (lowercase keys) |
| `server_status` | `map[string]string` | `SHOW GLOBAL STATUS` snapshot |
| `database_users` | `[]DBUser` | `mysql.user` rows — no credential hashes |
| `cluster_context` | `ClusterContext` | Cluster-level facts (backup encryption, proxy presence, tool versions, …) |
| `error_log`, `sql_error_log`, `audit_log` | `[]Msg` | Recent log lines |
| `slow_log` | `[]SlowMsg` | Recent slow query log entries |
| `pfs_queries`, `pfs_explain_plans` | `[]PFSQuery`, `[]PFSExplain` | Performance schema digests and cached plans |
| `process_list` | `[]Process` | `SHOW PROCESSLIST` snapshot |
| `metadata_locks` | `[]MDL` | Metadata locks |
| `binlog_events` | `[]BinlogEvent` | Recent decoded binlog QUERY events |
| `tables` | `[]Table` | Schema dictionary snapshot, on the primary's request only (wire 3; indexes and auto-increment since wire 4) |
| `graphite_api_url`, `graphite_hostname` | `string` | Where the plugin can read metrics history |
| `plugin_data_dir` | `string` | Directory of the plugin data files |
| `config` | `map[string]string` | Per-plugin configuration key-value pairs |

**DBUser fields:**

| Field | Type | Description |
|---|---|---|
| `user` | string | Account username (`""` = anonymous) |
| `host` | string | Account host (`%` = wildcard) |
| `plugin` | string | Authentication plugin name |
| `password_empty` | bool | `true` when `authentication_string` is empty |
| `account_locked` | bool | `true` when `ACCOUNT LOCKED` |

### 11.2.3.2 Response

One JSON object written to stdout before the process exits:

| Field | Go type | Description |
|---|---|---|
| `findings` | `[]Finding` | Security or operational findings |
| `score_checks` | `[]ScoreCheck` | Named pass/fail compliance checks |

**Finding fields:**

| Field | Type | Description |
|---|---|---|
| `err_key` | string | Unique code, e.g. `SEC0103`, `WARN0301` |
| `severity` | string | `"WARNING"`, `"ERROR"`, `"SECURITY"`, `"WORKLOAD"` or `"SCHEMA"`: it chooses the view (Security, Workload, Schema), so a finding never pollutes the HA view |
| `description` | string | Human-readable explanation including server URL |
| `count`, `total` | int | Optional counters |
| `remediations` | `[]Remediation` | Optional fixes: `type` (`sql`, `my_cnf`, `repman_config`), `description`, `sql`, `my_cnf`, `config_key`, `config_value`, `risk` (`safe`, `moderate`, `disruptive`) |

**ScoreCheck fields:**

| Field | Type | Description |
|---|---|---|
| `tag` | string | The score field it sets, e.g. `HasSSL`, `NoEmptyPassword` |
| `pass` | bool | `true` = check passes |
| `detail` | string | Optional explanation |

---

## 11.2.4 Plugin Configuration

Each plugin receives its configuration through two mechanisms, in priority order:

1. **`config` map in the JSON Request** — set via the replication-manager GUI or TOML file under `[cluster.plugin-config.plugin-name]`
2. **Scoped environment variables** — fallback when the config map key is absent

Environment variables follow the naming pattern `REPMAN_<PLUGINNAME>_<KEY>` where `<PLUGINNAME>` is the plugin name without the `plugin-` prefix, uppercased with hyphens converted to underscores.

**Example — `plugin-connection-storm`:**

```toml
[mycluster.plugin-config.plugin-connection-storm]
sleep-ratio-threshold = 0.75
min-connections = 20
```

Equivalent environment variables (fallback):
```
REPMAN_CONNECTION_STORM_SLEEP_RATIO_THRESHOLD=0.75
REPMAN_CONNECTION_STORM_MIN_CONNECTIONS=20
```

Helper functions in `wire.go` read from both sources transparently:

```go
threshold := wire.CfgFloat(req.Config, "sleep-ratio-threshold",
    wire.EnvFloat("REPMAN_CONNECTION_STORM_SLEEP_RATIO_THRESHOLD", 0.60))
```

---

## 11.2.5 Plugin Discovery and Loading

At each pull, replication-manager copies the plugins of its pull repository into one shared directory, `<working dir>/plugins`; each cluster's `plugins` directory points to it. Each file is checked before it is copied (see below). At startup and on reload, replication-manager loads every `plugin-*` executable of that directory (`LoadPluginsFromDir`). Each plugin's `<name>.manifest.json` describes it: description, tier, settings, prerequisites. The GUI draws the plugin settings from it.

The `/api/clusters/{clusterName}/plugins` endpoint lists the built-in and external log plugins of a cluster.

### 11.2.5.1 Plugin Signing

Since 4.0.3 and 3.1.55 the Ed25519 signature is **embedded in the plugin binary**, with the plugin's name, family and wire version. replication-manager checks it before a plugin is copied from the pull and before it is run. A plugin that fails is never run: every cluster shows **WARN0206** with the reason (unsigned, bad signature, wrong name, wrong wire version). A log plugin signed for another log wire version is refused. The rules are the same for every plugin family: see [The embedded signature and the official key](/plugins/plugin-interface).

A binary built before the embedded signature is still accepted when the detached `<name>.sig` shipped by the installed release verifies it (transition, until the 4.1 line at the latest).

```toml
# default: <ShareDir>/plugins/plugin-signing.pub, the key the package ships
plugin-signing-public-key = "/usr/share/replication-manager/plugins/plugin-signing.pub"
```

To sign your own plugin with your own key:

```bash
# Generate a key pair (once)
replication-manager plugin-keygen \
    --plugin-private-key /etc/repman-build/plugin-signing.key \
    --plugin-public-key  /etc/replication-manager/plugin-signing.pub

# Sign a plugin in place: the signature is embedded in the binary
replication-manager plugin-sign \
    --plugin-private-key /etc/repman-build/plugin-signing.key \
    build/plugins/plugin-my-check
```

An instance that uses your public key refuses the plugins signed with the official key.

### 11.2.5.2 The official key, and a build with a local key

Every official build (release packages, release and nightly images) ships the official Signal18 public key in `<ShareDir>/plugins/plugin-signing.pub`; every plugin delivered to an instance is signed with it. Its SHA-256 fingerprint is `a8281c2e2c2cadf0d4d9bc9566c94887f7850030a8a1328d38cda7c4353e250e`. To check a key file:

```bash
plugin-signer check-key --public-key /usr/share/replication-manager/plugins/plugin-signing.pub
```

A build from source without the signer credentials signs its plugins with a local key and ships that local public key. It still works for development, but an instance running it refuses every delivered plugin. The build prints a `WARNING: LOCAL PLUGIN SIGNING KEY` banner, and the instance opens **GWARN032** for as long as `plugin-signing-public-key` is not the official key. To receive delivered plugins, point `plugin-signing-public-key` at the official public key or run an official build.

### 11.2.5.3 A refused file in the pull

The plugins an instance receives come through its pull repository, and each file is checked before it is installed. If a pulled file fails the check while the plugin's installed copy is still valid, the installed copy is kept and keeps running. The instance then opens one **GWARN033@&lt;plugin&gt;** naming the refused pulled file. If no valid copy is installed, the plugin is missing, and every cluster shows **WARN0206** for it. Either state goes away once the pull delivers a valid file or stops holding the refused one.

Every plugin family of a release is published in the official set: log, replication (`replplugin-*`), archive (`archiveplugin-*`) and, for plans that include them, the enterprise plugins.

---

## 11.2.6 Security Considerations

- **Process isolation:** each plugin runs as a child process of replication-manager with the same OS user. No elevated privileges are granted.
- **No network access required:** plugins operate entirely on the JSON snapshot passed via stdin; they do not need database credentials.
- **No persistent state:** plugins must not write files or modify system state. All output goes to stdout.
- **Signature verification:** keep `plugin-signing-public-key` set (the default) so that a tampered binary is never run. Leaving it empty turns verification off, for development only.
- **Timeout:** a plugin process is killed when it does not answer within 5 seconds. It contributes no findings for that evaluation.

---

## 11.2.7 Global Plugin Settings

| Config key | Default | Description |
|---|---|---|
| `log-plugin` | `false` | Master switch — enable the log plugin evaluation loop |
| `log-level-plugin` | `0` | Verbosity for the plugin subsystem (0=off … 4=debug) |
| `plugin-signing-public-key` | `<ShareDir>/plugins/plugin-signing.pub` | Path to the Ed25519 public key that verifies every plugin binary (empty: no verification) |
