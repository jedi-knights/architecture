# Portal on apex (subpath mount under jedi-knights.tech)

Make `login-ui`'s sign-in, sign-up, and dashboard flows reachable as
subpaths of the apex domain — `jedi-knights.tech/portal/sign-in`,
`/portal/sign-up`, `/portal/dashboard` — rather than at
`jk-login-ui.fly.dev`. Match the apex site's visual identity so the
subpath feels like one product, not two.

- **Affected services:** `jk-api-gateway`, [`login-ui`](identity-platform-go.md)
- **Affected apex site:** [`jedi-knights.tech`](jedi-knights-tech.md) (Hugo + Ananke)
- **Status:** **Phase 1 shipped 2026-12-23**. DNS cutover complete; the gateway serves the apex, `/portal/*` reaches `login-ui`, `/portal/sign-in` 400s on missing `login_challenge` by design (temp workaround: apex nav says "Get started" → `/portal/sign-up`, tracked at [identity-platform-go#329](https://github.com/jedi-knights/identity-platform-go/issues/329) for the real fix). **Phase 2 stages 1, 2, and 3-Surface-1 shipped 2026-12-24** — shared design system at `/theme/jk.css`, linked from both the apex and login-ui, with login-ui's inline palette flipped from dark (slate/sky) to the apex look (near-white + Honeyed Terracotta). Phase 2 remaining: delete login-ui's inline `<style>` in favor of jk.css classes (pure refactor), and migrate the remaining `.jk-*` adoption. Phase 3 (retire the standalone hostname from docs) absorbed into the Phase 1 cutover — orphan infra already destroyed.
- **Prior state retired 2026-12-24:** `jedi-knights-website` Fly app destroyed, `s3://jedi-knights.tech` bucket removed, certs detached. The private `jedi-knights/website` source repo archived 2026-12-24 with its `FLY_API_TOKEN` secret deleted.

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
| **Keep apex on S3** (current `aws s3 sync` deploy) or **S3 + CloudFront** for the Hugo origin | Public-internet hop from gateway to origin + the only non-6PN upstream in `gateway.yaml`; two vendors in the apex cold path. Replaced by a `jk-apex` static container on Fly — see Phase 1 and the gateway audit subsection. |

## Shape at a glance

```mermaid
graph LR
    User[Customer browser]

    subgraph Edge
        Gateway[jk-api-gateway<br/>owns jedi-knights.tech TLS]
    end

    subgraph Origins
        Hugo[jk-apex<br/>caddy:alpine Hugo static<br/>/, /posts/*, /en/*]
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
- **OAuth redirect URIs come from one list.** No current clients
  have browser-flow URIs — the registry today holds only
  `client_credentials` clients with empty `redirect_uris`. When
  browser-flow (`authorization_code`) clients eventually land, their
  registered URIs use the apex only.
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

Changes, grouped by repo. The `jk-apex` deploy must land before the
gateway config PR, otherwise the catch-all route points at a
non-existent upstream and every non-portal request on
`jedi-knights.tech` returns 502.

- **`jedi-knights.tech` (new Fly app `jk-apex`)**: bake the Hugo
  `public/` build into a static container (`FROM caddy:alpine` with
  `COPY public /srv` and the default `caddy file-server --root /srv
  --listen :8080` entrypoint is enough), deploy as `jk-apex` to Fly
  in `iad`, `[http_service] internal_port = 8080`, always-on
  (`auto_stop_machines = false`, `min_machines_running = 2`) to
  match the other apex-adjacent services. Flip `hugo.toml`'s
  `baseURL` from `'https://example.org/'` to
  `'https://jedi-knights.tech/'` in the same PR. Rewire
  `.github/workflows/ci.yml`'s deploy job from `aws s3 sync` to
  `fly deploy -c fly.apex.toml` — the current workflow also has a
  latent bug (`--baseURL "${{ steps.pages.outputs.base_url }}/"`
  references a `pages` step that is never defined; Hugo builds with
  an empty baseURL today), which the rewrite fixes incidentally.
  Decommission `s3://jedi-knights.tech` and the repo's AWS
  credentials afterward.
- **`jk-api-gateway`**: `fly certs add` for `jedi-knights.tech` and
  `www.jedi-knights.tech` on `jk-api-gateway` (operator step, no code
  change); two new `gateway.yaml` route blocks (`/portal` and
  `/assets/portal` → `jk-login-ui.internal:8087`, both with
  `strip_prefix: ""`), plus a `path_prefix: "/"` catch-all →
  `jk-apex.internal:8080`. DNS A/AAAA records on `jedi-knights.tech`
  point to the gateway. No gateway Go change.
- **`identity-platform-go/services/login-ui`**: new
  `PORTAL_BASE_PATH` + `SESSION_COOKIE_DOMAIN` env vars; one mux wrap
  (`http.StripPrefix(basePath, mux)`) at the composition root so
  `routes.go` patterns stay unchanged; one template funcmap helper
  (`{{ path "/sign-in" }}`) called from 14 attribute sites; the two
  Go URL builders (`signup.go:146`, `portal_dashboard.go:103`)
  prefixed; the reset-challenge cookie's `Path` either threaded or
  widened to `/`.
- **`jk-identity-service`**: flip
  `IDENTITY_EMAIL_PASSWORD_RESET_URL_TEMPLATE` in
  `fly.identity-service.toml` from
  `https://jk-login-ui.fly.dev/reset-password?token={{token}}` to
  `https://jedi-knights.tech/portal/reset-password?token={{token}}`.
  This is the only production env var carrying the old hostname in
  user-facing content today; the OAuth-redirect surface is empty of
  login-ui-hostname entries and the fleet has no CORS middleware to
  update (see the audit subsection below).
- **`jk-auth-server`**: no `AUTH_LOGIN_UI_URL` to update today —
  authorization_code is not yet deployed. When it lands, wire the
  apex URL directly; never stage via `jk-login-ui.fly.dev`. (The
  trajectory previously listed a "CORS allowlist adds apex origin"
  step here. Audit found no CORS middleware anywhere in the fleet
  — `go-platform/httpmw.Stack` has none, auth-server registers none,
  no `Access-Control-*` references in the repo. Step dropped.)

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
  `http://jk-login-ui.internal:8087` with `strip_prefix: ""`.
  Internal hostname + port confirmed from `fly.login-ui.toml`:
  always-on (`auto_stop_machines = false`, `min_machines_running =
  2`) so `.internal` works without `.flycast` auto-wake; port 8087
  matches both `LOGIN_UI_SERVER_PORT` and `internal_port`.
- One new route block — `apex` (`path_prefix: /`) pointing at
  `http://jk-apex.internal:8080` (the new Hugo static container on
  Fly), also `strip_prefix: ""`.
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

Hugo origin decision (2026-12-22): **`jk-apex` on Fly** — static
container serving the compiled `public/` dir, same-region (`iad`) as
the gateway, reachable over 6PN at `http://jk-apex.internal:8080`.
Rationale: matches the house pattern (every apex-adjacent service is
already on Fly over 6PN), collapses two trust boundaries (public-
internet hop to S3 + S3 IAM) into one (Fly 6PN), and `strip_prefix:
""` + `path_prefix: "/"` catch-all is designed around an internal
origin — a public-internet upstream would be the only such route in
`gateway.yaml` and the inconsistency is itself a smell. Rejected:
S3 direct (HTTP-only website endpoint, no CDN) and S3 + CloudFront
(two vendors in the apex cold path, raw-distribution-domain required
to avoid a `jedi-knights.tech` alias loop, invalidations become part
of deploy). The existing AWS deploy infrastructure
(`.github/workflows/ci.yml`'s `aws s3 sync` step,
`s3://jedi-knights.tech` bucket, repo's `AWS_ACCESS_KEY_ID` secrets)
is decommissioned as part of the Phase 1 `jk-apex` deploy (see the
Phase 1 changes list above).

No ADR needed. One PR in `api-gateway`, one PR in `jedi-knights.tech`
(the `jk-apex` deploy).

#### Sizing — OAuth clients audit (2026-12-22)

Audited `identity-platform-go` on `main`. The "does any OAuth client
need both hostnames during cutover?" open question turns out to rest
on a false premise — **there are no OAuth clients with browser-flow
redirect URIs today, and none will exist through Phase 1.**

Evidence:

- **Authorization_code is not deployed.** `fly.auth-server.toml`'s
  `[env]` block has no `AUTH_LOGIN_UI_URL`.
  `services/auth-server/internal/container/container.go:774` treats
  that as "login-ui not wired" — the authcode issuer returns nil and
  `HasLoginUI: false`. The fly.toml comment is explicit: "Phase 1
  deploys only auth-server + client-registry-service +
  token-introspection-service, serving `client_credentials` grants
  for a machine-to-machine consumer (cutline)."
- **All currently-registered clients are `client_credentials` with
  empty `redirect_uris`** by construction. The only client with
  evidence in the workstream history (verify-metering probe,
  `client_id = 21362c138f5e4257ab0ee3fbb4f4b5e1`, registered
  2026-10-25) has `grant_types: ["client_credentials"]` and per
  runbook §12 convention `redirect_uris: []`.
- **No `jedi-knights.tech` references in `identity-platform-go`**
  (grep clean) — every apex mention is still aspirational.
- **No CORS middleware anywhere in the fleet.** `go-platform/httpmw/
  Stack` (RequestID → TraceID → Recovery → Logging) has no CORS
  step; `services/auth-server/` registers no CORS of its own; grep
  for `Access-Control-*` across the repo returns zero hits. The
  "add apex origin to auth-server CORS allowlist" step the
  trajectory originally listed is a no-op — there is no allowlist.
  Fleet doesn't need CORS at Phase 1 because
  `/.well-known/openid-configuration` is served same-origin through
  `jk-api-gateway` once DNS cuts over.

The actual jk-login-ui.fly.dev hostname surface in the repo:

- `fly.login-ui.toml` (lines 5, 45, 49) — the service's own Fly
  config. Non-production-user-facing — comments and app name.
- `fly.identity-service.toml:25` —
  `IDENTITY_EMAIL_PASSWORD_RESET_URL_TEMPLATE`. **The only
  user-facing env var carrying the hostname today.** Flipped in the
  Phase 1 changes list above.
- `README.md:559` — doc.

Forward-looking: when authorization_code lands, set
`AUTH_LOGIN_UI_URL` on `jk-auth-server` directly to the apex URL
(`https://jedi-knights.tech`). Do not stage via
`jk-login-ui.fly.dev` — the hostname flip would be unnecessary
rework. Container.go:784 constructs it as
`strings.TrimRight(cfg.LoginUI.URL, "/") + "/device"` for the OIDC
`end_session_endpoint`, so the value needs to be the browser-facing
apex origin, not an `.internal` host.

Sized as one env-var edit in `fly.identity-service.toml`. No
registry mutations. The Phase 1 `jk-client-registry-service` step
originally scoped in the trajectory is a no-op today and has been
replaced above.

#### Retrospective — what actually shipped (2026-12-23 / 2026-12-24)

Phase 1 cutover executed over two days. Everything in the original
plan landed, plus seven items the audits missed or that only
surfaced during execution. Shipping record for the future reader:

- **`jk-apex` scaffold + first deploy** (`jedi-knights.tech#10`,
  `fly.apex.toml` + `Dockerfile` with pinned Hugo 0.114 extended +
  `caddy:alpine`).
- **CI rewrite from `aws s3 sync` to `fly deploy`** including
  the `hugo.toml` baseURL flip from `example.org` to the apex
  (`jedi-knights.tech#11`).
- **`login-ui` subpath-native refactor** (`identity-platform-go#322`
  → tag `login-ui/v0.9.0`): new `PORTAL_BASE_PATH`,
  `SESSION_COOKIE_DOMAIN`, template funcmap `{{ path }}` wired across
  14 attribute sites, `http.StripPrefix` wrap at `NewRouter`'s seam.
- **Gateway routes** (`api-gateway#11`): three `gateway.yaml` blocks
  (`/portal`, `/assets/portal`, `/` catch-all); no gateway Go
  change.
- **TLS certs + DNS flip**: `fly certs add` for apex + `www`;
  `_fly-ownership` TXT + `_acme-challenge` CNAME for pre-validation;
  Route 53 A/AAAA flipped from `jedi-knights-website` IPs to
  `jk-api-gateway` IPs. Cert issuance verified `Issued` before
  traffic flipped; zero downtime.
- **`identity-service` password-reset URL** flipped
  (`identity-platform-go#327`) + `jk-identity-service` redeployed.

Surfaced during execution and tracked separately:

- **Internal `/portal/*` prefix collision**
  (`identity-platform-go#325` → tag `login-ui/v0.9.1`): the
  trajectory's success-criterion URL `/portal/dashboard` collided
  with login-ui's internal `/portal/dashboard` route after
  StripPrefix (strip → `/dashboard` → no handler). Collapsed the
  three ADR-0033 internal routes (`/portal/plans`, `/portal/checkout`,
  `/portal/dashboard`) to bare paths so the gateway mount produces
  clean URLs.
- **Viper default registration miss**
  (`identity-platform-go#326`): `PortalConfig.BasePath` and
  `ServerConfig.SessionCookieDomain` were added to the structs but
  not to `v.SetDefault(...)`, so `AutomaticEnv` ignored the matching
  env vars. Fixed one commit later with two `SetDefault` lines.
- **GitHub secret pipe bug** (fixed in
  `jedi-knights.tech#12`): `fly tokens create ... | gh secret set
  --body -` stores a single byte from the pipe. Switched to tmpfile
  + stdin redirect (`gh secret set --body - < tmpfile`). Debug probe
  was the only way to see it — the secret is masked in logs.
- **Apex "Sign in" dead end**
  (`jedi-knights.tech#14`, follow-up tracked at
  `identity-platform-go#329`): login-ui's `/sign-in` requires an
  OAuth `login_challenge` by design and authorization_code is not
  yet deployed, so a cold click from the apex 400s. Temporary
  workaround on the apex: "Get started" → `/portal/sign-up` + Caddy
  `/login` → `/portal/sign-up` (temporary 302, uncached, flipped
  back when authcode lands).
- **Pre-cutover content orphan**
  (`jedi-knights.tech#15`): discovered during pre-destroy audit that
  a private `jedi-knights/website` repo had been serving the apex.
  Migrated the unique content (4 essays, 3 legal pages, 4 project
  cards) into `jedi-knights/jedi-knights.tech` before destroying
  `jedi-knights-website`.
- **ADR-0029 drift** (`identity-platform-go#328`): fleet-wide
  single-machine state on all five internal identity services.
  Observed during the `jk-identity-service` redeploy. Non-blocking
  for Phase 1; tracked for the fleet.

Four cross-repo issues track the loose ends:

| Issue | Shape | Blocks |
|---|---|---|
| `identity-platform-go#328` | ADR-0029 §2 single-machine drift (5 services) | Nothing user-facing; HA posture |
| `identity-platform-go#329` | Make `/sign-in` tolerate missing `login_challenge` | Required before flipping apex "Get started" back to "Sign in" |
| (Phase 2 scope) | Realize DESIGN.md as `/theme/jk.css` consumed by apex + portal | Scheduled separately; see Phase 2 below |
| (`jedi-knights/website` repo) | Archive or delete | No code dependency; operator call |

Phase 3 retroactively absorbed what was practically a no-op by
cutover — the Fly app and its DNS entry are already gone (the entire
`jedi-knights-website` source was decommissioned 2026-12-24). The
`jk-login-ui.fly.dev` hostname remains live on Fly (always will,
per Fly's auto-attached-`<app>.fly.dev` behavior); only its mention
in in-repo docs is being cleaned up as a follow-up pass.

### Phase 2 — Shared theme (realize DESIGN.md)

Compile the YAML tokens in `jedi-knights.tech`'s `DESIGN.md`
frontmatter (colors, typography scale, spacing, radius, component
specs) into CSS custom properties in
`jedi-knights.tech/static/theme/jk.css`, then realize the 8 named
components (`button-primary`, `button-ghost`, `card`, `nav-link`,
etc.) and 4 named rules ("One Accent," "Flat-At-Rest," "Tactile
Hover," "Measure-Wide") in the same stylesheet.

Both surfaces `<link>` it. The apex adds `<link rel="stylesheet"
href="/theme/jk.css">` to `layouts/partials/site-style.html` *after*
Ananke's `GetMainCSS` call, so system rules override Ananke defaults
where they conflict (links, button fills, accent surfaces) and leave
Tachyons utilities alone otherwise. The portal's `base.html` adds
the same `<link>` and starts adopting the component class names;
its current inline `<style>` block stays as a fallback until a visual
regression pass confirms every surface renders correctly without it.

Scope guardrails inherited from `DESIGN.md`:

- **No JavaScript framework, no SPA primitives.** The spec itself
  says "ship new components as Hugo partials/shortcodes with no-JS
  fallbacks." If Phase 2 scope creep proposes Tailwind, a CSS build
  step beyond Hugo's `resources.Get`, or a React-anywhere adoption,
  point at the Do's/Don'ts list in DESIGN.md.
- **One accent only.** DESIGN.md's "One Accent Rule" caps Honeyed
  Terracotta (`#c3663a`) to ~10% of any screen, never on backgrounds
  or borders. Phase 2 must not introduce a second interactive color.

#### Sizing — apex CSS source audit (2026-12-22)

Audited `jedi-knights.tech` on `main` (commit `b1bef37`). The "where
does the apex's CSS live?" open question has a non-obvious answer:
the **design system is in `DESIGN.md`** (YAML frontmatter + prose
rules), but **almost none of it is shipped in CSS yet**.

Shipped state:

- **Hugo pipeline:** Ananke theme's `GetMainCSS` partial concatenates
  `_tachyons.css` + 4 theme files into one fingerprinted blob served
  via `layouts/partials/site-style.html`.
- **Site overrides:** none via `config.toml`'s `custom_css` (empty).
  No `assets/css/` directory, no `<style>` tags in site `layouts/`,
  no custom stylesheet.
- **Only in-repo CSS customization:** 20 lines of `_styles.css`
  inside the theme directory, scoped to TOC + blockquote only.
- **Visual identity today = Tachyons utility classes composed inside
  `layouts/partials/*.html`** (`bg-black`, `near-white`,
  `measure-wide`, `fw2`, `light-silver`).

Not yet shipped (from `DESIGN.md`):

- **Honeyed Terracotta (`#c3663a`) accent.** Grep across the full
  repo including compiled theme CSS: the hex appears only in
  `DESIGN.md`. Link hover and button fill today are Ananke defaults.
- **The 8 components and 4 named rules** in the DESIGN.md frontmatter
  — specified, not yet realized.

This reshapes Phase 2. The original framing was "extract what the
apex already looks like and share it." Reality: the apex is also
pre-design-system, and `DESIGN.md` is the spec both surfaces need.
Phase 2's output is a stylesheet that realizes DESIGN.md — a net
design-system shipment that upgrades both surfaces simultaneously,
not a cosmetic chore. Stronger case for scheduling Phase 2 close to
Phase 1 instead of deferring.

Pre-cutover trap worth flagging now:

- **`hugo.toml` `baseURL` is still `https://example.org/`.** Must be
  flipped to `https://jedi-knights.tech/` before Phase 1 cutover, or
  absolute URLs in generated content break. Not a Phase 2 concern —
  flagged here so Phase 1 execution does not miss it.

#### Retrospective — what shipped in Phase 2 (2026-12-24)

Three stages landed same-day after Phase 1 was declared complete.
Shape matches the trajectory's original plan (`jk.css` tokens →
apex link → login-ui link → adoption) with one pragmatic deviation
noted below.

**Stage 1 — `static/theme/jk.css` + apex `<link>` wiring**
([`jedi-knights.tech#16`](https://github.com/jedi-knights/jedi-knights.tech/pull/16)).
9.1 KB stylesheet compiled from `DESIGN.md` frontmatter — 29 CSS
custom properties on `:root`, 6 named rules enforced via selectors
(One Accent, Tactile Hover, Flat-At-Rest, Measure-Wide, Reading
Gray, Thin-Weight Hero), 16 `.jk-*` component classes (prefixed
to avoid Tachyons/Ananke collisions). `<link>` appended to
`layouts/partials/site-style.html` *after* Ananke's `GetMainCSS`
so system rules win on conflicts. The one accent rule is scoped
`a:not([class*=white]):not([class*=light-silver]):not([class*=moon-gray]):hover`
to preserve nav/footer color behavior while catching plain content
links. No visible change to the apex layout — only link hover
color flips to Honeyed Terracotta on content pages.

**Stage 2 — login-ui `<link>` to `/theme/jk.css`**
([`identity-platform-go#330`](https://github.com/jedi-knights/identity-platform-go/pull/330)
→ tag `login-ui/v0.9.3`). Single `<link>` in `templates/base.html`
after the inline `<style>` block. Visually a no-op — login-ui
templates still used their own `.form` / `.primary` / `.card`
classes; Stage 2 only made the apex `--jk-*` tokens *available*
inside login-ui pages. Under the standalone `jk-login-ui.fly.dev`
deploy (no apex routing) `/theme/jk.css` 404s; the inline `<style>`
block is the fallback.

**Stage 3 Surface 1 — flip login-ui's inline palette to the apex**
([`identity-platform-go#331`](https://github.com/jedi-knights/identity-platform-go/pull/331)
→ tag `login-ui/v0.10.0`). Pragmatic deviation from the original
plan: instead of migrating templates markup from `.form` →
`.jk-form` etc. (and incurring a transition state where some
surfaces look old and others new), the inline `<style>` block's
VALUES were rewritten to the apex palette while keeping every
class name and selector shape intact. Zero template markup change.
Every login-ui surface (sign-up, sign-in, forgot-password,
reset-password, device, accounts, plans, dashboard) flipped
palette at once. Also swapped favicon fill `#38bdf8` → `#c3663a`
so the browser tab matches, and body font-family to the Avenir
Next stack mirroring `--jk-font-sans`.

Verified live on `https://jedi-knights.tech/portal/sign-up`:
`color-scheme: light`, `--bg: #f4f4f4`, `--accent: #c3663a`,
`--fg: #333333`, `h1` in Athelas serif, `.primary` button
tactile-hover `translateY(-2px)`, zero occurrences of the old
dark literals (`#020617`, `#38bdf8`, `#0b1220`, `#e2e8f0`).

Remaining Phase 2 scope (follow-ups, not blocking Phase 2 "done"):

- **Delete login-ui's inline `<style>` block** entirely and have
  templates consume `/theme/jk.css` directly via `.jk-*` classes.
  Pure refactor now — the inline block is a value-identical mirror
  of jk.css. Needs a visual regression pass per surface once
  template markup migrates. Not urgent.
- **Adopt `.jk-*` classes in the remaining login-ui surfaces**
  (`sign-in.html`, `forgot-password.html`, `reset-password.html`,
  `device.html`, `accounts.html`, `portal-plans.html`,
  `portal-dashboard.html`) once the first bullet lands. One PR
  per surface or grouped by chrome similarity.
- **`/portal/sign-in` dead-end** ([`identity-platform-go#329`](https://github.com/jedi-knights/identity-platform-go/issues/329))
  still returns a plain-text 400 "missing login_challenge" — no
  base.html, no palette. Related to the broader "teach /sign-in
  to tolerate missing login_challenge" work; when that lands, the
  styled chrome will surround the sign-in form at the apex nav
  entry too and the apex can flip "Get started" back to "Sign in."

### Phase 3 — Retire the standalone hostname

Remove `jk-login-ui.fly.dev` from any in-repo docs that still link
to it. (Neither CORS nor OAuth-redirect allowlists need cleanup —
the fleet has no CORS middleware and no OAuth clients with browser-
flow redirect URIs exist; both findings in the Phase 1 audit
subsection.) The Fly app itself remains — it is the origin the
gateway proxies to — and Fly's auto-attached `<app>.fly.dev`
hostname stays live for as long as the app exists. "Retired" here
means "undocumented," not "unroutable." That self-heals the stale-
email case: any password
reset email sent before cutover continues to resolve through its
TTL even if a user clicks post-cutover.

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
  reach — but that is a constraint on the Phase 2 realization, not a
  separate phase.

## Reference

- [`portal.md`](portal.md) — the trajectory this subpath mount hangs
  off; `login-ui` is the host service and this doc only affects where
  it is reachable from, not what it does.
- [`identity-platform-go.md`](identity-platform-go.md) — `login-ui`
  service shape and template layout.
- [`jedi-knights-tech.md`](jedi-knights-tech.md) — apex Hugo site;
  source of the chrome being shared.
- `jedi-knights.tech/DESIGN.md` — authoritative design system for the
  apex (YAML tokens + named rules); the spec Phase 2 realizes.
- [`operator-runbook.md`](operator-runbook.md) — will gain an
  apex-cutover section when Phase 1 ships.
