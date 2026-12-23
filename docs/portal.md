# Portal (unified self-serve signup + metered billing)

The single customer-facing surface across the Jedi Knights portfolio.
One landing, one plan picker, one Stripe checkout, one invoice —
covering OAuth client issuance, Cutline sports-data API, Holocron
managed broker, MCP tool access, and future services.

- **Host service:** [`identity-platform-go/services/login-ui`](identity-platform-go.md)
- **Deploy:** Fly.io (planned, Phase 1)
- **Status:** Design approved 2026-12-18. Phase 1 scope locked.
- **Plan file (internal):** `~/.claude/plans/now-i-want-people-moonlit-karp.md`
- **Bundle catalog:** [`portal-bundles.md`](portal-bundles.md) — authoritative bundle IDs per backend, how dispatch routes them, how to compose `LOGIN_UI_PORTAL_BUNDLE_PRICES_JSON` and `LOGIN_UI_PORTAL_CATALOG_JSON`.
- **Apex subpath mount:** [`portal-on-apex.md`](portal-on-apex.md) — trajectory for serving the portal under `jedi-knights.tech/login`, `/signup`, `/account` with shared theming; design draft, not scheduled.

## Why it exists in this portfolio

Today a prospect has to walk into each product separately:

- OAuth clients: registered via admin CLI, no customer-facing flow
- Cutline: its own Stripe Checkout + webhook (Phase 2 Slices 1–7 shipped)
- Holocron: JWT-via-JWKS accepted but no provisioning flow
- MCP servers: deployed but no plan-gated access, `.future` audit wiring

[`identity-platform-go`](identity-platform-go.md)'s `login-ui` already
ships plan-picker scaffolding (`templates/plans.html`, `billing_test.go`,
`provision_plan_test.go`, `plan_activator.go` → entitlements-service),
and the audit → [`jk-metering`](jk-metering.md) → Lago → Stripe pipeline
is live. The ingredients exist; what's missing is **the single surface
that a paying customer actually sees** and the multi-service
provisioning that fans out behind it.

The portal is where "prospect → paying customer" happens.

## Direction: pragmatic federation

`login-ui` becomes **THE** portal. Downstream backends keep their
current internal identity + billing shapes. Three new ports on
`login-ui` fan out provisioning after a successful Stripe checkout.

Three alternatives considered and rejected:

