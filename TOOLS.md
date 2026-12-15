# Components

What is in this repository, what each part needs, and its known limits.
Design rationale lives in [`docs/adr/`](./docs/adr/); denial codes in
[`docs/business-rules/denial-rules.md`](./docs/business-rules/denial-rules.md).

## Service: `server/app.py` (FastAPI, port 5185)

Pre-submit gate, audit ledger writer and calculator for Anthropic Message
Batches.

Environment:

| Variable | Purpose |
|---|---|
| `GOVERNOR_API_TOKEN` | Bearer token required on every mutating endpoint. If unset, those endpoints reject all callers (fail closed). See "Authentication" below. |
| `REDIS_URL` | Hot state (default `redis://127.0.0.1:6379/0`, ADR-007) |
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | Optional REST fallback when `REDIS_URL` is unset (ADR-002, superseded) |
| `ANTHROPIC_API_KEY` | Batch submit, list, cancel |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Audit ledger |
| `GOVERNOR_MODE` | `enforcing` (default) or `permissive` (approve and flag instead of deny) |
| `GOVERNOR_FLAGS_PATH` | Where permissive-mode flag events are appended |
| `GOVERNOR_PORT` | Listen port (default 5185) |

Authentication. These endpoints need `Authorization: Bearer $GOVERNOR_API_TOKEN`:
`POST /v1/check`, `/v1/submit`, `/v1/register`, `/v1/kill/{batch_id}`,
`/v1/kill-switch`, `/v1/reconcile/{batch_id}`, `POST /calc/calibrate` and `POST /calc/estimate-input`.
The token is compared in constant time. Read-only endpoints (`/healthz`,
`/metrics`, `/v1/status`, `/calc/pricing`, and the stateless `/calc/project-*`
projections) need no token. Bind the service to loopback or a private
network regardless; the token is a second layer, not a substitute.

Known limits:

- Single-shot `messages.create` is not gated (ADR-006). Only batches are.
- Direct HTTP to `api.anthropic.com` bypasses the wrapper; the monitor's
  rogue-batch detection is the backstop.
- `count_tokens` can be rate limited; the calculator then falls back to a
  character heuristic and marks `source="heuristic"`.

## Monitor: `server/monitor.py`

A separate process that polls the batch list every 60 s, cancels batches
that run past 1.5x their P95 projection, and flags batches that were never
registered with the governor (after a 30 s grace window for the race between
`batches.create` returning and `/v1/register`). It uses the same environment
as the service. If it dies the service keeps approving; if the service dies
the monitor can still cancel. Worst-case overrun before detection is bounded
by the per-submit cap you configure per app.

## CLI: `batch-governor` (bash)

Subcommands: `check`, `submit`, `status`, `kill`, `kill-switch`, `ledger`,
`budget`. Needs only `curl` and `jq`. Reads `GOVERNOR_BASE_URL` (default
`http://127.0.0.1:5185`) and `GOVERNOR_API_TOKEN`. Exits non-zero on a
denial so `||` works in shell scripts.

## Clients: `clients/python`, `clients/ts`

`governor.Anthropic` (Python) and `@batch-governor/governor` (TypeScript)
route `messages.batches.create` through the service; `calc_tokens` and
`@batch-governor/calc-tokens` call the calculator. All four send
`GOVERNOR_API_TOKEN` as a bearer token when it is set in the environment.
Behaviour when the service is unreachable is documented in ADR-005.

## CI check: `scripts/ci-governor-check.sh`

A grep-based check that fails when a file calls `.batches.create(` without
importing the governor wrapper, or hardcodes pricing constants. It is
deliberately over-eager: a false positive costs a few seconds, a false
negative costs a batch. It does not catch dynamic imports or direct HTTP.

## Optional macOS supervision: `launchd/`

Example launchd plists and wrappers for running the service and monitor on
macOS. They contain `/path/to/batch-governor` placeholders. On Linux use any
supervisor (systemd, cron `@reboot`).
