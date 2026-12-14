---
title: Developing Plugins
taxonomy:
    category: docs
---

## 11.7.1 Developing Plugins

This page shows how to write a **log plugin** (a workload, security, score or schema check). Log plugins are standalone Go binaries that follow a simple JSON stdin/stdout contract. No special framework is required — only the `wire` package from the replication-manager module.

The other plugin families (replication and CDC links, archives, volume snapshots) have their own contracts: see [Writing a plugin](/plugins/plugin-interface) on the Plugin Interface (4.0) page.

---

## 11.7.2 Quick Start

### 11.7.2.1 Create the plugin directory

```
cluster/logplugin/plugins/plugin-<category>-<name>/
└── main.go
```

Category conventions: `workload`, `security`, `score`, `binlog`.

### 11.7.2.2 Write the plugin

```go
package main

import (
    "encoding/json"
    "fmt"
    "os"

    "github.com/signal18/replication-manager/cluster/logplugin/plugins/wire"
)

func main() {
    // 1. Decode the request from stdin
    var req wire.Request
    if err := json.NewDecoder(os.Stdin).Decode(&req); err != nil {
        fmt.Fprintf(os.Stderr, "decode error: %v\n", err)
        os.Exit(1)
    }

    // 2. Read configuration (config map first, env var as fallback)
    threshold := wire.CfgFloat(req.Config, "my-threshold",
        wire.EnvFloat("REPMAN_<PLUGINNAME>_MY_THRESHOLD", 0.50))

    // 3. Inspect the server snapshot
    var findings []wire.Finding

    if val := req.ServerVariables["some_variable"]; val == "UNSAFE" {
        findings = append(findings, wire.Finding{
            ErrKey:      "WARN0399",
            Severity:    "WARNING",
            Description: fmt.Sprintf("Server %s: some_variable is unsafe", req.ServerURL),
        })
    }

    // 4. Write the response to stdout
    json.NewEncoder(os.Stdout).Encode(wire.Response{Findings: findings})
}
```

### 11.7.2.3 Build the plugin

```bash
cd cluster/logplugin/plugins/plugin-<category>-<name>
go build -o ../../../../share/plugins/plugin-<category>-<name> .
```

### 11.7.2.4 Sign the plugin (if signature verification is enabled)

The signature is embedded in the binary (since 4.0.3 and 3.1.55); no `.sig` file is written:

```bash
replication-manager plugin-sign \
    --plugin-private-key /etc/repman-build/plugin-signing.key \
    share/plugins/plugin-<category>-<name>
```

The instance must verify with the matching public key (`plugin-signing-public-key`). An instance that uses your key refuses the plugins signed with the official key.

---

## 11.7.3 Wire Protocol Reference

### 11.7.3.1 wire.Request

```go
type Request struct {
    ServerURL       string            `json:"server_url"`
    ServerVariables map[string]string `json:"server_variables"`
    DatabaseUsers   []DBUser          `json:"database_users"`
    ClusterContext  ClusterContext    `json:"cluster_context"`
    ErrorLog        []Msg             `json:"error_log"`
    SlowLog         []SlowMsg         `json:"slow_log"`
    ProcessList     []Process         `json:"process_list"`
    BinlogEvents    []BinlogEvent     `json:"binlog_events"`
    Config          map[string]string `json:"config,omitempty"`
    Tables          []Table           `json:"tables,omitempty"`   // wire v3+, primary only
}
```

`Tables` is the schema dictionary snapshot, present on the primary's request only: per table `schema`, `name`, `engine`, `row_format`, `rows`, `data_length`, `avg_row_length` and `columns` (name, type, nullable, charset, collation) since wire v3; `indexes` (name, unique, primary, type, columns with `sub_part`), `auto_increment`, `index_length` and `columns[].extra` since wire v4 (replication-manager 3.1.42). The JSON is additive: the fields of an older version keep their meaning. The signature is not: a plugin is signed for one wire version, and a replication-manager that speaks another one refuses it. Rebuild and sign the plugin against the wire of the release that runs it.

`ServerVariables` keys are always **lowercase** (e.g. `require_secure_transport`, not `REQUIRE_SECURE_TRANSPORT`). Boolean values may be `"ON"` / `"OFF"` or `"1"` / `"0"` depending on the MariaDB/MySQL version — always test both.

### 11.7.3.2 wire.DBUser

```go
type DBUser struct {
    User          string `json:"user"`
    Host          string `json:"host"`
    Plugin        string `json:"plugin"`
    PasswordEmpty bool   `json:"password_empty"`
    AccountLocked bool   `json:"account_locked"`
}
```

### 11.7.3.3 wire.Finding

```go
type Finding struct {
    ErrKey      string `json:"err_key"`
    Severity    string `json:"severity"`
    Description string `json:"description"`
}
```

**Severity values:**

| Value | Routing |
|---|---|
| `"WARNING"` | Main HA log |
| `"ERROR"` | Main HA log |
| `"SECURITY"` | Dedicated `security.log` + SecurityStateMachine |

### 11.7.3.4 wire.ScoreCheck

