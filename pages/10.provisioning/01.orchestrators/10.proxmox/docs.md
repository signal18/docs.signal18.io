---
title: Proxmox VE
taxonomy:
    category: docs
---

## Proxmox VE: MariaDB clusters and their proxies as VMs (4.0, enterprise)

replication-manager builds and runs a complete MariaDB cluster on Proxmox VE: the VMs of the
database servers **and of their ProxySQL proxy**, the database and the replication in them, and
the monitoring, failover and backups that follow. An orchestrator of type `proxmox` is the
on-premise orchestrator (each host is reached over SSH, exactly as with `onpremise`) plus the
machine under each server and proxy. replication-manager:

- **creates the VM** of each database server and of each ProxySQL proxy at its provisioning: a
  full clone of a cloud-init template, sized by the cluster's settings;
- **gives it its address** in either of two ways, chosen per server by its name:
  - **a fixed address**: a server or proxy named by its IPv4 address (`10.0.0.21`) gets exactly
    that address through cloud-init. Nothing else is needed on the Proxmox side: no DHCP, no DNS.
    The prefix and gateway are read from Proxmox (the VNet's subnet, or the node bridge);
  - **DHCP and DNS**: a server named by a name gets its address from a Proxmox SDN network that
    publishes the name in DNS;
- **builds that template** from a cloud image when it does not exist (Proxmox VE 8.4 or later),
  through the Proxmox API only, the image's SHA-512 verified;
- then **installs and runs the database or ProxySQL in it over SSH**, creates the replication
  user, starts the replication and points the proxy at the master;
- reads each VM's status, shuts it down, starts and reboots it, also in the rolling upgrade;
- **destroys the VM** at the unprovisioning, and only a VM it created.

Limits today:

- The proxies' VMs are created for ProxySQL, when `prov-proxy-host-template` is set (it may name
  the database template). Left empty, proxies run on hosts you provide, as on-premise. HAProxy
  and the other proxy types do not get a VM yet. Apps are not provisioned on Proxmox.
- The disk is sized when the VM is created; a later change of `prov-db-disk-size` takes the
  on-premise resize path (your `prov-db-dynamic-resource-change-script`, otherwise a restart).
- A VM stays on the node it was created on.

### Licence

The status, start, stop, reboot of an existing VM and the rolling upgrade's host step are part of
replication-manager (since 4.0.1), on VMs you created and listed in `prov-db-host-vmids`.

**The VM creation and destruction are enterprise**: they are done by the executable
`orchestrator-proxmox`, run through the [script orchestrator contract](../09.script-contract),
delivered signed by the Signal18 back office with an enterprise licence of the instance. It is
looked up in `<working directory>/plugins`, then in the `plugins` directory next to the
replication-manager binary; its signature is checked and it runs only with a licence of the
instance. Without it, the provisioning of a server stops with the reason (see Errors below) and
no SSH bootstrap is tried against a host that does not exist.

The VM creation, the proxies' VMs, the fixed addresses and the template built from a cloud image ship in 4.0.6.

## What the operator prepares, once per Proxmox

Tested on **Proxmox VE 8.4** (one node), an SDN **Simple** zone with IPAM `pve`, DHCP
`dnsmasq` and **PowerDNS 4.7**, the **Debian 12 `genericcloud`** image, MariaDB 10.11, VMs of
512 MB. Other versions are not tested yet.

### 1. The API token

In the Proxmox GUI (Datacenter, Permissions), create a dedicated user and an **API token** for
it (privilege separation as you wish), and a role with these privileges:

| For | Privileges | On |
|---|---|---|
| Status, start, stop, reboot of a VM | `VM.PowerMgmt`, `VM.Audit` | the VMs (`/vms/<vmid>`, or a pool holding them) |
| Creating and destroying VMs | `VM.Allocate`, `VM.Clone`, `VM.Config.Disk`, `VM.Config.CPU`, `VM.Config.Memory`, `VM.Config.Network`, `VM.Config.Cloudinit`, `VM.Config.Options`, `Datastore.AllocateSpace`, `Datastore.Audit`, `Sys.Audit` | `/` (or the pool and the storages used) |
| The SDN network | `SDN.Use`, `SDN.Audit` | `/sdn/zones/<zone>` (the zone of the VNet) |
| Building a missing template from the image | `Datastore.AllocateTemplate` and `Datastore.Allocate` (to remove the image after the build; without it the file stays), `VM.Config.HWType`, and `Sys.Modify` on `/` (or `Sys.AccessNetwork` on the node) | the storages used, `/` |

