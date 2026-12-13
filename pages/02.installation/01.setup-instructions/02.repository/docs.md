---
title: Install from Repository
taxonomy:
    category: docs
---

## 2.1.4.1 Install from Repository

Signal18 provides signed package repositories for Debian/Ubuntu and CentOS/RHEL. Package installations deploy binaries, configuration templates, and static assets to standard system paths.

> **Upgrading from 2.x?** Version 3.x introduced configuration file location changes and parameter renames. See the [Migration Guide](/installation/migration) before upgrading.

---

### Which version: 4.0 or 3.1

The repository has one component per release line. Pick it once, in the commands below:

| Line | Component | Latest | For |
|---|---|---|---|
| **4.0** | `4.0` | 4.0.3 | New installations: plugins (CDC destinations, archives, snapshots), every feature of this documentation marked 4.0 |
| **3.1** | `3.1` | 3.1.55 | Existing 3.1 installations that stay on the 3.1 line (bug fixes only) |

Both lines register with Cloud18 the same way and receive their own plugin set.

---

## 2.1.4.2 CentOS / RHEL

### 2.1.4.2.1 Configure the repository

```bash
cat > /etc/yum.repos.d/signal18.repo <<'EOF'
[signal18]
name=Signal18 repositories
baseurl=http://repo.signal18.io/centos/${releasever}/${basearch}/4.0/
gpgcheck=0
enabled=1
EOF
```

Use `3.1` instead of `4.0` in `baseurl` to stay on the 3.1 line.

### 2.1.4.2.2 Install

```bash
yum install replication-manager-osc
```

Replace `replication-manager-osc` with your chosen flavor (`replication-manager-pro`, `replication-manager-arb`).

### 2.1.4.2.3 Upgrading from 2.x (epoch conflict)

If you encounter this error when upgrading from 2.x:

```
file /usr/bin/replication-manager-cli from install of replication-manager-client-3.1.xx-1.x86_64
conflicts with file from package replication-manager-pro-1730721861:2.3.53-1.x86_64
```

This is caused by an epoch removed in 3.x packages. Resolve it as follows:

1. Stop the replication-manager service
2. Back up `/var/lib/replication-manager/` and `/etc/replication-manager/`
3. Remove all existing replication-manager packages:
   ```bash
   yum remove replication-manager-pro replication-manager-osc replication-manager-client
   ```
4. Clear cached repository metadata:
   ```bash
   dnf clean metadata --disablerepo="*" --enablerepo=signal18
   ```
5. Install the 3.x package
6. Review and restore your configuration

---

## 2.1.4.3 Debian / Ubuntu

### 2.1.4.3.1 Configure the repository and install

```bash
# Release line: 4.0 (new installations) or 3.1
version="4.0"

# Tools to import the key (absent from a minimal Debian 12 / Ubuntu install)
apt-get update
apt-get install -y gnupg dirmngr lsb-release

# Import GPG signing key
gpg --recv-keys --keyserver keyserver.ubuntu.com FAE20E50
gpg --export FAE20E50 > /etc/apt/trusted.gpg.d/signal18.gpg

# Add repository
echo "deb [signed-by=/etc/apt/trusted.gpg.d/signal18.gpg] http://repo.signal18.io/deb $(lsb_release -sc) $version" \
  > /etc/apt/sources.list.d/signal18.list

# Install
apt-get update
apt-get install replication-manager-osc
```

Replace `replication-manager-osc` with your chosen flavor (`replication-manager-pro`, `replication-manager-arb`).

---

## 2.1.4.4 Post-Installation

After package installation:

- Configuration template: `/etc/replication-manager/config.toml`
- Cluster configuration directory: `/etc/replication-manager/cluster.d/`
- Static assets: `/usr/share/replication-manager/`
- Data directory: `/var/lib/replication-manager/`
- Log file: `/var/log/replication-manager.log`

Enable and start the service:

```bash
systemctl enable --now replication-manager
```

The package ships `/etc/replication-manager/config.toml` with no cluster, and a sample cluster file
`cluster.d/cluster1.toml.sample`. **Before the first start, declare your first cluster**: copy the sample to
`cluster.d/cluster1.toml` and set your database hosts and credentials in it (see
[First Config](/installation/first-config)). Started with no cluster at all, 4.0.3 and 3.1.55 stop with
*No clusters discovered*.

Change the default `admin` password before you open the GUI to anyone ([First Login](/installation/first-login)),
then set up your first cluster ([First Config](/installation/first-config)).