```go
type ScoreCheck struct {
    Name        string `json:"name"`
    Pass        bool   `json:"pass"`
    Description string `json:"description"`
}
```

### 11.7.3.5 wire.Response

```go
type Response struct {
    Findings    []Finding    `json:"findings"`
    ScoreChecks []ScoreCheck `json:"score_checks"`
}
```

---

## 11.7.4 Configuration Helpers

The `wire` package provides helpers to read configuration from the request `Config` map with typed conversion and an environment variable fallback.

```go
// Integer with env fallback
hours := wire.CfgInt(req.Config, "timeframe-hours",
    wire.EnvInt("REPMAN_MYNAME_TIMEFRAME_HOURS", 1))

// Float with env fallback
ratio := wire.CfgFloat(req.Config, "ratio-threshold",
    wire.EnvFloat("REPMAN_MYNAME_RATIO_THRESHOLD", 0.30))

// String with env fallback
users := wire.CfgStr(req.Config, "ignored-users",
    wire.EnvStr("REPMAN_MYNAME_IGNORED_USERS", ""))

// Bool with env fallback
flag := wire.CfgBool(req.Config, "include-empty",
    wire.EnvStr("REPMAN_MYNAME_INCLUDE_EMPTY", "true") != "false")
```

**Environment variable naming convention:**

```
REPMAN_<PLUGIN_NAME_UPPER>_<KEY_UPPER>
```

Where `<PLUGIN_NAME_UPPER>` is the plugin name without the `plugin-` prefix, with hyphens replaced by underscores and uppercased.

| Plugin name | Env prefix |
|---|---|
| `plugin-connection-storm` | `REPMAN_CONNECTION_STORM_` |
| `plugin-security-hardening` | `REPMAN_SECURITY_HARDENING_` |
| `plugin-binlog-creditcard-leak` | `REPMAN_BINLOG_CREDITCARD_LEAK_` |

---

## 11.7.5 Error Code Assignment

Assign error codes from the appropriate range:

| Prefix | Range | Category |
|---|---|---|
| `WARN` | 0300–0399 | Workload and operational anomalies |
| `SEC` | 0100–0199 | Security findings |
| `INFO` | 0300–0399 | Informational nudges |

Check existing codes in the current plugins to avoid collisions.

---

## 11.7.6 Registering GUI Configuration

To expose plugin configuration in the replication-manager GUI, add the plugin to `pluginKnownKeys()` in `share/dashboard_react/src/Pages/Settings/PluginsSettings.jsx`:

```js
case 'plugin-<category>-<name>':
    return ['my-threshold', 'timeframe-hours']
```

Also add entries in `pluginKeyType()`, `pluginKeyRange()`, `pluginKeyLabel()`, `pluginKeyDefault()`, and `pluginKeyHelp()` for each key. Each key gets:
- A type: `'int'`, `'float'`, `'text'`, or `'bool'`
- A numeric range for number inputs (min, max, step)
- A human-readable label
- A default value matching the plugin source code
- A markdown help string explaining the calculation

---

## 11.7.7 Adding an Automated Remediation

If the finding has a fix via a compliance module tag, add an entry to `secTagMap` in `cluster/cluster_sec_fix.go`:

```go
"WARN0399": {action: "drop_tag", tag: "with_my_tag", risk: "safe"},
```

Then add a `case "WARN0399":` to `FixSecState()` in the same file.

If the fix is a direct database operation (e.g. locking accounts), implement it as a helper function and call it from `FixSecState()`.

If the fix requires a server restart, add `go cluster.RollingRestart()` after the tag is applied and set the risk to `"disruptive"`.

---

## 11.7.8 Testing a Plugin Locally

The simplest way to test a plugin is to pipe a sample JSON request into it:

```bash
echo '{
  "server_url": "127.0.0.1:3306",
  "server_variables": {"some_variable": "UNSAFE"},
  "database_users": [],
  "config": {"my-threshold": "0.75"}
}' | ./plugin-<category>-<name>
```

The output should be a valid `wire.Response` JSON object:

```json
{"findings":[{"err_key":"WARN0399","severity":"WARNING","description":"Server 127.0.0.1:3306: some_variable is unsafe"}],"score_checks":null}
```

For integration testing, enable the plugin in a development cluster, set `log-level-plugin = 4`, and watch the plugin log in the monitoring output.

---

## 11.7.9 Checklist

- [ ] Plugin binary placed in `share/plugins/`
- [ ] Signature file created if signing is enabled
- [ ] Env var names follow `REPMAN_<PLUGINNAME>_<KEY>` convention
- [ ] All config keys read via `wire.CfgXxx` with env fallback
- [ ] Error code checked against existing codes — no collision
- [ ] `Description` always includes `req.ServerURL` so findings are traceable to a server
- [ ] Response always written even when `findings` is empty (write `wire.Response{}`)
- [ ] Plugin exits 0 on success; non-zero exit is logged as a plugin error
- [ ] GUI keys registered in `PluginsSettings.jsx` with correct type, range, and help text
- [ ] Remediation entry added to `secTagMap` / `FixSecState` if automated fix exists
