---
title: Troubleshooting
taxonomy:
    category: docs
---

## 4.6.1 Troubleshooting High Availability

This page lists every file and API endpoint replication-manager writes or exposes during normal operation, failovers, and crashes — and explains how to read them when something goes wrong.

---

## 4.6.2 Data Directory Layout

All runtime state is stored under `monitoring-datadir` (default `/var/lib/replication-manager`). Each cluster gets its own sub-directory named after the cluster section in the config file.

```
/var/lib/replication-manager/
├── panic.log                          # stacktrace on daemon panic (JSON)
├── carbonapi.log                      # embedded Graphite backend log
└── <cluster-name>/
    ├── clusterstate.json              # full cluster state snapshot (persisted every tick)
    ├── sla.json                       # SLA counters (uptime, failover counts)
    ├── queryrules.json                # active ProxySQL query rules
    ├── agents.json                    # OpenSVC agent list
    ├── <cluster-name>.toml            # active runtime config (written by API/GUI changes)
    ├── cache.toml                     # cached config values
    ├── immutable.toml                 # config values locked from API changes
    ├── overwrite.toml                 # config values that override the main config
    ├── failover.YYYYMMDDHHMMSS.json   # one file per failover/switchover event
    ├── sql_error.log                  # SQL errors from all DB connections
    ├── sql_general.log                # all SQL statements executed by replication-manager
    ├── ca-cert.pem                    # generated CA certificate
    ├── ca-key.pem                     # generated CA private key
    ├── server-cert.pem                # server TLS certificate
    └── server-key.pem                 # server TLS private key
```

---

## 4.6.3 Key Files Explained

### 4.6.3.1 `clusterstate.json`

Written on every monitoring tick. Contains the complete cluster snapshot including:
- Current primary and all replicas with their status, GTID positions, and lag
- Active error and warning state codes (e.g. `ERR00076`, `WARN0108`)
- Crash history (`dbServersCrashes`) — cleared when all servers are back up
- Failover history (`failoverHistory`) — kept across restarts for PITR reference

```bash
cat /var/lib/replication-manager/mycluster/clusterstate.json | jq .
# Show current state codes
cat /var/lib/replication-manager/mycluster/clusterstate.json | jq '.crashes'
# Show SLA
cat /var/lib/replication-manager/mycluster/sla.json | jq .
```

### 4.6.3.2 `failover.YYYYMMDDHHMMSS.json`

One file is written per failover or switchover event, named with a timestamp. Contains:
- Old primary URL and elected new primary URL
- Binlog file and position at the moment of the event
- GTID positions (IO GTID, executed GTID set)
- Semi-sync slave status at failover time
- Whether it was a switchover (`"switchover": true`) or failover

```bash
# List all failover events, most recent first
ls -lt /var/lib/replication-manager/mycluster/failover.*.json

# Inspect the most recent event
ls -t /var/lib/replication-manager/mycluster/failover.*.json | head -1 | xargs cat | jq .
```

The number of retained failover files is controlled by `failover-log-file-keep` (default: 5).

### 4.6.3.3 `sql_error.log` and `sql_general.log`

- `sql_error.log` — every SQL error returned when replication-manager queries the database (connection failures, permission errors, invalid queries)
- `sql_general.log` — every SQL statement replication-manager executes against the cluster (useful to audit what the daemon does at each step of a failover or rejoin)

```bash
# Watch SQL errors in real time
tail -f /var/lib/replication-manager/mycluster/sql_error.log

# Find statements executed during a failover window
grep "2024-06-01 03:" /var/lib/replication-manager/mycluster/sql_general.log
```

### 4.6.3.4 `panic.log`

If replication-manager itself crashes, a JSON-formatted stacktrace is written here. Send this file to Signal18 support when reporting a daemon crash.

```bash
cat /var/lib/replication-manager/panic.log | jq .
```

---

## 4.6.4 Log Files

See the [Logs](../../usage/logs) reference for the full list of log files and journalctl commands. For HA troubleshooting the most relevant are:

| File | What to look for |
|---|---|
| Main log (`log-file`) | `STATE`, `ERR0`, `WARN0` lines around the incident time |
| Maintenance log (`*-maintenance.log`) | Rejoin and reseed progress |
| `sql_error.log` | Permission or connectivity errors that blocked a failover step |
| `sql_general.log` | Exact SQL sequence replication-manager ran during failover/rejoin |

```bash
# Find all state changes in the main log
grep 'STATE' /var/log/replication-manager.log

# Find failover-related lines around a specific time
grep '2024-06-01 03:' /var/log/replication-manager.log | grep -E 'failover|Failover|ERR0|STATE'

# Follow the maintenance log during a rejoin
tail -f /var/log/replication-manager-maintenance.log
```

---

## 4.6.5 REST API Endpoints

All in-memory state is also accessible over the API without reading files:

| Endpoint | Content |
|---|---|
| `GET /api/clusters/{name}/topology/servers` | All servers with status, GTID, lag, replication health |
| `GET /api/clusters/{name}/topology/master` | Current primary details |
| `GET /api/clusters/{name}/topology/slaves` | All replicas with replication thread status |
| `GET /api/clusters/{name}/topology/alerts` | Active alert and warning state codes |
| `GET /api/clusters/{name}/topology/crashes` | Crash and failover history (in-memory) |
| `GET /api/clusters/{name}/topology/logs` | General cluster log buffer |
| `GET /api/clusters/{name}/topology/http-logs` | HTTP/API log buffer |

