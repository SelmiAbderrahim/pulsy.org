<h1 align="center"><img src="apps/web/public/favicon.svg" width="32" height="32" alt=""> Pulsy</h1>

<p align="center">
  <strong>Open-source uptime, server and API monitoring.</strong><br>
  Find out when a service fails before a customer opens a support ticket.
</p>

<p align="center">
  <strong><a href="https://pulsy.org/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=oss">Try Pulsy Cloud</a> · <a href="#quick-start">Self-host for free</a> · <a href="#documentation-and-resources">Documentation</a></strong>
</p>

<p align="center">
  <a href="LICENSE"><img alt="AGPL-3.0-or-later" src="https://img.shields.io/badge/license-AGPL--3.0--or--later-blue.svg"></a>
  <a href="https://github.com/SelmiAbderrahim/pulsy.org/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/SelmiAbderrahim/pulsy.org/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/SelmiAbderrahim/pulsy.org/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/SelmiAbderrahim/pulsy.org"></a>
  <a href="https://github.com/SelmiAbderrahim/pulsy.org/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/SelmiAbderrahim/pulsy.org?style=flat"></a>
</p>

![Pulsy dashboard showing six healthy monitors, one degraded service and one outage](docs/screenshots/dashboard.png)

## What is Pulsy?

Pulsy is an open-source uptime monitor for websites, APIs and Linux servers.
A health endpoint can return `200 OK` while its job queue is filling up. With Pulsy you can
check the queue depth in the JSON response, track response times and get an alert when either crosses a threshold.

Looking for a self-hosted Uptime Kuma alternative? Pulsy combines website downtime monitoring
with DNS and TCP checks, cron heartbeats, SSL expiry alerts and Linux server health.
Send notifications to your team and choose which services appear on your public status page.

## Choose how you run Pulsy

