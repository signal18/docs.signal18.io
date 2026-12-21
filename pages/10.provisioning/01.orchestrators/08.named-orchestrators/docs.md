---
title: Named orchestrators
taxonomy:
    category: docs
---

## Named orchestrators: `[orchestrator.<name>]` blocks (4.0)

A named orchestrator is one orchestrator defined once and used by several clusters: an OpenSVC
collector, a Kubernetes cluster, a Proxmox VE, an OpenStack project, the client's own script. It
is a top-level TOML table whose keys are **the same keys the flat configuration uses**, plus
`type`:

```toml
[orchestrator.infra1]
type = "opensvc"
opensvc-host = "collector.example:1215"
opensvc-p12-secret = "..."            # a secret: encrypted when replication-manager saves it
prov-orchestrator-cluster = "infra1"

[orchestrator.k8s]
type = "kube"
kube-config = "/etc/replication-manager/kube/k8s.yaml"
prov-kube-storage-class = "fast"

[orchestrator.lab]
type = "script"
prov-orchestrator-script = "/usr/local/bin/repman-orchestrator"
prov-orchestrator-script-timeout = 600

[cluster1]
prov-orchestrator = "infra1"           # a block's name...

[cluster2]
prov-orchestrator = "opensvc"          # ...or a type: the flat keys of the cluster, as before
```

- `prov-orchestrator` names a block or a type. A type alone keeps the flat form unchanged: the
  cluster's own keys (or those of `[Default]`) describe its orchestrator, as in every earlier
  release. The flat form is not deprecated.
- A block carries every key of its type; a key it does not set is at its default. The keys of
  each type: OpenSVC (`opensvc-*`, `prov-orchestrator-cluster`), Kubernetes (`kube-config`,
  `prov-kube-*`, `prov-net-cni-cluster`), on-premise, Proxmox, script and OpenStack (the
  `onpremise-ssh*` keys), SlapOS (`slapos-*`), Proxmox (`proxmox-api-*`, see [Proxmox VE](../10.proxmox)), script
  (`prov-orchestrator-script*`), OpenStack (`openstack-*`, see [OpenStack](../07.openstack)).
- A cluster on a block takes the block's keys: they are changed in the block, not in the
  cluster (the cluster settings API refuses them with 409). Leaving the block (pointing
  `prov-orchestrator` at another block or a type) gives the cluster its own values back.
- `type` is one of `opensvc`, `kube`, `onpremise`, `slapos`, `local`, `proxmox`, `script`,
  `openstack`; the type must also be listed in `prov-orchestrator-enable`. A block name is
  lowercase letters, digits, `-` and `_`; it cannot be a type nor `default`. A cluster cannot be
  named `orchestrator`.

### Values of the instance's own orchestrator type

`prov-orchestrator-cluster` and `prov-net-cni-cluster` set in the `[Default]` section describe the instance's own orchestrator type (the `prov-orchestrator` of the configuration file). They reach that type's clusters and entry only. An OpenStack, Proxmox or script cluster on an OpenSVC instance never inherits the OpenSVC cluster name or network: its block sets them, or it sets its own (an empty DNS zone keeps the servers' addresses as their names).

### Where blocks live

- **In a configuration file** (`/etc/replication-manager/config.toml`, the include directory):
  read-only. The API and the GUI show them and refuse to change or delete them.
- **Set at runtime** (GUI or API): saved by replication-manager in its working directory
  (`default.toml`), every secret encrypted with the instance's key, never in clear.
- **On the peer instance** (arbitration standby, DR): a block set at runtime reaches it like any
  other global setting, through the configuration event log of the config repository: created,
  changed and removed there too. A block of the peer's own configuration files is never changed
  by it.

### GUI and API

Global settings, **Orchestrators**: the list of blocks with their type, the clusters using each,
the keys of each (secrets masked, never returned), a form to create, change or delete one. A
change is the local admin's (as every global setting); a block a cluster uses, or one from a
configuration file, cannot be deleted.

| Method | Path | |
|---|---|---|
| GET | `/api/orchestrators` | the blocks, and per type the keys a block may set |
| GET | `/api/orchestrators/{name}` | one block |
| POST | `/api/orchestrators/{name}` | create or change: `{"type": "...", "keys": {"key": "value"}, "unset": ["key"]}`; an empty or masked secret keeps the one held |
| DELETE | `/api/orchestrators/{name}` | remove a block no cluster uses |

### ERR00148

`ERR00148` (configuration, ERROR) is open on a cluster whose `prov-orchestrator` names neither a
block nor a type. The cluster is monitored as usual; provisioning is refused until the name is
fixed. replication-manager never stops for it.

### Terminal sessions

The terminal sessions default to off unless the orchestrator is OpenSVC: the type a block
resolves to counts, so a cluster on a block of type `opensvc` keeps them.
