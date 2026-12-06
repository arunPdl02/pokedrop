# PokéDrop — Implementation Plan

Trainers compete to reserve limited collectible cards during simulated drops. A React + TypeScript dashboard shows cards and reservation outcomes; a Go backend on AWS processes reservations asynchronously and protects inventory under concurrent requests and message retries.

**Core question:** How do we ensure the last available card is reserved only once, even when many trainers request it and a worker fails halfway through processing?

## Scope (first release)

- Three card listings, one card per reservation
- One AWS region: **us-west-2**, profile `pokedrop`
- Authenticated trainer dashboard; the workflow ends with a reservation outcome

## Architecture

```mermaid
flowchart LR
    Auth["Amazon Cognito"] -->|Sign in|UI["React + TypeScript<br/>S3 + CloudFront"]
    UI -->|Submit or check status|API["API Gateway<br/>Go Lambda"]
    API -->|Queue request|Q["Amazon SQS"]
    Q -->Worker["Go Lambda worker"]
    Worker -->|Atomic inventory update|DB["DynamoDB"]
    API -->|Read reservation|DB
    Q -->|Retry limit reached|DLQ["Dead letter queue"]
```

Infrastructure: AWS CDK (TypeScript). CI/CD: GitHub Actions. Observability: CloudWatch.

## Invariants (never violate)

1. Inventory never becomes negative.
2. A repeated request ID never consumes inventory twice.
3. Trainers can access only their own reservations.
4. `POST /reservations` returning 202 means **queued**, not reserved.

## Endpoints (full contract in docs/api.md)

| Endpoint | Responsibility |
|---|---|
| `GET /cards` | Return the catalog and current availability |
| `POST /reservations` | Validate and queue a reservation |
| `GET /reservations/{requestId}` | Return the caller's reservation outcome |

## Repository layout

```text
pokedrop/
  frontend/
  backend/
    cmd/api/
    cmd/worker/
    internal/reservations/
    internal/storage/
  infra/
  tests/load/
  scripts/
  docs/
```

---

## Phase 1 — Repository and system contract (est. 1–1.5 h)

- [x] Create workspaces for frontend, backend, infra, tests, scripts and docs
- [x] Initialize TypeScript (strict), Go modules, formatting, lockfiles and `.gitignore`
- [x] Keep reservation rules in `backend/internal/`, separate from Lambda handlers
- [x] Write `docs/api.md` (request/response shapes, statuses, error codes, auth rules)
- [x] CDK app: stack tags (`project=pokedrop`), 1-week log retention, DynamoDB tables for inventory and reservations (PAY_PER_REQUEST, RemovalPolicy.DESTROY in dev)
- [x] Seed script for three fictional cards (`make seed`)
- [x] Makefile targets: `build`, `test`, `deploy`, `hotswap`, `seed`
- [x] Budget alert confirmed; README teardown instructions

**Commits**
- [x] `chore: initialize frontend backend and infrastructure workspaces`
- [x] `feat: provision development resources and seed card inventory` (committed as `feat: provision development resources` and `feat: seed card inventory`, one logical change each)

**Milestone**
- [x] The repository builds, dev resources deploy, and the catalog seeds reproducibly

---

## Phase 2 — Authentication and reservation API (est. 2–3 h)

- [x] Cognito user pool with hosted sign-in; app client using authorization code + PKCE; callback/logout URLs for `http://localhost:5173`
- [x] Separate dev-only app client allowing `ADMIN_USER_PASSWORD_AUTH`
- [x] HTTP API with JWT authorizer (required scopes) and CORS for `http://localhost:5173`
- [x] Trainer identity derived from the validated token's `sub` claim
- [x] Go API Lambda (`provided.al2023`, arm64) using AWS SDK for Go v2
- [x] Reservation = client-generated `requestId` (UUID) + `cardId`; frontend reuses the same ID on retry
- [x] `POST /reservations` returns **202 only after SQS accepts the message**
- [x] `GET /cards` and `GET /reservations/{requestId}`, scoped to the authenticated trainer
- [x] `make token`: create a dev test user if missing and print a token (password from `.env.local`)
- [x] Stack outputs needed by the frontend recorded in `docs/api.md`