| Alternative | Why not |
|---|---|
| **Converge on identity-platform-go now** (teach `entitlements-service` to express cutline's 6-dimension `plan_scope`; migrate cutline customers) | Kills cutline's working revenue path for a multi-quarter unification. Wait for a real customer signal before paying that cost. |
| **Converge on cutline's scope-string model** | Downgrades OAuth 2.1 / OIDC / RAR / DPoP to API keys. Loses the shipped identity platform surface. |
| **New standalone `provisioning-service`** | Three stacks instead of two. No problem Phase 1 has demands its own state store; revisit if federation logic grows state. |

Convergence (option 1) is deferred to a Phase 4 decision gate — only
opens if a cross-stack *shared-quota* bundle is actually requested and
federation overhead exceeds one engineer-week per quarter.

## Shape at a glance

```mermaid
graph TB
    Prospect[Customer browser]

    subgraph Portal["login-ui (portal)"]
        Picker[plan picker<br/>plans.html]
        Aggregator[checkout aggregator<br/>fans out provisioning]
        StripeWH[Stripe webhook listener<br/>unified]
        Dashboard[dashboard<br/>Phase 2]
    end

    subgraph Backends["Service backends — each keeps internal identity + Lago sub"]
        Ent[entitlements-service<br/>OAuth / MCP / Holocron bundles]
        CutlineProv[cutline<br/>POST /internal/provision<br/>+ /internal/subscription_event]
        HoloProv[holocron<br/>JWKS trust<br/>+ ADR-0018 audit emission]
        MCPProv[jk-mcp-nwsl / jk-mcp-ecnl<br/>finish .future audit wiring]
    end

    subgraph Payment["Payment plane"]
        Stripe[(Stripe<br/>ONE Customer<br/>ONE Subscription<br/>N line items)]
        Lago[(Lago<br/>per-backend subscriptions<br/>metered events)]
    end

    Prospect -->|signs up| Picker
    Picker --> Aggregator
    Aggregator -->|creates sub+Checkout| Stripe
    Stripe -->|webhook| StripeWH

    StripeWH -->|Activate| Ent
    StripeWH -->|Activate / fwd lifecycle| CutlineProv
    StripeWH -->|Activate| HoloProv
    StripeWH -.indirect via entitlements.-> MCPProv

    Ent --> Lago
    CutlineProv --> Lago
    HoloProv --> Lago
    MCPProv --> Lago

    Lago -.priced invoices.-> Stripe
```

## Key invariants (locked in Phase 1)

- **One Stripe Customer per tenant, owned by `login-ui`.**
- **One Stripe Subscription per tenant** with one line item per active
  service bundle. `login-ui` creates and mutates it; cutline's existing
  Stripe webhook is refactored from "Stripe Subscription owner" to
  "Stripe Subscription consumer."
- **Each backend remains Lago-attached** for metering and per-service
  pricing. [`jk-metering`](jk-metering.md) continues to post usage
  events to Lago per tenant per backend. Lago invoicing still happens
  per Lago subscription; Stripe-side unification is consolidation at
  the payment-method level, not at Lago.
- **Provisioning calls are idempotent.** `login-ui` retries on partial
  failure; each backend's `/internal/provision` is safe to call twice
  with the same session ID.
- **Tenant identity** lives in `identity-platform-go/identity-service`.
  Cutline, holocron, and the MCP servers all store `tenant_id` from
  that root as a foreign-key column.
- **Internal service-to-service calls** (`login-ui` →
  `<backend>/internal/*`) authenticate with a JWT issued by
  identity-platform-go `auth-server`. Every backend already runs a
  JWKS adapter against that issuer.

## Phases

| Phase | Deliverable | Timeline |
|---|---|---|
| **1** | Unified portal + all four services + one Stripe subscription | ~3–4 weeks |
| **2** | Metered-usage dashboard in `login-ui` | ~1 week after P1 |
| **3** | Self-serve plan changes (upgrade / downgrade / cancel) | ~1 week after P2 |
| **4** | Convergence decision gate (no code; only opens on signal) | — |

### Phase 1 — Unified portal (in flight)

Deliverable: a prospect lands on `login-ui`, signs up, picks any
combination of OAuth / Cutline / Holocron / MCP bundles, completes one
Stripe checkout, lands on a dashboard, and can immediately make
authenticated calls to every provisioned service.

Changes, grouped by repo:

- **`identity-platform-go/services/login-ui/`**: new checkout
  aggregator, unified Stripe webhook listener, cutline + holocron
  `plan_activator` adapters, extended `plans.html` service catalog.
- **`identity-platform-go/services/entitlements-service/`**: seed MCP +
  Holocron bundles (no schema change — bundles are rows under ADR-0028).
- **`cutline/`**: refactor Stripe webhook from owner → consumer; new
  `/internal/provision` and `/internal/subscription_event` handlers;
  new `docs/adr/0001-accept-externally-owned-stripe-subscription.md`.
- **`holocron/`**: finish JWKS trust of identity-platform-go issuer,
  wire ADR-0018 audit emission at wire-protocol boundaries, new
  `docs/adr/0014-audit-events-and-portfolio-billing.md`.
- **`jk-mcp-nwsl/`, `jk-mcp-ecnl/`**: finish the `.future` audit-event
  wiring using the pattern proven across the 8 identity-platform-go
  services.
- **New ADRs in `identity-platform-go`:**
  - `0033-federated-provisioning-portal.md` — the login-ui-as-portal
    decision, the single-Stripe-Subscription contract, the fan-out
    model, retry / idempotency rules, and the internal-JWT trust
    boundary.
  - `0034-tenant-identity-root.md` — identity-service as the universal
    tenant root; cutline / holocron / MCP store `tenant_id` as FK.

Success criterion: one Stripe receipt, one Stripe subscription, four
line items; four active Lago subscriptions under the one `tenant_id`;
all four endpoints respond `200` after activation; `402` fires on all
four simultaneously after grace expiry.

### Phase 2 — Dashboard

Read-only Lago client in `login-ui` aggregating per-backend usage
keyed by `tenant_id`; render in `templates/dashboard.html`. No change
to `jk-metering`.

### Phase 3 — Self-serve plan changes

Line-item upgrade / downgrade / cancel paths on the Stripe
Subscription; each backend's `/internal/subscription_event` already
handles the lifecycle events from Phase 1.

### Phase 4 — Convergence gate

Not a shipping phase. Opens **only** if both:

1. A customer requests a cross-stack *shared-quota* bundle.
2. Federated-portal operational overhead exceeds one engineer-week per
   quarter.

If both fire, open an ADR choosing between option A (converge on
`entitlements-service`, migrate cutline off its own auth stack) and
staying federated with stronger tooling.

## Reusable surfaces to lean on (do not rewrite)

- [`go-platform/audit`](go-platform.md) + `audit/durable` — ADR-0018
  emission template. Holocron, MCP, cutline all adopt it.
- [`go-platform/otel`](go-platform.md) — standard OTel bootstrap;
  per-provisioner counters + spans.
- [`go-platform/httputil`](go-platform.md) + `httpmw` — HTTP handlers
  + middleware stack for the new endpoints.
- [`go-platform/jwtutil`](go-platform.md) — JWT auth for
  `/internal/provision` + `/internal/subscription_event`.
- Cutline's existing `billing.usage_events` + aggregator + 402
  enforcement ([`cutline.md`](cutline.md) "Current state (2026-12-18)")
  — do not re-derive.
- `entitlements-service`'s existing bundle catalog + ADR-0027 / 0028
  shape ([`identity-platform-go.md`](identity-platform-go.md)) — only
  add seed data.
- [`jk-metering`](jk-metering.md)'s poll → Lago path — unchanged.

## Decision gates

**Forced now (Phase 1 cannot ship without a locked answer):**

- **Trust boundary for `login-ui → <backend>/internal/*`** — internal
  JWT via identity-platform-go `auth-server`. Codified in ADR-0033.
- **Tenant identity root** — identity-service. Codified in ADR-0034.
  Phase 1 adds the column where missing + a one-time backfill.
- **Stripe Subscription ownership** — `login-ui`. Cutline's Stripe
  webhook becomes a consumer. Codified in cutline ADR-0001.

**Can wait:**

- **Cutline-fork convergence** — Phase 4 gate.
- **Unifying the two audit schemas** — both conform to ADR-0018;
  cosmetic alignment can slip.
- **Dashboard look-and-feel and self-serve plan-change UX** — Phases 2
  and 3.

## Reference

- [`identity-platform-go.md`](identity-platform-go.md) — the host
  service for the portal.
- [`cutline.md`](cutline.md) §"Current state (2026-12-18)" — the
  shipped Phase 2 Slices 1–7 that the federation bridge reads from.
- [`holocron.md`](holocron.md) — JWKS auth mode that the portal
  issues broker credentials against.
- [`jk-metering.md`](jk-metering.md) — the metering shim that remains
  unchanged under the portal.
- [`agentic-posture.md`](agentic-posture.md) — the Phase B gap
  analysis the portal closes.
- [`billing-and-metering-setup.md`](billing-and-metering-setup.md) —
  the design-time sequence; Phase 1 turns the one-Stripe-subscription
  variant on.
- [`operator-runbook.md`](operator-runbook.md) — will gain a §13
  portal-deploy section when Phase 1 lands.
