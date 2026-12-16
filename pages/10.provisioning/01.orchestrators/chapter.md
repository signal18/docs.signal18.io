---
title: Orchestrators
taxonomy:
    category: docs
---
## Configuration

##### `prov-orchestrator` (2.1)

| Item | Value |
| ---- | ----- |
| Description | Orchestration type |
| Type | String |
| Values | onpremise, opensvc, kube, slapos, local, proxmox, script, openstack, or the name of an [orchestrator block](08.named-orchestrators) (4.0) |
| Default | "onpremise" |
| Example | "opensvc" |

All available for pro release and onpremise, local for the osc release