| | Self-hosted | Pulsy Cloud |
| --- | --- | --- |
| Best for | Control over your data and network | Managed monitoring |
| Hosting | Your server | Hosted by Pulsy |
| Setup | Run Docker Compose | Create an account and add monitors |
| Maintenance | You handle updates and backups | Pulsy manages the infrastructure |
| Pricing | Free software plus your infrastructure costs | Free, Pro and Team plans |
| Get started | **[Self-host Pulsy](#quick-start)** | **[Try Pulsy Cloud](https://pulsy.org/?utm_source=github&utm_medium=readme&utm_campaign=oss)** |

**Self-hosted Pulsy is free and fully featured.** You need no Cloud account. There are no subscription caps or paid unlocks. Technical safety and rate limits apply equally to everyone.

Prefer to spend your time building? Pulsy Cloud runs the monitoring infrastructure for you.
[Compare Cloud plans and limits](https://pulsy.org/pricing?utm_source=github&utm_medium=readme&utm_campaign=oss).

## Features

- **[Website and API monitoring](docs/uptime/http-checks.md)** — Check `GET`, `HEAD` or `POST` responses against status, header, body and JSON rules. Set credentials and redirect policies, flag [slow responses](docs/uptime/latency-alerts.md) and catch expiring TLS certificates.
- **[Linux server monitoring](docs/self-hosting/server-health-agent.md)** — Use the dependency-free Go agent to see CPU, RAM, swap, disk, load and uptime when investigating a slowdown.
- **[DNS and TCP checks](docs/uptime/dns-tcp.md) and [heartbeats](docs/uptime/heartbeat.md)** — Check that a hostname resolves and a port accepts connections. See when a scheduled backup last ran or missed its deadline.
- **[Incidents and alerts](docs/uptime/incidents.md)** — Group failures, acknowledge incidents, add notes and follow runbooks. Escalate in two steps by email, Slack, Discord, Telegram or signed v1 webhooks. [Maintenance windows and snoozes](docs/uptime/maintenance.md) defer alerts during planned work.
- **[Status pages](docs/uptime/status-communication.md) and [SLA reports](docs/sla-reports.md)** — Publish service updates on your open-source status page. Track [reliability objectives](docs/uptime/reliability.md) against duration-weighted history, daily aggregates and deployment annotations, and send monthly reports or download PDFs.
- **[Automation and integrations](docs/api/README.md)** — Manage monitors through the REST API, scrape authenticated Prometheus metrics or [preview and reconcile imports](docs/uptime/configuration-portability.md). Reuse templates, saved views and bulk actions. Expiring share links support previews and optional attribution without sharing private history, notification credentials or channels.
- **[Self-hosting and privacy](#production-security-checklist)** — Control retention and network access. Pulsy encrypts provider credentials, destinations, custom headers and signing secrets. The responsive dashboard includes Help, keyboard navigation, dark mode and local time zones. Choose English, French, German, Spanish or Arabic with right-to-left layout.

## See Pulsy in action

Open any screenshot at full size, [watch the 34-second incident walkthrough](https://www.youtube.com/watch?v=Lu0kyunYM4U) or [browse the captioned demos](https://pulsy.org/demos?utm_source=github&utm_medium=readme&utm_campaign=oss).

| Monitoring dashboard | Response-time history |
| --- | --- |
| [![Dashboard with monitor states and check history](docs/screenshots/dashboard.png)](docs/screenshots/dashboard.png) | [![Customer API overview with check success and response-time chart](docs/screenshots/monitor-detail.png)](docs/screenshots/monitor-detail.png) |
| **Incident alerts and delivery history** | **Public status page** |
| [![Customer API alert channels, email providers and delivery log](docs/screenshots/notifications.png)](docs/screenshots/notifications.png) | [![Acme status page with degraded performance, service updates and recent incidents](docs/screenshots/status-page.png)](docs/screenshots/status-page.png) |

## Quick start

Use Git, Make, OpenSSL and Docker Engine with the Compose plugin.
Start on a trusted machine. The web port is published on all interfaces by default.

**1. Clone Pulsy and prepare the environment file**

```bash
git clone https://github.com/SelmiAbderrahim/pulsy.org.git
cd pulsy.org
cp .env.example .env
chmod 600 .env
```

**2. Generate three independent values**

```bash
openssl rand -hex 32
openssl rand -base64 32
openssl rand -base64 32
```

Edit the existing entries in `.env`. Replace both occurrences of `DB_PASSWORD` with
the first output. Keep it URI-safe because Compose builds the connection URL from
`POSTGRES_PASSWORD`. Use the second output for `ENCRYPTION_KEY` and the third for
`BETTER_AUTH_SECRET`. Never commit this file.

```dotenv
POSTGRES_PASSWORD=DB_PASSWORD
DATABASE_URL=postgres://pulsy:DB_PASSWORD@postgres:5432/pulsy
ENCRYPTION_KEY=SECOND_OUTPUT
BETTER_AUTH_SECRET=THIRD_OUTPUT
```

**3. Start the stack**

```bash
make start
```

Open `http://localhost:3000` and create your account. Add a website you control
with **Quick add**, then open its overview to see the first check.
The server applies committed Drizzle migrations on startup. Use `make migrate` to run them explicitly.

<details>
<summary><strong>Optional local demo with sample monitors</strong></summary>

On an isolated local instance with signup enabled, run the following after startup.

```bash
make seed
```

Sign in with `demo@pulsy.org` and password `pulsy-demo-1234`.
These credentials are public. Skip seeding in production and remove any demo account
before exposing the instance.

</details>

Before going public, follow the [production security checklist](#production-security-checklist).
For prebuilt multi-architecture server and web images from GHCR, see the
[release Compose file](docker/docker-compose.ghcr.yml).

> Don't want to maintain a Docker deployment? [Start with Pulsy Cloud](https://pulsy.org/?utm_source=github&utm_medium=readme&utm_campaign=oss_quickstart).

## Who is Pulsy for?

- **SaaS founders** — [Monitor production APIs](https://pulsy.org/monitoring/api?utm_source=github&utm_medium=readme&utm_campaign=oss) to catch a slow checkout after a release.
- **Agencies** — [Watch client websites](https://pulsy.org/monitoring/website?utm_source=github&utm_medium=readme&utm_campaign=oss) and send each customer a monthly PDF.
- **Developers** — [Check an API response](https://pulsy.org/monitoring/api?utm_source=github&utm_medium=readme&utm_campaign=oss) and [detect a missed cron job](docs/self-hosting/heartbeat.md) even when the web server is up.
- **DevOps engineers** — [Monitor Linux servers](https://pulsy.org/monitoring/server?utm_source=github&utm_medium=readme&utm_campaign=oss) for disk pressure before a volume fills up.
- **Businesses** — [Publish a status page](https://pulsy.org/monitoring/status-page?utm_source=github&utm_medium=readme&utm_campaign=oss) so customers can follow an outage through recovery.

## Documentation and resources

| Task | Start here |
| --- | --- |
| Install and deploy | [Quick start](#quick-start) · [Deployment model](#deployment-model) · [Migrations](docs/self-hosting/migrations.md) |
| Configure monitors | [HTTP](docs/uptime/http-checks.md) · [DNS and TCP](docs/uptime/dns-tcp.md) · [Cron ingress](docs/self-hosting/heartbeat.md) |
| Connect a Linux host | [Install and maintain the server-health agent](docs/self-hosting/server-health-agent.md) |
| Configure notifications | [Incident escalation and recovery](docs/uptime/incidents.md) · [Maintenance](docs/uptime/maintenance.md) |
| Publish status | [Status pages](#public-status-pages) · [Custom domains and TLS](docs/custom-domain-status-pages.md) |
| Automate checks | [REST authentication](#rest-api) · [Endpoints and OpenAPI](docs/api/README.md) |
| Secure an instance | [Configuration](#configuration) · [Network policy](docs/self-hosting/ssrf.md) · [Security policy](SECURITY.md) |
| Troubleshoot | [Startup and checks](#troubleshooting) · [Community support](SUPPORT.md) |

## Architecture, development and configuration

### Deployment model

The default stack contains three containers:

| Service | Container | Host port | Purpose |
|---|---|---:|---|
| Web | `pulsy-web` | `3000` | Unprivileged nginx serving the React SPA and proxying `/api/*` |
| Server | `pulsy-server` | `4000` | Express, tRPC, better-auth, REST API, scheduler, and migrations |
| Database | `pulsy-postgres` | `5432` | PostgreSQL 16 |

The API and PostgreSQL host ports bind to `127.0.0.1`. The web service is the
public entry point. Put a TLS-terminating reverse proxy in front of it for
production. One PostgreSQL advisory-lock leader owns scheduled work across
server processes. Rate limits remain per process. Keep the default single-server
deployment unless you also account for shared request budgets and proxy trust.

Useful commands:

```bash
make start              # build and start the stack
make logs               # follow all service logs
make migrate            # apply committed migrations
make seed               # create demo data
make seed-superadmin    # create/promote the configured operator account
make test               # run server/db tests and the web build/test pipeline
make typecheck          # typecheck server/db and validate the web image
make stop               # stop the stack
```

See [database migrations](docs/self-hosting/migrations.md) before upgrading an
installation created by an early `drizzle-kit push` release.

### Production security checklist

- Keep `.env` outside version control and deployment archives. It is ignored by
  Git and Docker, while `.env.example` contains placeholders only.
- Keep `ENCRYPTION_KEY` stable and backed up. Rotating it makes previously
  encrypted provider credentials, notification targets, and custom header
  values unreadable.
- Use a unique `BETTER_AUTH_SECRET` and database password for every deployment.
- Terminate TLS at the edge and set `PUBLIC_WEB_URL` and `BETTER_AUTH_URL` to
  the browser-facing HTTPS origin. Add any extra origins to `TRUSTED_ORIGINS`.
- Registrations are open by default. Set `DISABLE_SIGNUP=true` for a private
  instance. Set `MONITOR_ALLOW_PRIVATE_NETWORKS=false` when accounts should
  reach only public targets. Private/LAN destinations are allowed by default.
  metadata and link-local addresses are always blocked. DNS is pinned at connect
  and every redirect is checked. See [network policy](docs/self-hosting/ssrf.md).
- Restrict access to PostgreSQL and the server port, keep images updated, and
  back up both PostgreSQL and the long-lived encryption key.
- Configure an outbound email provider if you require verification and password
  reset messages in production.

Security issues should be reported privately as described in
[SECURITY.md](SECURITY.md).

### Configuration

The root [`.env.example`](.env.example) is the deployment configuration
reference and the only environment-file template. Important groups include:

| Variables | Purpose |
|---|---|
| `POSTGRES_*`, `DATABASE_URL` | Database credentials and connection settings |
| `ENCRYPTION_KEY`, `BETTER_AUTH_SECRET` | Required application secrets |
| `PUBLIC_WEB_URL`, `BETTER_AUTH_URL`, `TRUSTED_ORIGINS` | Browser-facing auth/CORS trust |
| `DISABLE_SIGNUP`, `REQUIRE_EMAIL_VERIFICATION` | Registration and email-verification policy |
| `MONITOR_ALLOW_PRIVATE_NETWORKS` | Defaults to `true` for LAN targets. Metadata/link-local always blocked |
| `BLOCK_PRIVATE_TARGETS` | Deprecated alias: `true` denies private targets only when the new setting is absent |
| `TRUST_PROXY_HOPS` | Trusted reverse-proxy depth, default `1` |
| `RESEND_API_KEY`, `EMAIL_FROM` | Optional auth and operator email delivery |
| `CHECK_LOG_RETENTION_DAYS` | Defaults to `30` days for check logs, server metrics and reliability retention |
| `CHECK_CONCURRENCY`, `CLEANUP_BATCH_SIZE`, `DATABASE_POOL_MAX` | Probe concurrency, cleanup batches and connection pool |
| `AUTH_RATE_LIMIT_PER_MIN`, `TRPC_RATE_LIMIT_PER_MIN`, `NOTIFICATION_RETRY_DELAYS_MS` | Request ceilings and delivery retries |
| `API_V1_ENABLED`, `API_RATE_LIMIT_PER_MIN` | REST API switch and per-key rate limit |
| `VITE_APP_URL`, `CUSTOM_DOMAIN_*`, `DNS_RESOLVERS`, `CERTBOT_*` | Custom status-page domains and TLS provisioning |
| `VITE_SOURCE_CODE_URL` | Public corresponding source linked from every app route |

`VITE_*` values are compiled into the browser bundle. Rebuild the web image
after changing them. Before building a fork or a modified deployment, set
`VITE_SOURCE_CODE_URL` to the publicly reachable tag or commit containing the
exact source used for that deployment. The upstream repository URL is only the
default. For custom status-page domains, follow
[the complete operator guide](docs/custom-domain-status-pages.md).

### Public status pages

Status pages are explicit, publishable resources. Owners choose which monitors
appear, and the unauthenticated response exposes only monitor names, current
states, aggregate uptime/response time, page metadata, and recent incidents.
Monitor URLs, TLS details, owners, channels and credentials are not returned.
Owners can publish announcements and maintenance notices, enable compact history,
and configure double opt-in email subscriptions. Feed URLs provide RSS/Atom,
`status.json`, `badge.svg` and explicitly enabled `history.json` projections.

Pages can use an app-host URL such as `/status/<userId>/<slug>` or a verified
custom domain. Custom-domain TLS automation is optional host-side tooling under
[`ops/custom-domains/`](ops/custom-domains/README.md).

### REST API

The authenticated REST API is mounted at `/api/v1`. Create a key under
**API Keys** in the dashboard and send it as a Bearer token:

```bash
curl https://your-pulsy.example/api/v1/monitors \
  -H 'Authorization: Bearer pul_…'
```

Choose `read` for read-only clients or `full` for writes, with optional expiry.
Plaintext keys are shown once and only their SHA-256 hashes are stored. Revocation,
expiry, removal and banning the owner invalidate access. The
complete reference and OpenAPI document live in [`docs/api/`](docs/api/README.md).

### Architecture

Pulsy is a pnpm workspace:

```text
apps/web/      React 19 SPA (Vite, TanStack Router/Query, Tailwind, i18next)
apps/server/   Express API, tRPC, better-auth, REST routes, and scheduler
packages/db/   Drizzle schema, migrations, validation, and PostgreSQL client
docker/        Development and release container definitions
docs/          API, operations, testing, and feature documentation
ops/           Optional host-side custom-domain provisioner
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for request flows, trust boundaries, and
the data model.

### Development and testing

Complete the [quick start](#quick-start) first. Development is Docker-first. Do not run the application directly on the host.

```bash
make start
make migrate
make typecheck
make lint
make translations-check
make test
make agent-check
```

The test suite uses Vitest. Server and database integration tests run against
an isolated PostgreSQL database. Web tests run in the web Docker build. Coverage
configuration is maintained per workspace for focused coverage runs. See
[docs/TESTING.md](docs/TESTING.md) for details.

CI typechecks, tests, audits production dependencies, enforces ESLint and
translations, checks agent installation and runs browser acceptance with the real
60-second reporting interval. Separate workflows retain CodeQL and full-history
secret scanning. Containers contain source snapshots: rebuild with `make start`
before checks after edits. See [the agent guide](docs/self-hosting/server-health-agent.md),
[heartbeat ingress](docs/self-hosting/heartbeat.md) and [testing](docs/TESTING.md).

### Troubleshooting

- **Stack won't start?** Run `make logs` and check the four entries in `.env`. Confirm ports 3000, 4000 and 5432 are available. For an older database, read the [migration guide](docs/self-hosting/migrations.md) before changing the schema.
- **A healthy endpoint fails a check?** Test the monitor without saving it. Check the expected status, redirects and [response assertions](docs/uptime/http-checks.md).
- **Missing alerts?** Check delivery history under **Alerts**, then review snoozes, maintenance windows and escalation delays.

## Community, support and license

If Pulsy helps you catch an outage, a GitHub star helps other developers discover it.

Contributions are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md), follow
the [Code of Conduct](CODE_OF_CONDUCT.md), and use [SUPPORT.md](SUPPORT.md) to
choose the right help channel. Please never include credentials, private URLs,
or unredacted logs in an issue.

Report reproducible bugs and feature requests in [GitHub Issues](https://github.com/SelmiAbderrahim/pulsy.org/issues).
Report vulnerabilities privately to **security@pulsy.org** following [SECURITY.md](SECURITY.md).

### License

Pulsy is licensed under the GNU Affero General Public License, version 3 or any
later version (`AGPL-3.0-or-later`). See [LICENSE](LICENSE).

---

**Run Pulsy yourself, or let Pulsy Cloud handle the infrastructure.**

[Visit pulsy.org](https://pulsy.org/?utm_source=github&utm_medium=readme&utm_campaign=oss_footer)
