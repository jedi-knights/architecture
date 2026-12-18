# Holocron

A Go-native distributed-log message broker: append-only topics, per-partition
strict ordering, replayable consumers, Raft replication — shipped as a single
binary with no JVM, no ZooKeeper, no operator. Kafka-shaped where it matters,
smaller where it doesn't.

- **Repo:** [`jedi-knights/holocron`](https://github.com/jedi-knights/holocron)
- **Language:** Go (single module; broker, SDK, CLI, embed)
- **Min Go version:** 1.23
- **Status:** Alpha. [Wire v1](https://github.com/jedi-knights/holocron/blob/main/docs/wire-v1.md) is frozen.
- **Sibling SDKs:** [holocron-python](holocron-sdks.md), [holocron-typescript](holocron-sdks.md), [holocron-dotnet](holocron-sdks.md)
- **Dashboard:** [holocron-ui](holocron-ui.md)

## Why it exists in this portfolio

Every other paid surface in the fleet — `identity-platform-go`, the MCP
servers, `jk-metering` — already emits audit events to the shared
`audit_events` Postgres table (see [`jk-metering`](jk-metering.md)). That
pipeline is the billing path. Holocron is the *operational* path: the
event backbone every service reaches for when the work is "tell somebody
else this happened, reliably, in order, replayable later" and the
destination is not a Postgres row.

Running Kafka or Pulsar for this would be two orders of magnitude more
operational surface than the rest of the fleet. JetStream's truncation
behaviour under the [Jepsen 2.12.1](https://jepsen.io/analyses/nats-2.12.1)
analysis is a correctness hazard rather than a packaging one. Holocron
is the broker that fits the "small-fleet, one-operator, Go-everywhere"
shape that the portfolio already runs.

## Shape at a glance

```mermaid
graph LR
    subgraph Producers
        AS[auth-server]
        MCP[MCP servers]
        App[other services]
    end

    subgraph Holocron["holocron (one binary)"]
        Wire[wire v1 listener<br/>:9092]
        Raft[Raft replication<br/>peers :9093]
        Admin[inspection API<br/>:9094]
        MQTT[MQTT 5.0 adapter<br/>:1883]
        Store[(segmented log<br/>+ sparse index<br/>+ KV / Object<br/>+ queues)]
        Wire --> Store
        Raft --> Store
        Admin -.read-only.-> Store
        MQTT --> Wire
    end

    subgraph Consumers
        Group[consumer groups]
        Stream[streams DSL]
        UI[holocron-ui<br/>dashboard]
        Mirror[mirror pair]
    end

    AS -->|produce| Wire
    MCP -->|produce| Wire
    App -->|produce| Wire

    Wire --> Group
    Wire --> Stream
    Admin --> UI
    Wire --> Mirror
```

## What's shipped (alpha)

The wire v1 contract is frozen. Four SDKs (Go in-tree, plus Python,
TypeScript, .NET) are pinned to shared byte-for-byte fixtures. The
following surface is present:

| Capability | Notes |
|---|---|
| Topics, partitions, per-partition ordering | Disk-backed segmented log, sparse offset index, atomic recovery, time + size retention |
| Consumer groups | Range-assignment rebalancing |
| Raft cluster | Multi-node leader election + replication (`--cluster`) |
| TLS | Server TLS, optional or required mTLS for clients, mandatory mTLS for Raft, cert hot-reload on `SIGHUP` |
| Auth + ACLs | JWT credentials — operator-held Ed25519 issuer *or* external OIDC via JWKS (identity-platform-go / Auth0 / Keycloak); per-topic scopes (`produce` / `consume` / `admin`) |
| Multi-tenancy | Account-scoped topics; per-account produce/fetch, topic/partition count, and on-disk-bytes quotas |
| Idempotent producer | Broker-side dedup via per-partition sequence headers |
| Connect framework | Source/sink connector framework with reference connectors |
| Mirror streams | Cross-cluster pull + push replication via `connect` pair; TLS + JWT end-to-end |
| KV / Object store | Layered on compacted / chunked topics with the JetStream-style get/put/watch shape (in-process + network) |
| Schema registry | Optional Confluent-shape HTTP API |
| Streams DSL | Stateful operators, windows, joins |
| Queue model | Competing-consumer queues over the durable log (ADR-0003): visibility timeout, delivery counts, dead-letter routing, AMQP-style link credit, per-message delivery delay |
| Pub/sub tier | In-memory subject router: MQTT-style `+` / `#` wildcards, retained messages, QoS 0/1, durable sessions |
| MQTT 5.0 adapter | QoS 0/1/2, retained messages, shared subscriptions, session takeover, Will messages (with delay), topic alias, property pass-through, `$SYS/broker/*` observability |
| Inspection API | Read-only JSON over HTTP under `/api/v1`, GET-only by construction, account-scoped, `admin` scope gated — powers holocron-ui and out-of-tree dashboards |
| `holocronctl` | Operator CLI with `--json` everywhere |

What's deferred to post-v1.0 (tracked in the
[roadmap](https://github.com/jedi-knights/holocron/blob/main/docs/roadmap.md)):
Jepsen reports, published benchmarks, zero-copy fetch, per-partition
Raft when the current global Raft group bottlenecks.

## Integration with the rest of the fleet

Holocron is a *platform* service, not a new application. It shows up in
two places:

- **Auth.** The broker's JWT mode accepts external OIDC issuers via JWKS,
  which means `identity-platform-go`'s `auth-server` can issue
  broker-authentication tokens directly. No separate broker-user
  registry; broker ACLs are scoped on the JWT the service already holds.
- **Observability.** The broker emits OpenTelemetry traces and metrics
  through the fleet's standard `go-platform/otel` bootstrap (see
  [`observability-strategy.md`](observability-strategy.md)). Dashboards
  under [`observability.md`](observability.md) will acquire a Holocron
  panel once the first production cluster lands.

## Deployment shape (planned)

Not yet deployed to Fly.io; current status is local-only and on a
development cluster. The deployment plan mirrors the rest of the fleet:

- One Fly app per Holocron node for small clusters (3-node Raft group);
  volumes attached for the data directory.
- Private network for Raft peer traffic; public TLS listener for wire
  clients; separate public listener for the inspection API behind a JWT
  `admin`-scope gate.
- `holocron-ui` deployed as a separate Fly app behind the gateway,
  pointing at the inspection API endpoint.

Until the production cluster lands, Holocron's primary use is the local
`docker compose` stack that the broker repo ships (single node + UI,
schema registry, or 3-node cluster profiles).

## Reference

- [Wire v1 contract](https://github.com/jedi-knights/holocron/blob/main/docs/wire-v1.md)
  — frozen; fixture-pinned across every SDK.
- [What is event-driven architecture?](https://github.com/jedi-knights/holocron/blob/main/docs/eda.md)
  — 10-minute primer in the broker repo.
- [Holocron vs the alternatives](https://github.com/jedi-knights/holocron/blob/main/docs/comparison.md)
  — feature matrix and when-to-pick-what against Kafka, JetStream,
  Redpanda, Pulsar, WarpStream.
- [`holocron-ui`](holocron-ui.md) — read-only dashboard trajectory.
- [`holocron-sdks`](holocron-sdks.md) — Python / TypeScript / .NET SDK trajectory.
