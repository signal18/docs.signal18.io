---
title: Registration & SSO
taxonomy:
    category: docs
---

## 2.5.1 Overview

The goal of Cloud18 registration in replication-manager is to connect your open source instance to free additional community resources, additional commercial services like support — turning a standalone monitoring tool into a fully supported on-premise solution — and cloud infrastructures for deploying database applications as a service.

> **Definition — Cloud18:** the commercial infrastructure and services that extend the open source replication-manager. It has two dimensions:
>
> 1. **Signal18 commercial infrastructure** — a set of hosted services that enrich the open source replication-manager experience with additional features and support
> 2. **DBaaS marketplace** — a marketplace delivered by Signal18 and partner infrastructures where complex database applications can be consumed as a service via replication-manager, deployed on Docker or Podman containers and in some cases on virtual machines

Registering your replication-manager instance with Cloud18 just links your instance under a free plan to a Signal18 identity found at [gitlab.signal18.io](https://gitlab.signal18.io), and brings:

- **Config backup and restore** — all replication-manager configurations versioned in a private GitLab repository, recoverable on any new instance in one command
- **Community security alert plugins and score** — security auditing, CIS Benchmark checks, and scoring plugins kept up to date automatically
- **Community workload alert plugins and tags** — workload anomaly detection, performance monitoring, and configuration tag plugins
- **Community resource documentation and blogs** — access to community knowledge base, documentation, and blog content
- **Cluster role sharing** — grant scoped access to any cluster to other registered SSO users without sharing credentials
- **Direct chat** — real-time messaging with the Signal18 team and partners via the replication-manager GUI or Mattermost clients
- **Arbitration for monitoring HA** — external arbitrator service for automatic split-brain resolution between active/standby replication-manager pairs
- **Enterprise advisory plugin updates** — automatic daily refreshes of security CVE, replication bug, workload regression, and compliance advisory databases without waiting for a new release
- **Alert forwarding** — cluster ALERT/ALERTOK notifications forwarded to the Signal18 operations team
- **Bug fixes and feature requests** — direct engineering support for issues and feature development
- **Developer sponsorship** — fund development of specific features or integrations
- **Professional service remote engagement** — remote DBA consulting, troubleshooting sessions, and on-site services
- **Marketplace namespace** — consume clusters provided by other participants or publish your own
- **Marketplace credit** — free credit to get started on the cloud
- **Marketplace provider** — expose your replication-manager infrastructure for sale

See [Subscription Plans](#2-5-6-subscription-plans) for the full plan comparison.

---

## Quick start — what to do

Pick your situation:

**Your replication-manager has internet access** → register from its GUI:
**Global Settings → Register**, fill email / password / domain / sub-domain /
zone, click the link in the confirmation email, done (details in 2.5.7).

**Your production is air-gapped (PCI DSS)** → your licences come with your
support contract, one per seat, nothing to declare:

1. Your packages are in your GitLab project **`<company>/licences`** (one
   `<company>.<YYYYMM>.<seat>.tar.gz` per seat); your member page, **Resources → Licences**
   (`https://www.signal18.io/members#resources`), links each one.
2. Each seat has its licence, bound to its URI `company.YYYYMM.seat` (for
   example `acme.202612.1`): on the instance that uses it set
   `cloud18-domain = "acme"`, `cloud18-sub-domain = "202612"`,
   `cloud18-sub-domain-zone = "1"`.
3. Load the package with `replication-manager license-pull <file>`, or in
   **Setup → Cloud18 → Support Plugins Package** (see **2.5.12** below).

Made a typo? **Unregister** the instance in the list and register it again.

**You script your onboarding** → call the API directly (2.5.3).

---

## 2.5.2 Concepts — Domain, Subdomain, Zone

Every registered instance is identified by three slugs that together form a unique identifier to your replication-manager running instance:

| Field | Role | Example |
|---|---|---|
| `domain` | Organisation or company namespace — maps to a **GitLab group** | `mycompany` |
| `subdomain` | Datacenter or environment label | `ovh` |
| `zone` | Cluster zone identifier | `fr-1` |

The three fields are combined as `domain.subdomain.zone` (the **URI**) when calling the API.

Inside GitLab the following objects are created:

| Object | Path |
|---|---|
| GitLab group | `gitlab.signal18.io/mycompany/` |
| Main config repository | `gitlab.signal18.io/mycompany/mycompany-ovh-fr-1.git` |
| Peer distribution repository | `gitlab.signal18.io/mycompany/mycompany-ovh-fr-1-pull.git` |

`subdomain.zone` must be unique within the same `domain`. `domain.subdomain.zone` is globally unique across all registered instances.

---

## 2.5.3 Registering via the API

Registration is a **two-step** process. The admin user calls both endpoints in sequence.

### Step 1 — Create the GitLab account

```bash
# Obtain an admin token first
TOKEN=$(curl -s -X POST https://repman-host:10005/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"repman"}' | jq -r .token)

# Step 1: create the GitLab account — GitLab sends a confirmation email
curl -X POST https://repman-host:10005/api/register \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "email":    "admin@mycompany.com",
    "password": "gitlab_password",
    "uri":      "mycompany.ovh.fr-1"
  }'
```

This creates a GitLab account at [gitlab.signal18.io](https://gitlab.signal18.io) and triggers GitLab's own email confirmation. **No external mailer is needed** — GitLab handles all email delivery through its built-in SMTP.

**Step 1 request fields:**

| Field | Required | Description |
|---|---|---|
| `email` | Yes | Email address — used as the GitLab username |
| `password` | Yes | Password for the new GitLab account (min 8 chars) |
| `uri` | Yes | `domain.subdomain.zone` — all lowercase, alphanumeric and hyphens |

**Step 1 responses:**

| HTTP | Meaning |
|---|---|
| `202 Accepted` | GitLab account created — confirmation email sent by GitLab |
| `400 Bad Request` | Invalid input (missing field, bad URI format, weak password) |
| `401 Unauthorized` | No valid JWT provided |
| `403 Forbidden` | Authenticated user is not `admin` |
| `409 Conflict` | Email already confirmed or zone already registered |
| `502 Bad Gateway` | CRM API unreachable |

### Step 2 — Confirm email and complete registration

Click the confirmation link in the GitLab email, then call:

```bash
# Step 2: confirm email and create group + projects
curl -X POST https://repman-host:10005/api/register/confirm \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "email":    "admin@mycompany.com",
    "password": "gitlab_password",
    "uri":      "mycompany.ovh.fr-1"
  }'
```

The CRM verifies that the GitLab account is confirmed (`confirmed_at` is set), then creates the domain group and both Git projects. On success, replication-manager automatically runs the connect flow — no restart required.

**Step 2 responses:**

| HTTP | Meaning |
|---|---|
| `201 Created` | Registration complete — Cloud18 connect flow ran successfully |
| `201 Created` + `connect_error` field | Projects created but connect failed — see [2.5.4](#2-5-4-what-happens-on-success) |
| `400 Bad Request` | Email not yet confirmed — click the GitLab confirmation link first |
| `401 Unauthorized` | No valid JWT provided |
| `403 Forbidden` | Authenticated user is not `admin` |
| `404 Not Found` | GitLab account not found — complete step 1 first |
| `409 Conflict` | Zone already registered |
| `502 Bad Gateway` | CRM API unreachable |

---

## 2.5.4 What Happens on Success

When the CRM API returns `201` on the confirm step, replication-manager automatically runs the **connect flow** without requiring a restart:

1. Sets `cloud18-domain`, `cloud18-sub-domain`, `cloud18-sub-domain-zone` from the URI
2. Stores the GitLab credentials (`cloud18-gitlab-user`, `cloud18-gitlab-password`)
3. Authenticates to `gitlab.signal18.io` with basic auth and obtains an OAuth token
4. Creates a **personal access token** named `domain-subdomain-zone` in GitLab
5. Idempotently creates the main and pull Git projects under the domain group
6. Sets `git-url` and `git-url-pull` in the running configuration
7. Clones the config repository into the working directory (if `monitoring-restore-config-on-start` is set)

After this, replication-manager continuously pushes configuration changes to GitLab on every tick — no restart required.

If step 3–7 fail (e.g. GitLab is temporarily unreachable), the response still returns `201` but includes a `connect_error` field. In that case trigger connect manually by setting `cloud18=true` in global settings once GitLab is reachable.

---

## 2.5.5 Registering via the CLI

The `replication-manager-cli register` command drives the same two-step flow from the terminal. It prompts for the GitLab password interactively (hidden input) so the password never appears in shell history.

### Default mode — register and wait

```bash
replication-manager-cli register \
  --host  repman-host \
  --port  10005 \
  --user  admin \
  --email admin@mycompany.com \
  --uri   mycompany.ovh.fr-1
```

```
GitLab password for admin@mycompany.com: ••••••••
GitLab account requested for admin@mycompany.com.
A confirmation email will be sent by GitLab. Please click the link to confirm.
Waiting for confirmation (up to 5 minutes) …
Registration complete. Cloud18 is now active for mycompany.ovh.fr-1.
```

The CLI polls `GET /api/register/status` every 10 seconds for up to 5 minutes while you click the GitLab confirmation link. Once confirmed it exits with a success message.

### Manual confirm mode

If the background poller already ran (or you want explicit control), pass `--confirm` after clicking the link:

```bash
replication-manager-cli register \
  --host  repman-host \
  --port  10005 \
  --user  admin \
  --email admin@mycompany.com \
  --uri   mycompany.ovh.fr-1 \
  --confirm
```

This calls `POST /api/register/confirm` once and exits immediately with the result.

### Flags

| Flag | Required | Description |
|---|---|---|
| `--email` | Yes | Email address for the GitLab account |
| `--uri` | Yes | Registration URI in `domain.subdomain.zone` format |
| `--confirm` | No | Skip polling — call confirm endpoint directly (use after clicking the email link) |
| `--host` | Yes | replication-manager server hostname or IP |
| `--port` | No | API port (default `10005`) |
| `--user` | No | API user (default `admin`) |

---

<a name="2-5-6-subscription-plans"></a>

## 2.5.6 Subscription Plans

Every registered instance starts on the **Free** plan. Plans are per URI — a user with several repman instances can put each on a different tier.

| Plan | Value | Description |
|---|---|---|
| Free | `free` | Default — community plugins (security, workload advisor), config backup & restore, cluster role sharing, marketplace access, direct chat |
| Support | `support` | All Free features plus arbitration for monitoring HA, automatic enterprise advisory updates, alert forwarding, bug fixes, developer sponsorship, feature requests |
| Support + Services | `support-services` | All Support features plus 12 days per year of DBA professional services and remote engagement |
| Partner | `partner` | All Support features plus marketplace provider — publish clusters for sale |

### What each plan unlocks

| Feature | Free | Support | Support + Services | Partner |
|---|:---:|:---:|:---:|:---:|
| Community security alert plugins and score | x | x | x | x |
| Community workload alert plugins and tags | x | x | x | x |
| Community resource documentation and blogs | x | x | x | x |
| Configuration backup and restore via GitLab | x | x | x | x |
| Cluster role sharing with external SSO users | x | x | x | x |
| Marketplace namespace (consumer) | x | x | x | x |
| Marketplace free credit | x | x | x | x |
| Direct chat with Signal18 team and partners | x | x | x | x |
| Enterprise advisory plugins (embedded defaults) | x | x | x | x |
| Automatic enterprise advisory plugin updates (daily) | | x | x | x |
| Arbitration for monitoring HA (split-brain resolution) | | x | x | x |
| Alert forwarding to Signal18 operations team | | x | x | x |
| Bug fixes and feature requests | | x | x | x |
| Developer sponsorship | | x | x | x |
| 12 days/year DBA professional services | | | x | x |
| Professional service remote engagement | | | x | x |
| Marketplace provider (publish clusters for sale) | | | | x |
| Per-database and per-application unit pricing | | | | x |
| Infrastructure description via Google Spreadsheet | | | | x |
| CRM invoicing for marketplace customers | | | | x |
| Partner-level collaboration and SLA coordination | | | | x |

### Your licence: what you receive and how long it lasts

These rules apply strictly from **replication-manager 3.1.55 and 4.0.3**. On an earlier version, ask us at **sales@signal18.io** before relying on them.

When you choose a plan, your instance asks for it; Signal18 confirms it against your contract and answers in your
instance's pull repository. Then:

| Your situation | What you receive | New plugins and updates |
|---|---|---|
| Registered, no contract yet | A **test licence**: the paid plugins work while it runs | 1 month, renewed while your instance is registered |
| Support or Support + Services contract | Your **licence**, with the paid plugins | Delivered until the end of your contract. **What you received is yours for life** on your plugin protocol version. |
| Partner | Your **licence**, with the paid plugins | Delivered until the end of your partner subscription. **What you received is yours for life** on your plugin protocol version. |

What happens when a contract ends:

- **30 days before:** a warning in your dashboard, so you can renew in time.
- **A paid licence that ends cuts one single thing: you no longer receive new plugins and updates.** Everything you
  already have keeps working: the plugins delivered to you, arbitration, monitoring and failover. What you paid for is
  yours for life on your plugin protocol version; nothing is ever removed from your instance.
- **A test licence that ends** (never paid): its paid plugins are no longer used. Nothing is deleted; they work again
  as soon as a licence covers them.
- **Upgrading replication-manager** to a version that changes the plugin protocol needs plugins built for that
  protocol: those are new plugins, delivered with a current contract. An upgrade that keeps the protocol keeps
  your plugins working.
- **Renewing** restores updates at once, with no restart.

**If your instance does not behave like this** (a plugin refused, a licence not shown, a plan not confirmed, a
feature stopping), please contact us at **sales@signal18.io**: it is on us to fix, not on you.

Plans can be changed at any time from **Global Settings → Register → Marketplace** in the GUI, or via the API:

```bash
TOKEN=$(curl -s -X POST https://repman-host:10005/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"repman"}' | jq -r .token)

# Get the current plan for your instance
curl -s "https://repman-host:10005/api/register/subscription?uri=mycompany.ovh.fr-1" \
  -H "Authorization: Bearer $TOKEN"

# Change to the Support plan
curl -s -X POST https://repman-host:10005/api/register/subscription \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"uri":"mycompany.ovh.fr-1","plan":"support"}'
```

---

## 2.5.7 Registering via the GUI

Open **Global Settings → Register** in the replication-manager dashboard. Click **Register** to open the two-step wizard:

1. **Step 1** — fill in email, GitLab password, domain, subdomain, and zone, then click **Send Confirmation Email**. GitLab sends a confirmation link to the provided address.
2. **Step 2** — click the link in the GitLab email to confirm your account, then return to the dashboard and click **Complete Registration**. The server verifies the confirmation and creates the group and projects automatically.

The Register button is disabled while Cloud18 is already connected. Disconnect first to re-register.

### The former web console

The standalone page `/register-instance` on the CRM is no longer used: an
air-gapped client's licences are in its GitLab project `<company>/licences`, linked from its member
page, **Resources → Licences**.

---

## 2.5.8 Starting Fresh from GitLab (Restore)

To bootstrap a new replication-manager host from an existing GitLab config repository:

```toml
# config.toml
cloud18                          = true
cloud18-domain                   = "mycompany"
cloud18-sub-domain               = "ovh"
cloud18-sub-domain-zone          = "fr-1"
cloud18-gitlab-user              = "admin@mycompany.com"
cloud18-gitlab-password          = "gitlab_password"
monitoring-restore-config-on-start = true
```

Or as command-line flags:

```bash
replication-manager monitor \
  --cloud18 \
  --monitoring-restore-config-on-start \
  --cloud18-domain          mycompany \
  --cloud18-sub-domain      ovh \
  --cloud18-sub-domain-zone fr-1 \
  --cloud18-gitlab-user     admin@mycompany.com \
  --cloud18-gitlab-password gitlab_password
```

When `monitoring-restore-config-on-start` is set, replication-manager:

1. Authenticates to `gitlab.signal18.io` and obtains a personal access token
2. Clones `gitlab.signal18.io/mycompany/mycompany-ovh-fr-1.git` into the working directory — replacing any existing local config
3. Clones the pull mirror `mycompany-ovh-fr-1-pull.git` into `<working-dir>/.pull`
4. Clears the flag so the restore does not repeat on the next restart
5. Reads `cloud18.toml` and reconstructs all cluster definitions

---

## 2.5.9 Configuration Reference

| Parameter | Default | Scope | Description |
|---|---|---|---|
| `cloud18` | `false` | server | Enable GitLab config sync and SSO integration |
| `cloud18-domain` | `""` | server | Organisation namespace (maps to GitLab group) |
| `cloud18-sub-domain` | `""` | server | Datacenter or environment label |
| `cloud18-sub-domain-zone` | `""` | server | Geo-zone identifier |
| `cloud18-gitlab-user` | `""` | server | GitLab username or email used to authenticate |
| `cloud18-gitlab-password` | `""` | server | GitLab password (stored AES-encrypted) |
| `cloud18-crm-api-url` | `https://api.crm.ovh-fr-2.signal18.cloud18.io` | server | CRM API base URL called by `POST /api/register` |
| `monitoring-restore-config-on-start` | `false` | server | Clone config from GitLab on startup and wipe local working directory |
| `cloud18-self-service-clusters` | `false` | server | Let Cloud18 users create clusters on this infrastructure without the subscription chain (see below) |
| `cloud18-self-service-max-clusters-per-user` | `3` | server | Clusters one Cloud18 identity may sponsor here through self-service |
| `cloud18-self-service-cache-seconds` | `10` | server | Seconds the self-service status (pool, templates, enabled-script verdict) is served from a snapshot: one computation per interval whatever the request rate on `GET /api/cloud18/self-service`, `0` computes at every request |
| `cloud18-self-service-clusters-enabled-script` | `""` | server | Your own gate on every self-service creation: a non-zero exit refuses it, its first output line is the reason (see below) |
| `cloud18-self-service-clusters-can-borrow` | `false` | server | Let a self-service cluster be created on borrowed capacity when the plan pot cannot guarantee its units |
| `cloud18-self-service-clusters-can-consume-for-sale` | `true` | server | Count the plans your clusters for sale hold above their floors as room (see below): at a self-service creation, in the Cloud18 quote, and in the resource ledger's plan and borrow gates (plan increase, application add, child or staging cluster, borrow; see [Dynamic resources](/provisioning/dynamic-resources)); off, only the free pool counts |

### Self-service clusters

A marketplace provider (OpenSVC or Kubernetes orchestrator) can let Cloud18 users create a
cluster on its infrastructure **directly**, from their own **replication-manager** or from an
AI assistant ([MCP](/usage/mcp)), without the subscription and email-acceptance chain. Enable
it in *Settings → Cloud → Self-Service Clusters* or with `cloud18-self-service-clusters = true`.

- The cluster starts on the infrastructure's default unit plan (`prov-db-dbu`,
  `prov-service-plan-apu`, `prov-service-plan-bku`); no service plan is chosen.
- The creator becomes the **sponsor** of the cluster: enough grants to populate, provision,
  use and drop it, nothing on other clusters.
- A single identity may sponsor at most `cloud18-self-service-max-clusters-per-user` clusters
  (3 by default), so nobody can flood your listing; dropping a cluster frees a slot.
- The resource manager must have room: a new cluster reserves the default plan of a master
  and a replica (2 × `prov-db-dbu`) and `prov-service-plan-apu`, and is refused when the
  infrastructure pool (capacity × `resource-manager-infra-quota-pct` minus the plans already
  sold) cannot hold it. Declare the capacity with `resource-manager-infra-cpu-cores` and
  `resource-manager-infra-memory-mb` when your agents do not report it; an unknown capacity
  does not gate.
- **A self-service client comes before a cluster for sale** (3.1.45): a cluster you share
  for sale (`cloud18-shared`) keeps only its floor in the pool, the plan it would hold with
  every plan lowered as far as the plan rules allow: 1 DBU per database node, 1 APU per proxy
  and per running app instance (a failover app 1, a load-balanced app 1 per node it runs on,
  a stateful app none), a plan you locked (immutable) whole, and its BKU plan whole. Its plan
  above the floor does not block a self-service creation, so the offer stays on sale with a
  lower plan without losing a proxy or an app. The status shows that part apart
  (`forSaleDbu`, `forSaleApu`) and a refusal gives the free and releasable figures. The
  Cloud18 quote counts the same room, so a partner is never shown full when a creation would
  pass. Set `cloud18-self-service-clusters-can-consume-for-sale = false` to keep your clusters
  for sale out of it: only the free pool counts then. Over-commit is not involved: it is
  measured on the resources the services use, not on plans.
- **Borrowed capacity**: with `cloud18-self-service-clusters-can-borrow`, a pool that cannot
  guarantee the units asks the over-commit pot instead (capacity minus every plan minus what
  is already borrowed). The cluster is then created **without guarantee**, the self-service
  status says `borrowed` with the figures, and the ledger shows the plan pot further overdrawn.
- **Your own gate**: `cloud18-self-service-clusters-enabled-script` runs before every
  creation, after the switch and the orchestrator check and before the per-user limit and the
  pool. It receives the identity and the orchestrator as arguments and the pool figures in
  the environment (`REPMAN_IDENTITY`, `REPMAN_ORCHESTRATOR`, `REPMAN_SPONSORED_CLUSTERS`,
  `REPMAN_NEEDED_DBU`, `REPMAN_NEEDED_APU`, `REPMAN_FREE_DBU`, `REPMAN_FREE_APU`,
  `REPMAN_FOR_SALE_DBU`, `REPMAN_FOR_SALE_APU`, `REPMAN_BORROW_DBU`, `REPMAN_BORROW_APU`). A non-zero exit refuses the creation and the
  first line it prints is the reason shown to the user; a script that does not answer within
  30 s refuses too. It can only refuse more than the switch, never open what the switch closes.
- **Born dynamic**: on OpenSVC and Kubernetes a self-service cluster starts with
  `prov-db-apply-dynamic-config` and `prov-db-dynamic-resource` on, so its configuration is
  applied live and its resources follow the load from day one (see
  [Dynamic resources](/provisioning/dynamic-resources)). On OpenSVC the docker run-args cap
  is dropped so the PG slice governs; on Kubernetes the requests/limits pair is declared so
  the in-place Pod resize applies.
- You are informed, nothing to accept: a mail to `mail-to` when SMTP is configured, an entry
  `cloud18_self_service_cluster` in the security log, and a warning in the cluster log.
- `GET /api/cloud18/self-service` tells a caller whether they may create a cluster here and
  how many they already sponsor.
- **What a cluster costs**: the resource manager keeps a month statement per cluster, the
  integral over every monitoring period since the first of the month of each unit family's
  rate, unit price × (plan + over-commit at the over-commit percentage − under-commit at the
  under-commit percentage), for the database plan (DBU), the stateful applications (DBU), the
  applications and proxies (APU), the local backups (BKU) and the archives (BAU). Read it with
  `GET /api/clusters/{clusterName}/price`, for the whole infrastructure with
  `GET /api/global/price` (running month) or `/api/global/price/YYYY-MM` (a closed month),
  on the Resource Manager page, or from the assistant with `get-cloud18-cluster-price`. The
  statement of each month is kept as a file in the working directory, `billing/billing-YYYY-MM.json`,
  closed as final at the month change: that file is what invoicing is built from. Each row
  carries the partner and the sponsor identities, so a cluster dropped mid-month keeps its days.

---

## 2.5.10 GitLab Object Mapping

| replication-manager concept | GitLab object |
|---|---|
| Organisation (`domain`) | GitLab group `gitlab.signal18.io/<domain>/` |
| Instance slot (`subdomain-zone`) | GitLab project `<domain>-<subdomain>-<zone>` under the group |
| Peer distribution | GitLab project `<domain>-<subdomain>-<zone>-pull` under the group |
| Config history | Commits in the main project repository |
| Team access | GitLab group and project membership with role assignments |

---

## 2.5.11 Secret Storage

All secrets (passwords, encryption keys) are **AES-encrypted** at the replication-manager host before being written to GitLab. The encryption key is generated locally and never leaves the host.

```
replication-manager host
    └─ AES encryption key  (local only — never synced)
           │
           ▼
     encrypted value  →  GitLab repository  (ciphertext only)
```

See [Security — Configuration Guide](/security/configuration-guide) for key generation and rotation.

---

## 2.5.12 Air-Gapped / PCI DSS — Offline Licence

**Air-gapped** means the replication-manager instance runs with **no outbound
network**, on purpose. It is a legitimate and common security choice — typically a
PCI DSS cardholder-data environment, where **PCI DSS v4.0 Requirement 1** restricts
all traffic into and out of the zone (req. 1.3.1/1.3.2), or any comparably isolated
network. The balance for staying offline is that the instance reaches none of the
Cloud18 infrastructure at runtime, so:

- you lose the **plugins Cloud18 delivers continuously** — the community and
  enterprise security/workload advisories and the CVE and compliance refreshes an
  online instance picks up automatically; and
- you lose the **live proof of your entitlement**, the signed licence that unlocks
  the advanced features — **cluster arbitration** today, and what comes next (for
  example the enterprise disk driver).

Air-gapped delivery gives both back as **signed files** you carry in by hand: you
prepare everything from a connected work network, and Signal18 builds and signs the
plugins **and** your licence against your support contract, for you to deposit into
the isolated zone. Because the licence is bound to that contract, the set-up starts
by linking you to Cloud18 and checking it:

```
  You — on a connected work network          Signal18 — Cloud18
  ─────────────────────────────────          ───────────────────
  1  Sign up on signal18.io  ──────────────▶  Cloud18 account
  2  Open the Cloud18 section,
     declare your instance    ────────────▶  identity  domain.subdomain.zone
     (domain / sub-domain / zone)                    │
                                                      ▼
                                            3  Back office prepares the technical
                                               delivery: builds + signs the
                                               plugins and your licence plugin
                                               for your version
                                                      │
                                                      ▼
                                            4  Checks your support contract in the
                                               ERP — the plan and its end date set
                                               the licence
                                                      │
  5  Collect the signed files  ◀───────────────────── delivery ready
     (plugins + licence)
     │
     ▼
  6  Deposit into the air-gapped zone, start, verify
```

The licence itself is a **signed plugin** (`plugin-licence`): replication-manager
verifies it locally against the plugin-signing public key already embedded for
plugin verification, with no network. It:

- is bound to **one instance identity** (`domain.subdomain.zone`) — it does not
  apply to any other instance;
- carries the **expiry of your support contract**: a warning is raised as it nears,
  a **two-month renewal grace** keeps full function just after the end date, and
  only once that grace elapses is the advanced feature set held back — **monitoring
  is never cut**;
- never blocks monitoring: without a valid licence the instance simply runs the
  community (`free`) feature set.

> Releases older than the licence plugin read the previous signed **file**
> (`license.json` + `license.sig`, via `cloud18-license-file`); it is delivered
> alongside the plugin for them, so an older instance keeps working until you
> upgrade to the plugin.

### Requirements

- For the **licence plugin**: **replication-manager v3.1.48 or newer**.
- For the legacy **licence file** (`license.json`): v3.1.41 or newer — delivered
  alongside the plugin so an instance still on an older release keeps working.
- The on-premise package must include the plugin binaries and the embedded
  plugin-signing public key (standard in the packages).

### Procedure

1. **Declare each instance from your work network** using the
   [Web Console](#registering-via-the-web-console-no-replication-manager-needed)
   (one sub-domain per instance). Your domain must match your registered client
   name at Signal18 — licences are only issued for known clients **under a support
   contract** (the back office reads its plan and end date from the ERP).
2. **Collect the delivery**: shortly after registration, Signal18 drops into the
   instance's `-pull` GitLab project the `plugins/` binaries for your
   version/platform — **including the signed `plugin-licence`** (and its `.sig`),
   and, for older releases, the `license.json` + `license.sig`. Clone the `-pull`
   project from your work network.
3. **Deposit into the production zone** through your standard change-management
   procedure (everything is Ed25519-signed and re-verified locally).
4. **Configure the instance**:

```toml
cloud18-domain          = "yourcompany"
cloud18-sub-domain      = "prod1"        # identical to the declaration
cloud18-sub-domain-zone = "fr-1"
```

   Place the `plugins/` directory — with `plugin-licence` **and** its `.sig` — in
   the instance plugin location. The licence loads and is verified like any other
   plugin; there is **no extra setting** for it.
   *Older releases, before the plugin:* also copy `license.json` and `license.sig`
   into the same directory and set
   `cloud18-license-file = "/etc/replication-manager/license.json"`
   (replication-manager finds the detached `.sig` next to it).
5. **Start and verify**: arbitration and the enterprise plugins are available, and
   no licence warning is raised. A warning means the declared identity does not
   match the signed one, or the support contract has lapsed past its two-month
   renewal grace.

No outbound network is ever required in production.
