# ADR-0005: Cutline accepts externally-owned Stripe subscriptions

- **Status:** Proposed
- **Date:** 2026-12-18
- **Scope:** `jedi-knights/cutline`. Implements the backend side of the fan-out
  contract specified in identity-platform-go ADR-0033 (federated-provisioning
  portal) and the schema contract specified in ADR-0034 (tenant identity root).
  Companion to [`docs/portal.md`](../portal.md).

## Context

Cutline shipped Phase 2 Slices 1–7 of its billing surface in Q4 2026:

| Slice | Delivery | Current state |
|---|---|---|
| 5 PR 1 | `migrations/billing/0003_customers.sql` + Stripe webhook skeleton | live |
| 5 PR 2 | `checkout.session.completed` → provisions OAuth client via `authadmin` → writes `billing.customers` | live |
| 5 PR 3 | `invoice.*` + `customer.subscription.deleted` → updates `plan_renews_at` / `plan_canceled_at` | live |
| 5 PR 4 | Gateway returns 402 to clients past the 72h grace window | live |
| 7 | OTel business counters, MRR gauge, provisioning counter | live |

The route `/webhook/stripe` is wired in `internal/gateway/http/` and tested by
`internal/gateway/http/stripe_webhook_test.go`. The business logic lives in
`internal/billing/checkout/checkout.go` (checkout.session.completed → Registrar
→ CustomersWriter → Emailer) and `internal/billing/invoice/` (lifecycle events
→ UPDATE). The current customer shape, from
`migrations/billing/0003_customers.sql:21-32`:

```sql
CREATE TABLE billing.customers (
    id                 UUID PRIMARY KEY,
    email              TEXT NOT NULL,
    stripe_customer_id TEXT,
    plan_tier          TEXT NOT NULL CHECK (plan_tier IN ('free', 'developer', 'pro')),
    plan_scope         JSONB NOT NULL,
    plan_started_at    TIMESTAMPTZ NOT NULL,
    plan_renews_at     TIMESTAMPTZ,
    plan_canceled_at   TIMESTAMPTZ,
    created_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

In this shipped shape, **cutline owns the Stripe Subscription**: the customer
lands on cutline's own page, picks a tier, cutline opens the Checkout Session,
Stripe delivers events to cutline's webhook, cutline reads `tier` from
`Session.metadata` (see `internal/billing/checkout/checkout.go`'s
`tierMetadataKey = "tier"`), mints the OAuth client, writes a row.

ADR-0033 requires a different shape: **login-ui** is the Stripe Subscription
owner, one Subscription per tenant, each service bundle is a line item.
Cutline becomes one of N backends whose bundles are line items. It no longer
opens the Checkout; it is told what the customer bought and provisions
accordingly.

ADR-0034 requires every billing-root backend to carry a `tenant_id UUID`
column keyed on `entitlements-service.accounts.id`. Cutline's
`billing.customers` has no such column today.

### Two funnels must coexist during the transition

Pre-portal, every cutline customer visits cutline's own page. The flow is
live and generates revenue.

Post-portal, new customers visit login-ui, pick a bundle set (which may
include a cutline tier), and are provisioned through the portal fan-out.
Login-ui owns the Stripe Subscription.

There is no feasible day when cutline's direct checkout is replaced
instantaneously. A transition is unavoidable. This ADR specifies the dual-mode
shape and the deprecation sequence.

## Decision

Cutline accepts an **externally-owned Stripe Subscription** in parallel with
its existing owner path. Two internal endpoints are added per ADR-0033; a
`tenant_id UUID` column is added per ADR-0034. The existing cutline-direct
funnel keeps working during the transition and is retired after portal uptake.

### 1. Schema — add `tenant_id` to `billing.customers`

New migration `migrations/billing/0005_customers_tenant_id.sql`:

```sql
-- +goose Up
ALTER TABLE billing.customers
    ADD COLUMN tenant_id UUID;

-- The fan-out contract from identity-platform-go ADR-0033 uses tenant_id
-- as the natural key; make it unique where set so a crossed-wire portal
-- call cannot double-provision the same tenant. Nullable until backfill
-- completes (see §4).
CREATE UNIQUE INDEX customers_tenant_id_idx
    ON billing.customers (tenant_id)
    WHERE tenant_id IS NOT NULL;

