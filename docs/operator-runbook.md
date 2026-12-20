# Operator runbook — billing + metering deployment

Concrete steps to bring the Phase B billing pipeline live: deploy
self-hosted Lago, connect Stripe, deploy the two metering services,
configure login-ui, define the first SKUs, and run an end-to-end smoke
test. Run the steps top-to-bottom on a fresh environment; resume from
the matching section when re-running parts.

> All the code is merged. This runbook is the missing operator-side work
> — accounts, secrets, deployments, and Lago configuration.

- **Design context:** [`agentic-posture.md`](agentic-posture.md#usage-accounting),
  [identity-platform-go ADR-0019](https://github.com/jedi-knights/identity-platform-go/blob/main/docs/adr/0019-usage-accounting-and-billing.md)
- **Design-time sequence:** [`billing-and-metering-setup.md`](billing-and-metering-setup.md)
- **Per-project pages:** [`jk-metering`](jk-metering.md)

## Pipeline once everything is live

```mermaid
graph LR
    User[End user] -->|sign up| LUI[login-ui]
    LUI -->|list plans| Lago[(self-hosted Lago<br/>on Fly.io)]
    LUI -->|Checkout session| Stripe[(Stripe<br/>Checkout • Tax)]
    User -->|card| Stripe
    Stripe -.webhook.-> Lago

    User -->|tool call + bearer| MCP[jk-mcp-* / auth-server]
    User -->|web app event| Ingest[jk-metering-ingest]
    MCP -->|audit| Audit[(audit_events)]
    Ingest -->|audit| Audit
    Audit --> Meter[jk-metering<br/>worker]
    Meter -->|usage events| Lago
    Lago -->|invoice| Stripe
    Stripe -.charge result.-> Lago
```

## 0. Prerequisites

- Fly.io org with billing enabled
- Stripe account (start in test mode; flip to live last)
- `flyctl` and `gh` CLIs authenticated
- `psql` for one Lago admin task that doesn't fit in `fly ssh`
- Domain on the gateway (e.g. `auth.jediknights.dev`) — referenced by
  the JWKS URL and the Stripe success/cancel URLs

Decide once, write down:

| Decision | Recommended default | Why |
|---|---|---|
| Lago region | `iad` | Matches existing identity services |
| Stripe mode | test until end-to-end smoke passes | Test invoices stay separate from real |
| Billing identity | `subject` | "User owns the cost" per ADR-0019 |
| Polling interval | 5 s | Worker default; tighten when billing latency matters |
| Currency | USD | Switch in step 5 if different |

## 1. Stripe setup

Test mode unless noted.

```bash
# Toggle test mode at https://dashboard.stripe.com (top-right)
```

1. **Enable products** in the Stripe dashboard:
   - **Stripe Checkout** (Settings → Payments → Checkout) — default config is fine
   - **Customer Portal** (Settings → Billing → Customer portal) — allow:
     card update ✅, invoice history ✅, subscription cancellation per
     business rules
   - **Stripe Tax** (Settings → Tax) — register origin address, set
     automatic tax to ON

2. **Create a restricted API key** at Developers → API keys:
   - **Permissions:** Customers (write), PaymentMethods (write),
     PaymentIntents (write), Invoices (write), Subscriptions (write),
     Webhooks (read).
   - Save the secret as `STRIPE_API_KEY_TEST` in your password manager.

3. **Configure a webhook endpoint pointing at Lago** (you'll set the
   exact URL after Lago deploys in step 2; come back to this then):
   - Endpoint URL: `https://<lago-api-host>/webhooks/stripe/<lago-org-id>`
     — Lago's webhook route is org-scoped (`POST /webhooks/stripe/:organization_id`
     in `rails routes`); a bare `/webhooks/stripe` returns 404. Get the
     org id from Lago admin (Settings → Organization) or via
     `fly ssh console -a jk-lago-api -C "bundle exec rails runner 'puts Organization.pluck(:name, :id)'"`.
     Example with fly.dev defaults from §2:
     `https://jk-lago-api.fly.dev/webhooks/stripe/<lago-org-id>`.
   - Events: `checkout.session.completed`,
     `invoice.payment_succeeded`, `invoice.payment_failed`,
     `customer.subscription.updated`,
     `customer.subscription.deleted`
   - Save the webhook signing secret as `STRIPE_WEBHOOK_SECRET_TEST`.

## 2. Deploy self-hosted Lago to Fly.io

Lago ships three Docker images. Four Fly apps total (two Lago Rails
apps + admin UI + Postgres), plus an Upstash Redis for the Sidekiq
queue.

**Naming.** `lago-api`, `lago-worker`, and `lago-front` are all
globally-taken app names on Fly. Use the `jk-lago-*` prefix that
matches the rest of the jedi-knights suite. `lago-pg` was still free
at time of writing but is grabbed here without the prefix — rename to
`jk-lago-pg` if it clashes at deploy time.

**URLs.** These steps deploy against Fly's default `*.fly.dev`
hostnames. If you own a domain and want branded URLs, add a `CNAME`
after §2.7 and run `fly certs create` per app — then rotate the
`LAGO_API_URL` / `LAGO_FRONT_URL` / `API_URL` secrets and redeploy.
The Stripe webhook URL (§3) needs to be updated in lock-step.

### 2.1a Provision Postgres

Lago's canonical `docker-compose.yml` runs `getlago/postgres-partman`,
not vanilla Postgres — the image bundles `pg_partman` for partitioning
the `events` table. `fly postgres create` provisions vanilla Postgres
and Lago's migrations expect the partman extension, so deploy the
partman image as its own Fly app instead.

**Wrap the entrypoint.** Two Fly-side gotchas stack on this image:

1. Fly mounts volumes as `root:root 0755` on every boot, overriding
   any filesystem-level ownership you set. `postgres:alpine`'s
   `docker-entrypoint.sh` `gosu`s to the `postgres` user before
   creating `$PGDATA`, so it cannot `mkdir` a subdir of a root-owned
   mount root — the machine restart-loops on `Permission denied`.
2. `$PGDATA` cannot point at the mount root itself, because the ext4
   filesystem leaves a `lost+found` there and `initdb` refuses to
   initialize a non-empty directory.

Fix both by (a) using a subdirectory for `$PGDATA` and (b) building a
tiny wrapper image that chowns the mount before delegating to the
stock entrypoint.

```bash
mkdir -p /tmp/lago-pg-build && cd /tmp/lago-pg-build

cat > Dockerfile <<'DOCKERFILE'
FROM getlago/postgres-partman:15.0-alpine
USER root
COPY entrypoint.sh /usr/local/bin/wrapped-entrypoint.sh
RUN chmod +x /usr/local/bin/wrapped-entrypoint.sh
ENTRYPOINT ["/usr/local/bin/wrapped-entrypoint.sh"]
CMD ["postgres"]
DOCKERFILE

cat > entrypoint.sh <<'SH'
#!/bin/sh
set -e
# Fly re-chowns the mount root to root:root on every boot; fix it here
# before the stock entrypoint drops privileges to `postgres`.
chown -R postgres:postgres /data/postgres
chmod 0700 /data/postgres
exec docker-entrypoint.sh "$@"
SH

cat > fly.toml <<'TOML'
app = "lago-pg"
primary_region = "iad"

[build]
  dockerfile = "Dockerfile"

[env]
  POSTGRES_DB = "lago"
  POSTGRES_USER = "lago"
  # PGDATA must be a subdir of the mount, not the mount root itself
  # (initdb refuses non-empty dirs; the mount root has lost+found).
  PGDATA = "/data/postgres/pgdata"

[mounts]
  source = "lago_pg_data"
  destination = "/data/postgres"

[[vm]]
  cpu_kind = "shared"
  cpus = 1
  memory = "1gb"
TOML

fly apps create lago-pg --org <your-org>
fly volumes create lago_pg_data -a lago-pg --region iad --size 10 --yes

POSTGRES_PASSWORD="$(openssl rand -hex 32)"
fly secrets -a lago-pg set POSTGRES_PASSWORD="$POSTGRES_PASSWORD"

fly deploy -a lago-pg -c fly.toml --remote-only

# Construct the DATABASE_URL for downstream apps. Fly's 6PN routes any
# TCP port on <app>.internal automatically; no public listener needed.
DATABASE_URL="postgres://lago:${POSTGRES_PASSWORD}@lago-pg.internal:5432/lago"
```

Trade-off: this Postgres is single-instance with a volume. There's no
Fly-managed HA or automated backup. Schedule `pg_dump` to object
storage as a follow-up, or accept the trade for the (small) billing
volume Phase B starts at. Switching to managed Postgres later means
re-deploying with a `pg_dump | psql` migration — straightforward but
not zero-downtime.

### 2.1b Provision Redis

```bash
fly redis create --name lago-redis --region iad --org <your-org> \
  --plan "Pay-as-you-go" --disable-eviction --no-replicas
# Interactive: answer `n` to the ProdPack ($200/mo) prompt.
# This flag cannot be scripted around; the command needs a TTY.

# Note the REDIS_URL from the output — save it to your vault.
REDIS_URL="redis://default:<password>@fly-lago-redis.upstash.io:6379"
```

**Pricing watch.** Pay-as-you-go is $0.20 per 100K commands, and
Sidekiq polls Redis constantly. On any real workload this beats the
$10/mo Fixed 250MB plan within days. Migrate with `fly redis update
--plan "Fixed 250MB"` after §2.6 smoke passes.

### 2.2 Generate encryption keys

Lago needs three encryption secrets and an RSA signing key.

```bash
LAGO_RSA_PRIVATE_KEY="$(openssl genrsa 2048 | openssl base64 -A)"
ENCRYPTION_PRIMARY_KEY="$(openssl rand -hex 32)"
ENCRYPTION_DETERMINISTIC_KEY="$(openssl rand -hex 32)"
ENCRYPTION_KEY_DERIVATION_SALT="$(openssl rand -hex 32)"
SECRET_KEY_BASE="$(openssl rand -hex 64)"
```

Save all five plus `POSTGRES_PASSWORD`, `REDIS_URL`, `DATABASE_URL`,
and `STRIPE_API_KEY_TEST` to a vault — Fly's secret store is
write-only, so a lost value cannot be recovered without a key rotation
that invalidates every issued JWT.

### 2.3 Deploy jk-lago-api

```bash
fly apps create jk-lago-api --org <your-org>
fly secrets -a jk-lago-api set \
  DATABASE_URL="$DATABASE_URL" \
  REDIS_URL="$REDIS_URL" \
  LAGO_RSA_PRIVATE_KEY="$LAGO_RSA_PRIVATE_KEY" \
  ENCRYPTION_PRIMARY_KEY="$ENCRYPTION_PRIMARY_KEY" \
  ENCRYPTION_DETERMINISTIC_KEY="$ENCRYPTION_DETERMINISTIC_KEY" \
  ENCRYPTION_KEY_DERIVATION_SALT="$ENCRYPTION_KEY_DERIVATION_SALT" \
  SECRET_KEY_BASE="$SECRET_KEY_BASE" \
  LAGO_FROM_EMAIL="noreply@jk-lago-api.fly.dev" \
  LAGO_API_URL="https://jk-lago-api.fly.dev" \
  LAGO_FRONT_URL="https://jk-lago-front.fly.dev"

# Minimal fly.toml. Pin to an explicit Lago release — there is no
# floating `v1` tag on Docker Hub; bump this when upgrading.
cat > /tmp/jk-lago-api.fly.toml <<'TOML'
app = "jk-lago-api"
primary_region = "iad"

[build]
  image = "getlago/api:v1.48.1"

# RAILS_ENV=production is load-bearing: the image defaults to
# `development`, which references the dotenv-rails and annotate_rb
# gems that only exist in the development bundle. Rails will abort at
# boot without this. LAGO_DISABLE_SEGMENT keeps analytics quiet.
[env]
  RAILS_ENV = "production"
  RAILS_LOG_TO_STDOUT = "true"
  LAGO_DISABLE_SEGMENT = "true"

[http_service]
  internal_port = 3000
  force_https = true
  auto_stop_machines = false
  auto_start_machines = true
  min_machines_running = 1

  [[http_service.checks]]
    grace_period = "60s"     # Rails boot is slow; short grace churns
    interval = "15s"
    method = "GET"
    timeout = "10s"
    path = "/health"

[[vm]]
  cpu_kind = "shared"
  cpus = 1
  memory = "1gb"
TOML
fly deploy -a jk-lago-api -c /tmp/jk-lago-api.fly.toml --remote-only

# Run Lago's DB migration once. The `lago` database is created by
# postgres-partman on first boot from POSTGRES_DB; only the schema
# needs bootstrapping here.
fly ssh console -a jk-lago-api -C "bundle exec rails db:migrate"

# Seed the four Lago roles (Admin, Finance, Manager, Accountant).
# Without this, `UsersService#register_from_email` raises
# ActiveRecord::RecordNotFound on `Role.admins.first!` inside the
# signup transaction, and the entire signup rolls back — the front-end
# form silently fails and the DB stays at 0 users / 0 orgs.
#
# Side effect: Lago's db/seeds.rb also seeds a demo organization named
# "Hooli" (UUID 11111111-2222-3333-4444-555555555555) with sample
# billable metrics, plans, add-ons, an invoice, and a credit note.
# **Hooli is permanent in v1.48 — there is no supported way to delete
# it.** Verified: no DELETE route on `/api/v1/organizations` or
# `/admin/organizations`, no `Organizations::DestroyService` (the
# services directory only ships `create_service.rb` and
# `update_service.rb`), no admin UI path. Direct SQL cascade is
# blocked by `entitlement_entitlements` → `entitlement_entitlement_values`
# and other FK relationships that lack `dependent: :destroy`;
# bypassing with `SET session_replication_role = 'replica'` needs
# SUPERUSER which Fly's managed Postgres does not grant. Accept it as
# harmless clutter — real signups get a different UUID and Hooli
# never appears in any user's org switcher unless they are explicitly
# added as a member.
fly ssh console -a jk-lago-api -C "bundle exec rails db:seed"
```

### 2.4 Deploy jk-lago-worker (background jobs)

Same image and same secret set as `jk-lago-api`, with an overridden
CMD to run the worker script:

```bash
fly apps create jk-lago-worker --org <your-org>
# Re-run the same `fly secrets set` block from §2.3, targeting
# jk-lago-worker. There is no cross-app secret copy on Fly.

cat > /tmp/jk-lago-worker.fly.toml <<'TOML'
app = "jk-lago-worker"
primary_region = "iad"

[build]
  image = "getlago/api:v1.48.1"

[env]
  RAILS_ENV = "production"
  RAILS_LOG_TO_STDOUT = "true"
  LAGO_DISABLE_SEGMENT = "true"

# Overrides the image's default CMD (which starts the Rails server).
# The image has no ENTRYPOINT, so [processes] fully replaces CMD.
[processes]
  app = "./scripts/start.worker.sh"

[[vm]]
  cpu_kind = "shared"
  cpus = 1
  memory = "512mb"

[[restart]]
  policy = "always"
TOML
fly deploy -a jk-lago-worker -c /tmp/jk-lago-worker.fly.toml --remote-only
```

### 2.5 Deploy jk-lago-front (admin UI)

```bash
fly apps create jk-lago-front --org <your-org>
fly secrets -a jk-lago-front set \
  API_URL="https://jk-lago-api.fly.dev" \
  APP_ENV="production"

cat > /tmp/jk-lago-front.fly.toml <<'TOML'
app = "jk-lago-front"
primary_region = "iad"

[build]
  image = "getlago/front:v1.48.1"

[http_service]
  internal_port = 80
  force_https = true
  auto_stop_machines = false
  auto_start_machines = true
  min_machines_running = 1

  [[http_service.checks]]
    grace_period = "30s"
    interval = "15s"
    method = "GET"
    timeout = "5s"
    path = "/"

[[vm]]
  cpu_kind = "shared"
  cpus = 1
  memory = "256mb"
TOML
fly deploy -a jk-lago-front -c /tmp/jk-lago-front.fly.toml --remote-only
```

### 2.6 First-run smoke

```bash
curl -fsS https://jk-lago-api.fly.dev/health
# {"version":"v1.48.1","github_url":"...","message":"Success"}
```

Open `https://jk-lago-front.fly.dev` and sign up **immediately** — the
first account to register becomes the admin. The URL is publicly
reachable; treat that time window as sensitive.

### 2.7 Mint a Lago API key

Lago admin → Settings → API keys → Create. Save as `LAGO_API_KEY` in
the vault — every downstream service needs it.

## 3. Connect Stripe to Lago

In Lago admin:

1. **Settings → Integrations → Add Stripe.**
2. Paste `STRIPE_API_KEY_TEST` and the webhook signing secret from
   step 1.3.
3. Click Test connection.
4. Go back to the Stripe dashboard webhook from step 1.3; the URL is
   now `https://jk-lago-api.fly.dev/webhooks/stripe/<lago-org-id>`
   (or your custom domain if you attached one after §2.7). Confirm the
   endpoint shows recent successful pings.

## 4. Deploy the metering services

Both binaries live in [`jedi-knights/jk-metering`](https://github.com/jedi-knights/jk-metering)
and share one Dockerfile. The worker has no public listener; the
ingest service runs HTTP behind the gateway.

### 4.1 Worker — `jk-metering`

```bash
cd /path/to/jk-metering
fly apps create jk-metering --org <your-org>
fly secrets -a jk-metering set \
  METERING_AUDIT_DSN="<identity audit_events DSN>" \
  METERING_LAGO_BASE_URL="http://jk-lago-api.internal:3000" \
  METERING_LAGO_API_KEY="$LAGO_API_KEY"
fly deploy -a jk-metering --remote-only -c fly.toml
```

The `audit_events` table is whatever Postgres the identity services
write to via `go-platform/audit/durable`. It can be the
identity-platform-go DB or its own dedicated Postgres.

### 4.2 Ingest — `jk-metering-ingest`

```bash
fly apps create jk-metering-ingest --org <your-org>
fly secrets -a jk-metering-ingest set \
  METERING_AUDIT_DSN="<identity audit_events DSN>" \
  METERING_INGEST_JWKS_URL="http://jk-auth-server.internal:8080/.well-known/jwks.json" \
  METERING_INGEST_EXPECTED_ISSUER="identity-platform"
fly deploy -a jk-metering-ingest --remote-only -c fly.ingest.toml
```

**On the JWKS URL.** Internal over Fly's 6PN (HTTP, port `8080` per
`fly.auth-server.toml`) is preferred: no public-routing dependency, no
TLS termination in the path, and the JWKS document is cached in the
ingest for an hour so latency is irrelevant. Use the public
`https://auth.jediknights.dev/.well-known/jwks.json` only if you have
a specific reason to bypass 6PN.

**On the expected issuer.** The value must match exactly what
`jk-auth-server` mints into the `iss` claim of access tokens, which
comes from `AUTH_JWT_ISSUER` on that service. The deployed setting is
the bare string `identity-platform` (see `fly.auth-server.toml`, and
where the value flows in through `container.go` →
`NewRS256TokenGenerator(keys, cfg.JWT.Issuer, cfg.JWT.Audience)`). If
the platform later switches to an OIDC-compliant URL issuer, update
both `AUTH_JWT_ISSUER` on the auth-server *and* this value in
lock-step — a mismatch fails every token verification silently at the
ingest.

Route `https://auth.jediknights.dev/metering/events` →
`jk-metering-ingest:8090` on the `jk-api-gateway`.

## 5. Wire login-ui to Lago

```bash
fly secrets -a login-ui set \
  LOGIN_UI_BILLING_LAGO_URL="http://jk-lago-api.internal:3000" \
  LOGIN_UI_BILLING_LAGO_API_KEY="$LAGO_API_KEY" \
  LOGIN_UI_BILLING_SUCCESS_URL="https://auth.jediknights.dev/billing/portal?subject={CHECKOUT_SESSION_SUBJECT}" \
  LOGIN_UI_BILLING_CANCEL_URL="https://auth.jediknights.dev/billing/plans?subject={CHECKOUT_SESSION_SUBJECT}"
fly deploy -a login-ui --remote-only
```

Replace `{CHECKOUT_SESSION_SUBJECT}` with whatever Lago substitutes for
the customer's external ID in URLs — check the Lago docs for the exact
placeholder syntax.

## 6. First SKUs in Lago

Set up enough Lago configuration to bill one full SKU shape per
category, so the smoke test exercises every audit event_type the
portfolio currently emits.

### 6.1 Billable metrics

In Lago admin → Billable metrics → Create one per row:

| Code | Aggregation | Filter |
|---|---|---|
| `mcp_tool_call` | count | `event_type = tool_invoked` |
| `nwsl_server_use` | count | `resource_parent = jk-mcp-nwsl` |
| `auth_token_issuance` | count | `resource_kind = token` AND `action = issue` |
| `webapp_feature_use` | count | `resource_kind = feature` |

Each metric reads against the single `usage` event code that
`jk-metering` emits — Lago discriminates entirely via filters.

### 6.2 Plans

In Lago admin → Plans → Create three plans:

- **Free** ($0/mo). Add every billable metric from 6.1 with a generous
  free quota and no overage.
- **Starter (PAYG)** ($0/mo). Add billable metrics with `standard`
  per-unit pricing, no minimums.
- **Pro** (e.g. $19/mo). Flat fee + generous included quotas + overage
  at Starter pricing.

## 7. End-to-end smoke

The acceptance scenario for Phase B. Run it as a new user in test mode.

```bash
# 1. Sign up via login-ui (creates a user in identity-service).
open https://auth.jediknights.dev/sign-up

# 2. Sign in (the identity-service emits user_authenticated).
# 3. Land on /billing/plans?subject=<user-id>.
# 4. Pick Starter → POST /billing/checkout → redirect to Stripe Checkout.
# 5. Pay with Stripe test card 4242 4242 4242 4242, any future date, any CVC.
# 6. Stripe webhook → Lago → subscription provisioned.

# 7. Obtain an access token (client-credentials for a test agent
#    registered in client-registry-service with actor_type=agent).
curl -sX POST https://auth.jediknights.dev/oauth/token \
  -d grant_type=client_credentials -d client_id=<id> -d client_secret=<secret>

# 8. Call an MCP tool with the bearer token.
# 9. Verify the audit_events row.
psql "$AUDIT_DSN" -c "SELECT event_id, event_type, actor_type, resource_path
                       FROM audit_events ORDER BY created_at DESC LIMIT 5"

# 10. Within METERING_METERING_POLL_INTERVAL_SECONDS (5s default), the
#     row's consumed_at goes non-null. Confirm a matching event in Lago:
open https://jk-lago-front.fly.dev  # Events → filter by subject
```

Then advance Lago's clock (admin → Subscriptions → … → Issue invoice
now in test mode) and confirm Stripe shows a charge against the test
card.

