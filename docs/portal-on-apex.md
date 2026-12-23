# Portal on apex (subpath mount under jedi-knights.tech)

Make `login-ui`'s sign-in, sign-up, and dashboard flows reachable as
subpaths of the apex domain — `jedi-knights.tech/portal/sign-in`,
`/portal/sign-up`, `/portal/dashboard` — rather than at
`jk-login-ui.fly.dev`. Match the apex site's visual identity so the
subpath feels like one product, not two.

- **Affected services:** `jk-api-gateway`, [`login-ui`](identity-platform-go.md)
- **Affected apex site:** [`jedi-knights.tech`](jedi-knights-tech.md) (Hugo + Ananke)
- **Status:** Design draft 2026-12-22. Not scheduled.
- **Blocks:** nothing shipped today; `jk-login-ui.fly.dev` continues to
  serve the portal until Phase 3.

## Why it exists in this portfolio

Today the portal lives at `jk-login-ui.fly.dev`. From a customer's
perspective, that URL is a visibly separate product: a `.fly.dev`
hostname, an un-themed page, and no visual link back to the brand they
just read about on `jedi-knights.tech`. Intent is one product;
delivery reads as two.

Two problems compound:

1. **Hostname trust.** Users bounce between `jedi-knights.tech` and
   `jk-login-ui.fly.dev`. For a billing-facing flow that is the worst
   possible trust signal.
2. **Visual drift.** [`portal.md`](portal.md) Phase 1 ships with no
   theming budget; `jedi-knights.tech`'s Ananke-derived chrome does
   not propagate.

Mounting the portal as a subpath of the apex closes both: one origin
for cookies, one visual language, one hostname in the Stripe receipt's
"Managed by" line.

## Direction: gateway path-mount + shared tokens

Keep today's internal shape (`login-ui` on Fly, `jedi-knights.tech` as
a Hugo static site). Change two things:

- **`jk-api-gateway` owns `jedi-knights.tech`.** It terminates TLS for
  the apex, routes `/portal/*` and `/assets/portal/*` to `login-ui`
  (both with `strip_prefix: ""` so the full path reaches the service),
  and routes everything else (`/`, `/posts/*`, `/en/*`, `/theme/*`,
  `/assets/apex/*`) to the Hugo origin via a `path_prefix: "/"`
  catch-all.
- **A shared CSS "theme bundle"** served from a stable URL on the apex
  origin; `login-ui`'s HTML templates `<link>` it. One edit updates
  both surfaces.

Alternatives considered and rejected:

| Alternative | Why not |
|---|---|
| **Subdomain (`login.jedi-knights.tech`)** | Cheap (DNS + Fly cert, no gateway change). User direction is one product, one origin — a subdomain still reads as two systems. |
| **Reverse-proxy inside `login-ui`** (serve `/` by proxying the Hugo build from the identity service) | Puts a static-site-serving concern inside a Go identity service. Wrong layer. |
| **Rebuild apex as a framework app that embeds the portal** | High rebuild cost for a visual-alignment problem. Hugo stays fit-for-purpose for marketing content. |
| **Copy the apex CSS into `login-ui`** | Drifts the day someone touches the apex theme. Eliminating a shared source is the entire point of this trajectory. |

## Shape at a glance

```mermaid
graph LR
    User[Customer browser]

    subgraph Edge
        Gateway[jk-api-gateway<br/>owns jedi-knights.tech TLS]
    end

    subgraph Origins
        Hugo[Hugo static origin<br/>/, /posts/*, /en/*]
        LoginUI[login-ui<br/>/portal/sign-in, /portal/sign-up,<br/>/portal/dashboard, /portal/billing/*]
        ThemeCSS[/theme/jk.css<br/>shared tokens + chrome/]
    end

    User -->|HTTPS jedi-knights.tech| Gateway

    Gateway -->|/portal/*, /assets/portal/*| LoginUI
    Gateway -->|/ catch-all, /theme/*, /assets/apex/*| Hugo

    LoginUI -. link rel=stylesheet .-> ThemeCSS
    Hugo -. link rel=stylesheet .-> ThemeCSS
```

## Key invariants

- **One origin, one cookie scope.** Session cookies set by `login-ui`
  use `Domain=jedi-knights.tech`. The apex site today sets no cookies;
  keep it that way so the apex never accidentally re-scopes a session.
- **`login-ui` is subpath-native.** Template `action=` / `href=` and
  the two Go URL-builder helpers (`signup.go:146`,
  `portal_dashboard.go:103`) emit paths through a configurable prefix
  (`PORTAL_BASE_PATH`: default `""` for the current standalone
  deploy; set to `/portal` under the apex mount). The gateway passes
  the full path through — no `StripPrefix` at the edge. The service
  may strip internally (`http.StripPrefix(basePath, mux)` at the
  composition root) so `routes.go`'s existing patterns stay unchanged
  — the prohibition is on edge stripping, not on in-service
  stripping.
- **Asset path discipline.** `/assets/portal/*` → `login-ui`;
  `/assets/apex/*` → Hugo; `/theme/*` → Hugo. Prefixes are disjoint so
  the gateway router stays trivial and asset collisions are
  impossible.
