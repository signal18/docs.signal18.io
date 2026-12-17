---
title: Script orchestrator
taxonomy:
    category: docs
---

## The script orchestrator: your executable drives the services (4.0)

With an orchestrator of type `script`, every orchestration operation of a cluster runs one
executable of yours with the operation as its first argument. You own the provisioning (your
cloud API, your Ansible, your CMDB); replication-manager keeps the orchestration: the order of the
operations, the waits, the states, the replication. It is opt-in: `onpremise` stays the default.

```toml
[DEFAULT]
prov-orchestrator-enable = "onpremise,local,script"

[orchestrator.mine]
type = "script"
prov-orchestrator-script = "/usr/local/bin/repman-orchestrator"
prov-orchestrator-script-timeout = 600
prov-orchestrator-script-env = "SITE=paris,API=https://cmdb.example"
onpremise-ssh = true
onpremise-ssh-credential = "root:"
onpremise-ssh-private-key = "/home/repman/.ssh/id_ed25519"

[cluster1]
prov-orchestrator = "mine"
```

| Setting | Default | |
|---|---|---|
| `prov-orchestrator-script` | | the executable; required for the type |
| `prov-orchestrator-script-timeout` | 600 | seconds for `provision`, `unprovision`, `upgrade`, `provision-host`, `unprovision-host`, `resize-data-volume`; a third of it for the other actions. At the end the executable and its children are killed |
| `prov-orchestrator-script-env` | | `KEY=VALUE,KEY=VALUE` added to the environment: your own parameters, never a secret |

### Invocation

```
<executable> <action> <kind> <host> <port> <cluster>
```

- `kind` is `database`, `proxy`, `app` or `cluster`; `host` and `port` are the service's, empty
  for `cluster`.
- Every action of a service: `provision`, `unprovision`, `start`, `stop`, `restart`, `freeze`,
  `unfreeze`, `upgrade`, `update-service-config`, `refresh-service-definition`,
  `service-definition`, `service-image`, `working-node`; of the cluster: `check`, `nodes`; and the
  host actions below.
- The command line is logged (it carries no secret): run it by hand with the same environment to
  reproduce what replication-manager did.