**Commits**
- [x] `feat: authenticate trainers and validate reservation requests`
- [x] `feat: enqueue reservations and expose catalog and status endpoints`

Also committed (one logical change each): `feat: provision trainer sign-in and app clients`, `feat: add make token for dev test users`, and `docs: record stack outputs and Phase 2 decisions`.

**Milestone**
- [x] Unauthenticated requests get 401
- [x] An authenticated request reaches SQS; invalid requests are rejected
- [x] Reservation reads enforce ownership

> **Not verified in Phase 2, verified in Phase 4:** the browser authorization-code + PKCE exchange.
> Phase 2 checked only the hosted sign-in page and the redirect rules (registered `redirect_uri`
> accepted, others refused, implicit flow refused). Phase 4 signed in from the real frontend.

> After Phase 2: run Phase 4 in a parallel worktree (`phase-4-frontend`) that edits only `frontend/`.

---

## Phase 3 — Inventory correctness and duplicate handling (est. 1–1.5 h)

- [x] Inventory records keyed by card ID; reservation results keyed by trainer ID + request ID
- [x] Worker Lambda consumes SQS
- [x] One DynamoDB `TransactWriteItems`:
  - [x] Decrement stock only if stock ≥ 1
  - [x] Put confirmed reservation only if no outcome exists for that request (`attribute_not_exists`)
- [x] Duplicate message → return existing outcome without changing inventory
- [x] Retain outcome records through the retry/replay window
- [x] Insufficient stock → `SOLD_OUT` as a normal terminal outcome
- [x] Transaction conflicts, throttling and transient errors classified as retryable
- [x] Unit tests for the logic; concurrency test against DynamoDB Local

**Commits**
- [x] `feat: reserve card inventory with conditional transactions`
- [x] `test: verify duplicate and concurrent reservation handling`

Also committed (one logical change each): `feat: add dead letter queue to reservation queue` and
`feat: consume reservation queue with worker lambda` (DLQ and partial batch responses pulled
forward from Phase 5), and `docs: record Phase 3 decisions and verification`.

**Milestone**
- [x] Repeating one request leaves one reservation and one inventory decrement
- [x] Exhausting stock produces `SOLD_OUT`, never negative stock

> Verified on `pokedrop-dev` (2026-11-07): one `requestId` posted 3 times → 3 queue messages, 1
> `CONFIRMED` + 2 duplicates, one stored row, `card-001` 10 → 9. Three concurrent requests for
> `card-003` (stock 1) → 1 `CONFIRMED`, 2 `SOLD_OUT`, raw `stock` 0. Queue and DLQ empty, no worker
> warnings or errors.

---

## Phase 4 — Trainer dashboard (est. 2–3 h, parallel worktree)

- [x] React + TypeScript + Vite in `frontend/`
- [x] Cognito hosted sign-in (PKCE) and authenticated API calls
- [x] Three card listings with quantities, reserve button and reservation status
- [x] One request ID per submission, reused across network retries
- [x] Accepted request IDs kept in localStorage so a refresh can still check them
- [x] Bounded polling with increasing intervals; a timeout is never shown as sold out
- [x] States displayed:

  | State | Meaning |
  |---|---|
  | Queued | The API accepted the request for processing |
  | Confirmed | The worker recorded a successful reservation |
  | Sold out | The worker recorded insufficient inventory |
  | Delayed | Processing exceeded the normal polling window (UI-only) |

- [x] Vitest tests: submission, duplicate clicks, status updates, API errors

**Commits**
- [x] `feat: build trainer catalog and sign in flow`
- [x] `feat: display reservation progress and outcomes`

Also committed (one logical change each): `chore: scaffold frontend with Vite React and strict
TypeScript`, `feat: sign trainers in with Cognito PKCE`, `feat: submit reservations with stable
request ids`, `fix: resend interrupted reservation submissions after a refresh`, and
`test: run frontend tests in make test`.

**Milestone**
- [x] A trainer can sign in, reserve a card, and see the persisted result

> Verified on `pokedrop-dev` (2026-11-07) from `http://localhost:5173` with `npm run dev`: hosted
> sign-in with authorization code + PKCE, a card reserved, and the persisted result shown. This also
> closes the PKCE gap left open in Phase 2.

