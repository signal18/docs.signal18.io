---
title: First Login
taxonomy:
    category: docs
---

## 2.5.1 First Login

replication-manager exposes **two HTTP listeners** that serve the dashboard and REST API. The one you use depends on your deployment topology:

| Listener | Default port | Protocol | Bind | Use case |
|----------|-------------|----------|------|----------|
| **API server** (`api-port`) | `10005` | HTTP or HTTPS | `0.0.0.0` | Direct browser and CLI access. Switches to HTTPS automatically when `monitoring-ssl-cert` is set. |
| **HTTP server** (`http-port`) | `10001` | HTTP only | `localhost` | Reverse-proxy deployments — TLS is terminated at the proxy (nginx, HAProxy, Traefik). Serves the full dashboard and API over plain HTTP on a local interface. |

### Which URL to open

| Deployment | URL |
|------------|-----|
| Default (no certificate) | `http://<host>:10005` |
| With TLS certificate | `https://<host>:10005` |
| Behind a reverse proxy | `https://<proxy-host>/` → proxy forwards to `http://localhost:10001` |

### API server modes

When `api-https-bind = true` the API server enforces HTTPS — protected endpoints (`/api/monitor`, Swagger, cluster operations, alerts) are **not** served on the HTTP server (port 10001). Only unauthenticated endpoints (health, proxy checks, login) remain available on port 10001 in that mode.

| `monitoring-ssl-cert` | `api-https-bind` | Port 10005 protocol | Port 10001 protected endpoints |
|-----------------------|-----------------|---------------------|-------------------------------|
| Not set (default) | `false` (default) | HTTP | Yes — full API |
| Set | `false` | HTTPS | Yes — full API |
| Set | `true` | HTTPS only | No — unauthenticated only |

### Binding configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `api-port` | `10005` | Port for the API server (HTTP or HTTPS) |
| `api-bind` | `0.0.0.0` | IP address the API server binds to |
| `monitoring-ssl-cert` | `""` | Path to TLS certificate — activates HTTPS on port 10005 when set |
| `monitoring-ssl-key` | `""` | Path to TLS private key |
| `api-https-bind` | `false` | When `true`, drops protected endpoints from the HTTP server |
| `http-port` | `10001` | Port for the plain-HTTP server (reverse-proxy use) |
| `http-bind-address` | `localhost` | IP the plain-HTTP server binds to (loopback by default — not exposed externally) |

**Reverse-proxy example (nginx):**

```nginx
server {
    listen 443 ssl;
    server_name repman.example.com;

    ssl_certificate     /etc/ssl/repman.crt;
    ssl_certificate_key /etc/ssl/repman.key;

    location / {
        proxy_pass http://127.0.0.1:10001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

```toml
# replication-manager.toml
http-bind-address = "127.0.0.1"
http-port         = "10001"
api-https-bind    = true   # keep protected endpoints off the plain-HTTP port
```

---

## 2.5.2 Local Users

replication-manager ships with two built-in local accounts:

| Username | Default password | Default role |
|---|---|---|
| `admin` | `repman` | Full access — all cluster, proxy, provisioning, and global settings |
| `dba` | `repman` | Database operations — no provisioning, no global settings, no user management |

These accounts are defined by the `api-credentials` configuration key:

```toml
api-credentials = "admin:repman,dba:repman"
```

or via command-line flag:

```bash
replication-manager monitor --api-credentials "admin:repman,dba:repman"
```

**Change the default passwords immediately after first login.** Accounts using the default password `repman` trigger a cluster warning (see below).

---

## 2.5.3 Changing Passwords

Passwords can be changed from the **Settings → Users** panel in the GUI, or by updating `api-credentials` in the cluster TOML file and reloading.

Each entry in `api-credentials` follows the format `username:password`. Multiple accounts are separated by commas.

---

## 2.5.4 Default Password Warning — WARN0108

replication-manager continuously monitors whether the built-in accounts still use their default passwords. When either `admin` or `dba` retains the password `repman`, the cluster enters state:

```
WARN0108: Default users still use default password.
          Please change the credentials for users: (admin,dba)