**Environment:** `REPLICATION_MANAGER_URL`, `_USER`, `_PASSWORD`, `_CLUSTER_NAME` (the API, to
read anything else), `REPLICATION_MANAGER_ORCHESTRATOR` (the block's name), `_ORCHESTRATOR_TYPE`,
`_ORCHESTRATOR_WIRE_VERSION` (the contract's version, below),
`_ACTION`, `_KIND`, `_SERVER_HOST`, `_SERVER_PORT`, `_SERVER_NAME`, `_SERVER_ID`, the database
credential `_DB_USER` and `_DB_PASSWORD` (proxy: `_PROXY_USER`, `_PROXY_PASSWORD`),
`_FORCE_PULL`, `_KEEP_IMAGE`, `_NODE`, `_RID` where they apply, and the pairs of
`prov-orchestrator-script-env`. Credentials are in the environment only, never on the command
line.

**Standard input:** the service's JSON as the API serves it (passwords absent); for the
`cluster` kind `{"name", "orchestrator", "orchestratorType"}` only: read the rest through the API.

**Standard output** is logged (DEBUG, module orchestrator), every secret of the environment
masked. Actions that answer read it: `nodes` a JSON array of nodes, `service-image` and
`working-node` the last line, the host actions a JSON object on the last line. **Standard error**
is logged as warnings; its last line is the reason of a failure.

**Exit code:** `0` done; `3` not supported: replication-manager takes its own path (the
on-premise one over SSH for the database and proxy services, `check`, `nodes`, `upgrade`): an
executable that answers `3` to everything is the on-premise orchestrator; anything else, or the
kill at the timeout, is a failure.

### ERR00149

A failed action opens `ERR00149` on the server (a service's action) or the cluster: the block,
the action, the target, the exit code or the timeout, and the last error line, secrets masked.
The operation reports the error as any orchestrator error. The next success of the same action
on the same target closes it.

### Contract version (next release)

`REPLICATION_MANAGER_ORCHESTRATOR_WIRE_VERSION` is the version of this contract: `2` since the
proxies' VMs (`kind = proxy` in the host actions, and `HOST_PORTS`). A script written for an earlier
version can check it and refuse what it does not know. The executables Signal18 delivers carry
their version in their signature: replication-manager runs only those of its own version. Another
is asked nothing: a host action that needs it stops with `ERR00149` ("refused", both versions named)
on its server or proxy, and the other actions take replication-manager's own path, as when an
executable answers 3. The state closes as soon as replication-manager finds an executable it runs:
the back office delivers the build of its release.

### Host actions: the machine under a database server or a proxy

An executable may also create and drive the virtual machine of each database server, and of
each ProxySQL or HAProxy proxy (`kind = proxy`, `prov-proxy-host-template`, contract version 2).
All of them answer a JSON object on the last line of stdout; exit 3 leaves the host alone.

| Action | Extra environment (`REPLICATION_MANAGER_` + ...) | Answer |
|---|---|---|
| `provision-host` | `HOST_NAME` (`<server>.<cluster>`), `HOST_CORES`, `HOST_MEMORY_MB`, `HOST_DISK_GB`, `HOST_DATA_VOLUME_TYPE`, `HOST_DATA_FS`, `HOST_DATA_DIR`, `HOST_SSH_PORT`, `HOST_USER`, `HOST_PUBLIC_KEY` (replication-manager's SSH key), `HOST_TAG` (`repman-<cluster>`), `HOST_DOMAIN`, `HOST_TEMPLATE`, `HOST_NETWORK`, `HOST_ADDRESS`, `HOST_PORTS` (the service's TCP ports, comma separated: a database server's port; a proxy's admin, write and read ports) | `vmid`, `node`, `address` |
| `unprovision-host` | `HOST_NODE`, `HOST_VMID`, `HOST_TAG`, `HOST_DOMAIN` | `state`: `destroyed`, `absent` or `kept` (a VM without the tag) |
| `host-status` | `HOST_NODE`, `HOST_VMID` | `vmid`, `node`, `state` (`running`, `stopped`, `paused`, `absent`, `unknown`), `uptime` in seconds |
| `host-start`, `host-stop`, `host-reboot` | `HOST_NODE`, `HOST_VMID` | |
| `resize-data-volume` | `HOST_NODE`, `HOST_VMID`, `DISK_SIZE_GB` | `dataVolumeSerial`, `dataVolumeSizeGB`, `state` (`grown`, `unchanged`) |

- `provision-host` runs at a server's provisioning when `prov-db-host-template` is set, one at a
  time per cluster. Answer the VM as soon as it exists (a line with its `vmid`): a later failure
  then keeps it recorded in `prov-db-host-vmids` for the unprovisioning to destroy. After the
  answer replication-manager waits for SSH, for `cloud-init status` to finish and for the name to
  resolve (within `prov-db-host-reboot-timeout`), then installs the database over SSH.
- `unprovision-host` runs after a server's unprovisioning: destroy only a VM carrying
  `HOST_TAG`. `destroyed` and `absent` remove the server's entry from `prov-db-host-vmids`.
- `resize-data-volume` runs when `prov-db-disk-size` grows: grow the volume, answer its serial
  (as `/dev/disk/by-id` shows it) and its size; replication-manager grows the filesystem of the
  data directory over SSH. Never shrink: answer the larger size and `unchanged`; it is kept as a
  warning on the server.

### Delivered orchestrators (enterprise)

The VM creation on **Proxmox VE** (type `proxmox`, see [Proxmox VE](../10.proxmox)) and on **OpenStack**
(type `openstack`, see [OpenStack](../07.openstack)) are executables of this same contract,
`orchestrator-proxmox` and `orchestrator-openstack`, delivered by the Signal18 back office with an
enterprise licence of the instance, signed, and checked before each run. Without the licence or
the executable, a Proxmox cluster keeps its host actions on VMs you made, and no VM is created.