## 8. Flip to live mode

After the test-mode smoke passes:

1. Generate a **live** Stripe restricted API key + webhook signing
   secret.
2. `fly secrets -a jk-lago-api set STRIPE_API_KEY=$STRIPE_API_KEY_LIVE
   STRIPE_WEBHOOK_SECRET=$STRIPE_WEBHOOK_SECRET_LIVE` and redeploy.
3. Update the Lago Stripe integration to use the live key.
4. Stripe will require activation (business details, bank account) —
   complete that in the Stripe dashboard.

## 9. Operations

### Monitoring

- **`jk-metering` worker.** Watch the `Skipped` and `Failed` counters
  exposed on the `Stats()` snapshot; emit them as Prometheus / OTel
  metrics in the follow-up that adds OTel.
- **`audit_events` table size.** A consumed row stays in the table —
  add a periodic prune in a future iteration, or set up Postgres
  partition-by-week now.
- **Lago dashboards.** Lago admin → Analytics shows invoiced amount,
  active subscriptions, MRR.
- **Stripe radar.** Card-decline patterns surface here, not in Lago.

### Key rotation

- **Lago API key.** Mint a new key in Lago admin, set it on every
  consumer (`jk-metering`, `jk-metering-ingest` (if it ever calls
  Lago — today it does not), `login-ui`), then revoke the old one in
  Lago admin.