The token is written `user@realm!tokenid=secret` in `proxmox-api-token`. Without
`prov-db-host-template` only the first line is used: replication-manager neither creates,
changes nor deletes a VM.

### 2. The DNS (DHCP mode only)

With fixed addresses (servers named by their IP) skip this step and the next one: put the VMs on
a bridge or VNet that replication-manager reaches, and give the API token `SDN.Use` on it.

A **PowerDNS** authoritative server with its HTTP API, a zone for the VMs
(`db.example.com`), and a resolver that answers for that zone to replication-manager and to the
VMs. The SDN's dnsmasq can be that resolver on the VNet: a file in `/etc/dnsmasq.d/<zone>/`
with `server=/db.example.com/<PowerDNS address>`, `server=<your resolver>`, `no-resolv`,
`no-negcache`.

- Keep the zone's negative TTL (the SOA minimum) short, a minute: a name looked up before its
  VM exists is otherwise cached as missing for that long.
- A zone created with `pdnsutil` is served only after PowerDNS refreshes its zone cache
  (`zone-cache-refresh-interval`, 5 minutes) or restarts; one created through its API at once.
- In Proxmox: Datacenter, SDN, Options, DNS: add `powerdns` with its URL and API key.

### 3. The SDN network (DHCP mode only)

1. `apt install dnsmasq` on each node, then `systemctl disable --now dnsmasq` (the SDN starts
   its own `dnsmasq@<zone>` instances).
2. With the Debian 12 dnsmasq package, those instances may fail to start with "DBus error: ...
   not allowed to own the service uk.org.thekelleys.dnsmasq.<zone>". Add a DBus policy that
   allows the prefix (`/etc/dbus-1/system.d/dnsmasq-sdn.conf` with
   `<allow own_prefix="uk.org.thekelleys.dnsmasq"/>` for the users `root` and `dnsmasq`), then
   `systemctl reload dbus`.
3. Keep `/etc/dnsmasq.d/<zone>/` readable by the `dnsmasq` user (directory 0755, files 0644): an
   SDN apply run under a restrictive umask creates it 0700, and dnsmasq then ignores every DHCP
   request ("cannot read .../ethers: Permission denied").
4. Create a **Simple** zone with IPAM `pve`, DHCP `dnsmasq`, the DNS server above and its
   `dnszone` (`db.example.com`); a **VNet** in it (`dbnet`); a **subnet** with its gateway, a DHCP
   range, the DHCP DNS server (the resolver above), SNAT if the VMs reach the internet through
   the node, and a `dnszoneprefix` (`svc`). Apply the SDN.

On Proxmox VE 8 the SDN gives addresses by DHCP in Simple zones only. A Simple zone is a routed
network local to each node: to reach the VMs from replication-manager's host (or with VMs on
several nodes), the routes to the subnet are yours.

replication-manager checks at each creation that the VNet's zone has an IPAM, DHCP and a DNS
with its `dnszone`, and that the VNet's subnet publishes its VMs under
`prov-orchestrator-cluster` (`<dnszoneprefix>.<dnszone>`, here `svc.db.example.com`).

### 4. The template VM (or let replication-manager build it)

With Proxmox VE 8.4 or later you can skip this step: replication-manager builds the template
from a cloud image the first time it needs it (see "The template built from a cloud image"
below). The template by hand, for an older Proxmox or your own image:

A VM made from the Debian 12 `genericcloud` image, with a cloud-init drive, converted to a
template, **with its network card on the VNet** (Proxmox checks `SDN.Use` on the template's
bridge at each clone; a template on `vmbr0` would need that privilege on the host bridge too).

The on-premise provisioning configures and initialises the database the host already has (it
does not install it) and downloads its bootstrap with `wget`, which the image lacks. Add both to
the image once, the database service disabled, and remove the distribution's `my.cnf` (the
bootstrap never replaces a `my.cnf` it did not write, and Debian's binds the database to
127.0.0.1). For example with `virt-customize` (package `libguestfs-tools`):

```sh
wget https://cloud.debian.org/images/cloud/bookworm/latest/debian-12-genericcloud-amd64.qcow2
virt-customize -a debian-12-genericcloud-amd64.qcow2 \
  --install wget,mariadb-server \
  --run-command 'systemctl disable mariadb; rm /etc/mysql/my.cnf'

qm create 9000 --name debian12-db --memory 1024 --cores 1 --cpu host \
  --net0 virtio,bridge=dbnet --scsihw virtio-scsi-single --ostype l26 \
  --serial0 socket --vga serial0 \
  --scsi0 local:0,import-from=/root/debian-12-genericcloud-amd64.qcow2 \
  --scsi1 local:cloudinit --boot order=scsi0
qm template 9000
```

