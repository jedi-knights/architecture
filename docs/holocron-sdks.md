# Holocron SDKs

Hand-written clients for the [Holocron](holocron.md) broker, one per
non-Go language. The reference Go SDK ships inside the broker repo; this
page covers the three sibling SDKs that let Python, TypeScript, and
.NET applications talk to the same broker with the same semantics.

- **Python:** [`jedi-knights/holocron-python`](https://github.com/jedi-knights/holocron-python)
- **TypeScript:** [`jedi-knights/holocron-typescript`](https://github.com/jedi-knights/holocron-typescript)
- **.NET:** [`jedi-knights/holocron-dotnet`](https://github.com/jedi-knights/holocron-dotnet)

## Why three separate repos

The broker's wire v1 contract is frozen and lives in the main
[holocron](holocron.md) repo as a byte-level fixture file
(`docs/wire-v1-fixtures.json`). Every SDK pins its encoders and decoders
to those fixtures — a protocol change on the broker side is a fixture
change, and every SDK's CI catches the drift on the next build.

Keeping the SDKs in their own repos (rather than language subfolders of
the broker repo) earns three things:

1. **Release cadence decoupling.** The Python package bumps on PyPI
   without a broker tag; the TypeScript package publishes on npm when
   its own test matrix is green. Nothing waits on the broker's release.
2. **Ecosystem-native tooling.** Each SDK uses its language's idiomatic
   build/test/publish surface (`uv` + `pytest`, `pnpm` + `vitest`,
   `dotnet test` + NuGet) without polluting the broker repo with
   polyglot tooling.
3. **No cross-language `replace` directives.** The broker's Go SDK can
   iterate without being held to the wire shape of the slowest
   downstream SDK.

The *cost* of three repos is the drift pressure on the wire fixture.
The guard is that every SDK's conformance suite consumes the same
JSON fixture file vendored from the broker repo — if that file changes
in a way one SDK can't decode, its CI breaks before the change can
merge in the broker.

## Current surfaces

| SDK | Status | Wire version | Min broker | Min runtime |
|---|---|---|---|---|
| **holocron-python** | Alpha — `holocron-sdk` 0.1.0 on PyPI | v12 (per-frame reqID) | v0.43.0+ | Python 3.11+ |
| **holocron-typescript** | Pre-alpha — pre-release; 178 conformance tests pass | v1 (frozen) | TBD at first npm release | Node 20+ |
| **holocron-dotnet** | Alpha — first cut | v11 (per-frame reqID) | v0.27.0+ | .NET 8.0 / 9.0 |

The three are at slightly different wire versions because each SDK was
cut against a different broker release while the per-frame-reqID
reshape was landing. Convergence onto the frozen wire v1 contract is
tracked in each SDK's CHANGELOG; the broker's compatibility promise is
wire v1 forward from the first v1 release.

### Shape parity

All three SDKs ship the same first-cut surface — a synchronous `Client`
over TCP (TLS on Python and .NET; Node TCP + TLS on TypeScript) with:

- `connect` / `publish` / `fetch` / `subscribe` / `highWater` / `createTopic`
- `DefaultPartitioner` — FNV-1a 32-bit of the key, Go-compatible, so the
  same key routes to the same partition from every SDK
- Typed error hierarchy mapped from the broker's `Status` byte
- Byte-for-byte conformance tests against the vendored wire-v1 fixture file

The TypeScript SDK goes furthest today: full wire-v1 opcode coverage
(`publishBatch`, `commit`, `joinGroup`, `heartbeat`, `leaveGroup`,
`listTopics` / `listGroups` / `describeGroup`, cluster membership
calls, idempotent producer, producer linger, consumer-group session
with background heartbeat + auto-rejoin). The Python and .NET SDKs
start with the minimum viable surface and follow the broker's
capability matrix (batch producer, idempotent stamping, LZ4
compression, consumer groups, mTLS) in subsequent releases.

## Where they fit in the fleet

The SDKs are the integration surface for the non-Go applications in the
portfolio — notably the Python-based MCP servers
([`jk-mcp-nwsl`](jk-mcp-nwsl.md), [`jk-mcp-ecnl`](jk-mcp-ecnl.md)) when
they move off direct Postgres writes onto Holocron topics for audit and
pub/sub. Each SDK's package name resolves the same way from application
code:

```python
from holocron import Client, Record, PartitionRef
```

```ts
import { Client } from "holocron-sdk";
```

```csharp
using Holocron.Sdk;
```

The Python package is published as `holocron-sdk` on PyPI (the `holocron`
name was already taken by an unrelated project) but the import name is
`holocron` — code reads the same across all three SDKs.

## Reference

- [`holocron.md`](holocron.md) — broker trajectory, capability matrix,
  and the wire v1 contract.
- [`holocron-ui.md`](holocron-ui.md) — dashboard that fronts the same
  broker (unrelated codebase).
- [Wire v1 fixtures](https://github.com/jedi-knights/holocron/blob/main/docs/wire-v1-fixtures.json)
  — the single source of truth every SDK pins its conformance tests to.
