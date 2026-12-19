# ADR-0006: Holocron audit emission + portfolio billing

- **Status:** Proposed
- **Date:** 2026-12-18
- **Scope:** `jedi-knights/holocron`. Implements the audit and billing side of
  the unified portal: adopts the ADR-0018 audit schema already used across
  identity-platform-go's eight services, exposes the `/internal/provision` +
  `/internal/subscription_event` endpoints specified in identity-platform-go
  ADR-0033, and adopts the `tenant_id` contract from ADR-0034. Companion to
  [`docs/portal.md`](../portal.md) and [ADR-0005](0005-cutline-externally-owned-stripe-subscription.md).

## Context

Holocron ships today with a multi-tenant account model and quota enforcement
but no customer-provisioning surface and no portfolio-shaped audit stream:

| Surface | Shipped | File |
|---|---|---|
| Per-account visibility | yes | `broker/internal/auth/account.go` — `AccountVisible(viewer, owner)` |
| Per-account byte-rate limiter | yes | `broker/internal/server/quota.go` — token-bucket, replenished from wall-clock |
| JWT auth via JWKS | yes | `broker/internal/auth/jwks.go`, `verifier.go` |
| Account-scoped tests (namespace / limits / visibility / quota / retention) | yes | `broker/embed/account_*_test.go` (five files) |
| Cluster audit (replication / leadership) | yes | `broker/internal/cluster/audit_test.go` — **internal operational audit, not portfolio-shaped** |
| ADR-0018-shaped audit (`broker.*` events) | **no** | — |
| `/internal/provision` or any customer-side state | **no** | — |

"Accounts" today are string identifiers that arrive in the JWT. An empty
string is the operator (unauthenticated / single-tenant deployment path); any
non-empty string is a tenant. Visibility, namespace scoping, and quota all
key on that string. There is no persistence of "which accounts exist"; the
broker trusts the JWT issuer.

The portal has two requirements the broker does not satisfy yet:

1. **Billing.** Every usage dimension that the portal invoices on must flow
   through `go-platform/audit/durable` → `jk-metering` → Lago (per ADR-0019 in
   identity-platform-go). The broker emits none of this today.