- The cloud-init drive on SCSI (`scsi1`) is what was tested; the IDE drive Proxmox proposes by
  default was not.
- If you prefer to boot a VM from the image to install the packages, clean it before
  `qm template`: `cloud-init clean --logs`, `rm /etc/netplan/50-cloud-init.yaml` and
  `truncate -s 0 /etc/machine-id`. Without the last two the clones never get an address.
- The VMs are cloned on the template's node and storage. The template's disk is grown to
  `prov-db-disk-size` in each clone: the database lives on that disk.
- cloud-init upgrades the Debian packages at the first boot of each VM, so a new VM is up to
  date even from an old template; that first boot needs the Debian mirrors and takes longer.

## Configuration

Add `proxmox` to `prov-orchestrator-enable` (it is not in the default list), define a
[named orchestrator](../08.named-orchestrators) of type `proxmox`, and point the cluster at it:

```toml
[Default]
prov-orchestrator-enable = "onpremise,local,proxmox"

[orchestrator.pve]
type = "proxmox"
proxmox-api-url = "https://pve.example:8006"
proxmox-api-token = "repman@pve!orchestrator=<secret>"   # encrypted when replication-manager saves it
onpremise-ssh = true
onpremise-ssh-credential = "root:"                        # a user, no password: the key
onpremise-ssh-private-key = "/home/repman/.ssh/id_ed25519"
prov-orchestrator-script-timeout = 1200                   # one run of orchestrator-proxmox

[cluster1]
prov-orchestrator = "pve"
prov-db-host-template = "pve1/9000"                       # node/vmid of the template
prov-net-cni = true                                       # the VMs on the SDN
prov-net-cni-cluster = "dbnet"                            # the VNet
prov-orchestrator-cluster = "svc.db.example.com"          # <dnszoneprefix>.<dnszone>
db-servers-hosts = "db1,db2"                              # short names
db-servers-credential = "root:<password>"
replication-credential = "repl:<password>"
prov-db-cpu-cores = "2"
prov-db-memory = "4G"
prov-db-disk-size = "40G"
prov-db-host-reboot-timeout = 1200                        # the first boot with its package upgrade
```

The flat form works too: `prov-orchestrator = "proxmox"` and the same keys in the cluster.

**Set these before adding the servers.** With `prov-net-cni`, `prov-db-host-template` and
`prov-orchestrator-cluster` set, server `db1` of `cluster1` is named
`db1.cluster1.svc.db.example.com`, the name Proxmox publishes for its VM (named
`db1.cluster1`). A server's name is built when it is added: a server added before is refused
("is not named ..."); reload the cluster after setting them.

### Settings