```bash
# Quick cluster health check
curl -sk -u admin:repman https://localhost:10005/api/clusters/mycluster/topology/servers | jq '.[] | {host: .host, port: .port, state: .state, gtid: .currentGtid, lag: .delay}'

# Active alerts
curl -sk -u admin:repman https://localhost:10005/api/clusters/mycluster/topology/alerts | jq .

# Crash history
curl -sk -u admin:repman https://localhost:10005/api/clusters/mycluster/topology/crashes | jq .
```

---

## 4.6.6 Increasing Verbosity for an Investigation

To get more detail without restarting the daemon, bump the relevant module log levels via config reload or API:

```toml
# In cluster config — reload with SIGHUP or via API
log-level           = 4   # full DEBUG for all modules
log-level-topology  = 4   # topology discovery detail
log-level-sql       = 4   # every SQL statement with timing
log-level-sst       = 4   # state transfer / rejoin steps
```

```bash
# Follow debug output in real time
journalctl -u replication-manager -f -p debug

# Or if log-file is configured
tail -f /var/log/replication-manager.log | grep -E 'DEBUG|topology|rejoin|failover'
```

---

## 4.6.7 Common First Steps

| Symptom | Where to look |
|---|---|
| Unexpected failover | `failover.*.json` + main log `STATE` lines around the event time |
| Failover did not trigger | Main log — check false-positive check results (`ERR00023`, grace period messages) |
| Replica not rejoining | Maintenance log + `sql_error.log` for permission or GTID errors |
| Wrong server promoted | `clusterstate.json` — check replication health scores at the time |
| Daemon crashed | `panic.log` — JSON stacktrace |
| Proxy not updated after failover | Main log — search `[proxy]`, `[haproxy]`, `[proxysql]` module tags |
| Config not taking effect | `<cluster>.toml`, `cache.toml`, `immutable.toml` in the datadir — check which layer wins |
| No backup, log collection or config check on a server; state `WARN0324` (since 3.1.50) | The server's jobs container has not reached replication-manager for 10 minutes. Read that container's log. From 3.1.52, check that `replication-manager-cli` is next to the jobs script (the script stops with "no replication-manager-cli" otherwise). For an older script on a stock MySQL or Percona image, the usual cause is a missing `socat`: set `prov-db-docker-xtrabackup-img` (`auto`), then refresh the service definition and restart the database. Also check the container's network path to replication-manager and its clock. |
| State `WARN0325` on a server (since 3.1.52) | Its jobs run with a `replication-manager-cli` older than the current jobs script needs, and its script already uses the one-time job login: its jobs go on with their current script and the script upgrade waits for the next service start, which brings the new CLI and the new script together. A script from before the one-time login (3.1.46 and earlier), whose calls are all refused, is not deferred since 3.1.56/4.0.4: it gets the current script at once, and that script downloads `replication-manager-cli` itself (`scheduler-jobs-cli-fetch`, on by default). |
| State `ERR00155` on a server (since 3.1.56, 4.0.4) | Its older jobs script was upgraded live, but no call of its jobs has come through `replication-manager-cli` for 10 minutes: its backups and log collection do not run. The last line of `jobs-status` in the server's jobs directory says why (no curl, wget or socat in the jobs container, too little space, a `noexec` mount). The state names the action: on OpenSVC run the service's init container then restart its jobs container (the database container keeps running); elsewhere restart the database service. |
| State `WARN0158` (security, since 3.1.56, 4.0.4) | The jobs of a server post job log bodies replication-manager refuses (an older script's replayable body, a key or secret that does not match, a replay). It stays open while they go on and closes 10 minutes after the last one. |
| State `WARN0405` (since 3.1.56, 4.0.4) | `scheduler-jobs-mode` holds a value other than `api` or `sql` (saved before the settings API checked it, or set in a configuration file). Set it to `api` or `sql`. |
| State `WARN0410` on a server (since 3.1.56, 4.0.4) | A reseed of that server stopped, and the state says why: its jobs never reported ready to receive the backup within `sst-wait-max-loop` x `sst-wait-retry-delay` (a jobs script running in another `scheduler-jobs-mode` never matches), the backup stream failed, the job on the server failed, or the recovery after the restore failed. It closes at the next reseed of the server or once it replicates from the primary again. |
| State `ERR00150` on a server (since 3.1.56, 4.0.4) | The replica's replication stopped on a data divergence error (duplicate key, missing row, an object or account that exists or is missing): its data no longer matches the master's. Reseed it (server menu, Reseed), or arm the automatic reseed: `autorejoin`, a rejoin reseed method and `autorejoin-diverged-slave-reseed`. |
| State `WARN0182` stays open (since 3.1.56, 4.0.4) | The lost events of an old master were not captured at its rejoin; the crash list and the lost events viewer show "not captured" with the reason. Re-arm the rejoin of the server to capture them again while its binary log still holds them. |
| State `WARN0400` on a server (since 3.1.56, 4.0.4) | The server holds prepared XA transactions after it came back: they keep their locks and replication applying the same rows waits on them. End each with `XA COMMIT` or `XA ROLLBACK` and the identifier the state gives, once its application is known (`COMMIT PREPARED` / `ROLLBACK PREPARED` on PostgreSQL). |
| On-premise jobs not running, the server's `jobsCliError` set (since 3.1.52) | replication-manager could not put its CLI on the host. Common causes: a host of another OS or architecture (install the CLI of that platform by hand on the jobs user's `PATH`), no write permission or no space in the jobs directory, or a `noexec` mount. A failed copy is retried every 10 minutes. |