- **OAuth redirect URIs come from one list.** Every client registered
  in `jk-client-registry-service` uses the apex URL; the
  `jk-login-ui.fly.dev` host is retired from allowlists at Phase 3.
- **The theme bundle is the source of truth** for colors, typography,
  and shared chrome. No parallel token set inside `login-ui`'s
  template directory.

## Phases

| Phase | Deliverable | Timeline |
|---|---|---|
| **1** | Gateway routes + subpath-native `login-ui` + redirect URIs | ~1 week |
| **2** | Shared theme bundle, portal re-skinned to match apex | ~3–5 days after P1 |
| **3** | Retire `jk-login-ui.fly.dev` as a public hostname | immediate after P2 |

### Phase 1 — Subpath mount (functional, un-themed)

Changes, grouped by repo:

- **`jk-api-gateway`**: `fly certs add` for `jedi-knights.tech` and
  `www.jedi-knights.tech` on `jk-api-gateway` (operator step, no code
  change); two new `gateway.yaml` route blocks (`/portal` and
  `/assets/portal` → `login-ui`, both with `strip_prefix: ""`), plus a
  `path_prefix: "/"` catch-all → Hugo origin. DNS A/AAAA records on
  `jedi-knights.tech` point to the gateway. No gateway Go change.
- **`identity-platform-go/services/login-ui`**: new
  `PORTAL_BASE_PATH` + `SESSION_COOKIE_DOMAIN` env vars; one mux wrap
  (`http.StripPrefix(basePath, mux)`) at the composition root so
  `routes.go` patterns stay unchanged; one template funcmap helper
  (`{{ path "/sign-in" }}`) called from 14 attribute sites; the two
  Go URL builders (`signup.go:146`, `portal_dashboard.go:103`)
  prefixed; the reset-challenge cookie's `Path` either threaded or
  widened to `/`.
- **`jk-client-registry-service`**: operator step — update OAuth
  redirect URIs for every client that lands on the portal.
- **`jk-auth-server`**: CORS allowlist adds the apex origin;
  `jk-login-ui.fly.dev` stays in the allowlist until Phase 3.

Success criterion: a prospect reaches `jedi-knights.tech/portal/sign-in`,
signs in, completes Stripe checkout, lands on
`jedi-knights.tech/portal/dashboard`, and nothing on
`jk-login-ui.fly.dev` is required for the flow.

#### Sizing — `login-ui` prefix audit (2026-12-22)

Audited `services/login-ui/internal/adapters/inbound/http/` on
identity-platform-go `main`. The service is not prefix-tolerant today
— 32 hardcoded sites — but nothing is structurally stuck. Grouped:

- **14 template sites** across 9 files in `.../http/templates/`
  (`sign-in.html`, `sign-up.html`, `forgot-password.html`,
  `reset-password.html`, `device.html`, `accounts.html`, `plans.html`,
  `portal-plans.html`, plus a cross-reference in `sign-in.html`→
  `/sign-up` etc.). All are `href=` / `action=` attributes on absolute
  paths. Migrate via one template funcmap helper
  (`{{ path "/sign-in" }}`).
- **15 route patterns** in `routes.go`. No edit needed if the
  composition root wraps the mux in `http.StripPrefix(basePath, mux)`
  — patterns stay as-is.
- **2 Go URL builders** — `signup.go:146` (`/billing/plans?` + query)
  and `portal_dashboard.go:103` (`/billing/portal?subject=` + ...).
  Prefix both.
- **1 cookie `Path`** — `password_reset.go:309` scopes
  `resetChallengeCookie` to `/reset-password`. Either thread the
  prefix or widen to `/` (looser scope, fewer env dependencies).

Not a concern — `base.html` has no `/assets/*` reference (inline CSS,
favicon is a data: URI), and the 8 `http.Redirect` callsites all
target either a parsed `*url.URL` from upstream, a Stripe-returned
URL, or the operator-configured `billingSuccessURL` / validated
`return_to`. None embed a hardcoded `login-ui` path.

One PR in `identity-platform-go`. No ADR needed.

#### Sizing — `jk-api-gateway` router audit (2026-12-22)

Audited `api-gateway` on `main` (commit `6041320`). The gateway is
shaped exactly for this — Phase 1 is a `gateway.yaml` edit, no Go
change.

What the router already supports:

- **Config-driven ordered path-prefix routing.** `gateway.yaml`'s
  `routes:` list is matched by `internal/application/router.go`
  (34 lines) — longest-prefix-wins via `sort.Slice` on
  `len(PathPrefix)` descending, first `HasPrefix` match wins. A
  `path_prefix: "/"` entry sorts last and functions as the catch-all
  (no code change needed to introduce the Hugo fallback).
- **`strip_prefix: ""` is the house idiom.** All 10 current routes
  pass the full path through; the per-route `StripPrefix` field is
  implemented in `internal/adapters/outbound/proxy/transport.go:65`
  but intentionally unused across the fleet. The trajectory's
  no-edge-stripping invariant is already baseline behavior, not an
  exception being carved out.