| Setting | Default | |
|---|---|---|
| `proxmox-api-url` | | the Proxmox VE API, `https://host:8006` |
| `proxmox-api-token` | | the API token, `user@realm!tokenid=secret`. **A secret**: encrypted in the saved configuration, never logged, masked in the executable's output |
| `proxmox-api-insecure` | `false` | accept the API certificate without verification: a lab with the self-signed certificate of a fresh install only |
| `prov-db-host-template` | | the template a server without a VM is cloned from, `node/vmid`; **empty: no VM is created** (the off switch). Built from `prov-db-host-image-url` if it does not exist |
| `prov-proxy-host-template` | | the template a proxy without a VM is cloned from, `node/vmid` (it may be the same as the servers'); **empty: no VM for the proxies**, they run on hosts you provide (the off switch) |
| `prov-db-host-image-url` | a dated Debian 12 `genericcloud` amd64 qcow2 of `cloud.debian.org` | the cloud image a template that does not exist is built from |
| `prov-db-host-image-checksum` | the SHA-512 Debian publishes for that file | the image's SHA-512, verified by Proxmox at the download. **Required**: an image whose checksum is not verified is never used |
| `prov-db-host-vmids` | | the VM of each server, `host=node/vmid` pairs, comma separated. **Written by replication-manager** when it creates a VM; you set it only for VMs you made. Never set it in a file under `/etc`: replication-manager could not record the VMs it creates, and refuses to create one |
| `prov-db-host-reboot-timeout` | `600` | seconds for a host action, and, after a VM is created, for SSH, cloud-init and the name to answer. Raise it for the first boot's package upgrade |
| `prov-net-cni` | `false` | must be `true`: the VM's card on the SDN VNet |
| `prov-net-cni-cluster` | `default` | the SDN VNet of the VMs |
| `prov-orchestrator-cluster` | `local` (pro), empty (osc) | the DNS domain the VNet publishes the VMs under: `<dnszoneprefix>.<dnszone>` |
| `prov-db-cpu-cores` | `1` | the VM's cores |
| `prov-db-memory` | `4G` | the VM's memory (at least 256M) |
| `prov-db-disk-size` | `20G` | the VM's disk, grown from the template's at the creation |
| `onpremise-ssh` | `false` | `true`: replication-manager reaches the guests over SSH |
| `onpremise-ssh-port` | `22` | the guests' SSH port |
| `onpremise-ssh-credential` | `root:` | `user:` with **no password**: the user cloud-init creates in the VM. A secret |
| `onpremise-ssh-private-key` | | replication-manager's private key; empty: the key of the user's home. Its public half is put into each VM |
| `prov-orchestrator-script-timeout` | `600` | seconds one run of `orchestrator-proxmox` may take (the clone, start and address of one VM); a third of it for status and power actions |
| `prov-orchestrator-script-env` | | `KEY=VALUE` pairs added to the executable's environment, never a secret |

In a named orchestrator of type `proxmox`, the block carries `proxmox-api-*`, the `onpremise-ssh*`
keys and `prov-orchestrator-script-timeout` / `-env`; the others are cluster settings. The
cluster settings are also in the GUI (cluster, Configs, Databases, Orchestrator VM, shown when
the orchestrator is `proxmox`).

## What the provisioning does

For each database server without a VM (GUI or API provision of the cluster or of a server), one
VM at a time per cluster:

1. **Checks** (nothing is created if one fails): the template is a template with a cloud-init
   drive; the VNet's zone has an IPAM, DHCP and a DNS, and publishes under
   `prov-orchestrator-cluster`; the server's name **does not resolve yet** (a host that exists
   is never duplicated); `prov-db-host-vmids` is not set under `/etc`.
2. **Clone** of the template (full) into the next free id, named `<server>.<cluster>`, recorded
   in `prov-db-host-vmids` at once.
3. **Tag**, before anything else: `repman` and `repman-<cluster>`, and a description saying it
   was created by replication-manager.
4. **Configuration**: cores, memory, the card on the VNet, `ip=dhcp`, the cloud-init user and
   replication-manager's SSH public key, start at boot (and the first-boot package upgrade if the
   template turned it off); the disk grown to `prov-db-disk-size`.
5. **Start**; the address read from the VNet's IPAM (within 5 minutes). Proxmox publishes the
   name in PowerDNS.
6. replication-manager **waits** for SSH, for `cloud-init status` to be done (an `error` or
   `degraded` cloud-init is a warning, the provisioning goes on) and for the name to resolve to
   the address, all within `prov-db-host-reboot-timeout`.
7. Then the **common provisioning**: the database configured and started over SSH, the
   replication user created on the new servers ("Replication user repl created on 2 of 2
   provisioned servers"), the replication bootstrapped.

Each step is logged in the orchestrator log with the `pvesh` command that reproduces it, never
the token.

A VM whose creation fails half-way **stays**, recorded and tagged: nothing is deleted half-way.
A new provisioning does not finish it (the server has its VM): unprovision the server, then
provision it again. A recorded VM that no longer exists in Proxmox is dropped at the next
provisioning and a new VM created.

## The template built from a cloud image

When `prov-db-host-template` (or `prov-proxy-host-template`) names a VM that does not exist,
the first provisioning builds it, on the template's node, **through the Proxmox API only** (no
shell on the node):

1. Proxmox downloads `prov-db-host-image-url` into a storage of the node with the content type
   **Import** and verifies its SHA-512 against `prov-db-host-image-checksum` before keeping it.
   Turn Import on once, on a directory storage: Datacenter, Storage, `local`, Edit, Content,
   Import. A file that does not match is deleted by Proxmox and **nothing is created**: the
   provisioning stops with "the download of prov-db-host-image-url ... failed, or its SHA-512 is
   not prov-db-host-image-checksum ... checksum mismatch".
2. A VM is created at the template's id, named `repman-template-<vmid>` and tagged
   `repman-template`: its disk imported from the image, on the import storage if it holds disk
   images, otherwise on the storage of disk images with the most free space; a cloud-init drive;
   its card on the VNet; a serial console.
