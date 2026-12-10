---
title: Application Templates
taxonomy:
    category: Provisioning
---

Available from **replication-manager 3.1.43**.

An application is deployed next to the database cluster from a **template**: a TOML file
of the template repository (`prov-app-template-repo`, the public
[cloud18-templates](https://github.com/signal18/cloud18-templates)) or of the cluster's local
templates. Add it from the GUI, from the API (`POST /api/clusters/{cluster}/actions/addserver/{name}/{port}/app/{template}`)
or from the MCP tool `app-add`, then provision it.

## 10.6.1 Substitution keys

A template is substituted with the cluster's data before it is loaded. The raw file must be
valid TOML before the substitution, so selectors take bare values.

| key | value |
|---|---|
| `{{app.name}}`, `{{app.port}}`, `{{app.host}}` | the app being added; `host` is its service name in the cluster namespace (`<app>.<cluster>.svc.<orchestrator cluster>`) |
| `{{name}}` | the cluster name |
| `{{config.<field>}}` | a cluster setting, e.g. `{{config.provAppAgents}}`, `{{config.cloud18Domain}}` |
| `{{proxies.0.name}}`, `{{proxies.0.writePort}}`, `{{proxies.#.name}}` | the proxies: the first one, or all names comma-joined |
| `{{apps.#(name==valkey1).host}}` | another app of the cluster, by name: `host`, `port`, `config.deployment.variables.#(name==X).value`, `db.*` |

The namespace glues the apps together: every app answers on its service name, so a
dependent app references another one through its environment variables, e.g.
`REDIS_CACHE = "redis://{{apps.#(name==erpnext-cache).host}}:6379"`. The referenced app must
exist in the cluster when the dependent one is added (not necessarily provisioned).

A template carries plain default values, never free placeholders: an unresolved key refuses
the add with the list of missing keys.

## 10.6.2 A database for the app (`app.db`)

The cluster is the database service, so an app asks it for its own schema:

```toml
app-db-auto-create = true

[[deployment.variables]]
  name = "DB_HOST"
  type = "env"
  value = "{{proxies.0.name}}"
[[deployment.variables]]
  name = "DB_NAME"
  type = "env"
  value = "{{app.db.schema}}"
[[deployment.variables]]
  name = "DB_USER"
  type = "env"
  value = "{{app.db.user}}"
[[deployment.variables]]
  name = "DB_PASSWORD"
  type = "secret"
  value = "{{app.db.password}}"
```

Referencing `{{app.db.*}}` is enough to request the database. At add time the app settings
`app-db-schema` and `app-db-user` default to the app name (lower-case, `a-z0-9_`), and
`app-db-pass` to a generated password stored encrypted; all three can be set by hand in the
app Overview or through the app settings route. At provision, replication-manager creates
the schema, the user for `%` (the configurator disables name resolution, so a hostname-bound
account could never log in; the database is reachable from the cluster network only) and grants
it all privileges on that schema only. Every statement is in the SQL log.

**An existing schema or user is never touched.** The app records what it created
(`app-db-owned`); a provision that finds the schema or the user already present without that
mark is refused, the app shows the state `APPERR008` and nothing is altered. Free the names
with `app-db-schema` / `app-db-user`, or set `app-db-owned` when the objects really belong to
the app. On an owned account the provision re-applies the stored password, and setting `app-db-pass` rotates it at once.
Dropping the app never drops the schema or the user.

Dependent processes share the owner's database: `{{apps.#(name==erpnext-backend).db.user}}`,
`.db.schema`, `.db.password` (as a `secret` variable). A `prov-app-docker-cmd` reads the
password from its environment variable, never from the key.

Settings: `app-db-auto-create` (bool), `app-db-schema`, `app-db-user`, `app-db-pass`,
`app-db-owned` (bool), on the route
`/api/clusters/{cluster}/apps/{app}/settings/actions/set/{setting}/{value}` (or `switch` for
the booleans). The MCP tools `app-add` and `list-cluster-apps` answer the `db` object.

## 10.6.3 Files on the S3 provider (`s3-mounts`)

An app that must share files between its processes mounts a bucket of the cluster's S3
provider app (template `rustfs`, `app-s3-provider = true`, its volume is metered as
archive, BAU) instead of a shared block volume:

```toml
[[deployment.paths]]
  dockerpath = "/home/frappe/frappe-bench/sites/erpnext/public/files"
  name = "path-s3-erp-public"
  srcname = "erp-public"
  srcpath = "mnt/erp-public/"
  srctype = "s3"
  volumename = "erp-mounts"

[deployment.storages]
  [[deployment.storages.s3-mounts]]
    name = "erp-public"
    bucket = "erp-public"
    endpoint = "{{apps.#(name==rustfs1).host}}:9000"
    accesskey = "{{apps.#(name==rustfs1).config.deployment.variables.#(name==RUSTFS_ACCESS_KEY).value}}"
    secretkey = "{{apps.#(name==rustfs1).config.deployment.variables.#(name==RUSTFS_SECRET_KEY).value}}"
    volumename = "erp-mounts"
    volumedir = "mnt/erp-public"
    uid = "1000"
    gid = "1000"
```

A mount sidecar presents the bucket inside the container, as the owner `uid`/`gid` (default
33, www-data). The provider's credentials are read from its variables, MinIO
(`MINIO_ROOT_USER`/`MINIO_ROOT_PASSWORD`), RustFS (`RUSTFS_ACCESS_KEY`/`RUSTFS_SECRET_KEY`)
or AWS names.

## 10.6.4 Start timeout

`prov-app-start-timeout` (default `2m`) is the container start and image pull timeout
written in the service definition, per app or for the cluster.

## 10.6.5 How an app is monitored

An app **with a route** is probed on each route: over TCP for a `tcp` route, with an HTTP `GET` for an `http` or `https`
route. The HTTP check reads `/` and expects `200` unless the route carries a monitor block in the template:

```toml
[[deployment.routes]]
  cname = "{{app.name}}.{{name}}.{{config.cloud18SubDomain}}-{{config.cloud18SubDomainZone}}.{{config.cloud18Domain}}.cloud18.io"
  port = "8080"
  primary = true
  protocol = "https"
  [deployment.routes.monitor]
    path = "/api/method/ping"
    expect-status = "200"
```

Use it when the root of the application is slow (ERPNext's `/` renders a full page through its backend) or answers
something else than 200 to an anonymous request (the S3 API of RustFS answers 403 at its root, its health endpoint
`/health` answers 200). The route is named by its public URL and the destination port behind the gateway
(`https://name -> :8080`): the gateway terminates TLS on 443, the destination port is reached on the cluster network only.

An app **without a route** lives on the cluster network only. By default it is up when `app-port` answers a TCP
connect. A background process that listens on nothing (ERPNext's worker and scheduler) declares
`app-monitor-mode = "ping"`: the monitor sends one ICMP echo to the app host instead (IPv4 when the name has an A record, else IPv6 over ICMPv6), and `app-port` only identifies the
app. The setting is on the app page (Overview, "Monitor mode") and on the API
(`POST /api/clusters/{cluster}/apps/{id}/settings/actions/set/app-monitor-mode/ping`). A failed echo opens the
`APPERR009` state; a monitor that cannot open an ICMP socket says so instead of reporting the app up. The echo
proves that the instance's network is up: on OpenSVC the address belongs to the pause container of the instance, so a
background process that exited while its instance stays up is not detected by the ping.

A **web service** declares `app-monitor-mode = "https"` (or `"http"`): the monitor sends a GET to
`https://<app-host>:<app-port><app-monitor-path>` and expects `app-monitor-expect-status` (default path `/`, default
status `200`, a comma list such as `200,204`). Redirects are followed and the final status is compared: a page that
answers `302` to its login page is checked with the login page's status (usually `200`). This is the check that sees a service that accepts connections and
never answers, which `port` and `ping` report up. No answer within the monitor timeout opens `APPERR001`, a wrong status
`APPERR002`. A full `app-host` name (`status.example.com`) is called as is; a short one on the app's cluster address.
`app-monitor-mode = "https-cert"` adds a verified look at the certificate: an invalid certificate (chain, name), or one
that expires within `app-monitor-cert-expire-days` (default 14), opens `APPERR010` and shows the app in warning: an invalid certificate never makes the app fail, the service still
answers. Use it with the public name the certificate carries as the app host. The app
page shows the path, expected status and certificate fields for these modes.

### Product monitors: Redis / Valkey and Memcached (4.0.1)

A cache, search or streaming app is watched by the monitor plugin of its product instead of a plain port connect:
`app-monitor-mode = "redis"` (Valkey and Redis), `"memcached"`, `"manticore"`, `"elasticsearch"`, `"kafka"`,
`"rabbitmq"`, `"clickhouse"`, `"rustfs"` or `"php"`. The `valkey`, `memcached`, `manticore`, `elasticsearch`, `kafka`, `rabbitmq`,
`clickhouse` and `php` templates set it. The product check **is** the app's check: one check, one state for the app. Nothing
else polls the app on the side. If the product does not answer, or refuses the login, the app fails as with a
failed port connect (`APPERR013`, then Suspect and Failed after `app-error-debounce-threshold` checks), and it
is checked again at every monitoring tick until it answers.

| Product | What is read | Command |
|---|---|---|
| Redis / Valkey | version, role, memory used against `maxmemory` and its policy, evicted and expired keys, hit ratio, clients, ops/s, keys, the last RDB save and its status, AOF on/off and its write status, replication (the link to the master, or each replica with its offset lag) | `INFO` (after `AUTH` when a password is set) |
| ClickHouse | version, uptime, memory tracked against `max_server_memory_usage` (a warning at 90%), merges and queries running, active parts, rows, bytes and tables, the partition with the most parts (a warning at 1000 parts, an error at 3000: inserts refused) | HTTP `/ping` and read-only queries of the system tables, as `CLICKHOUSE_USER` with `CLICKHOUSE_PASSWORD` |
| PHP-FPM | the site's answer (`GET /`, a 5xx fails the app), then the pool: processes active, idle and total, connections and their rate, listen queue, how often the pool hit `pm.max_children` (a warning), slow requests | `GET /fpm-status?json` on port 9180, the status server the php configurator writes (tag `status`, set by the monitor) |
| Memcached | version, bytes against `limit_maxbytes`, items, evictions, hit ratio, connections against `max_connections`, ops/s | `stats` |
| Elasticsearch (4.0.1) | version, cluster name, health colour, nodes, active and unassigned shards, the documents and store size of the indices (the 16 largest one by one) | `GET /`, `_cluster/health`, `_cat/indices`, as `elastic` with `ELASTIC_PASSWORD` |
| RabbitMQ (4.0.1) | version, connections, channels, exchanges, queues, consumers, messages ready and unacknowledged, publish and deliver rates, each node's memory, disk and alarms, the 32 largest queues | management API `/api/overview`, `/api/nodes`, `/api/queues`, as `RABBITMQ_DEFAULT_USER` with `RABBITMQ_DEFAULT_PASS` |
| Kafka (4.0.1) | release, brokers, controller, topics, partitions (offline, under-replicated), the end offsets of each topic (the first 32 by name) | Kafka's `Metadata`, `ListOffsets`, `ApiVersions` |
| RustFS (4.0.1) | version, ready, read and write quorum, storage status, missing and unavailable drives, degraded reasons | `GET /health/ready` on the app's port (no login) |

Valkey also reports whether it is loading its dataset (`loading`, its percent and ETA), and ClickHouse its read-only
replicated tables and its replication queue.

The password, when the server requires one, is read from the app's secret `VALKEY_PASSWORD` (or `REDIS_PASSWORD`,
`REQUIREPASS`) at each check. It is never written in a log, a state or the API. A full `app-host` name
(`cache.example.com`) is checked as is, so a monitor-only app can watch a cache that runs elsewhere; a short one is
checked on the app's cluster address.

What the plugin finds opens states on the app's host, each in its own view:

| State | Severity | View | When |
|---|---|---|---|
| `APPERR014` persistence failing | error | cluster (HA) | the last RDB save or the AOF write failed: the dataset is not saved |
| `APPERR015` replication | warning | cluster (HA) | a replica's link to its master is down |
| `APPERR016` memory | warning | workload | memory at 90 % of its limit while keys are evicted, or with `noeviction` (writes refused once full) |
| `APPERR017` memory limit | warning | config | Redis/Valkey runs without `maxmemory`: the dataset can grow to the node's memory |
| `APPERR018` connections | warning | workload | connections refused since the last check, or 90 % of the maximum open |
| `APPERR021` health | warning / error | cluster (HA) | Elasticsearch yellow (a replica shard unassigned) / red (a primary unassigned); a Kafka partition under-replicated / without a leader; a RabbitMQ node down, or a memory or disk alarm (publishers blocked); Valkey loading its dataset (warning); a ClickHouse replicated table read only (error); RustFS degraded (a drive missing, warning) or not ready (a quorum lost, error) |
| `APPERR026` resource sensor silent | warning | config | the app's resource sensor container (its APU, or DBU for a stateful app) has not reported for 10 minutes: its consumption is not measured (graphs at 0, Resources page empty). Read the sensor container's log. A database server without any reading for 10 minutes gets `WARN0218` the same way |
| `APPERR025` route not published | warning | config | a route named in the instance's Cloud18 DNS zone while no gateway is set (`cloud18-gateway-domain-name`): its DNS record cannot be created, so its name never resolves. Set the gateway or drop the route; the route's local check stands for it meanwhile |

An HA finding shows the app in warning; a workload or config finding leaves it running. A finding becomes a state once
`app-error-debounce-threshold` consecutive checks (3 by default) have seen it, so a value that flickers does not
alert; the state closes at the first check that no longer sees it. Alerts follow the states as for any app.

### Status, version and support of an app (4.0.1)

Every product monitor gives the same three things a database server gives:

- **Its status as key/values**: everything the plugin read (the table above), a fixed list of keys per product. The
  app page's **Monitor** panel shows the product, its role, release and last check, then every key and value
  in a searchable, sortable grid, the same for every product, as the database Status tab.
- **Its health in repman's own words**, the same as a database's: a product problem (Elasticsearch health yellow or
  red, Valkey loading its dataset, a ClickHouse table read only, RustFS not ready or a quorum lost...) is a state of
  the app (`APPERR0xx`, WARN or ERROR) whose message names the problem in the product's terms, and an HA one makes the
  app `AppWarning`. The **Database servers** table and its cards show the app's role (`MASTER`) and its state as for
  a database server, the **Inventory** its state (`APPRUNNING`, `APPWARNING`, `FAILED`); no product word is shown as
  a badge. The product's own word stays in the raw key/values (`status`).
- **Its version** as the product reports it (`SELECT version()`, `GET /`, `INFO server`, `stats`...), shown in the
  Inventory **Engine** and **Version** columns like a database's.

The Inventory **Support** column (and the Monitor panel's *Release* line) reads that version against the same release
table and image list as the databases' rolling upgrades: whether its line is long-term support, the vendor's end of
support, the newest release of its line, and the next LTS release when it is not on one. The table holds the vendors'
published policies: ClickHouse LTS lines (`.3` and `.8`), Valkey's long-term lines (the latest minor of each major) and
end-of-support dates, Elasticsearch's end of support per major; Memcached, Manticore and RustFS publish no LTS policy
(*no LTS policy*). The release list comes from the back office (`plugins/data/repos.json`). A product with LTS lines
also counts in the cluster's security score item *Running a supported LTS release*, as a database server does.

The Inventory **Tags** column of an app shows the configurator tags of its type (`prov-<type>-tags`: the Valkey tags
for a Valkey app, the PostgreSQL tags for a PostgreSQL server).

Each of these apps is also listed in the cluster's **Database servers** table as a **MASTER** (Failed when it is
down), Valkey and Memcached alike, several Memcached masters in one cluster included. Its replication rows will be the
CDC links that feed it (the Redis and Memcached CDC destinations, to come); a Redis replica's own status is shown in its
Monitor panel only. The expanded row shows the Monitor panel and the name opens the app page.

The app page shows a **Monitor** panel in Overview (see *Status, version and support of an app* above) with the
replication links. With `graphite-metrics` on, the values each product monitor declares are graphed
as `app.<cluster>.<app name>.<value>` and drawn on the cluster's **Monitoring > Graphs** page, under
the app's type in the *Monitor type* selector (see [Monitoring overview](/monitoring/overview)).

To turn it off: per app, set `app-monitor-mode` back to `port` (app page, "Monitor mode"). For the whole cluster, set
`monitor-app-product = false` (Settings, Monitoring, "App Product Monitors"), and these apps are probed on their port.

### How often an app is checked

Each check runs on its own interval. A check that passes runs again once its interval has elapsed, and its last result
stands in between. A check that fails runs at every monitoring tick (`monitoring-ticker`, 2 s by default) until it
passes again, so a failure is confirmed in a few seconds (`app-error-debounce-threshold` checks in a row) and a recovery
is seen at the next tick.

| Setting | Where | Applies to | Default |
|---|---|---|---|
| `interval` in the route's monitor block | template `[deployment.routes.monitor]`, app page Routes (Edit, "Check interval"), API `apps/{id}/deployment/routes/index/{i}/monitor.interval/modify` | the route's local and external check, HTTP and TCP | the app's `app-monitor-interval` |
| `app-monitor-interval` | app page Overview ("Check interval"), API `apps/{id}/settings/actions/set/app-monitor-interval/{seconds}` | the check of an app without a route, and the default of its routes | 60 s |

Values are in seconds; `0` or empty means the default. Checks run on monitoring ticks, so an interval is rounded up to
the next tick (with a 30 s tick, a 45 s interval runs every 60 s). A check runs within a second of its interval, so an interval
at or below the monitoring tick checks at every tick, as before this setting existed. An HTTP route's external check goes through the public gateway, so a short interval
adds one request to the gateway's access log at each run.

```toml
  [deployment.routes.monitor]
    path = "/health"
    interval = 30
```

### Monitor-only apps

To watch a web service that runs elsewhere (another gateway, another team's server), add an app with **Monitor only**
ticked in the add dialog (Cluster, Add monitor, type app): host and port, no image, no template. Then set its monitor
mode (usually `https`), path and expected status on the app page. A monitor-only app is never provisioned (provision,
unprovision, start, stop and restart refuse it), reserves no plan unit, and publishes nothing on the cluster's gateway.
Its states and alerts are those of any app.

### Restarting an app with several instances

On OpenSVC v3, Restart on the app page (or `POST /api/clusters/{cluster}/apps/{app}/actions/restart`) restarts every
instance of the app; the orchestrator does it one instance at a time, each after the previous one is back up, so a
flex app keeps serving. `.../actions/restart/{node}` restarts the instance on that node only.

## 10.6.6 Database engines from templates (PostgreSQL)

A template with `app-monitor-mode = "postgres"` (4.0.1; `prov-app-configurator = "postgres"` before) deploys a **database server of the
cluster**, not an app next to it: the server is monitored, counted in the database plan, and
driven by the cluster's actions (rolling restart, upgrade, switchover, failover). The template
gives the deployment definition only; the **shape follows the cluster topology**:

- `replication-active-passive`: one instance that moves with its data, the template's shape,
  a failover service on every agent over a DRBD volume.
- `replication-master-slave-pg-stream` and `-pg-logical`: each member has its own data and
  never moves. The cluster places it on **one agent** (round-robin over `prov-db-agents`) and
  renders its volume on the cluster's data pool (`prov-db-volume-data`), whatever pool the
  template names, like a MariaDB server.

Existing services keep their shape until reprovisioned.

## 10.6.7 Example: ERPNext as linked apps

The `erpnext` templates deploy ERPNext as one container per process, no shared volume:
two valkey apps (`erpnext-cache`, `erpnext-queue`), `erpnext-backend` (owns the database through
`app.db` and the site, creates it on the empty schema at first start), `erpnext-worker`,
`erpnext-scheduler`, `erpnext-websocket`, `erpnext-frontend` (the https route). The site files live on
the S3 provider (`rustfs1`), the database is the cluster's MariaDB through the proxy. Add
them in that order with those names.

## 10.6.8 Sandbox runtime and trusted apps

The containers that run an app's image (the app, its jobs sidecar, its reload task) run under
the docker runtime `prov-app-docker-runtime`, set by the administrator of the instance only
(Setup, Cloud18, Marketplace, Apps). Its default `auto` is the gVisor sandbox (`runsc-hostnet`)
on a Cloud18 instance and the node's default runtime otherwise; `none` turns it off. The runtime
must be registered on every node that runs apps.

The sandbox is for **front apps**: a client's web or application code, sized in APU. A database
or storage product sized in DBU (its template sets `app-stateful`: ClickHouse, Manticore,
Elasticsearch, RustFS, PostgreSQL, Kafka...) always runs under the node's default runtime: its
image and command come from the template, and under the sandbox it ran several times slower
(since 4.0.1). A running app takes the new runtime when it is provisioned again.

Some apps are not clients' apps: an application of the instance itself, its own code, that is
too slow under the sandbox. The administrator can **trust** such an app: its containers then run
under the node's default runtime, every other app stays in the sandbox.

- In the app's settings, the **Trusted (no sandbox runtime)** switch. It is shown to the
  instance's local `admin` account (or a person in admin mode) only, and to everyone while the app
  is trusted. A cluster user, even one who can change the app's settings, cannot change it.
- Or the global setting `prov-app-docker-trusted`: a comma-separated list of app ids (`ap...`,
  as the API and the app's page name them).

The change applies at the next definition refresh (or provisioning) of the app. While a trusted
app runs outside the sandbox, the security warning `WARN0329` names it in the cluster's security
state. Trust only an app whose code you own: a trusted app runs directly on the node's kernel.

## 10.6.9 An app's configuration lives in its cluster's configuration (4.0.1)

Available from **replication-manager 4.0.1**.

An app keeps its template: it is created from it and can be reset from it. Once created, its
settings are part of its cluster's configuration, one entry per app in the cluster's saved config
file:

```toml
[[saved-<cluster>.apps]]
  name = "www"
  prov-app-template = "grav/grav"
  prov-app-template-version = "sha256:4f0c..."
  prov-app-template-overrides = ["prov-app-memory"]
  ...
```

- The entry is saved with the rest of the cluster's settings: it reaches the cluster's config
  repository, and the other replication-manager instances of the cluster (DR) take every change
  of an app as they take any setting. Its secrets are stored encrypted.
- At the first start of 4.0.1, each `apps/<app>.toml` file is moved into the entry, and the file
  is kept as `apps/<app>.toml.migrated`. Nothing changes for the running app: its service is not
  refreshed nor reprovisioned. If an `apps/<app>.toml` file appears later and says something else
  than the entry, it is not read and the app shows `APPERR020` until you remove the file.
- The cluster setting **Apps In Cluster Config** (`app-config-in-section`, Settings, Dynamic
  config) turns this off: each app then keeps its own `apps/<app>.toml` file, as before.

**Template version.** The app records the version of the template it was rendered from (a
checksum of the template's content). When its template changes (a new commit of the template
repository, an edit of a local template), the app shows `APPERR019` (a configuration warning):
the app is in drift from its template. It is checked when the templates are refreshed (every five
minutes), not at every monitoring tick.

**Overrides.** A setting you change on purpose on an app (its memory, cores, image, an
environment variable...) is recorded as an override: a reset from the template keeps your value.
The app's page, section **Template Configuration**, lists the overrides (each one can be cleared:
the next reset then takes the template's value), and **Preview template vs app** shows, for each
setting, the app's value, the template's, and whether the override is kept.

**Apply template.** In the same section, **Apply template** resets the app from its template
(the overrides kept) and refreshes its service on OpenSVC: the service definition, then its
config and secret maps. Nothing is restarted; the containers take the new definition at their next
start. API: `POST /api/clusters/{cluster}/apps/{app}/settings/actions/apply-template`.

**Database servers and proxies as apps.** Under the apps list, the cluster's database servers
and proxies are shown as apps derived from the cluster's configuration, read-only: their implicit
template (`rdbms/<flavor>`, `proxy/<type>`), their monitor, their plan (the cluster's `prov-db-*`
size and its DBU for a database, `prov-proxy-*` and its APU for a proxy, with the units consumed),
the cluster defaults they inherit and what they override (today, their agent). They keep their own
pages and actions. API: `GET /api/clusters/{cluster}/topology/derived-apps`.

## 10.6.10 Engines sized from the app plan: the configurator (4.0.1)

An app gets its engine's configuration files written from its **plan** (its memory and cores) each
time it starts: a resize followed by a restart applies the new size. The engine is the configurator
**type its monitor declares** (`app-monitor-mode`): `rdbms` MariaDB/MySQL, `postgres`, `php`,
`clickhouse`, `manticore`, `elasticsearch`, `kafka`, `memcached`, `redis` (Valkey), `rabbitmq`; a
port, ping or http check declares none. An app or a template written with `prov-app-configurator`
(before 4.0.1) is converted when it is read: its engine becomes its monitor mode, the key is dropped.
The 4.0.1 templates are on the `release/4.0.1` branch of the catalogue repository (the default of
`prov-app-template-repo-branch` in 4.0.1). Engines and what they size:

| Engine | File | Sized |
|---|---|---|
| `php` | php-fpm pool, php.ini | workers, opcache, memory_limit; the pool status for its monitor (tag `status`, set by the monitor) |
| `postgres` | conf.d | shared buffers, connections, vacuum (the database plan when the app is a server of the cluster); WAL and checkpoints (tag `walsizing`, set by its monitor): `max_wal_size` 5% of the disk within 4-64 GB, `min_wal_size` 2 GB, `checkpoint_timeout` 15 min, `checkpoint_completion_target` 0.9, `wal_compression` lz4 |
| `manticore` | manticore.conf | searchd threads and caches |
| `clickhouse` | config.d, users.d | server memory limit (85%), mark, uncompressed and query caches, a query's memory (60%) and threads, spill to disk |
| `elasticsearch` | jvm.options.d | JVM heap: half the memory, at most 31 GB |
| `kafka` | an environment file | broker heap (a third, at most 6 GB), network and I/O threads |
| `memcached` | an environment file | item memory (75%), worker threads |
| `valkey` | the server's configuration file | maxmemory (70%, allkeys-lru), I/O threads |
| `rabbitmq` | conf.d | memory alarm at 60% of the app memory, absolute |

The rules come from the engine's moduleset, maintained on the OpenSVC collector and shipped with
replication-manager (or the back office's newer copy). The template's start command writes the files
before the image's entrypoint: `printenv APP_CONFIGURATOR_SCRIPT | sh; exec <entrypoint>`.

**Tags of a type.** Each type has its tags, cluster-wide (`prov-<type>-tags`: `prov-php-tags`,
`prov-manticore-tags`...), shown in **Configs > Apps** as pills from its moduleset's catalogue, with
who relies on each one (a monitor, an index). `POST /api/clusters/{cluster}/settings/actions/add-tag/{type}/{tag}`
and `.../drop-tag/{type}/{tag}` (the database and proxy tags use the same routes with `db` and `proxy`).
A tag that excludes one held by an index is refused (`WARN0382`); a tag an index relies on cannot be
dropped. A new moduleset of a type waits for its accept when `prov-auto-update-compliance` is off
(`WARN0168`): accept every type, or one (`.../settings/actions/accept-compliance/{type}`).

**One file or fragments (#1495).** An engine that reads extra configuration files (PostgreSQL's
`include_dir`, ClickHouse's `config.d`, Valkey's `include`, RabbitMQ's `conf.d`, PHP's `pool.d` and
`conf.d`) gets one file per tag. An engine that reads only one file (Manticore, Kafka, Memcached)
gets its tags **merged into that file**: in the same section or block, a tag's setting replaces the
base one in place, a new setting is added. Example, the Manticore tag `slowlog`
(`POST .../settings/actions/add-tag/manticore/slowlog`, then a restart of the app) adds
`query_log`, `query_log_min_msec = 1000` and `query_log_format = sphinxql` to the `searchd` block of
`manticore.conf`: the queries slower than one second are logged in `/var/log/manticore/query.log`.
The **Configurator** tab says which way a type is written (*one file, tags merged* or
*fragments*).

A MariaDB or MySQL cluster can choose: **Configs > Databases > System Resources > Config In One
File** (`prov-db-config-single-file`, off by default, since 4.0.1). Off, each tag is a fragment of
`replication-manager.d` linked into `conf.d`. On, `conf.d` holds one `replication-manager.cnf`:
the tags merged in the order the server read the fragments (a later value replaces an earlier one,
plugins to load and replication filters add up), and the options the server's own configuration
check found unknown are left out, listed in a comment at the top of the file. The fragments stay
in `replication-manager.d`, and the preserved, delta and agreed files of `custom.d` still apply
over it. Each server takes it at its next configuration push and restart.

**See it.** The app's **Configurator** tab shows, without restarting anything, the type, its
moduleset and where it comes from (embedded, the back office's copy, or the accepted copy), the tags
that selected a file, the plan it was sized from and its values, the values used, and each file as
the container will write it. A secret value (a password, a key) is shown `<redacted>`. The type
follows the monitor mode, edited in **App Overview**; a new type applies at the next start. API:
`GET /api/clusters/{cluster}/apps/{app}/configurator`.

**Configuration tags of each type (4.0.1).** Every type has a catalogue of tags in **Configs > Apps**
(add or drop with `.../settings/actions/add-tag/{type}/{tag}`). A tag changes the files the next start
writes: adding one pushes the configuration and asks for a restart of the type's apps (restart them
when it suits you). Two tags of one group exclude each other.

| Type | Tag | Effect |
|---|---|---|
| clickhouse | `slowlog` | `system.query_log` keeps the queries of 1 s or more only |
| clickhouse | `zstd` | new and merged parts compressed with ZSTD level 3 (default LZ4) |
| clickhouse | `analytic` | joins switch to a disk-backed algorithm when they outgrow memory (`join_algorithm = auto`), GROUP BY on the sorting key in order, one insert may write up to 10000 partitions (a CDC load of many days) |
| clickhouse | `lowmemory` | a small server: 2 threads and 8192-row blocks per query, small merges |
| valkey | `cache` / `persistent` (one of) | `cache`: nothing written to disk, least recently used keys evicted. `persistent`: append-only file synced every second, no key evicted (a write past maxmemory is refused). Neither: the template's default, append-only file and LRU eviction |
| valkey | `slowlog` | commands of 1 ms or more in `SLOWLOG GET` (1024 kept), latency events of 100 ms or more |
| kafka | `zstd` | the topics' log compressed with ZSTD |
| kafka | `retentionshort` / `retentionlong` (one of) | the log kept one day / thirty days (default seven) |
| memcached | `largeitems` | items up to 16 MB (`-I`, default 1 MB) |
| memcached | `manyconnections` | 16384 connections (`-c`, default 4096) |
| rabbitmq | `quorum` | a queue declared without a type is a quorum queue |
| rabbitmq | `diskguard` | publishers blocked while the free disk is under the broker's memory limit |
| manticore | `slowlog` | queries of 1 s or more in `/var/log/manticore/query.log` |
| postgres | `walsizing` | WAL and checkpoints sized from the disk (set by its monitor) |
| php | `status` | the pool status page its monitor reads (set by its monitor) |

The Valkey and Memcached tags need the 4.0.1 templates of those apps (an app added before takes them
with **Apply template**): their start commands read the settings the tags change from the configuration
file instead of the command line.

**Index tables (Manticore, Elasticsearch).** The tags of these types also set how an analytic index
makes its tables in the app, at its next version only (a reload): a live table is never altered, an
index built with other tags shows *reload required*. The first index into an app of the type sets the
analytic defaults, which you may drop:

| Type | Tag | Effect on a new version |
|---|---|---|
| manticore | `columnar` (default) / `rowwise` | attribute storage |
| manticore | `notextsearch` | strings as attributes only, no full-text field |
| manticore | `nofastfetch` | no docstore copy of the columnar attributes (most of the `.spds` size) |
| manticore | `compression` | docstore compressed with lz4hc |
| elasticsearch | `keywordonly` | strings as `keyword` only |
| elasticsearch | `noindexnumerics` | numbers not indexed (doc values kept), except the partition and key columns |
| elasticsearch | `bestcompression` | `best_compression` codec |
