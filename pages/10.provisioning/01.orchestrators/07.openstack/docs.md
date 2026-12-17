---
title: OpenStack
taxonomy:
    category: docs
---

## OpenStack: the VM of each database server (4.0, enterprise)

For database servers that run as virtual machines on a cloud with the OpenStack APIs (an
OpenStack provider, or Virtuozzo Hybrid Infrastructure, whose compute API is OpenStack's). An
orchestrator of type `openstack` is the on-premise orchestrator (replication-manager reaches each
database host over SSH) plus the machine under each server: replication-manager creates the VM of
a server at its provisioning, installs MariaDB in it over SSH, can stop, start, reboot it and read
its status, grows its data volume live, and destroys it at the unprovisioning.

The cloud side is the enterprise executable `orchestrator-openstack` (see
[Script orchestrator](../09.script-contract)), delivered by the back office with an enterprise
licence of the instance. Without it every action takes the on-premise path and no VM is created.

## Configuration

The OpenStack settings exist in a named orchestrator only:

```toml
[DEFAULT]
prov-orchestrator-enable = "onpremise,local,openstack"

[orchestrator.mycloud]
type = "openstack"
openstack-auth-url = "https://keystone.example:5000/v3"
openstack-application-credential = "<id>:<secret>"
openstack-security-groups = "none"
onpremise-ssh = true
onpremise-ssh-credential = "root:"               # a user, no password: the key
onpremise-ssh-private-key = "/home/repman/.ssh/id_ed25519"
prov-orchestrator-script-timeout = 1800          # the creation of a VM

[cluster1]
prov-orchestrator = "mycloud"
prov-db-host-template = "debian-12-generic"     # the Glance image
prov-net-cni = true
prov-net-cni-cluster = "dbnet"                   # the Neutron network
prov-orchestrator-cluster = "db.example.com"     # the Designate zone (mode A)
db-servers-hosts = "db1,db2"
prov-db-cpu-cores = "2"
prov-db-memory = "4G"
prov-db-disk-size = "40G"                        # the data volume
prov-db-host-reboot-timeout = 1200               # the first boot with its package upgrade
```

| Block setting | Default | |
|---|---|---|
| `openstack-auth-url` | | the Keystone v3 endpoint |
| `openstack-application-credential` | | an application credential, `id:secret` (preferred: one project, revocable, no password). A secret: encrypted when saved, never logged |
| `openstack-credential` | | `user:password`, used only without an application credential. A secret |
| `openstack-project` | | the project of `openstack-credential`: `project` or `domain/project` |
| `openstack-region` | | the region; empty: the only region of the catalog |
| `openstack-api-insecure` | `false` | accept the API certificates without verification: a lab only |
| `openstack-security-groups` | `none` | existing groups attached to every VM besides `repman-<cluster>`, comma separated |

Cluster settings, with their meaning here:

| Setting | |
|---|---|
| `prov-db-host-template` | the Glance image, by name or ID; empty: no VM is created |
| `prov-proxy-host-template` | the Glance image of the proxies' VMs (it may be the same); empty: the proxies run on hosts you provide (next release) |
| `prov-proxy-cpu-cores`, `prov-proxy-memory`, `prov-proxy-disk-size` | a proxy's flavor and the size of its one volume (next release) |
| `prov-db-host-vmids` | the VM of each server, `host=region/server-id`, written by the creation |
| `prov-net-cni`, `prov-net-cni-cluster` | on, and the Neutron network of the VMs |
| `prov-orchestrator-cluster` | the Designate zone (mode A); empty for mode B |
| `prov-db-cpu-cores`, `prov-db-memory` | the smallest public flavor with at least these vCPUs and memory |
| `prov-db-disk-size` | the size of the data volume |
| `prov-db-volume-data` | the Cinder volume type of the data volume; empty or `default`: the cloud's default |
| `prov-db-disk-fs` | the data volume's filesystem: `xfs`, else `ext4` |
| `prov-db-host-reboot-timeout` | the wait for SSH, cloud-init and the name after the VM is created |

The project's `member` role is enough: replication-manager creates servers, ports, volumes, a
security group and DNS records in that project, nothing else.

## What the operator prepares, once per cloud

- **An image** with cloud-init: the Debian 12 `genericcloud` image uploaded to Glance.
- **A network** replication-manager and the VMs reach each other on, serving the **metadata
  service**: cloud-init reads the VM's data from it, never from a config drive (the
  `genericcloud` kernel has no CD-ROM driver). On a network without a router, enable Neutron's
  isolated metadata.
