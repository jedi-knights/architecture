# Portal bundle catalog

The authoritative list of bundle IDs the ADR-0033 unified portal
(`login-ui`) dispatches to each backend. This page settles the naming
drift surfaced by `identity-platform-go` issue #319 — before this
doc, the plan file was the only reference and three of its four
example IDs did not match what the receiving backends actually accept.

Every row below is pinned against a specific source file in the
receiving backend. When a backend adds, renames, or removes a bundle,
update both that backend's catalog map AND this doc in the same PR —
drift here breaks portal checkout silently.

## How dispatch works

`login-ui`'s aggregator keys on the bundle ID's prefix (see
`identity-platform-go/services/login-ui/internal/container/portal.go`
`BundleDispatchPrefix`):

| Prefix | Routes to |
|---|---|
| `cutline-*` | `cutlineservice.PlanActivator` → cutline `/internal/provision` |
| `holocron-*` | `holocronservice.PlanActivator` → holocron `/internal/provision` |
| (fallback) | `entitlementsservice.ServiceProvisionerBridge` → entitlements-service `/accounts/{id}/plans` |

The prefix lookup is exact — a bundle ID of `holocron-whatever` routes
to holocron regardless of whether that string is a real bundle on the
holocron side. The receiving backend is the one that validates the
full ID against its catalog map and returns 404 on an unknown value.

## Catalog

### cutline (source: `cutline/internal/billing/provision/provision.go:143-145`)

| Bundle ID | Maps to `plan_tier` | Notes |
|---|---|---|
| `cutline-tier-free` | `free` | Free tier (women's soccer D1 basics, 1k calls/mo, 10 rpm) |
| `cutline-tier-developer` | `developer` | $-TBD, D1 men + women, 500k calls/mo, 60 rpm |
| `cutline-tier-pro` | `pro` | $-TBD, full sport/division surface, higher ceilings |

Cutline owns pricing + tier definitions in `cutline/internal/billing/planscope/planscope.go`. Pricing columns above are placeholders — operator fills in `display_price` at `LOGIN_UI_PORTAL_CATALOG_JSON` composition time.

### holocron (source: `holocron/broker/internal/provisioning/provisioning.go:106-107`)

| Bundle ID | Maps to `quota_profile` | Notes |
|---|---|---|
| `holocron-broker-starter` | `starter` | Entry tier — connection + topic quotas per ADR-0006 §5 |
| `holocron-broker-pro` | `pro` | Higher quotas |

The entitlements seed (`services/entitlements-service/seeds/touchline-catalog.sql:390-394`) ALSO contains `holocron-broker-starter` + `holocron-broker-pro` plan rows. Those rows are currently **dead data** — the dispatcher prefix match sends every `holocron-*` bundle to holocronservice, not the entitlements bridge. See `identity-platform-go` issue #319 for the dual-fan-out design question. Until that resolves, treat the entitlements rows as informational only.

### MCP (source: `services/entitlements-service/seeds/touchline-catalog.sql:390-391`)

| Bundle ID | Routes via | Notes |
|---|---|---|
| `mcp-nwsl-tier-1` | entitlements bridge | Full NWSL MCP surface, standalone |
| `mcp-ecnl-tier-1` | entitlements bridge | Full ECNL MCP surface, standalone |

MCP bundles don't have a backend-side `/internal/provision` — provisioning IS the entitlements plan-attach, because MCP enforcement reads from entitlements at authorization time. The MCP binaries themselves remain unchanged by a provisioning call.

### OAuth

Not yet specced. The plan file's `oauth-pro` example does not resolve
to a plan row, a bundle, or a tier in any backend's catalog.

Open product questions before shipping an OAuth bundle:
- What does "OAuth Pro" grant that a free portal signup does not? Higher
  rate limits on identity-platform? Multiple OAuth clients per account?
  SCIM? SAML federation?
- Is it an entitlements-bridge bundle (routes to the fallback), or does
  identity-platform's auth-server need a `/internal/provision`-shaped
  endpoint of its own?
- How does enforcement happen — do auth-server's token-issuance paths
  branch on the account's attached plan?

Until this is resolved, portal catalogs omit the OAuth bundle. The §13
staging smoke exercises fan-out with three bundles (one cutline, one
holocron, one MCP), which is sufficient to prove the aggregator's
dispatch, Stripe webhook, and lifecycle paths.

## Composing `LOGIN_UI_PORTAL_BUNDLE_PRICES_JSON`

Each key must match a bundle ID from the tables above. Each value is a
Stripe test-mode `price_...` id from the Stripe dashboard → Products →
Prices.

```json
{
  "cutline-tier-pro": "price_REPLACE",
  "holocron-broker-starter": "price_REPLACE",
  "mcp-nwsl-tier-1": "price_REPLACE"
}
```

## Composing `LOGIN_UI_PORTAL_CATALOG_JSON`

The catalog is what `/portal/plans` renders. Grouping is operator
choice (one service per group, any user-visible display name). The
`bundle_id` values must match keys in `BUNDLE_PRICES_JSON` exactly.

```json
{
  "services": [
    {
      "service_id":   "cutline",
      "display_name": "Cutline Sports Data",
      "description":  "Standings, scoreboards, team data.",
      "bundles": [
        {"bundle_id":"cutline-tier-pro","name":"Cutline Pro",
         "description":"Full sport + division surface","display_price":"$99/mo"}
      ]
    },
    {
      "service_id":   "holocron",
      "display_name": "Holocron Broker",
      "description":  "Managed pub/sub with portfolio-grade quotas.",
      "bundles": [
        {"bundle_id":"holocron-broker-starter","name":"Holocron Starter",
         "description":"Entry tier","display_price":"$49/mo"}
      ]
    },
    {
      "service_id":   "mcp",
      "display_name": "MCP Access",
      "description":  "NWSL and ECNL model-context tools.",
      "bundles": [
        {"bundle_id":"mcp-nwsl-tier-1","name":"NWSL Tier 1",
         "description":"Full NWSL surface","display_price":"$19/mo"}
      ]
    }
  ]
}
```
