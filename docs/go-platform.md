# go-platform

A small, stdlib-preferring Go library that supplies the structural foundations
every Jedi Knights Go service depends on: structured errors, dependency injection,
HTTP responses + middleware, and JWT operations.

- **Repo:** [`jedi-knights/go-platform`](https://github.com/jedi-knights/go-platform)
- **Language:** Go (single module, multiple packages)
- **Min Go version:** 1.26
- **Primary consumer:** [`identity-platform-go`](identity-platform-go.md)
  — also consumed by [`jk-metering`](jk-metering.md),
  [`cutline`](cutline.md), and planned consumers
  [`archivist`](archivist.md), [`holocron`](holocron.md).

## Why it exists

Most of its packages began as `libs/<name>/` directories inside
`identity-platform-go`. As patterns stabilized, they were extracted into a
standalone module so every service could depend on a versioned tag rather than a
sibling directory. The library is a *consumed* dependency — it does not import
anything from the services that use it.

## Package map

```mermaid
graph LR
    subgraph go-platform
        AE[apperrors<br/>structured errors]
        CT[container<br/>DI + scoping]
        HU[httputil<br/>JSON responses]
        HM[httpmw<br/>middleware]
        HS[httpserver<br/>server lifecycle]
        JU[jwtutil<br/>HS256 / RS256 / OIDC]
        AU[audit<br/>event schema + sinks]
        AD[audit/durable<br/>Postgres sink]
        OT[otel<br/>OpenTelemetry bootstrap]
        TU[testutil<br/>test helpers]
    end

    AE --> HU
    HU --> HS
    AU --> AD
    HM -.uses logger.-> GL
    HU -.uses logger.-> GL[go-logging]
    TU -.uses logger.-> GL

    Services[identity-platform-go<br/>services] --> AE
    Services --> CT
    Services --> HU
    Services --> JU
    Services --> AU
    Services --> AD
    Services --> OT
    Services --> TU
```

`httputil` depends on `apperrors` (it maps `ErrorCode` to HTTP status);
`httpserver` depends on `httputil` for `WriteJSON`; `audit/durable`
depends on the `audit` event schema. Everything else is independently
usable.

## Packages

### `apperrors` — structured application errors

| Surface | Notes |
|---|---|
| `AppError`, `New()`, `Wrap()` | Error type with code + cause + message |
| `ErrorCode` constants | `ErrCodeNotFound`, `ErrCodeUnauthorized`, `ErrCodeForbidden`, `ErrCodeBadRequest`, `ErrCodeInternal`, `ErrCodeConflict`, `ErrCodeRateLimit`, `ErrCodeUnavailable` |
| `HTTPStatus(err)` | Code → HTTP status mapping |
| `IsNotFound(err)` (and siblings) | Predicate helpers |

The point is to decouple HTTP status mapping from business logic. Domain code
returns `AppError`; the HTTP layer translates.

### `container` — zero-dependency DI

| Surface | Notes |
|---|---|
| `Container`, `Provider[T]` | Generic provider closures with `context.Context` |
| `Register[T]()`, `RegisterLazy[T]()` | Eager vs lazy registration |
| `Resolve[T]()` | Typed resolution |
| `Scope()` | Per-request child container (e.g., trace-ID-enriched logger) |
| `Bootstrap()`, `Ready()`, `Done()`, `OnClose()` | Lifecycle hooks (LIFO cleanup) |
| `OverrideValue()` | Test seam |

Cycle detection is goroutine-local — the resolution stack lives on
`context.Context`, so concurrent resolves of overlapping graphs don't false-positive.

### `httputil` — HTTP responses

| Surface | Notes |
|---|---|
| `WriteJSON(w, status, body)` | Encodes to `bytes.Buffer` first → guarantees 500 on encode failure (not 200-with-truncated-body) |
| `WriteError(w, err)` | Maps `AppError` → JSON error envelope |
| `ErrorResponse`, `HTTPStatus()` | Wire shape + status mapping |

### `httpmw` — shared HTTP middleware

Design and tiering: [ADR-0001](adr/0001-shared-http-middleware.md). Tier 1 is implemented.

| Surface | Notes |
|---|---|
| `Stack(logger, opts...)` | `RequestID → TraceID → Recovery → Logging`; ordering is enforced, not conventional |
| `RequestID`, `TraceID`, `Logging`, `Recovery` | Individual pieces (moved from `httputil`; renamed without the `Middleware` suffix) |

### `httpserver` — server lifecycle

| Surface | Notes |
|---|---|
| `New(addr, h, opts...)`, `Run`, `Serve` | Standard timeouts, SIGINT/SIGTERM, graceful shutdown |
| `HealthHandler`, `ReadyHandler(checks...)` | Liveness / readiness; readiness never leaks check errors |
| `StartMetricsServer`, `DefaultMetricsAddr`, `DefaultMetricsPath` | Prometheus scrape listener (moved from `httputil`) |

### `jwtutil` — JWT signing and parsing

| Surface | Notes |
|---|---|
| `Claims`, `ClaimsConfig` | Access-token claims (extends `jwt.RegisteredClaims`) |
| `Sign() / Parse()` | HS256 (legacy symmetric path) |
| `SignRS256() / ParseRS256()` | Asymmetric, JWKS-friendly; rejects HS256 |
| `ParseWithAudience() / ParseWithIssuer()` | Convenience wrappers |
| `KeySource` | `keyfunc` adapter for JWKS lookup |
| `IDClaims`, `SignIDToken()`, `ParseIDToken()` | OIDC ID tokens |
| `AtHash()` | OIDC `at_hash` generation |
| `ErrTokenExpired`, `ErrTokenInvalid`, `ErrTokenMalformed` | Sentinel errors |

`Parse*` functions enforce the JOSE `typ` header to defeat token-confusion
attacks (RFC 8725 §3.11): access tokens require `typ: at+jwt`; ID tokens reject it.

### `testutil` — minimal test helpers

| Surface | Notes |
|---|---|
| `NewTestLogger()` | Logger that captures output for assertions |
| `RequireNoError()`, `AssertEqual()` | Lightweight pytest-style helpers |

### `audit` — agent audit event schema (ADR-0018)

| Surface | Notes |
|---|---|
| `Event` | Stable cross-service audit record (`event_id` ULID, `event_type`, `actor_*`, `subject_*`, `resource_*`, `attrs` map) |
| `Sink` interface | `Emit(ctx, event) error` — pluggable destination |
| `StderrSink`, `OTelLogSink`, `AppendFileSink` | Reference non-durable sinks |
| `NewEvent(...)` | Constructor that fills `event_id` + `timestamp` |

The schema is the portfolio-wide contract. Every paid surface emits
through this package so `jk-metering` and future consumers can reason
about a single record shape. See
[`agentic-posture.md`](agentic-posture.md) for how this participates in
the broader Phase B billing pipeline.

### `audit/durable` — Postgres-backed at-least-once sink (ADR-0019)

| Surface | Notes |
|---|---|
| `Sink` | Wraps a pgx pool; writes to `audit_events` with configurable table name |
| Schema (migration-managed) | `event_id` PK (ULID), the ADR-0018 columns, plus `consumed_at` nullable for downstream dedupe |
| Transactional variant | Emits inside the caller's transaction so audit and domain state commit atomically |

The `consumed_at` column is the handshake with downstream consumers
(see [`jk-metering.md`](jk-metering.md)): the shim marks a row
consumed only after the Lago POST returns 2xx, so a crash between
emission and billing leaves the row re-fetchable on next poll —
idempotent at-least-once from here to Lago.

### `otel` — minimal OpenTelemetry bootstrap

| Surface | Notes |
|---|---|
| `Init(ctx, serviceName, opts...) (shutdown, error)` | Configures tracer + meter provider, wires OTLP exporter, registers shutdown for graceful drain |
| `httpmw` integration | The middleware `Stack` wires trace-ID propagation via `otelhttp.NewHandler` so every request lands in a span |

The package is deliberately minimal — it is the one place every service
reaches for the same OTel setup rather than re-deriving `sdk/trace`
wiring. See [`observability-strategy.md`](observability-strategy.md)
for the fleet policy (non-negotiable per `CLAUDE.md`) and
[`observability.md`](observability.md) for the dashboards built on top.

## Notable design choices

- **stdlib preference.** `apperrors` and `container` have no external dependencies.
  `jwtutil` depends only on `golang-jwt/jwt/v5` and `keyfunc`. `httputil` and
  `testutil` use `go-logging`.
- **External types in public interfaces.** `Claims` embeds `jwt.RegisteredClaims`
  rather than redefining standard fields. OAuth/OIDC compliance beats minimal-deps
  purity.
- **Nil-receiver safety.** `AppError` and `Logger` methods handle nil receivers
  gracefully so logging or error wrappers can't panic on construction shortcuts.
- **Buffer before headers.** `WriteJSON` encodes into a buffer before touching
  `http.ResponseWriter`. An encoding failure becomes a clean 500, not a 200 with a
  truncated body.

## Versioning

- **One module, repo-wide semver.** All packages release together (e.g., `v0.2.0`).
  No per-package versioning.
- **semantic-release + Conventional Commits.** Scope is the package name —
  `feat(jwtutil): ...` bumps minor; `fix(httputil)!: ...` bumps major.
- **Pre-v1.0.0.** Surfaces are still stabilizing. v1.0.0 will mark API-stability
  commitment.

## What changed in the extraction

The `container` package is the one piece that wasn't lifted from
identity-platform-go's `libs/` — it's new in `go-platform`. It represents a
deliberate shift toward a single composition-root DI primitive with per-request
scoping, replacing per-service ad-hoc wiring.

`audit`, `audit/durable`, and `otel` landed after the initial extraction
to anchor the portfolio's billing and observability contracts (ADR-0018
+ ADR-0019 in `identity-platform-go`). They are the two surfaces the
rest of the fleet is required to use — observability is non-negotiable
per `CLAUDE.md`; audit emission is the Phase B prerequisite.
