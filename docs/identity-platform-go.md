# identity-platform-go

A production-grade reference implementation of OAuth 2.1 / OpenID Connect in Go,
built as eight independently deployable services with clean hexagonal architecture
enforced at compile time.

- **Repo:** [`jedi-knights/identity-platform-go`](https://github.com/jedi-knights/identity-platform-go)
- **Language:** Go (workspace monorepo)
- **Deploy:** Fly.io (per-service `fly.<service>.toml`)
- **Shared library:** [`go-platform`](go-platform.md)

## What it is

A complete identity and access management platform that supports both
machine-to-machine (`client_credentials`) and human-interactive (`authorization_code`
+ PKCE + OIDC) flows. It demonstrates how to build a distributed OAuth/OIDC stack
with framework-agnostic business logic, dual-mode persistence (in-memory for local;
Postgres + Redis for production), and zero external dependencies for development.

## Service topology

```mermaid
graph TB
    Client[OAuth/OIDC client]
    Gateway[api-gateway<br/>rate limit • cache • CB]

    subgraph Platform["identity-platform-go"]
        AS[auth-server<br/>:8080<br/>OAuth/OIDC]
        IS[identity-service<br/>:8081<br/>users + auth]
        CRS[client-registry<br/>:8082<br/>RFC 7591/7592]
        TIS[token-introspection<br/>:8083<br/>RFC 7662]
        APS[authz-policy<br/>:8084<br/>RBAC eval]
        LUI[login-ui<br/>:8087<br/>sign-in / consent]
        ERS[example-resource<br/>:8085<br/>RFC 6750 demo]
        ENT[entitlements<br/>:8086<br/>quota + Lago prices]
    end

    subgraph Stores["Persistence"]
        PG[(PostgreSQL<br/>relational)]
        RD[(Redis<br/>ephemeral + TTL)]
    end

    Client --> Gateway
    Gateway --> AS
    Gateway --> LUI
    Gateway --> ERS

    AS <-->|authn| IS
    AS <-->|client lookup| CRS
    AS <-->|login challenge| LUI
    ERS -->|introspect| TIS
    ERS -->|policy decision| APS
    TIS -->|JWKS / revocation| AS

    AS --> RD
    LUI --> RD
    APS --> RD

    IS --> PG
    CRS --> PG
    APS --> PG
    ERS --> PG
    ENT --> PG
    ENT <-->|quota + price lookup| AS
```

### Services

| Service | Port | Responsibility |
|---|---|---|
| **auth-server** | 8080 | Authorization server — issues access, ID, and refresh tokens; revocation; introspection; JWKS |
| **identity-service** | 8081 | User registration; password verification (bcrypt); identity claims for `/userinfo` |
| **client-registry-service** | 8082 | OAuth client lifecycle, secret validation, scope enforcement, RFC 7591/7592 dynamic registration |
| **token-introspection-service** | 8083 | Standalone validator — offline JWT verify via JWKS + Redis revocation check |
| **authorization-policy-service** | 8084 | RBAC evaluator over `{subject, resource, action}` tuples |
| **example-resource-service** | 8085 | Demonstrates two-layer authz: scope validation + policy call |
| **entitlements-service** | 8086 | Quota + Lago price enforcement per subject + plan (ADR-0027, ADR-0028) |
| **login-ui** | 8087 | Sign-in, registration, email verification, consent, logout, device approval, billing screens (multi-tenant, branded per RP) |

All inter-service communication is synchronous HTTP. No shared databases — each
service owns its data; service boundaries are enforced at the persistence layer.

## Architectural pattern

Ports and adapters (hexagonal) with strict, enforced dependency direction:

```
domain  →  application  →  ports  →  adapters
```

- **`domain/`** — pure business models and repository *interfaces*; no framework imports.
- **`application/`** — business logic (token issuance, PKCE validation, policy evaluation); depends only on domain interfaces.
- **`ports/`** — inbound (HTTP) and outbound (DB, sibling service) interfaces.
- **`adapters/`** — HTTP handlers, Postgres / Redis / in-memory repositories, inter-service HTTP clients.

Compile-time interface checks pinned at the declaration site catch drift early:

```go
var _ domain.ClientRepository = (*ClientRepository)(nil)
```

This is the ADR-0005 contract: every adapter declares the port it implements, so
swapping in-memory for Postgres at deploy time is mechanical, not exploratory.

### Patterns in use

- **Strategy** — pluggable OAuth grant types via `GrantStrategy` + `GrantStrategyRegistry` (ADR-0003).
- **Repository** — domain interfaces let adapters be swapped without touching application logic.
- **Specification** — composable, fine-grained policy rules.
- **Chain of Responsibility** — middleware pipeline (trace ID → recovery → logging → auth → handler).
- **Factory / Registry** — grant strategies; container-based DI (see [`go-platform`](go-platform.md)).

## Persistence model

Hybrid, environment-driven fallback. Every service can run with zero external
dependencies (in-memory) or with full persistence (Postgres + Redis), selected at
startup by env var.

| Data | Primary | Fallback | Toggle |
|---|---|---|---|
| Access / refresh tokens | Redis (TTL) | In-memory map | `AUTH_REDIS_URL` |
| Authorization codes | Redis (atomic GET+DEL) | In-memory map | `AUTH_REDIS_URL` |
| Revocation indices | Redis SET | In-memory set | `AUTH_REDIS_URL` |
| Users + credentials | Postgres | In-memory map | `DATABASE_URL` |
| OAuth clients | Postgres | In-memory map | `DATABASE_URL` |
| Authorization policies | Postgres | In-memory map | `DATABASE_URL` |
| SSO sessions | Redis | In-memory map | `LOGIN_UI_REDIS_URL` |
| Login challenges | Redis + memory | In-memory map | `AUTH_REDIS_URL` |

Postgres uses `pgx/v5` with embedded migrations via `golang-migrate`. Redis
stores ephemeral state with TTLs matching JWT expiry; atomic Lua scripts keep
replicas consistent.

## Authentication mechanisms

| Mechanism | Where | Standard |
|---|---|---|
| Bearer JWT (RS256) | Access tokens, ID tokens | RFC 6750, RFC 7519, RFC 9068, RFC 7518 |
| HTTP Basic | Confidential client auth at token endpoint | RFC 7617 |
| HTTP POST form | Confidential client auth at token endpoint | RFC 6749 §2.3.1 |
| PKCE-S256 | Authorization code flow (mandatory, public + confidential) | RFC 7636 |
| Password + bcrypt | User login via identity-service | de facto |
| Service bearer | Internal auth between login-ui ↔ auth-server | custom |

Detailed write-ups for each live under `docs/auth-mechanisms/` in the source repo.

## Authorization code + PKCE + OIDC flow

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant RP as Client (RP)
    participant LU as login-ui
    participant AS as auth-server
    participant IS as identity-service
    participant CR as client-registry

    RP->>AS: GET /oauth/authorize (state, nonce, PKCE challenge)
    AS->>CR: validate client + redirect_uri
    AS->>AS: persist LoginChallenge (5-min TTL)
    AS-->>LU: redirect with opaque challenge_id
    LU->>U: render sign-in (branded per RP)
    U->>LU: credentials
    LU->>IS: authenticate
    IS-->>LU: subject + claims
    LU->>AS: complete challenge (subject + consent)
    AS->>AS: mint authorization code (60s TTL, jti)
    AS-->>RP: redirect_uri?code=...&state=...
    RP->>AS: POST /oauth/token (code + verifier)
    AS->>AS: atomic Consume(code), verify PKCE
    AS-->>RP: access_token (RS256, at+jwt) + id_token + refresh_token
```

Replay defenses are layered:

- **Authorization code** — single-use, 60-second TTL, atomic `Consume`, `code_jti` claim on issued tokens (ADR-0009).
- **Refresh token family** — rotation marks tokens consumed (not deleted); reusing a consumed token revokes the entire family and cascades to all access tokens carrying that `family_id` (ADR-0014).

## OAuth / OIDC standards implemented

| RFC / Spec | What |
|---|---|
| RFC 6749 | OAuth 2.0 core (`client_credentials`, `authorization_code`, `refresh_token`) |
| RFC 6750 | Bearer token usage |
| RFC 7009 | Token revocation (idempotent) |
| RFC 7517 / 7518 | JWKS + JWA (RS256 primary, HS256 legacy) |
| RFC 7591 / 7592 | Dynamic client registration + management |
| RFC 7636 | PKCE (S256 only — `plain` rejected) |
| RFC 7662 | Token introspection (always 200 OK) |
| RFC 8414 | Authorization server metadata |
| RFC 9068 | JWT profile for access tokens (`typ: at+jwt`) |
| RFC 8628 | Device authorization grant (ADR-0022) |
| RFC 7521 / 7523 | JWT bearer client authentication (ADR-0023) |
| RFC 7522 | SAML 2.0 bearer assertion grant (ADR-0026) |
| RFC 8693 | OAuth 2.0 token exchange (ADR-0016) |
| RFC 9126 | Pushed authorization requests (ADR-0021) |
| RFC 9396 | Rich authorization requests (ADR-0017) |
| RFC 9449 | DPoP proof of possession (ADR-0025) |
| RFC 8707 | Resource indicators (ADR-0030) |
| RFC 9728 | OAuth 2.0 protected resource metadata (ADR-0031) |
| RFC 9470 | OAuth 2.0 step-up authentication challenge (ADR-0024) |
| OIDC Core 1.0 | `authorization_code` response type, ID tokens, nonce, `at_hash` |
| OIDC Discovery 1.0 | `/.well-known/openid-configuration` |
| OIDC Issuer Identification | RFC 9207 `iss` echo on authorization responses (ADR-0020) |
| Client ID Metadata Documents | OAuth 2.1 draft (ADR-0032) |

Intentional omissions (documented in roadmap): OIDC implicit/hybrid
flows (deprecated by OAuth 2.1).

## ADR index

| # | Title | Decision |
|---|---|---|
| 0001 | Ports and adapters | Hexagonal architecture across all services |
| 0002 | Go workspaces | Multi-module monorepo via `go work`; per-module independent versioning |
| 0003 | Strategy for grant types | Pluggable `GrantStrategy` interface + registry |
| 0004 | In-memory persistence (reference) | Default to in-memory adapters; zero external deps for local |
| 0005 | Adapter scalability contract | Compile-time interface checks on every adapter |
| 0006 | Redis token storage | Tokens + revocation in Redis with TTL; fallback to in-memory |
| 0007 | Postgres relational data | `pgx/v5` + embedded migrations; one DB per service |
| 0008 | RS256 + JWKS | Asymmetric signing with rotation; `kid`-based key selection |
| 0009 | Authorization code + PKCE | Mandatory PKCE-S256, single-use codes, replay detection via `code_jti` |
| 0010 | OIDC Core 1.0 | ID tokens, nonce, `at_hash`, `/userinfo` |
| 0011 | Unified login-ui | Multi-tenant user-facing service; auth-server stays protocol-only |
| 0012 | Authorization server metadata | RFC 8414 + OIDC Discovery from running config |
| 0013 | Dynamic client registration | RFC 7591 self-service + RFC 7592 management |
| 0014 | Refresh token rotation | Family tracking, replay detection, cascade revoke |
| 0015 | Agent principal type | `actor_type`, `agent_id` claims for human-vs-agent principals |
| 0016 | Token Exchange (RFC 8693) | Agent-to-agent delegation; subject + actor chains |
| 0017 | Rich Authorization Requests (RFC 9396) | Fine-grained `authorization_details` beyond scopes |
| 0018 | Agent audit event schema | Portfolio-shared event shape; see [`agentic-posture.md`](agentic-posture.md) |
| 0019 | Usage accounting + billing | Durable audit sink → [`jk-metering`](jk-metering.md) → Lago → Stripe |
| 0020 | Authorization server issuer identification (RFC 9207) | `iss` echo on authorization responses — mix-up defense |
| 0021 | Pushed authorization requests (RFC 9126) | PAR endpoint; mandatory for RAR + JWT-secured requests |
| 0022 | Device authorization flow (RFC 8628) | `device_code` grant; login-ui device approval screen |
| 0023 | JWT bearer client authentication (RFC 7521 / 7523) | Keyed client auth; unblocked by RS256 |
| 0024 | Step-up authentication challenge (RFC 9470) | `insufficient_user_authentication` + `acr_values` |
| 0025 | DPoP proof of possession (RFC 9449) | Sender-constrained tokens; replaces bearer for high-value grants |
| 0026 | SAML 2.0 bearer assertion grant (RFC 7522) | Enterprise federation migration path |
| 0027 | Entitlements enforces quota + Lago prices | Quota per subject + plan, priced via Lago sync |
| 0028 | Entitlements model | Entity/feature/limit shape consumed by the entitlements-service |
| 0029 | Reliable horizontal scalability without SPoFs | ≥2 replicas per service; startup-guard contract |
| 0030 | Resource indicators (RFC 8707) | `resource` parameter on token / authorization requests |
| 0031 | Protected resource metadata (RFC 9728) | `/.well-known/oauth-protected-resource` publication |
| 0032 | Client ID metadata documents | OAuth 2.1 draft — URL-dereferenceable client metadata |

Full ADRs live at `docs/adr/` in the source repo.

## Non-obvious design choices worth knowing

- **Login challenge opacity.** The full `/oauth/authorize` request is validated,
  persisted server-side with a 5-minute TTL, and handed to login-ui as a 32-byte
  opaque ID. This prevents URL-length exhaustion, log leakage of `state` / `nonce`,
  and allows mutation (login-ui sets `SessionID` after auth) without re-parsing
  the original query.
- **Dual replay defenses.** Access tokens may carry both `code_jti` (ADR-0009)
  and `family_id` (ADR-0014). The two are independent and both trigger idempotent
  revocation cascades.
- **`typ` header enforcement.** Access tokens carry `typ: at+jwt`; ID tokens carry
  `typ: JWT`. Parsers reject the wrong type to prevent token-confusion attacks
  (RFC 8725 §3.11).
- **Independent service versioning.** Conventional Commits drive per-module
  semantic-release. A change to `libs/errors` automatically propagates a patch
  release to every service that depends on it, even when those services have no
  new code of their own.
- **Fail-open authz cache.** The policy service caches decisions in Redis (60s TTL)
  keyed by `{subject}:{resource}:{action}`. Role mutations do not invalidate the
  cache by default — production deployments should call
  `DEL authz:{subject_id}:*` on role change.

## Comparison to a UUID-key gateway

The repo's `docs/sun-gateway-comparison.md` benchmarks this design against a
proprietary UUID-API-key model (Cassandra-backed, async provisioning). Highlights:

- **Synchronous provisioning** — one Postgres transaction, immediate consistency;
  no provisioning window where new keys return 401.
- **No tombstones** — Postgres `DELETE` + `INSERT` leaves no garbage; Cassandra
  tombstones degrade read perf under churn.
- **Self-validating tokens** — RS256 JWTs verify offline. UUID keys require a DB
  roundtrip on every request.
- **Immediate revocation** — Redis `DEL` propagates instantly; Cassandra has a
  replication-lag window.

What this platform does *not* yet have (and the gateway repo provides): rate
limiting, usage tracking pipelines, ESI aggregation, circuit breakers.
