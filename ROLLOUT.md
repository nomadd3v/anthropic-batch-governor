# Adopting the governor in an app

A checklist for an app that calls the Anthropic Batch API. The governor
owns pricing, projection, caps and spend tracking, so your app does not carry
that logic.

## 0. Run the service and set a token

```bash
export GOVERNOR_API_TOKEN="$(openssl rand -hex 32)"   # same value for server and callers
uvicorn server.app:app --host 127.0.0.1 --port 5185
```

Mutating endpoints (`/v1/check`, `/v1/submit`, `/v1/register`, `/v1/kill/*`,
`/v1/kill-switch`, `/v1/reconcile/*`, `/calc/calibrate`, `/calc/estimate-input`) require
`Authorization: Bearer <token>`. The bundled clients and CLI read
`GOVERNOR_API_TOKEN` from the environment and add the header for you.

## 1. Swap the import

Python:

```diff
- from anthropic import Anthropic
+ from governor import Anthropic

- client = Anthropic()
+ client = Anthropic(app="my-batch-job")   # API key still comes from the env
```

`governor.Anthropic` subclasses `anthropic.Anthropic` and routes
`messages.batches.create` through `/v1/check` and `/v1/submit`.
Install with `pip install -e clients/python/governor`.

TypeScript: `import { Anthropic } from "@batch-governor/governor"` from
`clients/ts/governor`.

## 2. Use the calculator for projections

Do not hardcode prices, count tokens yourself, or compute cache
amortization. Call the calculator (`calc_tokens` / `@batch-governor/calc-tokens`,
or `POST /calc/project-batch`). A projection returns P50/P95/P99 cost, token
counts, the number of observations behind it, and a `source` of
`reservoir`, `ledger-backfill` or `heuristic`. If the governor is unreachable
the calculator raises rather than guessing.

## 3. Handle denials

A denied check carries structured reasons, each with a `fix` hint. Codes are
explained in [`docs/business-rules/denial-rules.md`](./docs/business-rules/denial-rules.md):
`BATCH_SIZE_EXCEEDED`, `PER_SUBMIT_CAP`, `DAILY_CEILING`, `MONTHLY_CEILING`,
`MODEL_NOT_ALLOWED`, `MISSING_CUSTOM_ID`, `DUPLICATE_FINGERPRINT`,
`KILL_SWITCH_ACTIVE`. Give every request a stable `custom_id`. Never
auto-retry `DUPLICATE_FINGERPRINT` (it protects against crash-loop
resubmission) or `KILL_SWITCH_ACTIVE`.

## 4. Calibrate after each run

Report actual usage so projections improve:
`POST /calc/calibrate` (or `calc.calibrate(...)` in the clients) with the
operation label, model and actual tokens and cost. The reservoir is keyed on
`(operation, model)`, so use stable operation labels.

## 5. CI check

```bash
bash scripts/ci-governor-check.sh <path-to-your-repo>
```

Wire it into pre-commit or a GitHub Action. It flags raw-SDK batch calls and
hardcoded pricing in caller repos.

## Failure behaviour

- Projection fails closed: no governor, no number.
- Submit fails open when the service is unreachable (the wrapper warns and
  passes through, ADR-005). An authentication failure (401) is not an outage:
  fix the token.

## What the governor does not catch

It is a guardrail for cooperating code, not an adversarial control. It does
not see raw SDK use in a script that skips the wrapper, direct HTTP to the
API, or a different API key or workspace. The monitor flags and cancels
unregistered batches in the same workspace, and an Anthropic workspace spend
cap is the real backstop.

## Gotchas

- Service URL: `GOVERNOR_BASE_URL` (default `http://127.0.0.1:5185`).
- Keep keys in the environment, never in `config/apps.yaml`.
- Per-app caps, allowlists and ceilings live in `config/apps.yaml` and are
  owned by whoever runs the governor, not by callers.