2. **Provisioning.** Per [ADR-0033](https://github.com/jedi-knights/identity-platform-go/pull/302)
   the portal fans provisioning out to each participating backend's
   `/internal/provision` and lifecycle out to `/internal/subscription_event`.
   Holocron has neither endpoint.

### Volume concern

A chatty tenant can trivially publish 100k+ messages per second per topic. A
naive "one ADR-0018 event per broker message" approach would:

- Overflow the `audit_events` Postgres table within minutes.
- Starve `jk-metering`'s poll loop (default 5 s interval, 100-row batches).
- Fail to bill correctly because per-event Lago inserts collide with
  Lago's own rate limits.

The audit shape must be **aggregated** so one audit row represents a bounded
window of broker activity. Lago configures billable metrics as sums over the
aggregated attributes, not per-message counts.

### Account identity

[ADR-0034](https://github.com/jedi-knights/identity-platform-go/pull/303) names
`entitlements-service.accounts.id` (UUID) as the portfolio tenant root. The
broker's current "account" string is sourced from a JWT claim. Reconciling
these cleanly means **the broker's account string IS the tenant UUID** — not a
separate holocron identifier that needs a mapping table.

## Decision

Holocron adopts the portfolio audit + billing contract. Four changes, in
order of blast radius.

### 1. Account string = tenant UUID

The broker's account claim, as read by `broker/internal/auth/verifier.go`, is
the stringified `entitlements-service.accounts.id` UUID. This is the same
value cutline stores in `billing.customers.tenant_id` (ADR-0005). The portal's
`client-registry-service` stamps this value into every broker-scoped OAuth
client's token at issuance time (identity-platform-go's existing claim
projection; no new code in the broker).

**Backfill:** none — holocron has no production customers today.

**Compatibility:** the operator path (empty account string) is unaffected;
`AccountVisible(viewer, owner)` in `broker/internal/auth/account.go` continues
to grant the operator full visibility.

### 2. Adopt `go-platform/audit/durable` + four new event types

Holocron takes `github.com/jedi-knights/go-platform/audit` as a direct
dependency (`go-platform` is already Holocron's Go minor version per
`broker/go.mod`). The broker emits four ADR-0018 event types:

| `event_type` | Where it fires | `attrs` payload |
|---|---|---|
| `broker.topic.created` | Successful `create-topic` opcode | `{"partitions": N, "retention_ms": T}` |
| `broker.topic.deleted` | Successful `delete-topic` opcode (where supported) | `{}` |
| `broker.message.published` | **Aggregated** (see §3) | `{"message_count": N, "payload_bytes": B, "window_start_ms": W0, "window_end_ms": W1}` |
| `broker.message.consumed` | **Aggregated** per consumer-group, per topic | `{"message_count": N, "payload_bytes": B, "window_start_ms": W0, "window_end_ms": W1, "consumer_group": "..."}` |

Every event carries the ADR-0018 envelope:

- `event_id` — ULID.
- `subject_id` — the tenant UUID (same as the account string in the connection's JWT).
- `actor_id` — the client-id claim from the JWT, so operators can bill per
  OAuth client if `METERING_BILLING_IDENTITY=client` is set in `jk-metering`
  (see [`jk-metering.md`](../jk-metering.md)).
- `resource_kind` — `broker_topic`.
- `resource_parent` — the account string.
- `resource_path` — the topic name.

Events land in the shared `audit_events` Postgres table via
`go-platform/audit/durable` — the same shared table identity-platform-go's
eight services write into, so `jk-metering` already polls the right rows.
No schema change to `audit_events` is required.

### 3. Per-window aggregation

`broker.message.published` and `broker.message.consumed` are emitted once per
`(tenant, topic[, consumer_group])` per **window**, not once per message.

Window closure is whichever fires first:

- **10 seconds wall-clock**, aligned to the wall clock (so windows across
  broker nodes agree; a Raft leader change doesn't double-count).
- **10,000 messages** since the last emission for that
  `(tenant, topic, consumer_group)` key.
- **Explicit flush** on broker shutdown signal (`SIGTERM`) — ensures no
  in-flight window is lost. The broker's existing SIGTERM handling drains
  for 30 s; the flush fits comfortably inside it.

Aggregation state is in-memory, per broker node, keyed by
`(tenant, topic, [consumer_group])`. A node crash loses the in-flight window
(up to 10 s or 10k messages of **billing** data); the broker's own
disk-backed log is unaffected. This is a deliberate at-most-once-per-window
trade: a crash costs billable revenue on the dropped window but never
double-bills a window across a leader change.

Config:

| Env | Default | Purpose |
|---|---|---|
| `HOLOCRON_AUDIT_WINDOW_MS` | `10000` | Window length in ms. |
| `HOLOCRON_AUDIT_WINDOW_MESSAGES` | `10000` | Message count cap per window. |
| `HOLOCRON_AUDIT_DSN` | — | Postgres DSN for the shared `audit_events` table. Required to enable audit emission; empty = emission disabled (operator path). |

### 4. Lago billable metrics

| Metric code | Aggregation | Over `event_type` | Field |
|---|---|---|---|
| `broker.publish.messages` | sum | `broker.message.published` | `attrs.message_count` |
| `broker.publish.bytes` | sum | `broker.message.published` | `attrs.payload_bytes` |
| `broker.consume.bytes` | sum | `broker.message.consumed` | `attrs.payload_bytes` |
| `broker.topics.active` | max concurrent (derived) | `broker.topic.created` − `broker.topic.deleted` | per billing cycle |

These are **configured in Lago admin by the operator**, not hard-coded in
Holocron. The ADR-0019 (identity-platform-go) "SKU model — catalog-as-data"
promise carries over: adding or splitting a billable metric is a Lago-side
change, not a broker-side change. Holocron emits the shape; Lago decides what
costs what.

### 5. `POST /internal/provision`

New HTTP endpoint on a private port (`:9095`, inside Fly's 6PN), scope
`portal:provision`:

```http
POST /internal/provision HTTP/1.1
Authorization: Bearer <JWT iss=auth-server scope=portal:provision>
Content-Type: application/json

{
  "tenant_id":         "a7f3…",             // UUID; becomes the broker's account string
  "bundle_id":         "holocron-broker-pro", // maps to a quota profile
  "stripe_session_id": "cs_test_…",
  "email":             "ops@customer.example"
}
```

Response — idempotent on `(tenant_id, bundle_id, stripe_session_id)`:

```json
{
  "tenant_id":   "a7f3…",
  "oauth_client_id":               "…",     // minted by identity-platform-go's client-registry on behalf of the portal
  "oauth_client_secret_cleartext": "…",     // one-time; omitted on replay
  "wire_endpoint":                 "jk-holocron.fly.dev:9092",
  "quota_profile":                 "pro"
}
```

Server-side:

1. Verify the `portal:provision` JWT.
2. Call identity-platform-go `client-registry-service` to mint a broker-scoped
   OAuth client with `account` claim set to `tenant_id`. (The portal typically
   does this itself and passes credentials in the payload; for symmetry with
   cutline's `/internal/provision` the broker accepts both: an
   already-minted-credentials variant and a mint-via-registry variant.)
3. `INSERT INTO broker_tenants (tenant_id, bundle_id, quota_profile,
   stripe_session_id, created_at)`.
4. `broker_tenants` is a **new, small** Postgres table — see §7. The broker's
   wire path reads it at connection-authz time to resolve the account's quota
   profile. It is NOT the broker's segmented log — the log stays on disk per
   broker node as today.

### 6. `POST /internal/subscription_event`

Same scope, same idempotency shape as cutline (ADR-0005 §3):

```http
POST /internal/subscription_event HTTP/1.1

{
  "tenant_id":              "a7f3…",
  "stripe_subscription_id": "sub_…",
  "stripe_event_id":        "evt_…",
  "event_type":             "invoice.paid"
                         |  "invoice.payment_failed"
                         |  "customer.subscription.deleted",
  "line_item_price_id":     "price_…",     // the holocron line item only
  "payload":                { … }
}
```

Server-side updates `broker_tenants.grace_until` (72 h on
`invoice.payment_failed`, consistent with cutline's Slice 5 default) or
`broker_tenants.canceled_at` on cancellation. The broker's connection-authz
path checks: if `grace_until` is past and the payload is not `invoice.paid`,
return a wire-protocol `StatusPaymentRequired` on new connections. Existing
connections are left alone — matches cutline's gateway 402 behavior where
in-flight work drains cleanly.

### 7. Schema — new `broker_tenants` table

New migration `broker/migrations/0001_broker_tenants.sql`:

```sql
-- +goose Up
CREATE TABLE IF NOT EXISTS broker_tenants (
    tenant_id          UUID         PRIMARY KEY,
    bundle_id          TEXT         NOT NULL,
    quota_profile      TEXT         NOT NULL,
    stripe_session_id  TEXT,                     -- provisioning idempotency key
    grace_until        TIMESTAMPTZ,
    canceled_at        TIMESTAMPTZ,
    created_at         TIMESTAMPTZ  NOT NULL DEFAULT now(),
    updated_at         TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX broker_tenants_stripe_session_idx
    ON broker_tenants (stripe_session_id)
    WHERE stripe_session_id IS NOT NULL;

-- +goose Down
DROP TABLE IF EXISTS broker_tenants;
```

Unlike cutline, this is the broker's **first** customer-side Postgres table,
so `tenant_id` is `NOT NULL` from day one — no backfill phase.

### Not decided here

- **The quota-profile → actual-limits mapping.** `quota_profile = pro`
  resolves to a specific per-second byte rate and per-tenant topic cap in a
  config file; which numbers go in which tier is a product decision outside
  this ADR.
- **Cross-plane Raft audit.** Cluster-level operational audit
  (`broker/internal/cluster/audit_test.go`) stays separate from the ADR-0018
  stream — different consumers, different retention needs.
- **Audit emission for KV / Object stores** layered on compacted topics.
  Their published/consumed bytes already flow through `broker.message.*`
  because the KV/Object stores write to topics; no separate event type is
  needed unless a product reason emerges.
- **Mirror streams** (cross-cluster replication). Mirrored traffic is
  double-counted today if we emit on both the source and destination side;
  Phase 2 may introduce a `mirror=true` attribute so Lago can collapse the
  pair. Not blocking Phase 1.

## Rollout

| Step | What | Blocks |
|---|---|---|
| 1 | Add `go-platform/audit` dependency to `broker/go.mod`; wire `audit/durable` at the four emission sites | step 2 |
| 2 | Add per-window aggregator for `broker.message.published` / `consumed`; env-configurable windows | step 3 |
| 3 | Operator seeds Lago BMs (`broker.publish.messages`, `broker.publish.bytes`, `broker.consume.bytes`, `broker.topics.active`) | step 4 |
| 4 | Migration `0001_broker_tenants.sql` + the two internal endpoints; private listener on `:9095` | step 5 |
| 5 | Portal Phase 1 ships; `holocron-broker-*` bundles enabled | — |

## Consequences

**Enabled:**

- Every billable usage dimension of the broker flows through the same
  `audit_events → jk-metering → Lago → Stripe` pipeline the rest of the
  fleet already uses.
- Per-tenant 402 enforcement without re-deriving grace logic — mirrors
  cutline's shape.
- The broker's existing account/visibility/quota machinery gets a
  provisioning onramp; empty-account (operator) path keeps working.
- Audit volume is bounded by window size; a 100k-msg/sec tenant costs the
  same ~10 audit rows per second as a 1k-msg/sec tenant.

**Costs:**

- Audit precision drops to the window size for publish/consume events.
  A 10-second window on a 100k-msg/sec tenant can lose up to 1M messages of
  billing on a broker crash. Operator-tunable.
- Broker takes a new runtime dependency on Postgres (for `broker_tenants`
  and `audit_events`). Already present in-fleet; Fly Managed Postgres
  handles it.
- A new private listener (`:9095`) adds a Fly network-config step.

**Deferred:**

- Mirror-stream deduping in Lago.
- Audit emission for `broker.client.connected` / `disconnected` (not billable
  today; operational metrics cover the same ground via Prometheus scrape).
- The quota-profile value catalog — belongs in a seed file, not this ADR.

## References

- [`docs/portal.md`](../portal.md) — portfolio trajectory.
- [`docs/holocron.md`](../holocron.md) — broker trajectory, capability
  matrix, and JWT-via-JWKS auth surface.
- [`docs/jk-metering.md`](../jk-metering.md) — the metering shim this ADR's
  audit stream feeds. Unchanged.
- [`docs/go-platform.md`](../go-platform.md) — `audit`, `audit/durable`,
  `otel` packages the broker adopts.
- identity-platform-go `docs/adr/0018-agent-audit-event-schema.md` — the
  event envelope shape.
- identity-platform-go `docs/adr/0019-usage-accounting-and-billing.md` — the
  pipeline this ADR lights up on the broker side.
- identity-platform-go `docs/adr/0033-federated-provisioning-portal.md` —
  the fan-out contract this ADR implements the receiving side of.
- identity-platform-go `docs/adr/0034-tenant-identity-root.md` — the tenant
  UUID this ADR adopts as the broker's account string.
- [ADR-0005](0005-cutline-externally-owned-stripe-subscription.md) —
  cutline's receiving side, parallel to this one.
- holocron `broker/internal/auth/account.go`, `.../auth/jwks.go`,
  `.../auth/verifier.go` — the existing account / JWKS / JWT path the broker
  already runs.
- holocron `broker/internal/server/quota.go` — the token-bucket machinery
  that `broker_tenants.quota_profile` will configure.
