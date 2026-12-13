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
| **Provision** | Config downloaded via bootstrap script | Config copied via SCP (`/etc/haproxy/haproxy.cfg`) | Config pushed via bootstrap |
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
