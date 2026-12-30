# Magpie Team Manager (`magpie-key-portal`)

English | [简体中文](README.zh-CN.md)

An all-in-one [Magpie](https://usemagpie.ai) page plugin for teams sharing a Magpie gateway: **self-service gateway keys (Email OTP & Feishu/Lark OAuth PKCE)**, **built-in model/quota/health overview**, **model degradation email alert subscriptions**, and **scheduled fingerprint checks** — with **zero external npm dependencies** (runs natively on Bun and Node.js ≥ 22.5).

## Features

- **Dual-Port Security Isolation**
  - **Admin Backend (`127.0.0.1:3496`, Magpie Web sidebar: Team Manager)**: Mounted via `magpie.page.service`, protected by Magpie Web authentication and a per-session `X-Portal-Admin-Token` injected into the sandboxed iframe. Loopback-only.
  - **Public Member Portal (`127.0.0.1:3497`, prefix `/_register`)**: Exposed behind Caddy / Nginx for team members. Admin routes are never mounted on this port.
- **Unified Identity, External Approval & 1:N Multi-Key Management**
  - **Email OTP (Zero-Dependency SMTP)**: Built-in SMTPS (465) and STARTTLS (587) client supporting `AUTH PLAIN` / `AUTH LOGIN`, built-in test email sender, strict domain allowlist, `+` alias blocking, and per-email / per-IP rate limits.
  - **Feishu / Lark OAuth + PKCE (`S256`)**: Supports `state` cookie binding, enterprise email & tenant ID (`allowedTenantKeys`) verification, and one-click offboarding sync that disables **all** keys owned by resigned or frozen members. Tokens are exchanged at the v2 endpoint, because v3 rejects correct PKCE verifiers with error 20049. Failed sign-ins are written to the audit log.
  - **External Email Approval Mode**: Internal domains and Feishu tenant members auto-pass, while external emails verify OTP and queue for manual admin approval with explicit Key Group and quota assignment.
  - **1:N Multi-Key Quotas**: Configure a global default key quota plus per-member overrides; members can self-issue labeled keys (e.g. `alice-work`, `alice-ci`) and rotate each key independently; admins can bind existing legacy gateway keys under a member.
- **Native Magpie Key Groups Integration**
  - Talks strictly to Magpie's loopback Management API (`/v1/magpie/admin/gateway-keys/*`) without editing `caller-keys.json`.
  - Clone permissions from any existing gateway key in one click, manage model allowlists, account-group exclusions (e.g. `!@group-id`), `quotas` access, cost/token budgets, and concurrency/session limits via disabled template anchor keys (`[portal-template] <group>`).
  - **Fail-Closed Default Guard**: Self-service key claiming refuses requests if no default template group is configured.
  - **Zero Plaintext Secret Storage**: Only `key_id` and masked previews are stored in SQLite; full `sk-magpie-key-...` values are returned once on creation or rotation.
- **Built-in Model, Quota & Health Overview**
  - Logged-in members inspect their own permitted models & client restrictions, live subscription quota windows, **Model Fingerprint** history timelines (per-account breakdown, top candidate confidences, per-sample TTFT table), and **Pelican Lab** artwork archives — without manually pasting gateway keys.
- **Multi-Account Degradation Email Alerts, Scheduled Fingerprints & Built-in Per-Account Pelican Checks**
  - **Per-Account Pool-Aware Alerting**: Silent baseline seeding on first run, edge-triggered alerts with cooldown across every active upstream account, distinguishing partial degradation (`1/2`) from full pool degradation (`2/2`), and suppressing misleading member recovery emails until all permitted active accounts recover.
  - **Role-Scoped Delivery**: Admins receive full per-account status tables (real upstream accounts + predictions/errors); members self-subscribe per model in the portal and receive redacted pool scope (`Account #1 / #2`) strictly filtered by their active keys and `!@accountGroup` exclusions.
  - **Scheduled Fingerprint Runs**: Configure target models, cadence (hours), and per-active-account expansion to automatically invoke a local `@magpie-community/page-fingerprint` service over loopback (`127.0.0.1:3488`).
  - **Built-in Per-Account Pelican Runner**: Runs scheduled or on-demand pelican animation benchmarks directly against the loopback Magpie gateway using `X-Magpie-Account` to pin every active upstream account, archives per-account HTML/SVG artworks locally, and feeds per-account failure/recovery alerts into the same notification engine.

## Optional Companion Plugins

All portal, SMTP, OAuth, SQLite, alerting, scheduling, and per-account Pelican benchmark capabilities are built directly into this plugin with zero npm dependencies. Optional companion plugins add extra data sources when installed:

| Companion Plugin | Role | Behavior if Not Installed |
|---|---|---|
| `@magpie-community/page-fingerprint` | Runs model fingerprint sampling (`127.0.0.1:3488`, writes `fingerprint/jobs/*.json`) | Fingerprint charts and scheduled fingerprint runs stay unavailable; all other features work normally |
| Pelican Lab (`pelican-bench`) | Optional legacy default-routed archives (`pelican-bench/monitor.json`), merged automatically if present | Not required — built-in per-account Pelican runner works standalone |

## Installation & Setup

### 1. Install on your Magpie gateway host

```bash
magpie plugin add github:Boomboomdunce/magpie-key-portal
```

### 2. Create a minimal-privilege local admin key

Create a dedicated gateway key with no model permissions and `admin=local` only:

```bash
magpie gateway-key add key-portal-admin
# Save the printed key ID and sk-magpie-key-... secret
magpie gateway-key models <key-id> none
magpie gateway-key admin <key-id> local
```

### 3. Reverse-proxy only the Public Portal port (`:3497`)

Example Caddy configuration (never expose `:3496`):

```caddyfile
redir /_register /_register/ 302
handle /_register/* {
	reverse_proxy 127.0.0.1:3497
}
```

### 4. Configure in Magpie Web

Open Magpie Web → sidebar **Team Manager**:
1. **Overview & Connection**: Paste the `admin=local` key, test the connection, and set the public portal / gateway URLs.
2. **Template Groups & Permissions**: Clone permissions from an existing key or define a new group, then mark it as the default group.
3. **Email SMTP & Feishu**: Set allowed company domains, configure SMTP (465/587) and/or Feishu OAuth, and verify with the built-in test tools.
4. **Health Monitor & Alerts** *(optional)*: Set admin alert emails, enable member self-subscriptions, and configure scheduled fingerprint checks.

### Optional: Standalone CLI

```bash
PORTAL_ADMIN_PORT=3496 \
PORTAL_PUBLIC_PORT=3497 \
PORTAL_PREFIX=/_register \
MAGPIE_GATEWAY_URL=http://127.0.0.1:3425 \
node server/cli.mjs
```

## Security Model

- Admin port binds `127.0.0.1:3496` only and requires `X-Portal-Admin-Token`.
- Public port (`127.0.0.1:3497`) mounts no admin endpoints; POST mutations require same-origin + `X-Portal-Action: 1`.
- Scheduled fingerprint triggers enforce loopback-only target URLs (`127.0.0.1` / `localhost` / `::1`).
- Config secrets (`adminKey`, SMTP password, Feishu App Secret) are stored in `config.json` (`0600`) and redacted in all API responses.

## Testing

Zero-dependency test suites run on both Node.js (≥ 22.5) and Bun:

```bash
npm test
# or
bun test
```

## License

MIT
