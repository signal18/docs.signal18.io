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

Registering your replication-manager instance with Cloud18 links it to your Cloud18 account (the one you use to sign in on [signal18.io](https://www.signal18.io)), on the free plan to start with. What each plan gives you is just below.

---

<a id="2-5-7-subscription-plans"></a><a id="2-5-6-subscription-plans"></a>

## What you get: plans, plugins and licence

Every registered instance starts on the **Free** plan. Plans are per URI — a user with several repman instances can put each on a different tier.

| Plan | Value | Description |
|---|---|---|
| Free | `free` | Default — community plugins (security, workload advisor), config backup & restore, cluster role sharing, marketplace access, direct chat |
| Support | `support` | All Free features plus arbitration for monitoring HA, automatic enterprise advisory updates, alert forwarding, bug fixes, developer sponsorship, feature requests |
| Support + Services | `support-services` | All Support features plus a pack of DBA professional service days (the number of days is set by the pack you buy), delivered remotely |
| Partner | `partner` | All Support features plus marketplace provider — publish clusters for sale |

### What each plan unlocks

**To adjust your plan** (Cloud18 subscription, support subscription and its quote, your contract and invoices): your member page, [www.signal18.io/members](https://www.signal18.io/members), tab **Your Account**.

🟦 replication-manager 3.1 and later · 🟧 replication-manager 4.0 and later (plugins)

Row colours: <span style="background-color:#e6f4ea;padding:0 6px">community, every plan</span> <span style="background-color:#e8f0fe;padding:0 6px">from Support</span> <span style="background-color:#fef7e0;padding:0 6px">Support + Services</span> <span style="background-color:#fce8e6;padding:0 6px">Partner only</span>

<table>
<thead><tr><th>Feature</th><th style="text-align:center">Free</th><th style="text-align:center">Support</th><th style="text-align:center">Support + Services</th><th style="text-align:center">Partner</th></tr></thead>
<tbody>
<tr style="background-color:#e6f4ea"><td>🟦 Community security alert plugins and score</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟦 Community workload alert plugins and tags</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟦 Community resource documentation and blogs</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟦 Configuration backup and restore via GitLab</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟦 Cluster role sharing with external SSO users</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟦 Marketplace namespace (consumer)</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟦 Marketplace free credit</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟦 Direct chat with Signal18 team and partners</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟦 Enterprise advisory plugins (embedded defaults)</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟦 Secret store plugins (KV): versioned local secret store, HashiCorp Vault / OpenBao (KV v2, database engine for generated passwords)</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟦 Automatic enterprise advisory plugin updates (daily)</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟦 Arbitration for monitoring HA (split-brain resolution)</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟦 Alert forwarding to Signal18 operations team</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟦 Bug fixes and feature requests</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟦 Developer sponsorship</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#fef7e0"><td>🟦 DBA professional services, sold as packs of days</td><td style="text-align:center"></td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#fef7e0"><td>🟦 Professional service remote engagement</td><td style="text-align:center"></td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#fce8e6"><td>🟦 Marketplace provider (publish clusters for sale)</td><td style="text-align:center"></td><td style="text-align:center"></td><td style="text-align:center"></td><td style="text-align:center">x</td></tr>
<tr style="background-color:#fce8e6"><td>🟦 Per-database and per-application unit pricing</td><td style="text-align:center"></td><td style="text-align:center"></td><td style="text-align:center"></td><td style="text-align:center">x</td></tr>
<tr style="background-color:#fce8e6"><td>🟦 Infrastructure description via Google Spreadsheet</td><td style="text-align:center"></td><td style="text-align:center"></td><td style="text-align:center"></td><td style="text-align:center">x</td></tr>
<tr style="background-color:#fce8e6"><td>🟦 Invoicing of your marketplace customers</td><td style="text-align:center"></td><td style="text-align:center"></td><td style="text-align:center"></td><td style="text-align:center">x</td></tr>
<tr style="background-color:#fce8e6"><td>🟦 Partner-level collaboration and SLA coordination</td><td style="text-align:center"></td><td style="text-align:center"></td><td style="text-align:center"></td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟧 CDC to ColumnStore</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟧 CDC to MariaDB</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟧 CDC to PostgreSQL (table copy)</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟧 CDC to Manticore</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟧 CDC to Elasticsearch</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟧 CDC to RabbitMQ</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟧 CDC to Memcached</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟧 Archives with restic</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e6f4ea"><td>🟧 Snapshots with LVM, ZFS or your own script</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟧 CDC to ClickHouse (an index or a table copy)</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟧 CDC to Kafka (an index published on a topic)</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟧 CDC to PostgreSQL: indexes (a denormalizing query each) in partitioned PostgreSQL tables</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟧 CDC to S3 (an index as tables, partition by partition)</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟧 Your data copied continuously into files on object storage (S3 or compatible), in Parquet, the open file format analytics tools read directly: DuckDB, Spark, Snowflake, Databricks, Athena, BigQuery (preview)</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟧 CDC to Valkey / Redis (an index as keys)</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟧 DuckDB analytic child (chosen tables in DuckDB)</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟧 CDC from PostgreSQL into MariaDB (logical decoding)</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟧 Filesystem snapshots of a database volume (on premise)</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟧 Volume snapshots on storage arrays. <em>You need it if your database files live on a volume of one of these arrays:</em> NetApp ONTAP 9, Pure FlashArray, Dell PowerStore, TrueNAS, HPE 3PAR / Primera / Alletra 9000, Dell PowerMax / VMAX, Dell XtremIO, Huawei OceanStor Dorado, Hitachi VSP. <em>Preview: not yet validated on a real array; tell us yours at sales@signal18.io.</em> On a server with LVM or ZFS, the community snapshots are enough.</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
<tr style="background-color:#e8f0fe"><td>🟧 Archives to Proxmox Backup Server and Plakar</td><td style="text-align:center"></td><td style="text-align:center">x</td><td style="text-align:center">x</td><td style="text-align:center">x</td></tr>
</tbody>
</table>


A registered instance without a contract receives a 1-month **test licence**: the 4.0 paid plugins work during it (see below).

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
- **What you paid for is what existed during your contract, and you keep it.** What we build afterwards (new
  plugins, and plugins built for a newer plugin protocol of a newer replication-manager) is delivered only with a
  renewed licence.
- **Renewing** restores updates at once, with no restart.

**If your instance does not behave like this** (a plugin refused, a licence not shown, a plan not confirmed, a
feature stopping), please contact us at **sales@signal18.io**: it is on us to fix, not on you.

### How replication-manager uses your licence (3.1.55 and 4.0.3)

- **Where it reads it:** at start and after each pull of your pull repository, replication-manager reads the
  licence file (`license.json` and its signature) by itself, checks Signal18's signature and that it names
  this instance. An offline seat's licence is loaded with **Load licence package**. No setting is needed.
- **Paid plugins** (the CDC destinations, DuckDB, PostgreSQL feed, snapshots on storage arrays, archives to
  PBS and Plakar; on 3.1 the enterprise advisories) **start only when this instance holds a licence**: a paid
  licence, valid or expired, or a test licence still running. A copied plugin or a licence of another instance
  does not start them.
- **When they do not start**, nothing is deleted: the dashboard shows **GWARN031** with the plugins concerned and
  the reason. They start by themselves, with no restart, as soon as a licence arrives.
- **When a test licence ends**, running paid plugins stop within a minute, with no restart; a replication link
  is stopped and kept as it is (state **ERR00132** says why) and resumes when a licence arrives.
- **Arbitration** once unlocked stays unlocked on your branch (3.1.x, 4.0.x); a licence end never turns it off.
- **Free plugins** never depend on a licence.

### Requesting a plan

You never set a plan by hand: your instance **requests** it, Signal18 **confirms** it.

1. **Request.** GUI: **Setup → Cloud18 → Registration**, **Subscription** row, **Change**, pick the
   plan, confirm. API (admin):

   ```bash
   curl -sk -X POST https://repman-host:10005/api/register/subscription \
     -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
     -d '{"plan":"support"}'
   ```

   Plans: `free`, `support`, `support-services`, `partner`, `developer`. The request is written in the
   instance's configuration (`cloud18-subscription-plan`) and pushed to your config repository at once
   (answer `202`).
2. **Answer.** Signal18 checks the request against your contract and answers in your **pull
   repository**, file `cloud18.toml`: the plan now active, a state and, when needed, a message.
3. **Read it.** The **Change** window shows *Requested plan*, *active* and the state; the API gives
   the same:

   ```bash
   curl -sk https://repman-host:10005/api/register/subscription -H "Authorization: Bearer $TOKEN"
   # {"email":"…","uri":"mycompany.ovh.fr-1","plan":"support","planActive":"support","state":"active","message":""}
   ```

   `state` stays `pending` until the active plan is the one you requested. A plan that your contract
   does not cover is not applied: the previous plan stays active and the message says why. A plan with
   a contract (Support, Support + Services, Partner) is confirmed once the contract is signed; ask
   **sales@signal18.io**.

---

## Quick start — what to do

This page describes **replication-manager 3.1.54 and later**. On an earlier release, upgrade first: the
older registration (creating a GitLab account and confirming it by email) is no longer offered.

**Your replication-manager has internet access** → register it in one step:

1. Have a **Cloud18 account**. No account yet: create it at
   [cloud18.io/signup](https://cloud18.io/signup), confirm the email Cloud18 sends you and choose
   your password there. replication-manager never creates the account for you.
2. In the replication-manager GUI, open **Setup → Cloud18 → Registration**, click **Register**, type
   your Cloud18 email and password, your domain, sub-domain and zone, and click **Register**
   (details in [2.5.3](#2-5-3-registering-from-the-gui)).
3. Wait for **registered** (usually under a minute). Done: no restart, no email to confirm.

**Your production is air-gapped (PCI DSS)** → no registration on the instance. You load the
licence package Signal18 gives you, from the GUI or the API (see [2.5.12](#2-5-12-air-gapped-pci-dss-offline-licence)).

**You script your onboarding** → the same registration through the API ([2.5.4](#2-5-4-registering-with-the-api)).

---

## 2.5.2 Concepts — domain, sub-domain, zone and your two repositories

Every registered instance is named by three short words, its **URI** `domain.subdomain.zone`:

| Field | What it is | Example |
|---|---|---|
| `domain` | Your company. It becomes your **group** on `gitlab.signal18.io` | `mycompany` |
| `subdomain` | A datacenter, a site or an environment | `ovh` |
| `zone` | The zone of that site | `fr-1` |

Each part is lowercase letters, digits and dashes, starting with a letter or a digit (63 characters
at most). The URI must be unique: two instances never share one, except the two nodes of the same
active/standby pair.

Registering creates, under your group, **two repositories** for the instance:

| Repository | Path (for `mycompany.ovh.fr-1`) | What it holds |
|---|---|---|
| Config repository | `mycompany/ovh-fr-1` | Your instance's configuration and its history, pushed by replication-manager (secrets encrypted, see [2.5.11](#2-5-11-secret-storage)) |
| Pull repository | `mycompany/ovh-fr-1-pull` | What Signal18 sends back to the instance: plugins, the answer to your plan request (`cloud18.toml`), your licence |

replication-manager sets `git-url` and `git-url-pull` to these two repositories itself: do not set them.

**Who may use a domain.** The first registration of a domain creates its group, owned by the Cloud18
account that registered it. Any later registration under the same domain must be made with an account
that is a **maintainer** of that group: otherwise it is refused (*URI not available* or *Cloud18 login
refused*). Ask the person who registered your domain first to add your account, or write to us.

---

<a name="2-5-3-registering-from-the-gui"></a>

## 2.5.3 Registering from the GUI

You need: the replication-manager **admin** account, a Cloud18 account ([create it](https://cloud18.io/signup)), and
outbound HTTPS from the replication-manager host to `gitlab.signal18.io` and the Cloud18 sign-in service.

1. Open **Setup → Cloud18 → Registration**.
2. On the **Connect** row, click **Register**. The window *Register with Cloud18* opens.
3. Fill in:
   - **Cloud18 email** and **Cloud18 password**: your existing Cloud18 account (none yet: [cloud18.io/signup](https://cloud18.io/signup));
   - **Domain**, **Subdomain**, **Zone**: the three parts of the URI (the window shows the resulting URI).
4. Click **Register**. The window follows the registration and closes when it is done.

What you can see:

| Message | What it means | What to do |
|---|---|---|
| `registered <uri> as <email>` | Done | Nothing |
| `reconnected to <uri> as <email>` | The URI was already this instance's (or its standby's): the instance got new access to its repositories | Nothing |
| *Cloud18 login refused* | Wrong email or password, or your account is not a maintainer of the domain | Check the password on the Cloud18 sign-in page; see *Who may use a domain* above |
| *URI not available* | The domain or the URI belongs to someone else | Choose another sub-domain or zone, or ask the domain's owner to add you |
| A message asking you to confirm your email | Your Cloud18 account is not activated yet | Click the link in the Cloud18 email, choose your password, then **Register again** |
| `this replication-manager is registered as <uri>` | The instance is already registered under another URI | **Unregister** it first (2.5.6) |

When the registration is done, the **Status** row shows **ONLINE**, the **URI** row shows your URI, and
the **Subscription** row appears.

---

<a name="2-5-4-registering-with-the-api"></a>

## 2.5.4 Registering with the API

The API is the one the GUI calls. Log in as `admin`, start the registration, then follow its status.

```bash
# 1. admin token
TOKEN=$(curl -sk -X POST https://repman-host:10005/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"<admin password>"}' | jq -r .token)

# 2. start the registration (answers 202 at once)
curl -sk -X POST https://repman-host:10005/api/register \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@mycompany.com","password":"<Cloud18 password>","uri":"mycompany.ovh.fr-1"}'

# 3. follow it until "state" is no longer "pending"
curl -sk https://repman-host:10005/api/register/status -H "Authorization: Bearer $TOKEN"
```

Request fields of `POST /api/register`:

| Field | Required | Description |
|---|---|---|
| `email` | Yes | Your Cloud18 account email ([create an account](https://cloud18.io/signup)) |
| `password` | Yes | Its password |
| `uri` | Yes | `domain.subdomain.zone` |
| `plan` | No | A plan to request at once (see 2.5.7); `free` when omitted |

Answers of `POST /api/register`:

| HTTP | Meaning |
|---|---|
| `202 Accepted` | Registration started: follow `/api/register/status` |
| `400 Bad Request` | A field is missing, or the URI is not three valid parts |
| `403 Forbidden` | The caller is not the replication-manager administrator |
| `409 Conflict` | A registration is already running |

`GET /api/register/status` always answers `200`; its `state` tells the result:

| `state` | Meaning |
|---|---|
| `pending` | Running |
| `complete` | Registered (or reconnected); `message` says which |
| `verify` | The Cloud18 account waits for its email confirmation: confirm it, then call `/api/register` again |
| `credentials` | Cloud18 refused the email and password, or the account may not use this domain |
| `taken` | The URI or the domain belongs to someone else |
| `error` | Anything else; `message` says what |

The command line client does the same: `replication-manager-cli register --uri mycompany.ovh.fr-1
--email admin@mycompany.com` (it asks the Cloud18 password, never stored in your shell history).
If it offers to create a Cloud18 account, answer **no** and create it at
[cloud18.io/signup](https://cloud18.io/signup): a 3.1.54 instance refuses to create accounts.

---

## 2.5.5 What registration does

1. Signs in to Cloud18 with your email and password, and gets a one-time access to `gitlab.signal18.io`.
2. Creates your domain's group (first registration) or checks that you may use it.
3. Creates the config and pull repositories (or finds them, for a reconnect).
4. Creates the instance's **own access tokens**, one per repository. They are the only GitLab
   credentials the instance keeps; it renews them by itself before they end.
5. Sets the URI, `git-url` and `git-url-pull`, turns `cloud18` on and pushes its configuration.
6. Keeps your Cloud18 email and password **encrypted with the instance key**, so that it can register
   again by itself under the same URI if GitLab ever refuses its tokens (**Register Again By Itself**,
   `cloud18-auto-reregister`). Unregistering erases them.

If GitLab refuses the instance's tokens and it cannot register again by itself, the dashboard shows
the warning **GWARN022**: click **Register again** on the Connect row with the same URI; the instance
reconnects to its repositories, nothing is lost.

---

## 2.5.6 Unregistering

GUI: **Setup → Cloud18 → Registration**, **Unregister**. API: `POST /api/register/unregister` (admin).

The instance writes the request in its configuration and pushes it; once it has reached GitLab,
Cloud18 is turned off on the instance and the kept email and password are erased. Signal18 then ends
the subscription and removes the repositories. If the push does not get through, the API answers
`503` and Cloud18 stays on: try again. After unregistering you can register under another URI.

---


## 2.5.8 Moving an instance to a new host

Your configuration and its history are in your config repository: you can read them on
`gitlab.signal18.io` with your Cloud18 account at any time.

To move a registered instance to a new host and keep its URI:

1. Copy from the old host to the new one your configuration directory (`/etc/replication-manager`) and
   the instance's encryption key (`monitoring-key-path`, by default
   `/etc/replication-manager/.replication-manager.key`). Without the key the new host cannot read the
   secrets of your configuration, and registering under the same URI is refused as *URI not available*.
2. Start replication-manager on the new host and register it under **the same URI** with your Cloud18
   account (2.5.3). It answers `reconnected to <uri>` and gets its own access tokens to the same
   repositories.

Stop the old host first: two instances must never push to the same URI, except the two nodes of an
active/standby pair. If the old host is lost together with its key, write to us before registering again.

---

<a name="2-5-7-configuration-reference"></a>

## 2.5.9 Configuration Reference

You do not need any of these settings to register: **Register** sets them. They are listed so you can
read them in your configuration.

| Parameter | Default | Scope | Description |
|---|---|---|---|
| `cloud18` | `false` | server | On once the instance is registered |
| `cloud18-domain` | `""` | server | Domain of the URI (your group) |
| `cloud18-sub-domain` | `""` | server | Sub-domain of the URI |
| `cloud18-sub-domain-zone` | `""` | server | Zone of the URI |
| `cloud18-gitlab-user` | `""` | server | Your Cloud18 account email, set by Register |
| `cloud18-gitlab-password` | `""` | server | Your Cloud18 password, set by Register, stored encrypted with the instance key |
| `cloud18-subscription-plan` | `free` | server | The plan the instance requests (2.5.7) |
| `cloud18-auto-reregister` | `true` | server | Register again by itself under the same URI when GitLab refuses the instance's tokens |
| `cloud18-self-service-clusters` | `false` | server | Let Cloud18 users create clusters on this infrastructure without the subscription chain (see below) |
| `cloud18-self-service-max-clusters-per-user` | `3` | server | Clusters one Cloud18 identity may sponsor here through self-service |
| `cloud18-self-service-cache-seconds` | `10` | server | Seconds the self-service status (pool, templates, enabled-script verdict) is served from a snapshot: one computation per interval whatever the request rate on `GET /api/cloud18/self-service`, `0` computes at every request |
| `cloud18-self-service-clusters-enabled-script` | `""` | server | Your own gate on every self-service creation: a non-zero exit refuses it, its first output line is the reason (see below) |
| `cloud18-self-service-clusters-can-borrow` | `false` | server | Let a self-service cluster be created on borrowed capacity when the plan pot cannot guarantee its units |
| `cloud18-self-service-clusters-can-consume-for-sale` | `true` | server | Count the plans your clusters for sale hold above their floors as room (see below): at a self-service creation, in the Cloud18 quote, and in the resource ledger's plan and borrow gates (plan increase, application add, child or staging cluster, borrow; see [Dynamic resources](/provisioning/dynamic-resources)); off, only the free pool counts |
| `cloud18-hidden-partners` | `""` | server | Partner plan only: the partners whose offers this instance does not show, by their Cloud18 domain, comma-separated (see below) |
| `cloud18-hide-new-partners` | `false` | server | Partner plan only: add each partner that joins the marketplace to `cloud18-hidden-partners` (see below) |
| `cloud18-known-partners` | `""` | server | Kept by replication-manager: the partners this instance has already seen, so a partner you show again is never hidden again |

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

### Hidden partners

A marketplace partner can choose which other partners' offers appear **on its own instance**.
It is the partner's own view: its offers stay visible on the other partners' instances, and the
hidden partners' offers stay visible on every other instance.

- **Partner plan only.** Both settings work when the Partner plan is active (the plan Signal18
  answered, see *Requesting a plan*). On any other plan every partner's offers are shown, the
  settings cannot be changed (*Partner plan only*), and the choices you saved are kept for when
  the Partner plan is active again.
- **Hidden Partners** (*Settings → Cloud → Marketplace*, `cloud18-hidden-partners`): tick the
  partners to hide. A partner is named by its Cloud18 domain (the first part of its URI). The
  list shows every other partner that has clusters in the marketplace; your own domain is never
  listed nor hidden. A hidden partner's clusters leave the peer view, the clusters for sale, the
  list of infrastructures and the quotes, on the dashboard, the API and the assistant
  ([MCP](/usage/mcp)); they cannot be subscribed to nor created on from this instance. An empty
  list shows every partner. A name no partner carries hides nothing.
- **Hide New Partners** (`cloud18-hide-new-partners`): for an instance that should only show the
  partners you chose. When on, each partner that joins the marketplace afterwards is added to the
  hidden partners at once (an INFO line in the log says which); untick it to show it. The
  partners already there when you switch it on are left as they are, and a partner you show
  again is never hidden again, also after a restart (`cloud18-known-partners` keeps the partners
  already seen).
- Set in the configuration file under `/etc`, the settings are immutable, as every server
  setting: the GUI and the API cannot change them, and Hide New Partners does not add to a list
  fixed there.

---

## 2.5.10 Secret Storage

All secrets (passwords, encryption keys) are **AES-encrypted** at the replication-manager host before being written to GitLab. The encryption key is generated locally and never leaves the host.

```
replication-manager host
    └─ AES encryption key  (local only — never synced)
           │
           ▼
     encrypted value  →  GitLab repository  (ciphertext only)
```

Keep a copy of the key (`monitoring-key-path`) somewhere safe: it is what lets a new host take over
your URI (2.5.8). See [Security — Configuration Guide](/security/configuration-guide) for key
generation and rotation.

---

<a name="2-5-12-air-gapped-pci-dss-offline-licence"></a>

## 2.5.11 Air-Gapped / PCI DSS — Offline Licence

**Air-gapped** means the replication-manager instance runs with **no outbound network**, on purpose:
typically a PCI DSS cardholder-data environment (PCI DSS v4.0 Requirement 1 restricts all traffic into
and out of the zone) or any comparably isolated network. Such an instance is never registered: it
cannot reach Cloud18. Instead, Signal18 gives you a **licence package**, a signed file you carry into
the zone and load yourself. It brings what an online instance receives through its pull repository:
the plugins of your plan, your signed licence and its settings.

Available from **replication-manager 3.1.54** (*Load licence package*). On an earlier release, write
to **sales@signal18.io** before planning an air-gapped installation.

### What you receive

- One package per seat of your support contract, a `.tar.gz` file, available from your member area on
  [signal18.io](https://www.signal18.io/members#resources), **Resources → Licences**.
- Each package is bound to **one instance identity**, a URI `domain.subdomain.zone` (for example
  `acme.202612.1`), and built for **one platform** (for example `linux/amd64`) and one plugin protocol
  version. Tell us your replication-manager version and platform when you order, so the package matches.
- Everything in it is signed by Signal18 and checked by replication-manager with the key it already
  embeds: no network is needed.

### Procedure

1. **Name the instance.** In the `[Default]` section of the instance's configuration, set the URI of the
   seat and turn the plugins on (plugins, the licence included, run only with `log-plugin = true`):

   ```toml
   [Default]
   cloud18-domain          = "acme"
   cloud18-sub-domain      = "202612"
   cloud18-sub-domain-zone = "1"
   log-plugin              = true
   ```

   Leave `cloud18` off and `git-url-pull` empty: an instance that pulls a repository refuses a package
   (it receives it through its repository). Restart replication-manager after editing the file.
2. **Carry the package in** through your change-management procedure, and copy it into the instance's
   **data directory** (`monitoring-datadir`; `/var/lib/replication-manager` for a package installation).
   The file must be inside that directory.
3. **Load it.** GUI: **Setup → Cloud18 → Registration**, row **Licence package**: type the file name
   (relative to the data directory, or its full path), click **Load**. API (admin token as in 2.5.4):

   ```bash
   curl -sk -X POST https://repman-host:10005/api/clusters/settings/actions/license-pull \
     -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
     -d '{"path":"acme.202612.1.tar.gz"}'
   # {"package":"…","checksum":"…","unchanged":false,"loaded":["plugin-licence", …],"refused":[]}
   ```

   No restart is needed. Do not unpack the file and copy plugins by hand: the package places each file
   where replication-manager expects it and checks every signature.
4. **Check.** The answer lists the plugins **loaded** and **refused**. A refused package or plugin
   raises the warning **GWARN023** with the reason (a package built for another platform or protocol
   version, a signature that does not match, a file outside the data directory). The warning stays
   until the next successful load.

**Renewing** is the same: load the new package the same way. Loading the same package again changes
nothing. What each licence gives you and for how long is described in
*Your licence* under [What you get](#2-5-6-subscription-plans): monitoring and failover never
depend on it.

---

## If it does not work like this

If any step of this page does not behave as written (a registration refused, a plan not confirmed, a
package refused, a licence not shown), contact us at **sales@signal18.io** with the message you see:
it is on us to fix, not on you.