- **Stripe API key.** Generate the new restricted key, update on Lago
  (`fly secrets -a jk-lago-api set`), redeploy `jk-lago-api`, revoke
  the old key.
- **Stripe webhook secret.** Roll the new one into Lago via the same
  Settings → Integrations form; old webhook calls fail-fast.

### Scaling

- **`jk-metering` worker.** One process is enough through several
  hundred events/second on a `shared-cpu-1x`. When lag grows past a
  full polling interval, add machines and Postgres will round-robin
  via `SKIP LOCKED` on the partial index (`audit_events_unconsumed`).
- **`jk-metering-ingest`.** Stateless; scale on request rate. Behind
  the gateway, the rate limit is the natural ceiling.
- **Lago.** `jk-lago-api` scales horizontally; `jk-lago-worker` is
  per-process — add more instances when the Sidekiq queue grows.

## 10. Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| `jk-metering` logs "no billing identity" | Event missing `subject_id`, `client_id`, and `actor_id` | Inspect the row — emitter bug |
| Lago events never arrive | Worker can't reach Lago | `fly logs -a jk-metering` for `POST /api/v1/events` errors |
| Lago events arrive but stay "pending" | Lago worker is down | `fly status -a jk-lago-worker` |
| Checkout works, no invoice | Stripe webhook misconfigured | Stripe dashboard → Webhooks → recent attempts |
| Invoice raised, no charge | Stripe Tax not configured for region | Stripe Tax → Registrations |
| `consumed_at` never set after Lago push | DB connection lost mid-tick | `jk-metering` will retry; verify Lago dedupes on retry |
| `/billing/plans` shows empty | Lago has no active plans, or `LOGIN_UI_BILLING_LAGO_API_KEY` is unset | `curl -H "Authorization: Bearer $LAGO_API_KEY" .../api/v1/plans` |
| `/billing/checkout` returns 500 | Lago can't reach Stripe | `fly logs -a jk-lago-api` |