---

## Phase 5 — Failure recovery and operational visibility (est. 1.5–2 h)

- [x] SQS retries (`maxReceiveCount`), dead letter queue, visibility timeout ≥ 6× worker timeout (done in Phase 3)
- [x] Partial batch responses (`ReportBatchItemFailures`) (done in Phase 3)
- [x] Structured logs: requestId, cardId, outcome, duration (plus messageId and attempt, one line per record)
- [x] CloudWatch alarms: queue backlog age, DLQ messages, worker errors → SNS email (plus worker crashes/throttles)
- [x] Dev-only failure flag that throws **after the transaction commits, before returning success** (`make fail-on MODE=once|always`, `make fail-off`)
- [x] `docs/runbook.md`: inspect error → fix cause → replay messages → verify inventory and reservations

**Commits**
- [x] `feat: configure retries dead letter queue and monitoring` (retries and the DLQ were committed in Phase 3; the rest is committed as `feat: log every worker record with outcome and attempt`, `feat: alarm on queue backlog dead letters and worker failures` and `feat: inject worker failures after commit in dev`)
- [x] `test: verify worker recovery and document message replay`

Also committed (one logical change each): `test: add poison message script for the dead letter
queue`, `chore: drop duplicated hotswap note from fail-on comment`, `fix: build lambdas without vcs
stamps to skip unchanged redeploys`, and `docs: record Phase 5 decisions and verification`.

**Milestone**
- [x] A forced post-commit failure retries without creating a duplicate reservation
- [x] A poison message reaches the DLQ and triggers an alarm

> Verified on `pokedrop-dev` (2026-11-08), with full evidence in docs/runbook.md under "Drill results".
> `MODE=once`: attempt 1 committed and then failed; attempt 2, 60 s later, was `duplicate: true`. One
> `CONFIRMED` row, `card-001` 9 → 8. Poison message: 5 `FAILED` receives 60 s apart, then the DLQ;
> `worker-error-logs` and `dlq-messages` fired and both emails arrived. `MODE=always`: a committed
> request reached the DLQ next to the poison message. The runbook sorted them, deleted the poison
> message and replayed the request with `start-message-move-task`: `duplicate: true`, stock still 7
> (one decrement over 6 deliveries), one row. Queue and DLQ empty, all alarms OK, flag off.

---

## Phase 6 — Correctness and performance (est. 2–3 h)

- [x] Go unit tests for validation and error classification
- [x] Integration tests against an isolated `test` stack (`make test-integration`, `make test-integration-failure`)
- [x] k6 scripts for authenticated bursts (configurable card and request counts; `tests/load/burst.js`, `make load`)
- [x] Drain-and-verify script that checks inventory and reservation counts (`backend/cmd/drainverify`, `make drain-verify`)
- [x] Acceptance tests (run small first: 10 cards / 20 requests):

  | Scenario | Required result |
  |---|---|
  | 100 cards, 200 unique requests | 100 confirmed + 100 sold out after settling |
  | Repeated copies of a successful request | One reservation, one decrement |
  | Worker failure after commit | Retry preserves original outcome and inventory |
  | Permanently failing message | Reaches DLQ and triggers monitoring |
  | Trainer requests another trainer's result | 404 (result concealed) |

- [x] `docs/benchmark.md`: p50/p95 submit latency, time to final outcome, throughput, errors, queue drain time, workload size, concurrency, region, config
- [x] Review AI-generated code against the tests; record one concrete correction in `docs/decisions.md` (`SafeConcurrency`, caught by the load test)
- [x] Destroy the `test` stack afterwards (done by the maintainer; confirmed gone with read-only calls)

**Commits**
- [x] `test: cover reservation outcomes authorization and failure paths`
- [x] `perf: add reproducible load tests and benchmark report`

Also committed (one logical change each): `feat: allow worker failure injection in the test stage`, `feat: set card stock
from make seed`, `test: cover decoding, error mapping and retry cancellation`, `perf: add k6 bursts and a drain and verify
tool`, `fix: halve the load concurrency cap after observed throttling`, `fix: say whether the clock is ahead or behind in
the preflight`, `fix: state the one second timing floor in the load report`, and the final `docs:` commits.