- **Direct precedent.** The `holocron-ui` route (the trailing block
  in `gateway.yaml`) is the exact pattern needed — a UI with
  `basePath` baked in, mounted at a prefix, `strip_prefix: ""` — and
  its comment literally says "the Next.js build bakes
  basePath=/holocron so the forwarded request path stays intact."
  Portal-on-apex is the same shape, s/holocron/portal/.
- **Also in place:** per-route timeout, `websocket: true` (not needed
  here but useful if dashboard grows SSE), JWT middleware with
  `public_paths` bypass, CORS, rate-limit, circuit-breaker, cache,
  retry — none gating.

Phase 1 `gateway.yaml` diff, concretely:

- Two new route blocks — `portal` (`path_prefix: /portal`) and
  `portal-assets` (`path_prefix: /assets/portal`), both pointing at
  `http://jk-login-ui.internal:<port>` with `strip_prefix: ""`.
- One new route block — `apex` (`path_prefix: /`) pointing at the
  Hugo origin, also `strip_prefix: ""`.
- TLS: operator runs `fly certs add jedi-knights.tech jk-api-gateway`
  and the `www.*` variant. `fly.toml` already has
  `force_https = true`; no edit needed.

Traps to flag inline when the config PR lands:

- **Auth middleware `public_paths`.** Currently lists `/auth/login`
  and `/auth/register` (aspirational). If gateway auth is ever
  enabled, the portal prefix must be added or every portal GET is a
  401.
- **`/health` collision.** Both gateway and login-ui serve `/health`.
  Not a problem under `/portal/*` mount — the login-ui `/health` is
  reachable only on its own origin. Flag for completeness.

Pre-Phase-1 unknowns (gating the config PR):

- **Hugo origin URL.** [`jedi-knights-tech.md`](jedi-knights-tech.md)
  says "Deploy: TBD (plain static hosting)." The catch-all needs
  *some* upstream URL — Fly (`.flycast` / `.internal`), Cloudflare
  Pages, S3, or similar. Phase 1 cannot ship until Hugo lives
  somewhere.
- **`login-ui` internal hostname + port.** The current Fly app is
  external-only at `jk-login-ui.fly.dev`; confirm its `.internal` /
  `.flycast` address and `internal_port` from
  `identity-platform-go/services/login-ui/fly.toml` before writing
  the route block.

No ADR needed. One PR in `api-gateway`.

### Phase 2 — Shared theme

Extract the apex's Ananke-derived color palette, type scale, and link
chrome into `jedi-knights.tech/static/theme/jk.css`. Both the Hugo
`<head>` and `login-ui`'s base template link it. The apex keeps
Ananke as the baseline; the portal templates adopt the subset they
need (CSS variables, button styles, form-field styles, header / footer
partials).

### Phase 3 — Retire the standalone hostname

Remove `jk-login-ui.fly.dev` from CORS, OAuth allowlists, and any
in-repo docs that still link to it. The Fly app itself remains — it
is the origin the gateway proxies to. Only the public hostname is
retired.

## Decision gates

**Forced in Phase 1:**

- **Where apex TLS terminates.** Either `jk-api-gateway` adds the apex
  cert and takes over DNS, or a thin edge (Fastly / Cloudflare) sits
  in front doing the path-routing. **Recommend:** gateway adds the
  cert — one fewer system, and the gateway already fronts every other
  customer-facing surface.
- **Asset namespace split.** `/assets/portal/*` vs. `/assets/apex/*`
  is the lowest-friction choice. Rejected: a single `/assets/*`
  namespace with per-file routing at the gateway — too brittle, a new
  asset in either repo risks silent collision.

**Can wait:**

- **Edge caching for the apex.** Hugo is already cheap to serve; a
  CDN in front of the gateway is a later concern.
- **Per-tenant / RP-branded portal pages.** `login-ui`'s multi-tenant
  template story (`identity-platform-go.md` §login-ui) proceeds
  independently. The theme bundle must not hardcode
  `jedi-knights` into class names an RP-branded override would need to
  reach — but that is a constraint on the Phase 2 extraction, not a
  separate phase.

## Open questions

- **Does any OAuth client need both hostnames during cutover?** If
  yes, Phase 3 slips until every client is migrated — and the CORS /
  allowlist cleanup becomes a per-client checklist rather than a
  single operator step.
- **Where does the apex's current CSS source live?** If it is pure
  Ananke the theme bundle starts from the theme's compiled output; if
  there are overrides under `jedi-knights.tech/assets/`, those are the
  extraction target.

## Reference

- [`portal.md`](portal.md) — the trajectory this subpath mount hangs
  off; `login-ui` is the host service and this doc only affects where
  it is reachable from, not what it does.
- [`identity-platform-go.md`](identity-platform-go.md) — `login-ui`
  service shape and template layout.
- [`jedi-knights-tech.md`](jedi-knights-tech.md) — apex Hugo site;
  source of the chrome being shared.
- [`operator-runbook.md`](operator-runbook.md) — will gain an
  apex-cutover section when Phase 1 ships.