### verify-metering pipeline probe

The daily workflow in [`jk-metering/.github/workflows/verify-metering.yml`](https://github.com/jedi-knights/jk-metering/blob/main/.github/workflows/verify-metering.yml)
runs `scripts/verify-metering.sh` against staging. A failed scheduled
run files an issue on `jk-metering` tagged `ops`/`metering` with a link
to the Actions run. Interpret the failure by locating the step that
exited non-zero in the Actions log and mapping it below.

**Exit codes.** `0` verified; `1` real pipeline failure (step-specific
detail on stderr); `2` configuration error (missing secret, variable,
or binary on the runner).

**Workflow setup steps** (fire before the script):

| Step | Failure signal | Likely cause | First check |
|---|---|---|---|
| Set up flyctl | action step red | GitHub Marketplace or Fly outage | https://status.flyio.net |
| Open MPG proxy to audit Postgres | `flyctl mpg proxy did not bind localhost:5432 within 15s` | `FLY_API_TOKEN` revoked or missing; `METERING_AUDIT_PG_CLUSTER_ID` points at the wrong cluster; MPG cluster unavailable | `fly mpg list` with the same token; verify cluster ID matches `jk-identity-pg` |
| Install psql client | apt-get failure | GitHub-hosted runner image regression | Rerun; if persistent, pin a specific `ubuntu-24.04` runner |

**Script steps** (`scripts/verify-metering.sh`, four steps):

| Step | Failure signal on stderr | Likely cause | First check |
|---|---|---|---|
| 1/4 emit | `ingest returned <code>, expected 202` | `jk-metering-ingest` is down, auth broken, or payload rejected | `fly status -a jk-metering-ingest`; `fly logs -a jk-metering-ingest`; verify `METERING_TEST_TOKEN` has `metering:emit` scope and is signed by the current JWKS |
| 2/4 locate audit row | `no audit_events row found for probe_id=X after Ns` | Ingest returned 202 but durable sink failed to persist, OR `METERING_AUDIT_DSN` points at a different database than ingest writes to | `fly logs -a jk-metering-ingest` for `durable sink: insert` errors; confirm the DSN in the secret matches `jk-identity-pg` / `audit_events` |
| 3/4 wait for consumed_at | `worker did not set consumed_at within Ns (event_id=X)` | Row is in `audit_events` but the worker is not draining — process down, stuck, or lag past the poll interval | `fly status -a jk-metering`; `fly logs -a jk-metering --no-tail \| grep heartbeat \| tail -5` — zero deltas on consecutive heartbeats confirms a stall |
| 4/4 Lago lookup | `Lago returned <code>` or `expected 1 Lago event, got <n>` | Worker drained the row but Lago rejected the push (schema mismatch), or Lago API unreachable, or the event was deduped against a prior probe with the same `transaction_id` | `fly status -a jk-lago-api`; `fly logs -a jk-metering` for `POST /api/v1/events` responses; verify Lago has the billable metric filter excluding `event_type=verify.probe` (otherwise probes hit real invoices — see §6) |

**Behavioral notes:**

- Manual `workflow_dispatch` failures do **not** file an issue. Use the
  Actions log directly while iterating on fixes.
- The script emits one real `audit_events` row and one real Lago event
  per run. Filter `event_type=verify.probe` out of any billable-metric
  Lago filter so probes do not inflate invoices.
- Each run uses a fresh `probe_id` (`probe-<unix-ts>-<rand4>`), so
  reruns never collide with prior probes.

## 11. OIDC endpoints and login-ui

The identity-platform ships three OIDC-provider surfaces that OAuth clients (Touchline, future Scout Sleuth, etc.) consume through `jk-api-gateway.fly.dev`:

| Endpoint | Served by | Gateway route |
|---|---|---|
| `GET /.well-known/openid-configuration` | `jk-auth-server` | `/.well-known` → `jk-auth-server.internal:8080` |
| `GET /.well-known/jwks.json` | `jk-auth-server` | same prefix as above |
| `GET /userinfo` | `jk-auth-server` | `/userinfo` → `jk-auth-server.internal:8080` |
| `GET /oauth/authorize` → 302 to login-ui | `jk-auth-server` | `/oauth` → `jk-auth-server.internal:8080` |
| `POST /oauth/token` | `jk-auth-server` | same as above |

The sign-in UI (`jk-login-ui`) is **not** behind the gateway. `/oauth/authorize` 302s the user-agent directly to `https://jk-login-ui.fly.dev/sign-in?login_challenge=<id>` per ADR-0011. Only server-to-server calls (`login-ui → jk-auth-server.internal:8080/internal/issue-code`) stay on the private 6PN network.

### Deploy `jk-login-ui` for the first time

1. **Create the app:**
   ```bash
   fly apps create jk-login-ui
   ```
2. **Generate the shared service token** that lets login-ui call `jk-auth-server`'s `/internal/issue-code`:
   ```bash
   token=$(openssl rand -hex 32)
   ```
3. **Set the token as a secret on both apps:**
   ```bash
   fly secrets set LOGIN_UI_AUTH_SERVER_SERVICE_TOKEN="$token" -a jk-login-ui
   fly secrets set AUTH_LOGIN_UI_URL=https://jk-login-ui.fly.dev \
                   AUTH_LOGIN_UI_SERVICE_TOKEN="$token" \
                   -a jk-auth-server
   ```
   The two tokens must match exactly; the hex form is stored opaquely in Fly secrets.
4. **Deploy** by merging the identity-platform-go PR that adds `fly.login-ui.toml` and the deploy-matrix entry. The next push to `main` runs `fly deploy -c fly.login-ui.toml --remote-only` via `.github/workflows/deploy.yml`.
5. **Scale to the ADR-0029 N ≥ 2 floor:**
   ```bash
   fly scale count 2 -a jk-login-ui
   ```
   `min_machines_running = 2` in the toml holds the floor; `fly scale count` sets the ceiling.

### Smoke test from a laptop

```bash
# OIDC metadata — expect valid JSON with issuer, authorization_endpoint,
# token_endpoint, userinfo_endpoint, jwks_uri all set.
curl -s https://jk-api-gateway.fly.dev/.well-known/openid-configuration | jq

# JWKS — expect an RS256 key set.
curl -s https://jk-api-gateway.fly.dev/.well-known/jwks.json | jq '.keys[0].kty'
# "RSA"

# UserInfo unauthenticated — expect 401 with WWW-Authenticate: Bearer.
curl -i https://jk-api-gateway.fly.dev/userinfo | head -5

# /oauth/authorize happy-path — expect 302 to jk-login-ui.fly.dev/sign-in.
# Use a real client_id and redirect_uri from client-registry-service.
curl -i "https://jk-api-gateway.fly.dev/oauth/authorize?\
response_type=code&\
client_id=<registered-client-id>&\
redirect_uri=https%3A%2F%2Fexample.com%2Fcb&\
code_challenge=<base64url-s256>&\
code_challenge_method=S256&\
state=xyz" | head -5
# HTTP/2 302
# location: https://jk-login-ui.fly.dev/sign-in?login_challenge=<uuid>
```

If `/oauth/authorize` returns `501 Not Implemented`, `AUTH_LOGIN_UI_URL` is unset on `jk-auth-server`. If it returns 404, the gateway route is missing — check `gateway.yaml`.

### Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| `/.well-known/*` returns 404 at gateway | gateway route missing | `fly ssh console -a jk-api-gateway -C 'cat /app/gateway.yaml'` for the `/.well-known` route |
| `/userinfo` returns 404 at gateway | gateway route missing | same as above for the `/userinfo` route |
| `/oauth/authorize` returns 501 | `AUTH_LOGIN_UI_URL` unset on `jk-auth-server` | `fly secrets list -a jk-auth-server \| grep LOGIN_UI` |
| `/oauth/authorize` 302s to login-ui but login-ui returns 500 | login-ui can't reach `jk-auth-server` or the shared token mismatches | `fly logs -a jk-login-ui`; verify `LOGIN_UI_AUTH_SERVER_SERVICE_TOKEN` on login-ui equals `AUTH_LOGIN_UI_SERVICE_TOKEN` on auth-server |
| `jk-login-ui.fly.dev` doesn't resolve | app isn't created or deploy hasn't run | `fly apps list \| grep jk-login-ui`; `fly status -a jk-login-ui` |
| Signed-in user bounces back to sign-in | login-ui's call to `/internal/issue-code` is 401 | token mismatch (see above) OR challenge expired — check the auth-server log for `challenge not found` |

## 12. Register OAuth clients

Every OAuth client — the login-ui, the verify-metering probe, future
Scout Sleuth agents — is a row in `jk-client-registry-service`'s client
table. The service is `.internal`-only (no gateway route for admin
operations; see CLAUDE.md infra table), so registration happens from
inside the Fly 6PN. This section documents the one-time procedure.

### Request shape

`POST /clients` consumes a JSON body matching `domain.CreateClientRequest`
([`services/client-registry-service/internal/domain/client.go`](https://github.com/jedi-knights/identity-platform-go/blob/main/services/client-registry-service/internal/domain/client.go)):

| Field | Required | Default | Notes |
|---|---|---|---|
| `name` | yes | — | Human label; shown in `GET /clients` output |
| `scopes` | yes | — | Allowed scopes; auth-server rejects grants that request anything outside this set (`grant_strategy.go:resolveScopes`) |
| `grant_types` | yes | — | e.g. `["client_credentials"]`, `["authorization_code", "refresh_token"]` |
| `redirect_uris` | yes for `authorization_code` | — | Pass `[]` for pure `client_credentials` clients |
| `client_type` | no | `confidential` | `confidential` returns a `client_secret`; `public` does not (ADR-0009) |
| `actor_type` | no | `service` | ADR-0015 — stamps `actor_type` on tokens this client issues |
| `jwks_uri` | no | — | ADR-0023 RFC 7523 JWT-bearer client authentication |
| `trusted_issuer_cert` | no | — | ADR-0026 RFC 7522 SAML IdP cert (PEM) |

The response is `201 Created` with `domain.CreateClientResponse`. The
`client_secret` field is **only returned on this one response** — no
other endpoint re-exposes it. Capture it immediately or the client
has to be deleted and recreated.

### Register the verify-metering probe client

The verify-metering workflow needs a `client_credentials` client with
the `metering:emit:verify` scope (per
[jk-metering/internal/ingest/handler.go `principalCanEmit`](https://github.com/jedi-knights/jk-metering/blob/main/internal/ingest/handler.go)
and ADR-0019 §315–317). The service's container image is distroless —
no `curl` on PATH inside `fly ssh console`'s hallpass shell — so
registration goes through `fly proxy` from a laptop instead:

```bash
# Shell A — hold open while registering:
fly proxy 8082:8082 -a jk-client-registry-service

# Shell B — localhost:8082 now reaches the production service via the 6PN.
# 1. Idempotency check — expect [] if no probe client exists yet:
curl -sS http://localhost:8082/clients \
  | jq '[.[] | select(.name == "verify-metering probe")]'

# 2. Register. Pipe response straight into a tmpfile so the secret stays
#    off the terminal; shred on exit so it does not persist on disk:
tmp=$(mktemp) && trap "shred -u '$tmp' 2>/dev/null || rm -f '$tmp'" EXIT
curl -sS -X POST http://localhost:8082/clients \
  -H 'Content-Type: application/json' \
  -d '{"name":"verify-metering probe","scopes":["metering:emit:verify"],"grant_types":["client_credentials"],"redirect_uris":[]}' \
  > "$tmp"

# 3. Push both halves to jk-metering repo secrets. --body - reads from
#    stdin so the raw secret never materializes in a shell variable:
jq -r .client_id     "$tmp" | gh secret set METERING_CLIENT_ID     --repo jedi-knights/jk-metering --body -
jq -r .client_secret "$tmp" | gh secret set METERING_CLIENT_SECRET --repo jedi-knights/jk-metering --body -

# 4. Confirm — names + timestamps only, values are write-only on GitHub's side:
gh secret list --repo jedi-knights/jk-metering | grep -E 'METERING_CLIENT_(ID|SECRET)'
```

Response fields echoed by step 2 (the `tmp` file) match
`domain.CreateClientResponse`: `client_id`, `client_secret`,
`client_type: "confidential"`, `actor_type: "service"`, `scopes:
["metering:emit:verify"]`, `grant_types: ["client_credentials"]`. The
`client_secret` field is **only returned on this one response** — no
other endpoint re-exposes it. The one-shot pipeline above captures it
before anything else gets a chance to look.

The workflow consumes these two secrets to mint a fresh bearer per
run via `POST https://jk-api-gateway.fly.dev/oauth/token`
(`grant_type=client_credentials`, `scope=metering:emit:verify`) — see
[jk-metering#15](https://github.com/jedi-knights/jk-metering/issues/15)
for the workflow change that un-pauses the daily cron.

### Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| `fly ssh console -C "curl ..."` returns `exec: "curl": executable file not found in $PATH` | Service's container image is distroless — hallpass inherits that minimal env | Use `fly proxy` as shown above; `fly ssh console` is wrong-shape for this task |
| `curl: (7) Failed to connect to localhost port 8082` from laptop | `fly proxy` not running (or died silently); or `CLIENT_SERVER_PORT` has drifted from the fly.toml default | Check Shell A is still open; `fly ssh console -a jk-client-registry-service -C 'env \| grep CLIENT_SERVER_PORT'` reports the live port |
| `POST /clients` returns `400 invalid request body` | JSON body malformed (common: single-quoted shell string stripping inner quotes) | Keep the body on a single line with escaped quotes as shown above, or feed via a heredoc |
| `POST /clients` returns `201` but `client_secret` missing from response | `client_type: "public"` was set (public clients have no secret, ADR-0009) | Resend omitting `client_type` so the default `confidential` applies |
| Later `/oauth/token` returns `403 scope not allowed: metering:emit:verify` | Client was registered without the scope in `scopes[]` | `curl http://localhost:8082/clients/<id>` via the proxy to verify; the admin surface has no scope-update endpoint, so delete and recreate with the correct `scopes` list |
| Later `/oauth/token` returns `401 invalid_client` | `client_secret` was mis-captured or was never stored | Delete the registration (`DELETE /clients/<id>` via the proxy) and recreate; the secret is not retrievable from the registry |

## 13. ADR-0033 portal smoke

The ADR-0033 federated-provisioning portal (Phases 1–3) ships code into
`jk-login-ui`, `jk-sports-gateway` (cutline portal endpoints),
`jk-holocron` (broker portal endpoints), `jk-mcp-nwsl`, and
`jk-mcp-ecnl`. This section is the operator checklist that exercises
the full flow end-to-end on staging. It is the first-run smoke after a
portal code change lands on `main`; a passing smoke flips the ADR-0033
scorecard in `docs/portal.md` from *code-complete* to *live*.

### 13.1 Prerequisites

Each item below must be true before step 13.2 starts. Skip ahead to the
listed check command to verify, not to the setup command — this section
is a smoke, not a provision.

| # | Prerequisite | Check |
|---|---|---|
| A | Six portal secrets set on `jk-login-ui` | `fly secrets list -a jk-login-ui \| awk '/^ *LOGIN_UI_PORTAL_/ {print $1}' \| sort` prints six names: `LOGIN_UI_PORTAL_BUNDLE_PRICES_JSON`, `LOGIN_UI_PORTAL_CATALOG_JSON`, `LOGIN_UI_PORTAL_CUTLINE_URL`, `LOGIN_UI_PORTAL_HOLOCRON_URL`, `LOGIN_UI_PORTAL_STRIPE_SECRET_KEY`, `LOGIN_UI_PORTAL_STRIPE_WEBHOOK_SECRET`. The probe lists names only on purpose: `fly secrets list` reports the digest + status, never the value, so the Stripe secret key and webhook signing secret never leave the encrypted secrets store. **Do not** substitute `env \| grep ...` or any other probe that dumps values — a tool result is kept in the operator's shell history and any transcript this runbook is captured in |
| B | Lago billable metrics seeded | `curl -sH "Authorization: Bearer $LAGO_API_KEY" https://jk-lago-api.fly.dev/api/v1/billable_metrics \| jq '.billable_metrics[].code' \| sort -u` includes `broker.publish.messages`, `broker.consume.bytes`, `broker.topics.active`, `tool_invoked`, `api.requests` |
| C | Cutline `billing_customers.tenant_id` backfill ran | `fly mpg proxy <cutline-pg-cluster> -p 5432 &`, then `psql postgres://.../cutline -c "SELECT count(*) FROM billing_customers WHERE tenant_id IS NULL"` returns `0` |
| D | MCP apps resumed | `fly apps list -o personal \| grep -E 'jk-mcp-(nwsl\|ecnl)\|jk-sports-mcp'` shows `deployed`, not `suspended`. Resume with `fly scale count 1 -a <app>` if needed |
| E | Stripe webhook points at `jk-login-ui` | In Stripe test-mode dashboard → Developers → Webhooks: one endpoint with URL `https://jk-login-ui.fly.dev/stripe/webhook` and events `checkout.session.completed`, `invoice.*`, `customer.subscription.*`. The signing secret matches `LOGIN_UI_PORTAL_STRIPE_WEBHOOK_SECRET` from prerequisite A |
| F | Stripe test-mode active with card `4242 4242 4242 4242` reachable | Stripe dashboard shows the test-mode toggle (top-right); any card-collection UI accepts the test number |

Fail prerequisite C and the Stripe webhook's fan-out to cutline fails
with `tenant_id not nullable`; the cutline line item lands in the
`AggregateResult.Err` map rather than provisioning. Diagnose via
`fly logs -a jk-login-ui \| grep portal.checkout.completed`.

Bundle IDs that go into `LOGIN_UI_PORTAL_BUNDLE_PRICES_JSON` and
`LOGIN_UI_PORTAL_CATALOG_JSON` are pinned per-backend — see
[`portal-bundles.md`](portal-bundles.md). Use the catalog there as
the source of truth; the plan file's short-form examples
(`oauth-pro`, `cutline-tier-2`, etc.) are pre-drift and will 404 on
every backend.

### 13.2 Checkout + four-backend fan-out

Each step's pass is the exact log line or HTTP status in the right-hand
column. A mismatch is a hard stop — jump to the matching row in §13.5.

| Step | Action | Expected signal |
|---|---|---|
| 1 | Navigate a browser to `https://jk-login-ui.fly.dev/sign-up`; create a fresh account; pick **OAuth Pro + Cutline Tier 2 + Holocron Starter + MCP NWSL Tier 1** on `/portal/plans`; submit | Redirect to a Stripe Checkout URL on `checkout.stripe.com` with four line items visible in the price summary |
| 2 | Simultaneously, `fly logs -a jk-login-ui --no-tail \| grep portal.checkout.started \| tail -1` | One line with `session_id=cs_test_...` and `bundles=["oauth-pro","cutline-tier-2","holocron-starter","mcp-nwsl-t1"]` (order may vary) |
| 3 | Complete the Stripe Checkout with `4242 4242 4242 4242`, any future expiry, any CVC, any zip | Redirect to `https://jk-login-ui.fly.dev/billing/return?...` with no error flash |
| 4 | `fly logs -a jk-login-ui --no-tail \| grep portal.checkout.completed \| tail -1` | One line with four entries in `results=` and `has_failures=false` |
| 5 | `fly logs -a jk-sports-gateway --no-tail \| grep billing.external_sub.activated \| tail -1` | One line with `line_item=cutline-tier-2` and the `tenant_id` from step 4 |
| 6 | `fly logs -a jk-holocron --no-tail \| grep broker.tenant.provisioned \| tail -1` | One line with `bundle=holocron-starter` and the same `tenant_id` |
| 7 | Within 60 s of step 4, hit `https://jk-api-gateway.fly.dev/oauth/token` with `client_id` + `client_secret` from step 4's log (`oauth-pro` client credentials) | `200` with `access_token` + `token_type=Bearer` |
| 8 | With the access token from step 7, `curl -H "Authorization: Bearer $TOK" https://jk-sports-gateway.fly.dev/v1/soccer/women/d1/standings` | `200` with a JSON standings payload |
| 9 | With a broker JWT scoped `broker:publish` (minted the same way as step 7 against `oauth-pro`), open a TCP connection to the holocron broker's wire port and send one `Produce` frame per `docs/holocron.md` §wire-protocol | Wire ack; non-ack is a step-9 hard fail |
| 10 | Invoke an MCP tool against `jk-mcp-nwsl` using the bearer token | MCP tool-result frame; a non-result frame is a step-10 hard fail |

### 13.3 Metering fan-in

The portal smoke confirms the audit → metering → Lago side converges
on the same `tenant_id` within one polling cycle.

```
# One jk-metering poll cycle = METERING_METERING_POLL_INTERVAL_SECONDS
# (default 5s). Wait 10s to be safe, then check Lago has >= 4 events
# under the tenant.

tenant="<tenant-id-from-step-4-log>"
sleep 10
curl -sH "Authorization: Bearer $LAGO_API_KEY" \
  "https://jk-lago-api.fly.dev/api/v1/events?external_customer_id=$tenant" \
  | jq '.events | length'
# Expect >= 4 (one event per backend from steps 8–10 plus the OAuth
# token exchange from step 7).
```

### 13.4 Grace / 402 enforcement

Walks the grace window Stripe will hit in production. Requires Stripe
test clocks (Developers → Test clocks).

| Step | Action | Expected signal |
|---|---|---|
| 1 | In Stripe test-mode, `stripe trigger invoice.payment_failed --override invoice:customer=<cus_...>` where `cus_...` is from step 13.2 step 4's log | `fly logs -a jk-login-ui \| grep portal.lifecycle.forwarded` shows four forwards (one per backend) with `status=past_due` |
| 2 | Within the 72h grace window, retry steps 13.2 step 8 (cutline), step 9 (broker), step 10 (MCP) | All three still `200`/ack/tool-result |
| 3 | Advance the test clock > 72 h past the failed invoice | All three return `402 Payment Required` (broker wire returns status `0x52 StatusPaymentRequired`) |
| 4 | `fly logs -a jk-login-ui \| grep portal.lifecycle.forwarded \| tail -10` | Four forwards per lifecycle event, no `error=` |

### 13.5 Troubleshooting

| Step | Failure signal | Likely cause | First check |
|---|---|---|---|
| 13.1-A | The `awk` filter prints fewer than 6 names | One or more portal secrets never set, or set on the wrong app | Diff the printed names against the six expected in §13.1-A; `fly secrets set -a jk-login-ui LOGIN_UI_PORTAL_<MISSING>=...` for each gap, then wait for the auto-redeploy. The secret value itself must come from the Stripe dashboard (test-mode Developers → API keys / Webhooks) or the composition-root bundle-price map — never copy a value from one Fly app's secret to another without re-fetching from source |
| 13.1-E | Stripe webhook deliveries fail with `signature verification failed` | Rotated `LOGIN_UI_PORTAL_STRIPE_WEBHOOK_SECRET` without updating the Stripe endpoint | Re-copy the signing secret from the Stripe dashboard and `fly secrets set` with the new value |
| 13.2-2 | `portal.checkout.started` missing | Browser hit a stale `/portal/plans` cache or `BUNDLE_PRICES_JSON` has a stale `price_id` Stripe no longer recognizes | Reload with `?nocache=<ts>`; cross-check the four `price_...` ids against Stripe → Products → Prices |
| 13.2-4 | `has_failures=true` | One or more `/internal/provision` calls failed. The `results` map names the offending bundle | `fly logs -a jk-sports-gateway` (cutline bundles) or `fly logs -a jk-holocron` (holocron bundle) for the matching `/internal/provision` 4xx/5xx; cutline's common cause is prerequisite C still pending |
| 13.2-5/6 | No activation log on the backend | JWT trust between login-ui and the backend's `/internal/provision` is broken (JWKS fetch failing, wrong issuer) | `fly logs -a <backend> \| grep -i 'jwks\|portal:provision'` — expect one successful JWKS fetch at startup and one `scope=portal:provision` line per fan-out call |
| 13.2-8 | Cutline `/v1/soccer/...` returns `402` | `jk-sports-gateway`'s 402-enforcer ran before activation finished propagating | Wait 10 s and retry; if still 402, re-check step 5's activation log — cutline enforces on `billing_customers.active_subscription_id`, which is set in the `/internal/provision` transaction |
| 13.3 | `lago events ... | length` < 4 | A backend emitted the audit event but `jk-metering` has not drained yet (lag), or Lago rejected the event (schema mismatch) | §10 verify-metering table — the step 3/4 and step 4/4 rows apply directly |
| 13.4-3 | Any of the three endpoints still returns `200` past grace | `/internal/subscription_event` was accepted but the backend's enforcer missed the `status=canceled` transition | `fly logs -a <backend> \| grep subscription_event` — expect one line per lifecycle event with the matching `stripe_event_id` and `status` |

## Done state

The runbook is complete when:

- [ ] A new user can sign up via `login-ui`.
- [ ] They pick a plan and complete Stripe Checkout (test card).
- [ ] An agent / web app emits an event that lands in `audit_events`.
- [ ] `jk-metering` picks it up; a `usage` event appears in Lago
      within `METERING_METERING_POLL_INTERVAL_SECONDS`.
- [ ] At the end of a billing cycle Lago issues an invoice; Stripe
      charges the card; Lago marks the invoice paid.

At that point the gap matrix in [`agentic-posture.md`](agentic-posture.md#gap-matrix)
can flip the **Usage accounting / metering / billing** row from
*Phase B (prerequisite)* to ✅.