**Milestone**
- [x] The repository contains measured, reproducible evidence for its reliability claims

> Verified on `pokedrop-test` (2026-11-10); the full figures, limits and commit hashes are in docs/benchmark.md.
> Rows 1, 2, 3 and 5 are automated tests and all passed. **Row 1 at scale:** the first full run (4 in flight, commit
> `84f641e`) was throttled by the account's Lambda limit of 10 and got 194 of 200 accepted, 100 CONFIRMED + 94 SOLD_OUT;
> it is kept as a failing run. The corrected run (2 in flight, report commit `3746732`) gave **exactly 100 CONFIRMED + 100
> SOLD_OUT** with no throttles, no double rows and an empty DLQ. **Row 4** was not re-run: its evidence is the Phase 5
> drills on `pokedrop-dev`. The 1 s resolution of `updatedAt` limits time to final outcome, and one hot-key conflict in
> the clean run took the full 60 s visibility timeout.

---

## Phase 7 — Delivery automation and packaging (est. 2–3 h)

- [x] CI workflow: gofmt, go vet, go test, tsc, vitest, builds on every push (plus `cdk synth` and the DynamoDB Local tests)
- [x] Deploy workflow on `main` via GitHub OIDC; IAM role defined in CDK, trusted only for this repo's `main` branch
- [x] Application roles limited to the resources and actions they need (API and worker roles write only to their own log groups)
- [x] Frontend deployed to a private S3 bucket behind CloudFront (OAC); CloudFront URL added to Cognito callbacks and CORS
- [x] README: setup, architecture, API examples, test commands, benchmark results, recovery steps, tradeoffs (polling, small catalog, hot-key contention on a popular card), teardown
- [x] Secret scan before going public; `.env.local` never committed
- [ ] 2–3 minute demo: normal reservation, competing burst, duplicate handling, worker recovery (deferred by the maintainer; the README gets the link when it exists)

**Commits**
- [x] `ci: deploy tested application builds through scoped AWS roles` (`bde0672`)
- [ ] `docs: document architecture benchmarks recovery and demonstration` (the README part is committed as `docs: rewrite README with architecture setup and guarantees`, `e0b542c`; the demonstration is still to come)

Also committed (one logical change each), through pull requests #1 to #8 merged with merge commits:
build hygiene (`make install`, the frontend in `make build`, `fix: reject unknown statuses when reading a
reservation`), `ci: run tests builds and synth on every push and pull request`, the runtime
`config.json` and the prod `Frontend` construct, the `pokedrop-ci` stack and its immutable-subject fix,
`fix: ship only the generated config.json with the frontend`, `feat: limit Lambda log access to each
function's own log group`, `docs: add MIT license`, `docs: record pre-public checks`, and the decisions
entries.

**Milestone**
- [ ] A reviewer can open the app, inspect the code, reproduce the tests, and understand the decisions (open until the demo is done or dropped)

> Verified (2026-11-11 to 2026-11-18): `pokedrop-prod` serves the site at the CloudFront URL over HTTPS
> with the bucket unreachable directly, prod's own `config.json`, CORS and Cognito limited to that
> origin (decision 62); pushes to `main` deploy through the OIDC role, and a dispatch from another
> branch is refused at `AssumeRoleWithWebIdentity` (decision 69); after the log-role change the
> maintainer confirmed no managed policy on the four new roles, and both log groups on dev and prod
> kept receiving lines; the deploys after merging PRs #6 and #8 reported 0 differences; a fresh clone
> passes `make install && make test`; gitleaks found no leaks in any commit (decision 72).

---

## Final portfolio package

- [x] Deployed demo (<https://d1ewiq3l30zml1.cloudfront.net>)
- [x] Public repository
- [x] Passing tests
- [x] Reproducible benchmark report
- [x] Recovery walkthrough
- [ ] Resume bullets updated with measured results

## References

- [API Gateway JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [Go on Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-golang.html)
- [DynamoDB transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html)
- [Lambda with SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [SQS error handling and partial batch responses](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)
