# astromech

Linux-cron-compatible job scheduler for Go — library + daemon with
OpenTelemetry, YAML config, and per-job overlap policy. "Run cron jobs
where there is no cron."

- **Repo:** [`jedi-knights/astromech`](https://github.com/jedi-knights/astromech)
- **Language:** Go (library `pkg/cron` + daemon `cmd/astromech`)
- **Distribution:** Homebrew (`jedi-knights/tap/astromech`), GoReleaser binaries, Go module
- **Deploy:** library-first; daemon for containers, Fly.io sidecars, or macOS via `brew services`

## Why it exists in this portfolio

Several places in the fleet already want a scheduled runner: the
`jk-metering` shim polls Postgres on a 5-second interval
([`jk-metering.md`](jk-metering.md)), the cutline ingest-worker will
need nightly scrapes per program ([`cutline.md`](cutline.md)), and
every Fly app periodically needs housekeeping (backups, cert renewal,
cleanup). The default options each have a sharp edge:

- **Container cron** — classic cron in the image starts jobs with a
  stripped environment, mails their output, and needs a supervisor
  beside it.
- **In-service tickers** — every service re-derives cron parsing
  (including the Vixie DoM/DoW rule), timezones, overlap policy, drain
  on `SIGTERM`, and metrics emission.
- **Kubernetes CronJob / GHA cron / cloud scheduler** — adds an
  external system with its own config, cost, and monitoring surface.

astromech is the library version of the problem solved once. Services
that need "run this on a schedule" import `pkg/cron`; the daemon is the
same binary configured through YAML for the ops cases that don't want
code changes (backups, cert renewal, heartbeats on the box the fleet
runs on).

## Shape at a glance

Two surfaces from one codebase:

| Surface | Use when |
|---|---|
| **Library (`pkg/cron`)** | A Go service already running — add `sched := cron.New(...)` + `sched.Add(name, "*/5 * * * *", JobFunc(...))`. No YAML, no daemon. Honours `ctx.Done()` for drain. |
| **Daemon (`cmd/astromech`)** | Housekeeping that doesn't belong in a service — Docker prune, Postgres dumps, cert renewal, uptime heartbeats. One YAML file or a directory of them (like `/etc/cron.d`). |

### What's not obvious from "it's cron"

- **Vixie DoM/DoW semantics.** `30 4 1,15 * 5` fires on the 1st, the 15th,
  *and* every Friday — the OR semantics classic cron inherited from
  Vixie, not the AND semantics a naïve reimplementation would produce.
- **Per-job overlap policy.** `skip` by default; `delay` queues an
  overlapping fire for strictly-sequential work (a migration applier);
  explicit so the choice is visible, not accidental.
- **`command` is an argv list — no shell.** Pipes, redirects, `&&`,
  `$(...)`, `~` only fire when the job wraps `["sh", "-c", "..."]`
  explicitly. Means jobs don't silently expand `$HOME` surprises or
  swallow a word-split bug.
- **Config reloads without interrupting running jobs.** File change
  detection + `SIGHUP`; a broken edit is logged and the running config
  is kept.
- **Graceful 30-second drain on `SIGTERM`.** Fly deployment
  restarts don't kill mid-run jobs; `stop_wait` is configurable.

## Portfolio-shared conventions

- **Observability.** OpenTelemetry traces + metrics per run, plus
  `/healthz` and Prometheus `/metrics`. Works with the fleet's standard
  OTel stack (see [`observability-strategy.md`](observability-strategy.md))
  — a daemon or embedded scheduler on any Fly app already emits
  compatible spans.
- **Logging.** `slog` JSON on stdout, including per-run `job output`
  records at `ERROR` on non-zero exit.
- **Library ergonomics match `go-platform` conventions.** Context-first,
  injected logger, no package-level state.

## Where it already fits

| Candidate adopter | Current state | How astromech helps |
|---|---|---|
| `jk-metering` polling loop | Hand-rolled `time.Ticker` on `METERING_METERING_POLL_INTERVAL_SECONDS` | Could move to embedded `pkg/cron` with the same interval expressed as `@every 5s` — drain + overlap policy come for free |
| `cutline/ingest-worker` nightly scrape | Not yet shipped | Target for `pkg/cron` from day one — the `--since` filter + per-program timeout fits the `timeout:` field directly |
| Operator host housekeeping (laptop, Fly workers) | `brew services` or `nohup astromech -config ...` | Daemon mode; the `brew services` recipe in the astromech README is the canonical setup |

Adoption is opt-in per service — astromech is not a dependency the
fleet is required to use. It's a library for the services that would
otherwise hand-roll a scheduler, and a daemon for the hosts that would
otherwise lean on `/etc/crontab`.

## Reference

- [astromech getting-started](https://github.com/jedi-knights/astromech/blob/main/docs/getting-started.md)
- [astromech vs robfig/cron, systemd, GHA cron](https://github.com/jedi-knights/astromech/blob/main/docs/comparison.md)
- [Library guide (`pkg/cron`)](https://github.com/jedi-knights/astromech/blob/main/docs/library.md)
- [Migrating from cron](https://github.com/jedi-knights/astromech/blob/main/docs/migrating-from-cron.md) — includes `astromech convert`
