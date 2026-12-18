---
title: Overview
taxonomy:
    category: docs
---

## 10.1.1 Provisioning

replication-manager-pro can provision and manage the complete lifecycle of database and proxy infrastructure — creating service definitions, deploying containerised or bare-metal instances, bootstrapping replication topology, and tearing everything down — across five orchestration backends.

> **Requires:** `replication-manager-pro` flavor. The `osc` release supports `onpremise` and `local` orchestrators only.

---

## 10.1.2 Orchestration Backends

| Orchestrator | `prov-orchestrator` | Description |
|---|---|---|
| **OpenSVC** | `opensvc` | Service cluster with Docker/Podman micro-services across a pool of agents. Primary supported backend. Live resource resize in both directions (see [Dynamic Resources](/provisioning/dynamic-resources)). |
| **Kubernetes** | `kube` | Native K8s deployment using a kubeconfig file. In-place Pod resize grows CPU and memory live; a memory decrease waits for a restart with the default resize policy. |
| **SlapOS** | `slapos` | Distributed service mesh from Nexedi. |
| **On-Premise SSH** | `onpremise` | SSH-based bootstrap onto existing bare-metal or VM hosts. No agent required. |
| **Local** | `local` | Processes started directly on the replication-manager host. For testing only. |

---

## 10.1.3 What Can Be Provisioned

### 10.1.3.1 Database Services

- **Containers**: MariaDB, MySQL, Percona — any Docker/Podman image
- **Resources**: CPU cores, memory, shared memory, tmpfs
- **Disk**: size, filesystem (ext4, ZFS, Btrfs), pool, compression, device type
- **Snapshots**: daily snapshots on preferred primary, configurable retention
- **Network**: interface, netmask, gateway, CNI virtual networks
- **Bootstrap**: replication topology, initial data load (SQL/CSV), benchmark table setup
- **Config**: dynamic config application, binary log settings, max connections, expire-logs-days

### 10.1.3.2 Proxy Services

All proxy types share resource (memory, CPU, disk) and network configuration:

| Proxy | Notes |
|---|---|
| **HAProxy** | TCP load balancer, read/write split |
| **ProxySQL** | Query routing, connection pooling |
| **MaxScale** | MariaDB-native proxy with binlog routing |
| **ShardProxy** | Spider-based sharding proxy |
| **MySQL Router** | Lightweight routing for InnoDB Cluster |
| **Sphinx** | Full-text search engine as a service |

For Kubernetes native proxy provisioning in **version 3.1.42**, **HAProxy** and
**ProxySQL** are implemented. Other proxy types are not implemented yet.

### 10.1.3.3 Service Plans

Pre-defined plans set the number of database nodes and resource tiers in a single setting (`prov-service-plan`). Plans are registered in a central registry and can be switched dynamically, triggering automatic cluster resize.

---

## 10.1.4 Bootstrap Workflow

When you provision a cluster, replication-manager executes in order:

1. Provision all database service containers/processes
2. Provision all proxy service containers/processes
3. Bootstrap the replication topology
4. Create the sponsor/monitoring user if configured
5. Wait for proxies to synchronise with the new topology
6. Optionally initialise a benchmark (Sysbench) table

Serialised provisioning mode (`prov-db-service-plan-batch`) controls whether services are started one-by-one (dependency ordering) or in parallel.

---

## 10.1.4.1 Starting and stopping a cluster's services

Both actions are in the cluster menu, under **Provision**. They are also available through the API (`POST /api/clusters/{clusterName}/services/actions/start` and `.../stop`), the MCP tools `cluster-start` and `cluster-stop`, and Vigie's cards. Each service goes through its own start or stop, with its own right (`db-start`/`db-stop`, `proxy-start`/`proxy-stop`, `app-start`/`app-stop`). Every step is written to the cluster's log. `GET .../services/actions/start` (MCP `get-cluster-services`) returns the outcome of the last start or stop, service by service.

**Stop Cluster Services** stops the running services in this order: apps, proxies, replicas, then the master last.

- **The failover is held before anything stops.** failover-mode is set to manual, so no replica is elected while the services are down, either on this replication-manager or on its peers, which read the setting.
  - The hold is visible as an intervention named after the stop and the person who asked (WARN0173), and notifications are muted while it lasts.
  - It is kept across a restart of replication-manager. If something sets failover-mode back to automatic while the services are down, it is set to manual again.
- **The stop is refused before anything changes** when a failover or a switchover is running, or when you may not stop one of the running services. A cluster is never left half stopped for lack of a right.
- **A stop that fails on one service ends there.** The outcome says which services are stopped and which still run, and the failover stays held.
- **No replication link is changed.** Replication and CDC feeds pause while their end is down and resume from their positions after the start.
- **A child cluster's server** shown in the parent's topology belongs to the child: it is neither stopped nor started.
- **A server in maintenance** is left as it is by both the stop and the start: stop or start it alone.
- **An intervention you opened before the stop** carries the hold. If it has a scheduled end, that end waits until the services are started again.

**Start Cluster Services** starts every service that is down: the database servers first, the master before the replicas, then the proxies, then the apps.

- A server in maintenance, or an app that is not provisioned, is skipped, and the outcome says why.
- After a stop, the failover hold is lifted only once replication-manager's own checks see every database server answering. failover-mode then goes back to its previous value, and the intervention opened by the stop ends.
- A start that leaves a database server down keeps the hold. To drop the hold by hand, end the intervention, then set failover-mode yourself.

---

## 10.1.5 Configuration Guide

See the sub-sections for detailed configuration of the [Software Configurator](configurator), [Orchestrators](orchestrators), and [Service Plans](serviceplan).