- **The names, one of two modes:**
  - **A, with Designate:** a zone of the project in `prov-orchestrator-cluster`. Server `db1` of
    `cluster1` is `db1.cluster1.<zone>`, an A record replication-manager writes and removes.
  - **B, without a DNS service:** empty `prov-orchestrator-cluster`, and the VMs' addresses in
    `db-servers-hosts` (outside the subnet's DHCP pool): each VM's port gets exactly that address,
    and the VM is named after it (`10-0-1-21.<cluster>`). The project must be allowed to choose a
    port's address: a network the project owns, or a cloud policy that lets a member set
    `fixed_ips` on the shared network (Neutron's default refuses it on a network the project does
    not own: `PolicyNotAuthorized`, the provisioning stops before anything is made).

Set these **before adding the servers**: a server's name is built when it is added.

## The VM of a server

At a server's provisioning, one VM at a time per cluster: the checks (credential, active image,
a fitting flavor, the network, the zone or the address, the extra groups, a name not resolving
yet), the security group `repman-<cluster>` (the SSH and service ports, from the network's
subnets), the port, a blank data volume, the server booted from a volume made from the image with
the data volume second, tagged `repman` and `repman-<cluster>`; cloud-init sets the hostname, the
user with replication-manager's public key, upgrades the packages, installs MariaDB (stopped:
replication-manager configures it), formats the data volume and mounts it on the data directory.
Then the DNS record (mode A), the wait for SSH, cloud-init and the name, the database installed
over SSH, the replication user and the replication as for every orchestrator. Each step is logged
with the `openstack` command that reproduces it, never a secret. A VM whose creation fails after
the server exists stays recorded and marked: unprovision it, then provision again.

The unprovisioning destroys only what carries the cluster's tag or mark: the server, its marked
volumes, its tagged port, its DNS record, and `repman-<cluster>` once no VM uses it. A VM you
created and named in `prov-db-host-vmids` is never destroyed.

## VMs for the proxies (next release)

With `prov-proxy-host-template` set **before adding the proxies**, a ProxySQL or HAProxy proxy gets
its VM too: `prx1` of `cluster1` is `prx1.cluster1.<zone>` in mode A. The same steps as a server's,
with these differences: no data volume (a proxy keeps no data), one boot volume of
`prov-proxy-disk-size` (at least the image's), a flavor fitting `prov-proxy-cpu-cores` and
`prov-proxy-memory`, and a first boot that installs `wget` only. Then replication-manager installs
the proxy over SSH as the on-premise orchestrator does: `proxysql` from ProxySQL's repository or
the distribution's `haproxy`, and the configuration it generates (see
[On-premise](../06.onpremise)). The security group opens every port of the proxy from the
network's subnets: ProxySQL's admin and client ports (`proxysql-admin-port`, `proxysql-port`),
HAProxy's runtime API, write and read ports (`haproxy-api-port`, `haproxy-write-port`,
`haproxy-read-port`). Clients outside those subnets reach the proxy through a group of yours named
in `openstack-security-groups`. An HAProxy in `haproxy-mode = standby` runs on
replication-manager's own host and gets no VM; MaxScale gets none.

The unprovisioning of a proxy destroys its VM, its volume, its port and its DNS record, as for a
server.

## The data volume grows live

When `prov-db-disk-size` grows, each server's data volume is extended attached (Cinder volume API
3.42), then its filesystem grown over SSH (`resize2fs`, `xfs_growfs`), the database running. A
volume never shrinks; a cloud that refuses the online extend leaves a warning on the server, the
volume unchanged. When the volume API answers an error after extending (a slow cloud timing out),
the volume's size decides: at the size asked within two minutes, its filesystem is grown.

## Host actions

Server menu, Host (VM) status, stop, start, reboot (a stopped VM is started), and the rolling
upgrade's host step.

## Turning it off

Empty `prov-db-host-template`: no VM is created any more; those created stay, with their host
actions.