3. It is converted into a template, and the downloaded image is removed.

Every later VM is cloned from it: the image is downloaded once per template. A build interrupted
before the conversion is finished by the next provisioning; a VM of yours at that id is never
touched. **Proxmox VE 8.4 or later** is required (a disk image in an Import storage); on an older
Proxmox the provisioning stops with "cannot build it from an image through its API", and you
make the template by hand (step 4 above). `prov-orchestrator-script-timeout` bounds the download
and the first VM together: raise it on a slow link.

The default image is a dated Debian 12 `genericcloud` build and the SHA-512 Debian publishes for
that exact file, pinned in the release, so every replication-manager of a release builds the
same template. To use another image (a newer Debian, a mirror of yours), set both settings
together; Proxmox must be able to download the URL without credentials.

A plain cloud image has none of the packages the on-premise installation needs. In each new VM,
once it answers on SSH, replication-manager installs what is missing: `wget`; `mariadb-server`
for a database server (its service disabled and the distribution's `my.cnf` removed, as in the
manual recipe); `proxysql` (from ProxySQL's signed apt repository, 2.7 series) for a ProxySQL
proxy. A template that already has them gets nothing installed. The log is
`/var/log/repman-guest-packages.log` in the guest. It needs the Debian mirrors (and ProxySQL's
repository for a ProxySQL proxy) from the VMs.

## VMs for the proxies

Set `prov-proxy-host-template` (it may name the database template) **before adding the
proxies**: a ProxySQL proxy `prx1` of `cluster1` is then named
`prx1.cluster1.svc.db.example.com`, the name Proxmox publishes for its VM. Its provisioning
creates the VM first, exactly as for a database server (the same checks, record, tag and waits;
sized by `prov-proxy-cpu-cores`, `prov-proxy-memory`, `prov-proxy-disk-size`), then installs the
proxy over SSH as the on-premise orchestrator does. Its unprovisioning destroys the VM, only if it
carries `repman-<cluster>`. The proxies' VMs are listed in `prov-db-host-vmids` with the servers'.

```toml
[cluster1]
prov-proxy-host-template = "pve1/9000"   # the same template as the servers
proxysql = true
proxysql-servers = "prx1"                # a short name
prov-proxy-cpu-cores = "1"
prov-proxy-memory = "1G"
prov-proxy-disk-size = "10G"
```

Empty (the default), a proxy keeps today's behaviour: no VM, the host you name is reached over
SSH under that name. HAProxy and the other proxy types do not get a VM yet (the on-premise
installation has no HAProxy bootstrap script).

A provisioning resets ProxySQL to the configuration replication-manager generates, on a created
VM as on your own host (the on-premise bootstrap replaces its data directory); servers, users and
hostgroups are pushed again through the admin interface.

## What the unprovisioning does

After the database's unprovisioning, for each server with a VM in `prov-db-host-vmids`, one at a
time: the VM is read from Proxmox and destroyed **only if it carries `repman-<cluster>`** and is
not a template: a clean shutdown, a power-off if the guest does not stop within two minutes,
then the deletion with its disks. Proxmox releases its address and its DNS records; the entry
leaves `prov-db-host-vmids`. A VM without the tag (one you made and listed) is kept, with its
entry.

A provisioning asked right after an unprovisioning may be refused for the DNS record's TTL
("already resolves to ..."): wait a minute and ask again.

## The VM of a server

In the GUI, on a `proxmox` cluster, each database server's menu has **Host (VM) Status**,
**Reboot Host (VM)**, **Shutdown Host (VM)**, **Start Host (VM)**. A shutdown or reboot is
refused while the database runs (unless the server is in maintenance), and always on the
running master. The shutdown is always clean; a reboot of a stopped VM starts it.

| Method | Path |
|---|---|
| GET | `/api/clusters/{cluster}/servers/{server}/host-status` |
| POST | `/api/clusters/{cluster}/servers/{server}/actions/host-start` |
| POST | `/api/clusters/{cluster}/servers/{server}/actions/host-stop` |
| POST | `/api/clusters/{cluster}/servers/{server}/actions/host-reboot` |

With `prov-db-rolling-upgrade-host = true` the rolling upgrade reboots each VM between the stop
of its database and its upgrade (`prov-db-host-upgrade-script` runs in the guest before).

## Testing it, step by step

1. Prepare the Proxmox side (token, DNS, SDN, template) as above. From replication-manager's
   host, check: `curl -k -H 'Authorization: PVEAPIToken=<token>' https://pve.example:8006/api2/json/version`
   answers, and the VNet's subnet is routed to it.
2. Check that `orchestrator-proxmox` is delivered: it is in `<working directory>/plugins`
   (or the `plugins` directory next to the binary), and the instance has its enterprise licence.
3. Create the orchestrator block and a **2-server** cluster with the settings of the example
   (servers `db1`, `db2` added after the settings). Check that the servers are named
   `db1.<cluster>.<prov-orchestrator-cluster>`, and that the names do **not** resolve yet.
4. Provision the cluster (GUI, cluster menu, Provision; or
   `POST /api/clusters/{cluster}/services/actions/provision`). In the orchestrator log, follow
   the clone, tag, configuration, start and address of each VM, then the waits.
5. Check in Proxmox: two VMs `db1.<cluster>`, `db2.<cluster>`, tags `repman` and
   `repman-<cluster>`, cards on the VNet. In replication-manager: `prov-db-host-vmids` lists
   both; the names resolve.
6. Check the log line **"Replication user repl created on 2 of 2 provisioned servers"**
   (it appears when `replication-credential` is another user than `db-servers-credential`), one
   server master and one replica with its IO and SQL threads running, and no ERR00149 or
   WARN0390 on the cluster.
7. **Host (VM) Status** on each server shows `running`; try **Reboot Host (VM)** on the replica
   in maintenance.
8. Unprovision the cluster (GUI or `POST /api/clusters/{cluster}/services/actions/unprovision`):
   both VMs are shut down and destroyed in Proxmox, their DNS records and addresses released,
   `prov-db-host-vmids` empty, and the other VMs of the node untouched.

Run 4 to 8 a second time on the same cluster (wait a minute after the unprovisioning, for the
removed names to expire).

## States and errors

| What you see | Why | What to do |
|---|---|---|
| `ERR00148` (configuration) | `prov-orchestrator` names neither a block nor a type | fix the name; provisioning is refused until then |
| `ERR00149` on a server | a run of `orchestrator-proxmox` failed (the action, the exit code or the timeout, its last error line, secrets masked) | read the reason, fix, provision again; the next success of the same action closes it |
| Log ERROR "orchestrator-proxmox is a commercial orchestrator, not installed on this replication-manager" | the executable is not delivered | the back office delivers it with the enterprise licence; the provisioning stops, no VM is created |
| Log ERROR "commercial orchestrator orchestrator-proxmox not started" | no valid licence of the instance | check the licence |
| Log WARNING "the VM ... is kept" at the unprovisioning | the executable is missing: the VM and its entry are kept | deliver it, then unprovision again, or delete the VM in Proxmox |
| "is not named ..." | the server was added before the settings | set them, reload the cluster |
| "already resolves to ..." | a host with that name exists, or a removed record is still cached | use another name, or wait the TTL |
| "is not a template" / "has no cloud-init drive" | the template | `qm template <vmid>` / `qm set <vmid> --scsi1 <storage>:cloudinit` |
| "gives no address" / "publishes no name" / "publishes its VMs under ..." | the SDN zone, its DHCP, DNS, or `prov-orchestrator-cluster` | fix the zone or the setting |
| "no address in the IPAM ... within 5m" / a start failure | DHCP, or no free address left in the subnet | check dnsmasq of the zone (see the SDN traps above) |
| "the guest does not answer ... / is not ready within ..." | SSH or cloud-init slower than `prov-db-host-reboot-timeout` | raise it; the VM stays recorded: unprovision, provision again |
| `WARN0390` on a server | the replication user could not be created | the reason is in the state |
| `WARN0350`, `WARN0351` | the rolling upgrade's host step is on without effect | see the rolling upgrade |

## Limits

- Tested on one Proxmox VE 8.4 node; several nodes need your own routes to the Simple zone's
  subnet, and the VMs are cloned on the template's node.
- One VM is created or destroyed at a time per cluster.
- One disk per VM (the template's, grown): no separate data volume, no live grow.
- A recorded VM must stay on its node: migrated, it would look gone and get a second VM.
- Database servers and ProxySQL proxies; no HAProxy VM yet, no apps.

## Turning it off

Empty `prov-db-host-template` (and `prov-proxy-host-template`): no VM is created any more. The VMs already created stay, with
their entries and their host actions. `prov-orchestrator = "onpremise"` keeps the services as
they are, without the host actions.
