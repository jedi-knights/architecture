# SSO upstream (GitHub + Google) for the portal

Add "Continue with GitHub" and "Continue with Google" accelerators on
`/portal/sign-in` and `/portal/sign-up` so users with an existing
GitHub or Google identity can authenticate against the portal without
creating a password.

- **Affected services:** `jk-identity-service`, `jk-login-ui`
- **Not affected:** `jk-auth-server` (Hydra) stays the downstream
  OAuth-server speaker to relying parties. This trajectory is about
  consuming *upstream* IdPs, not changing what we expose to RPs.
- **Status:** **Design-only. Blocked on you provisioning OAuth
  apps.** No code lands from this doc; it exists so the implementation
  session has a concrete punch list once upstream credentials exist.
- **Impeccable finding:** closes F14b (the SSO-accelerator half of
  F14) from the 2026-12-24 `/portal/sign-up` critique arc. The
  autofocus half shipped in `identity-platform-go#338`.

## Why it exists

Password-only signup is a known conversion-funnel drag. The 2026-12-24
impeccable arc ranked F14 (autofocus + inline SSO) as P2 on Nielsen #7
Flexibility. The autofocus half shipped; SSO was deferred because the
work spans provider provisioning (external to this codebase),
identity-service route additions, and a UI contract — more surface
than any single polish PR should carry.

Standing it up on the design side first — without shipping UI chrome
that would stub to a disabled button or a 404 — matches the
Feature Skeptic rule in `ocrosby/claude-config`: don't ship pretend
affordances.

## What you provision first (outside this repo)

Both OAuth apps have free tiers that cover development and
production for a single-tenant portal.

### GitHub OAuth App

1. <https://github.com/settings/developers> → "OAuth Apps" → "New".
2. **Application name:** "The Jedi-Knights Collective (production)"
   (and a second one named `...-dev` if you want to iterate against
   `localhost`).
3. **Homepage URL:** `https://jedi-knights.tech`.
4. **Authorization callback URL:** `https://jedi-knights.tech/portal/auth/github/callback`.
   Exactly this path — GitHub's callback URL matcher is literal, no
   wildcards. (A dev app would use
   `http://localhost:8080/portal/auth/github/callback`.)
5. Generate a client secret. Record the **Client ID** (public) and
   **Client Secret** (confidential) for the Fly-secrets step.
6. GitHub returns `user:email` scope's `email` (and `name` in
   `/user`); both suffice. No `repo` or `admin` scopes — don't ask
   for more than account-match needs.

### Google OAuth 2.0 client

1. <https://console.cloud.google.com/apis/credentials> → "+ Create
   Credentials" → "OAuth client ID".
2. **Application type:** Web application.
3. **Authorized JavaScript origins:** `https://jedi-knights.tech`
   (no trailing slash).
4. **Authorized redirect URIs:** `https://jedi-knights.tech/portal/auth/google/callback`.
5. Consent-screen scopes: `openid`, `email`, `profile`. No
   Workspace-admin scopes.
6. Record **Client ID** and **Client Secret**.

## Config shape for identity-service

Register four secrets on `jk-identity-service` (and the dev app, if
you cut one). Secrets are URL-safe strings; `fly secrets set`
accepts them inline for client IDs (public) but prefer a file or
stdin for the client secrets.

```
IDENTITY_GITHUB_CLIENT_ID
IDENTITY_GITHUB_CLIENT_SECRET
IDENTITY_GOOGLE_CLIENT_ID
IDENTITY_GOOGLE_CLIENT_SECRET
```

Config struct additions (mirror existing viper fields in
`services/identity-service/internal/config`):

```go
type UpstreamProviderConfig struct {
    Enabled      bool   `mapstructure:"enabled"`
    ClientID     string `mapstructure:"client_id"`
    ClientSecret string `mapstructure:"client_secret"`
}

type UpstreamIdPConfig struct {
    GitHub UpstreamProviderConfig `mapstructure:"github"`
    Google UpstreamProviderConfig `mapstructure:"google"`
}
```

