# Archivist

Self-hosted secrets manager for people and services. Working names:
`Archivist` (product), `arc` (CLI). Pre-launch commercial product;
tracked here for portfolio completeness and because its Phase 2+ work
will depend on `go-platform` and `identity-platform-go`.

- **Repo:** `jedi-knights/archivist` — **private**, closed source
  during the dogfood phase (per repo ADR-0010).
- **Status:** Phase 1 scaffold. No production deployment, no public
  surface.
- **Server language:** Go (hexagonal layout, one binary with
  `serve`/`worker` modes)
- **Vault core:** Rust (compiled native + WASM)
- **CLI:** Rust (`arc`)

## Why it exists in this portfolio

The portfolio already has four places that hold secrets: Fly secrets,
Stripe restricted keys, Lago's connector credentials, and the
`METERING_*` env vars described in [`jk-metering.md`](jk-metering.md).
Today those are kept in a password manager and copy-pasted into `fly
secrets set` by hand (see
[`operator-runbook.md`](operator-runbook.md)). That works at the
current scale; it will not keep working past the next few services.

Archivist is the planned destination for all of them:

- **For services:** a stable sync surface into Fly, AWS SM, GHA, GSM,
  AKV, k8s, Cloudflare, Vercel — so a secret mint lands in the running
  app without the operator-runbook step.
- **For people:** a vault with browser extension and desktop apps that
  retires the password manager as a cross-concern.

The portfolio-integration ADRs sit behind Phase 3 (app-secrets + sync)
and Phase 7 (rotation). Before Phase 3 lands, Archivist does not touch
the production fleet — this trajectory page is a *plan*, not a live
dependency.

## Phase shape (planned)

| Phase | Deliverable | Portfolio impact |
|---|---|---|
| 0 | Design artifacts (ADRs, threat-model, data-model, comparison, OpenAPI spec) | None — docs only |
| 1 | Server scaffold (Go), vault core (Rust), SDK generation shelf | None — repo scaffolding |
| 2 | App secrets + environments | None yet |
| 3 | Fly.io sync + GitHub OIDC + delivery proven to running app | **First touch:** jedi-knights services' Fly secrets move behind Archivist |
| 6 | Personal + team vaults + browser extension | Retires password manager as cross-concern |
| 7 | Automatic rotation of app secrets + dynamic secrets | Replaces manual `fly secrets set` rotation in `operator-runbook.md` |
| 8 | Organization-wide breach rotation | — |
| 10 | Native desktop + mobile apps | — |
| 11 | SSO / SCIM + self-hosting pack | Potential migration from `identity-platform-go`'s login-ui for Archivist-tenant SSO; or Archivist federates to identity-platform-go — decision deferred until Phase 11 |

The full phase list, competitor comparison matrix, and SOC2 Phase 1
seed live in the Archivist repo (`docs/` — closed).

## Shape at a glance

```
archivist/
├── docs/              # ADRs, threat-model, data-model, OpenAPI, SOC2 seed
├── server/            # Go: API + worker, hexagonal, one binary
│   └── internal/adapters/outbound/postgres/migrations/
├── core/              # Rust: vault crypto core (native + WASM)
├── cli/               # Rust: arc
├── sdks/              # Generated transport + hand-written idiomatic layers:
│   └── go/ node/ python/ rust/ dotnet/ cpp/
├── dashboard/         # TypeScript + React
├── extension/         # Browser extension (Chrome/Edge/Firefox)
├── apps/              # Native apps (Phase 10)
├── plugins/
│   ├── destinations/  # Fly.io, AWS SM, GHA, GSM, AKV, k8s, Cloudflare, Vercel
│   └── rotation/      # PostgreSQL, AWS IAM, …
├── deploy/            # Fly.io config, Docker Compose, Helm chart
└── scripts/           # uv-run Python per CLAUDE.md
```

## Portfolio-shared conventions

The Go server side will adopt the same conventions the rest of the Go
fleet already follows:

- **Shared library:** `go-platform` (apperrors, container, httputil,
  httpmw, httpserver, jwtutil, audit, otel) — see
  [`go-platform.md`](go-platform.md).
- **Observability:** OpenTelemetry via `go-platform/otel`, standard
  `/metrics` and probe handlers — non-negotiable per `CLAUDE.md`.
- **Audit:** ADR-0018-shaped events through `go-platform/audit/durable`
  — the metering shim can bill Archivist usage identically to the rest
  of the fleet, no SKU-shim changes required (see
  [`jk-metering.md`](jk-metering.md)).

The Rust vault core and the Rust CLI are the first first-party Rust
surface in the portfolio. Second Rust surface in the portfolio is
`plug-audit` (see [`nvim-tool-portfolio.md`](nvim-tool-portfolio.md)).

## Reference

- Repo is closed; this page is the public portfolio pointer only.
- Phase-3 integration will land both in Archivist's repo (the sync
  plugin + GitHub OIDC flow) and here in
  [`operator-runbook.md`](operator-runbook.md) (how operators migrate a
  secret off `fly secrets set` onto Archivist).
