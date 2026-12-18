# holocron-ui

A read-only, real-time dashboard for a running [Holocron](holocron.md)
broker. Shows topics, partitions, the messages in any partition, the
connections producing and consuming, and consumer-group membership and
lag — all updating live.

- **Repo:** [`jedi-knights/holocron-ui`](https://github.com/jedi-knights/holocron-ui)
- **Language:** TypeScript (Next.js, React)
- **Deploy:** Fly.io (planned) — behind the api-gateway, server-side proxy to the broker
- **Consumes:** Holocron inspection API (`/api/v1/*`) + SSE event stream

## Why it exists in this portfolio

Holocron's inspection API is GET-only by construction (see
[`holocron.md`](holocron.md) for the broker's auth and capability model),
and it is intentionally minimal — JSON over HTTP under `/api/v1`, no
HTML, no UI. For day-to-day operation the fleet needs the same thing
it has for Postgres, Redis, and Lago: a browser surface. `holocron-ui`
is that surface.

It is deliberately an *external* dashboard rather than a page shipped
inside the broker binary. The broker stays small; the dashboard can
evolve on its own release cadence and acquire features (saved
viewpoints, pretty-printers for schema-registry payloads) without
pulling React into `holocrond`.

## Shape at a glance

```mermaid
graph LR
    Browser[User browser] -->|HTTPS| Gateway[jk-api-gateway]
    Gateway --> Next[holocron-ui<br/>Next.js server]
    Next -->|/api/broker/*<br/>server-side only| Admin[Holocron<br/>inspection API<br/>:9094]
    Next -->|/api/events<br/>shared EventSource| Admin
    Admin -.read-only.-> Broker[(holocrond<br/>segmented log)]
```

The browser never talks to the broker directly — every request routes
through a Next.js handler so `HOLOCRON_ADMIN_TOKEN` stays server-side
and the path allowlist shields the broker from unknown URLs. One SSE
subscriber per tab, shared across all views, because each subscriber
costs the broker a slot.

## What the views cover

| View | Broker source |
|---|---|
| **Overview** — topic/partition counts, open connections, leader, wire version, dropped-event counter, capability chips | `/health`, `/overview` |
| **Topics** — partition count, retention, segment size, account, compaction | `/topics` |
| **Topic detail** — per-partition high watermarks + tail-following message browser that decodes keys/values/headers (hex fallback for non-UTF-8) | `/topics/{topic}`, `/topics/{topic}/partitions/{p}/records` |
| **Clients** — one row per wire connection, with broker-derived role (`producer` / `consumer` / `mixed` / `idle`) and produce/fetch/commit counters | `/clients` |
| **Groups** — generation, members and partition assignments, committed offsets, and lag | `/groups`, `/groups/{group}`, `/lag` |

Two shapes to know, because the UI deliberately does not paper over them:

- **There is no first-class producer.** The broker tracks *connections*,
  not roles. The `role` field is derived from counters. Client IDs are
  self-asserted and unverified. The dashboard renders the broker's
  classification rather than inventing one.
- **Views degrade by capability, not by version.** An embedded broker
  with no wire listener does not serve `/clients`; the Clients page
  says so instead of showing an empty table.

## Freshness model

Live updates are **events plus a poll**, not events alone. The broker's
SSE stream is lossy by design — it drops events rather than block on a
slow subscriber, and reports the drop count on `/overview`. So the
dashboard treats an event as an invalidation hint that triggers a REST
refetch, and every view also refetches on a slow interval. Events make
the UI fast; the poll makes it eventually correct.

## Deployment shape (planned)

Not yet deployed to Fly.io. Current primary runtime is the broker's
`docker compose --profile single` stack, which brings up the broker and
the dashboard together (dashboard on `:3000`, broker wire on `:9092`,
inspection API on `:9094`).

For a hosted deployment:

- One Fly app behind `jk-api-gateway` with TLS termination at the edge.
- Server-side env: `HOLOCRON_ADMIN_URL` (private `.internal:9094`) and
  `HOLOCRON_ADMIN_TOKEN` (a broker-scoped JWT with the `admin` scope,
  issued by `identity-platform-go`).
- Neither var is prefixed `NEXT_PUBLIC_` — the token never leaves the
  Next.js runtime.

## Reference

- [`holocron.md`](holocron.md) — broker trajectory.
- [`holocron-sdks.md`](holocron-sdks.md) — Python / TypeScript / .NET
  SDK trajectory (unrelated to this dashboard; separate codebase).
- Broker inspection API shape: `broker/internal/inspect/dto.go` in the
  [holocron repo](https://github.com/jedi-knights/holocron) — the UI's
  `src/lib/types.ts` mirrors it and is the single place to follow a
  field rename before v1.0.