Registered via `v.SetDefault("upstream_idp.github.enabled", false)`
so both providers degrade to disabled when secrets are missing.
Login-ui calls a `/providers` endpoint on identity-service (next
section) to decide whether to render each button — a provider with
`Enabled: false` is omitted, not greyed out.

## Identity-service route table

Four routes per provider. The pattern mirrors identity-service's
existing `/sign-up`/`/sign-in` handlers so the error-handling and
logging seams stay consistent.

| Method | Path | Purpose |
|---|---|---|
| GET  | `/providers` | Returns `[{name, label, enabled}]` for login-ui to decide which buttons to render. |
| GET  | `/auth/github/start` | Redirects to GitHub `authorize` with a state cookie set. |
| GET  | `/auth/github/callback` | Exchanges code → user, matches/creates account, sets session, redirects. |
| GET  | `/auth/google/start` | As above for Google. |
| GET  | `/auth/google/callback` | As above for Google. |

State-cookie convention (CSRF defense):

- Cookie name `jk_oidc_state`, `HttpOnly`, `Secure`, `SameSite=Lax`,
  `Path=/portal/auth/`, 10-minute TTL.
- Value is a 32-byte random token, base64url-encoded.
- Callback compares the cookie's token with the `state` query param;
  mismatch → 400, clear cookie.
- The cookie also carries the originating `login_challenge` (if
  present on `start`) so the callback can close the Hydra loop the
  same way `/sign-in` does.

Account-linking strategy (the piece that's easy to get wrong):

- If the upstream email matches an existing user's primary email,
  **link** the upstream identity to that user. Store
  `(provider, upstream_subject_id)` in a new `user_identities` table
  alongside `user_id`. Don't link by `name` — only by verified email.
- If no match, create a new user with that email + a random long
  password hash (the user can reset via `/forgot-password`).
- If the upstream email is **unverified** (GitHub allows this;
  Google does not), reject with "Verify your email on GitHub first"
  rather than link to a potentially squattable address.

## Login-ui wiring

Two things change on `login-ui`:

1. **`base.html`** grows a provider list fetched at template
   render time (or a server-injected slice). Buttons render only for
   providers whose `enabled` is true.
2. **`sign-in.html` / `sign-up.html`** render the provider list
   above the email field, separated by a hairline "or continue with
   email" rule. Same button order on both pages so returning users
   land in the right muscle memory.

Button shape follows DESIGN.md's Rectangle-Default rule + the
existing `.primary` style, but neutral (not Terracotta) — SSO
buttons are secondary CTAs by convention, and the primary accent
should stay with "Create account" / "Sign in" so the One Accent rule
holds. Reuse `.jk-button-ghost` from `/theme/jk.css` with a
provider-mark SVG at left.

## Success criteria

- A user clicks "Continue with GitHub" on `/portal/sign-up`, is
  bounced through github.com, lands back on `/portal/dashboard`
  authenticated, no password in the account.
- The same user, later, clicks "Continue with GitHub" on
  `/portal/sign-in` and lands authenticated against the same user id
  (not a duplicate account).
- A user who already signed up with password `alice@example.com`
  and then clicks "Continue with Google" with the same email lands
  in the *same* account, with Google now linked.
- Removing `IDENTITY_GITHUB_CLIENT_ID` from Fly secrets and
  redeploying hides the GitHub button; the `/auth/github/*` routes
  return 404 (or 503 behind the existing wired-guard pattern).

## Out of scope for this trajectory

- Enterprise SSO (SAML, Okta, Azure AD). Follow-up once a customer
  asks for it; the `user_identities` table shape leaves room.
- Account unlinking UI. First version: contact-support flow.
- Social buttons for other providers (Apple, Microsoft, X). Add
  providers one at a time, each with its own OAuth-app provisioning
  step.

## Tracking

- F14b in `~/.claude/projects/-Users-omar-src-github-com-jedi-knights-architecture/memory/project_portal_signup_impeccable_arc.md`.
- Implementation issue goes on `jedi-knights/identity-platform-go`
  once OAuth apps are provisioned; link back to this doc from the
  issue body so future readers get the full contract.