```

This warning appears in the cluster dashboard and in the main HA log. It clears automatically once the passwords are updated.

The check is performed by `CheckDefaultUser()` on every monitoring tick — no restart is required after changing passwords.

---

## 2.5.5 SSO Login via gitlab.signal18.io

Once your instance is [registered](../registration), users can log in using their **gitlab.signal18.io** identity instead of a local password. SSO login does not require a local `api-credentials` entry — authentication is handled by the Signal18 GitLab OAuth flow.

To log in with SSO:

1. Click **Sign in with GitLab** on the replication-manager login page
2. Authenticate at gitlab.signal18.io (your Signal18 SSO account)
3. replication-manager validates your identity against the GitLab group membership for your registered instance namespace

The role and grants assigned to an SSO user are managed entirely through the replication-manager GUI and API — not through GitLab group roles. See [Cluster Role Sharing](../registration#cluster-role-sharing-with-external-users) for the full role and grant model.

### Logout of a Sign in with Cloud18 session (3.1.48)

When you signed in with **Sign in with Cloud18** (password, Google or GitLab at the Cloud18 sign-in page), **Logout** ends your Cloud18 session too: replication-manager closes it at the Cloud18 identity service, and you land on the login page, which asks you to sign in again, on this instance and on every other instance using Cloud18 sign-in. No "Do you want to log out?" page is shown any more.

If the Cloud18 identity service cannot be reached at that moment, it shows its own "Do you want to log out?" page: click **Logout** there, otherwise your Cloud18 session stays open and the next visit signs you in again.

A logout does not end your session at the identity provider behind Cloud18 (Google, GitLab): the next **Sign in with Google** can go through without asking for your password. Sign out of that provider to prevent it.

### Sign in with a partner's own account (partner instances)

A Cloud18 partner can let its customers sign in to its replication-manager with the account they already have with the partner, without creating a Cloud18 account. The login page of the partner's instance then shows one more button, with the partner's own text (for example *Sign up with* and the partner's name), above **Sign in with Cloud18**.

The button sends the browser through the Cloud18 identity service straight to the partner's sign-in page. At the first sign-in, Cloud18 creates the person's Cloud18 account from what the partner's identity provider sends (email, first and last name), with no form; the git account follows at the first login on Signal18's GitLab. The next sign-ins go straight in. **Sign in with Cloud18** and **Sign up** stay as they are. A person who already has a Cloud18 account with the same email is asked once to sign in with that account to link the two; accounts are never linked by email alone.

The button appears only where the login page already offers **Sign in with Cloud18** (a registered instance with a public https address and `cloud18-sso-login` on). On an instance where only Cloud18 logins are accepted, the login page shows the partner button beside **Sign in with Cloud18** instead of going straight to the Cloud18 sign-in page; a browser already signed in at Cloud18 still goes straight in.

| Setting | GUI (Global settings, Cloud) | Meaning |
|---|---|---|
| `cloud18-login-idp` | Partner Identity Provider | The alias of the partner's identity provider in the Cloud18 realm (letters, digits, dot, underscore, hyphen). Empty (default): no button. |
| `cloud18-login-idp-label` | Partner Sign-In Button | The button's text, 64 characters at most. Empty: *Sign in with your organization account*. |

Both are instance-wide settings (admin, global settings, no restart). Signal18's back office can set them for a partner's instance; set in the configuration file under `/etc`, they cannot be changed from the GUI or the API.

#### Procedure for a partner

1. **The partner sends Signal18** the connection details of its identity provider:
   - OpenID Connect: the issuer URL (its `/.well-known/openid-configuration`), a client id and a client secret of a confidential client created for Cloud18, scopes `openid email profile`; the tokens must carry `email` and `email_verified`.
   - or SAML 2.0: the identity provider metadata (URL or XML), the NameID in email format (or an email attribute), and the first and last name attributes.
   - Whether its identity provider verifies email addresses (if not, each customer confirms their email once at Cloud18).
2. **Signal18 declares the provider** in the Cloud18 realm under an alias chosen with the partner, hidden from the shared Cloud18 sign-in page (only the partner's button leads to it), with a first-login flow that shows no profile form and never links an existing account by email alone, and maps email, first name and last name.
3. **Signal18 gives the partner** the address to register on its side:
   - OpenID Connect redirect URI: `https://identity.cloud18.io/realms/cloud18/broker/<alias>/endpoint`
   - SAML: the service provider metadata `https://identity.cloud18.io/realms/cloud18/broker/<alias>/endpoint/descriptor` (entity id and assertion consumer service `https://identity.cloud18.io/realms/cloud18/broker/<alias>/endpoint`).
4. **The partner's instance gets** `cloud18-login-idp = "<alias>"` and `cloud18-login-idp-label = "Sign up with …"` (from Signal18's back office, or by the instance admin in Global settings, Cloud).
5. **Test** with a customer account: open the instance's login page, click the partner button, sign in at the partner, and check that you land in replication-manager signed in with that email.

---

## 2.5.6 Encrypt Your Clear Passwords

After changing the default passwords, encrypt them so they are not stored in clear text in your configuration files. replication-manager provides AES encryption for all password fields.

1. Generate an encryption key: `replication-manager keygen`
2. Encrypt each password: `replication-manager password`
3. Replace clear passwords in your configuration with the encrypted hashes

When an encryption key is detected at startup, encrypted passwords are automatically decrypted by the application — no further configuration change is required.

See [Security — Configuration Guide](/security/configuration-guide) for full details on key generation, password encryption, and secure deployment.

---

## 2.5.7 Summary

| Step | Action |
|---|---|
| 1 | Open `https://<host>:10005` |
| 2 | Log in as `admin` / `repman` |
| 3 | Change the `admin` and `dba` passwords — clears WARN0108 |
| 4 | Encrypt your clear passwords with `replication-manager keygen` and `replication-manager password` (see [Security](/security/configuration-guide)) |
| 5 | (Optional) Register the instance at gitlab.signal18.io to enable SSO and community plugins |