-- +goose Down
DROP INDEX IF EXISTS billing.customers_tenant_id_idx;
ALTER TABLE billing.customers DROP COLUMN IF EXISTS tenant_id;
```

A follow-up migration tightens `tenant_id` to `NOT NULL` once every production
row has been populated — see §4.

### 2. New `POST /internal/provision`

Scope: `portal:provision` (JWT issued by identity-platform-go `auth-server`;
cutline already runs a JWKS adapter against that issuer per
cutline's `docs/auth-platform.md`).

```http
POST /internal/provision HTTP/1.1
Authorization: Bearer <JWT iss=auth-server scope=portal:provision>
Content-Type: application/json

{
  "tenant_id":         "a7f3…",             // entitlements-service.accounts.id, UUID
  "bundle_id":         "cutline-tier-pro",  // maps 1:1 to plan_tier via planscope seed
  "stripe_session_id": "cs_test_…",         // from login-ui's Stripe Checkout
  "email":             "ops@customer.example"
}
```

Response — idempotent on `(tenant_id, bundle_id, stripe_session_id)`:

```json
{
  "customer_id":                   "…",
  "oauth_client_id":               "…",
  "oauth_client_secret_cleartext": "…"   // one-time; omitted on replay
}
```

Server-side flow:

1. Translate `bundle_id` → `plan_tier` + resolved `plan_scope` via existing
   `internal/billing/planscope/planscope.go`.
2. Mint the OAuth client via existing
   `internal/authadmin.Client.CreateClient` — same adapter the current
   `checkout.Handler` already calls (see `internal/billing/checkout/checkout.go`'s
   `Registrar` port). No port change required.
3. `INSERT INTO billing.customers (..., tenant_id, oauth_client_id, plan_scope,
   plan_started_at)`. `stripe_customer_id` is populated from the Stripe session
   (fetched via Stripe API on the server side, since the webhook arrives at
   login-ui, not here).
4. Email credentials via existing `internal/billing/emailer.Emailer`.
5. Record `stripe_session_id` for idempotency — replay returns the existing
   row's `oauth_client_id` without the one-time secret (clients are instructed
   to store the first response).

### 3. New `POST /internal/subscription_event`

Scope: `portal:provision`.

```http
POST /internal/subscription_event HTTP/1.1

{
  "tenant_id":              "a7f3…",
  "stripe_subscription_id": "sub_…",
  "stripe_event_id":        "evt_…",
  "event_type":             "invoice.paid"
                         |  "invoice.payment_failed"
                         |  "customer.subscription.deleted",
  "line_item_price_id":     "price_…",     // cutline line item only
  "payload":                { … Stripe event body, verbatim … }
}
```

Server-side:

1. Verify JWT (`portal:provision`). Reject wrong-scope with 403; replayed
   `stripe_event_id` returns 200 immediately.
2. Look up the customer by `tenant_id`.
3. Delegate to the **existing** `internal/billing/invoice/invoice.go` handler
   with the forwarded payload. The handler already knows how to UPDATE
   `plan_renews_at` / `plan_canceled_at`; it gains a new call site but no
   behavior change.
4. Record `stripe_event_id` to dedupe at-least-once forwarding from login-ui.

The gateway's 72h-grace / 402 enforcement at
`internal/billing/checkout/postgres.go` is unchanged. The forwarder path lands
at the same table columns the direct path already drives.

### 4. Backfill `tenant_id` on existing rows

Per ADR-0034 Step 3. One-time operator script (Python under `scripts/`, uv-run
per portfolio convention). For each row in `billing.customers` where
`tenant_id IS NULL`:

```
if stripe_customer_id is NULL:
    # pre-Slice-5 free-tier row; leave null, handled below
    continue

tenant_id := GET /accounts/by-stripe-customer/{stripe_customer_id}
             on entitlements-service
if 404:
    tenant_id := POST /admin/accounts
                 {stripe_customer_id, display_name=email}
UPDATE billing.customers SET tenant_id = tenant_id WHERE id = row.id
```

Pre-Slice-5 free-tier rows with `stripe_customer_id IS NULL` stay null until
the user signs into login-ui, at which point login-ui pushes a `tenant_id`
via a one-off `PATCH /internal/customer/{email}` endpoint (also scoped
`portal:provision`).

After the backfill verifies all rows filled, migration
`migrations/billing/0007_customers_tenant_id_not_null.sql` tightens the
column:

```sql
-- +goose Up
ALTER TABLE billing.customers ALTER COLUMN tenant_id SET NOT NULL;

