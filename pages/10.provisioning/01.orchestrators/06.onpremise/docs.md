---
title: OnPremise
taxonomy:
    category: docs
---

**replication-manager (2.2)** can connect via SSH using it's own user SSH private key and connect to the db or proxy host on a given sudoer root user to bootstrap the configuration files and start stop each service

We plan to extend this to deploy tar.gz binary distribution of each software in a way it does not conflict with repository distribution this would enable to upgrade and downgrade versions out of regular OS packaging  

### When are configurations pushed?

| Action | Database | HAProxy | ProxySQL |
|--------|----------|---------|----------|
| **Provision** | Config downloaded via bootstrap script | Config downloaded and installed by the HAProxy bootstrap script (`/etc/haproxy/haproxy.cfg`, see below) | Config pushed via bootstrap |
| **Start** | Start script executed via SSH (no config push) | `systemctl start haproxy` via SSH (no config push) | Start via SSH (no config push) |
| **Stop** | Stop script executed via SSH | `systemctl stop haproxy` via SSH | Stop via SSH |
| **Configurator** (`prov-db-config=true`) | Config files pushed continuously via dbjobs/SSH during monitoring | Not applicable — HAProxy managed via runtime API only | Not applicable |

> **Important**: For databases with `prov-db-config = true`, the configurator actively pushes configuration files (my.cnf snippets) to database servers during every monitoring cycle via the dbjobs mechanism. This requires `monitoring-scheduler = true`, `scheduler-jobs-ssh = true`, and `onpremise-ssh = true`. Use `prov-db-config-preserve = true` and `prov-db-config-preserve-vars` to protect dynamic variable changes from being overwritten.
>
> For HAProxy and ProxySQL, configuration is only pushed during initial provisioning. Ongoing management uses the runtime API (`haproxy-mode = runtimeapi`).

### Version 3.1.42 addendum

For HAProxy, ongoing backend state follows the selected `haproxy-mode`.
ProxySQL topology, hostgroup, and user changes are applied through the
ProxySQL admin API. This clarifies the lifecycle behavior without replacing the
original provisioning note above.


### HAProxy proxies (next release)

replication-manager installs the configuration it generates for an HAProxy proxy on the proxy's
host over SSH, as it does for ProxySQL. Before, the provisioning of an on-premise HAProxy failed:
there was no HAProxy bootstrap script.

**What the host needs:** the distribution's `haproxy` package installed (the script refuses with
that reason otherwise; a VM replication-manager creates on Proxmox or OpenStack gets it), SSH for
replication-manager's user (`onpremise-ssh*`), and the replication-manager API reachable from the
host at `monitoring-address:api-port`, the address the database hosts already use.

**What a provisioning does** (`repository/debian/haproxy/bootstrap`, the same script under the
`rpm` and `package` tags):

1. logs in to replication-manager (then to the DR one of an active/standby pair if the first does
   not answer) and downloads the proxy's generated configuration;
2. takes the runtime API configuration, or with `haproxy-mode = externalcheck` the external-check
   one and its two check scripts, installed in `/usr/bin`;
3. checks it with `haproxy -c`, and only then writes it to `/etc/haproxy/haproxy.cfg`, the file the
   distribution's service reads (a file of yours found there is kept once as
   `haproxy.cfg.before-repman`);
4. enables and restarts the `haproxy` service, and fails unless it runs; if the service does not
   start on the new file (a port another service of the host holds), the previous file is put back
   and the service restarted on it.

The provisioning reports the script's last lines when it fails, passwords masked. The password and
the token never appear on a command line of the host. The unprovisioning leaves the host's HAProxy
as it is.

The bootstrap scripts and the configuration they fetch are downloaded without checking
replication-manager's certificate (it is often self-signed): run the provisioning over a network you
trust between replication-manager and the hosts.

| Port | |
|---|---|
| `haproxy-api-port` (1999) | the runtime API replication-manager drives HAProxy with. It has no password: allow it from replication-manager's address only |
| `haproxy-write-port` (3306), `haproxy-read-port` (3307) | the application's write and read ports |
| `haproxy-stat-port` (1988) | the statistics page |

**The write route lives in HAProxy, not in its file.** With `haproxy-mode = runtimeapi` (the
default), replication-manager sets the write backend to the primary through the runtime API, at
each switchover or failover and whenever it finds HAProxy pointing elsewhere. `/etc/haproxy/haproxy.cfg`
keeps the route of the provisioning: the primary known then or, at a cluster's first provisioning
(the proxies are installed before the replication is set up), a placeholder address that accepts
no connection. When HAProxy restarts (by hand, after a crash, a reboot of its host), it starts on
that file, and the active replication-manager points it back to the current primary at its next
monitoring pass (within a second on our test); until then the writes go to the file's server (the
placeholder takes none, an old primary is read-only). With `haproxy-mode = externalcheck` the file
lists every server and HAProxy's own checks ask replication-manager which one is the primary, so a
restart keeps the route; the proxy's host must then reach replication-manager's HTTP port
(`http-port`), and the checks fail while replication-manager does not answer.

**The proxies' environment** (the bootstrap, `onpremise-ssh-start-proxy-script` and
`onpremise-ssh-stop-proxy-script`) is now the database servers' one: `REPLICATION_MANAGER_URL` is
`monitoring-address:api-port` (it was `api-public-url` for the proxies' bootstrap), the values are
single-quoted, and the bootstrap gets them on the shell's input, never on a command line; an
HAProxy's adds `REPLICATION_MANAGER_HAPROXY_MODE`.

MaxScale proxies are not installed over SSH: run them on hosts you prepare.

##### `onpremise-ssh` (2.2)

| Item | Value |
| ---- | ----- |
| Description | Connect to host via SSH using user private key |
| Type | Boolean |
| Default | false  |
| Example | true |


##### `OnPremiseSSHPort` (2.2)

| Item | Value |
| ---- | ----- |
| Description | Connect to host via SSH using ssh port |
| Type | Integer |
| Default | 22  |
| Example |2222 |

##### `onpremise-ssh-credential` (2.2)

| Item | Value |
| ---- | ----- |
| Description | Connect to host via SSH using user private key |
| Type | String |
| Default | "root"  |
| Example | "admin" |

### What the monitor reads over SSH, and how long it waits (3.1.55, 4.0.3)

With `onpremise-ssh = true`, replication-manager uses SSH while it monitors, besides the provisioning and
the jobs:

- every 30 monitoring ticks it checks that each database and proxy host answers the SSH connection,
  authentication included. A host that fails raises **WARN0178** "On-premise SSH unreachable", which names
  the host and the reason;
- every 30 monitoring ticks it reads each database host's capacity for the node list (CPU cores, kernel,
  memory and CPU frequency, with the `linux` database tag). A host that cannot be read is left out of the
  list.

Each SSH connection the monitor opens is bounded by the database timeouts: the connect, the handshake and
the authentication by `db-servers-connect-timeout` (5 s by default), each command by
`db-servers-exec-timeout` (10 s by default); a command's output is read up to 64 KiB. The hosts are checked
and read together, so the monitoring tick waits at most one `db-servers-connect-timeout`, whatever the number
of hosts. A host that accepts the connection and never answers fails the check; it no longer stops the
monitoring.

With `onpremise-ssh = false`, the default, replication-manager opens no SSH connection while it monitors:
there is no node list with capacity, no WARN0178, and the monitoring of the databases is unchanged.