-- +goose Down
ALTER TABLE billing.customers ALTER COLUMN tenant_id DROP NOT NULL;
```

### 5. The direct-checkout funnel during the transition

`internal/billing/checkout/checkout.go`'s `Handler.OnEvent` continues to work
for `checkout.session.completed` arriving directly from cutline-owned Stripe
Sessions. The handler is modified in one place: on INSERT, it writes
`tenant_id = NULL`, and the backfill script on the next operator run picks the
row up. There is no code-level dual-write; the transition is route-level.

### 6. Deprecation of the cutline-direct funnel

When portal Phase 1 is live and taking traffic for ≥ 7 days with < 1% error
rate on `POST /internal/provision`, cutline's own checkout page redirects to
`login-ui/signup?include=cutline`. The webhook route at `/webhook/stripe`
remains live for a further 30 days to drain in-flight sessions, then is
removed. The Slice 5 code is not deleted — its ports (`Registrar`,
`CustomersWriter`, `Emailer`) are reachable from both the direct handler and
the new `/internal/provision` handler, and its tests remain valid.

### Not decided here

- **The cutline-fork convergence** (`plan_scope` vs entitlements bundle
  model). Still deferred to the Phase 4 decision gate per
  [`docs/portal.md`](../portal.md).
- **Whether login-ui owns the cutline customer's email** or passes it as a
  payload field. This ADR assumes payload; a single-email-per-tenant
  invariant on the portal side would clean up the backfill but is not
  required.
- **How cutline's `cmd/auth-admin` CLI relates to the portal.** It keeps
  working for operator-run provisioning; the two paths write consistent
  `billing.customers` rows.

## Rollout

| Step | What | Blocks |
|---|---|---|
| 1 | Entitlements-service lands `POST /admin/accounts` + `GET /accounts/by-stripe-customer/{id}` (ADR-0034) | step 2 |
| 2 | Cutline adds `tenant_id` column (nullable) and the new `/internal/provision` + `/internal/subscription_event` endpoints | step 3 |
| 3 | Operator runs backfill script; verifies every production row has `tenant_id` | step 4 |
| 4 | Migration tightens `tenant_id` → NOT NULL | step 5 |
| 5 | Login-ui portal Phase 1 ships; cutline bundle selectable | step 6 |
| 6 | After ≥ 7 days of < 1% error rate, cutline-direct checkout redirects to login-ui | step 7 |
| 7 | 30 days after step 6: remove the direct webhook route | — |

## Consequences

**Enabled:**

- A customer can buy a bundle set that includes cutline alongside OAuth / MCP
  / Holocron through one checkout, one invoice.
- Cutline's existing billing shape (`billing.customers`, `invoice` handler,
  72h grace + 402 enforcement, business metrics) stays intact — only the
  funnel changes.
- Backfill is one-time; afterward `tenant_id` is the primary foreign key on
  every customer row and the direct path is a 30-day drain window.

**Costs:**

- A dual-code transition period. `/internal/provision` and the direct
  `checkout.session.completed` handler run side by side for weeks. Code
  review must confirm both paths write consistent `billing.customers` rows.
- The backfill script is a point-in-time artifact. It MUST run before the
  NOT NULL migration; missing the sequence breaks prod inserts.
- Cutline's provisioning path now depends on entitlements-service being
  reachable (via the portal's payload containing a valid `tenant_id`).
  Mitigation: `/internal/provision` rejects a `tenant_id` that does not
  resolve on `/accounts/{id}` lookup; login-ui retries idempotently.

**Deferred:**

- Deleting the cutline-direct checkout page UI code. Lives on until Step 6.
- Audit emission for `/internal/provision` and `/internal/subscription_event`
  calls (ADR-0018-shaped). Follow-up; the existing cutline Stripe webhook
  does not emit either, so the portal path matches today's parity.

## References

- [`docs/portal.md`](../portal.md) — portfolio trajectory for the unified portal.
- identity-platform-go `docs/adr/0033-federated-provisioning-portal.md` — the
  fan-out contract this ADR implements the receiving side of.
- identity-platform-go `docs/adr/0034-tenant-identity-root.md` — the schema
  contract this ADR implements.
- cutline `docs/auth-platform.md` — cutline's existing auth stack.
- cutline `docs/phase-2-plan.md` — Slices 1–7 that this ADR rolls into the
  portal.
- cutline `internal/billing/checkout/checkout.go` — the current
  `checkout.session.completed` handler that continues to serve direct-funnel
  traffic during the transition.
