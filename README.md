<p align="center">
  <img src="docs/images/hero-banner.jpg" alt="PaySentinel — Reliable Payout Processing and Ledger Reconciliation" width="100%" />
</p>

<h3 align="center">Reliable Payout Processing &amp; Ledger Reconciliation</h3>

<p align="center">
  A Spring Boot payout orchestration service that keeps money movement correct when messages duplicate,<br />
  workers crash, and payment providers time out — built on the <strong>transactional outbox pattern</strong>,<br />
  an <strong>append-only PostgreSQL ledger</strong>, and <strong>idempotency at every boundary</strong>.
</p>

<p align="center">
  <a href="https://github.com/srinathdoggala-tech/merchant-payout-orchestrator/actions/workflows/ci.yml">
    <img src="https://github.com/srinathdoggala-tech/merchant-payout-orchestrator/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI" />
  </a>
  <img src="https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring%20Boot-3.5.14-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot 3.5.14" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 16" />
  <img src="https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white" alt="Redis 7" />
  <img src="https://img.shields.io/badge/Flyway-V1%E2%80%93V5-CC0200?logo=flyway&logoColor=white" alt="Flyway V1-V5" />
  <img src="https://img.shields.io/badge/Tests-146%20passing%20(Testcontainers)-10B981" alt="146 automated tests" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-38BDF8" alt="MIT License" />
  </a>
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#payout-lifecycle">Lifecycle</a> ·
  <a href="#ledger">Ledger</a> ·
  <a href="#api">API</a> ·
  <a href="#security">Security</a> ·
  <a href="#testing">Testing</a> ·
  <a href="#documentation">Docs</a>
</p>

> [!IMPORTANT]
> **Simulated payment provider.** All payments go to a built-in idempotent simulator (`SimulatedPaymentProvider`). No real money moves and no bank or payment network is called.

---

## Why PaySentinel?

In distributed payout systems, bugs rarely show up on the happy path — they show up when Redis restarts, a worker gets `SIGKILL`'d mid-call, a client retries during a timeout, or a gateway pays a request whose HTTP response was dropped. PaySentinel is designed so **correctness is enforced by database transactions and constraints**, not by hoping queues behave.

| Failure mode | How PaySentinel handles it | Enforcement |
| --- | --- | --- |
| **Dual-write crash** (DB commits, queue publish lost) | Payout row, ledger `HOLD`, and outbox event commit in one PostgreSQL transaction; a relay publishes asynchronously | Single ACID transaction + `outbox_events` (`FOR UPDATE SKIP LOCKED`) |
| **Duplicate client request / concurrent race** | Per-client idempotency keys; identical replays return the original payout, changed payloads return `409 Conflict` | `UNIQUE (client_id, idempotency_key)` |
| **At-least-once redelivery / zombie worker** | Workers claim payouts with a conditional `UPDATE`, lease duration, and attempt number fencing token | Database lease + fencing token check on write |
| **Double refund or refunding a settled payout** | At most one `HOLD` and at most one terminal entry (`SETTLE` *or* `RELEASE`) per payout | PostgreSQL partial unique indexes + append-only triggers |
| **Gateway timeout after paying** | Every retry and recovery uses `payout-<ID>`; timeouts trigger a provider status lookup. Unknown outcomes move to `MANUAL_REVIEW` with funds **held** | Never auto-refunds on uncertain status |
| **Unauthorized / single-operator balance edits** | Production funding requires two distinct `TREASURY` keys; `ADMIN` inspects but cannot move money | Code check + database dual-control constraint + `audit_events` |

**Verified with 146 automated tests** across 21 test classes against real PostgreSQL 16 and Redis 7 via Testcontainers, plus a GitHub Actions CI workflow (SHA-pinned actions, digest-pinned Docker images).

---

## Contents

- [Quick start](#quick-start)
- [Architecture](#architecture)
- [Payout lifecycle](#payout-lifecycle)
- [Ledger](#ledger)
- [Manual review of uncertain payouts](#manual-review-of-uncertain-payouts)
- [Treasury: funding and adjustments](#treasury-funding-and-adjustments)
- [Reliability design](#reliability-design)
- [Technology stack](#technology-stack)
- [API](#api)
- [Configuration](#configuration)
- [Database migrations](#database-migrations)
- [Testing](#testing)
- [Queue recovery and dead-letter behaviour](#queue-recovery-and-dead-letter-behaviour)
- [Security](#security)
- [Performance](#performance)
- [Upgrading from the Redis ledger (V3 → V4 → V5)](#upgrading-from-the-redis-ledger-v3--v4--v5)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Documentation](#documentation)
- [License](#license)

---

## Quick start

### Prerequisites

- **Java 21**
- **Docker Desktop** (or Docker Engine with Compose v2)
- Maven 3.9+ is optional — the Maven Wrapper (`mvnw` / `mvnw.cmd`) is included

### 1. Clone and configure `.env`

```bash
git clone https://github.com/srinathdoggala-tech/merchant-payout-orchestrator.git
cd merchant-payout-orchestrator
cp .env.example .env        # Windows PowerShell: Copy-Item .env.example .env
```

Edit `.env` and replace every placeholder:

- `APP_CLIENT_API_KEY` and `APP_ADMIN_API_KEY`: at least **32 random characters** each.
  - macOS/Linux: `openssl rand -hex 32`
  - PowerShell: `$b = New-Object byte[] 32; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); -join ($b | ForEach-Object { $_.ToString('x2') })`
  - You may set `*_API_KEY_SHA256` (hex SHA-256 digest) instead so the server never holds plaintext keys.
- `APP_CLIENT_ACCOUNTS`: comma-separated ledger accounts the client key may use (e.g. `user_123`). This only *authorizes* the key; it does not create the account (see step 4).
- `APP_ENVIRONMENT=local`: required for any dev-only feature (`dev` profile, ledger seeding, `loggers` actuator endpoint). If unset or set to anything else, startup is refused.

The application refuses to start if a key is missing, too short, a placeholder, or reused.

> [!NOTE]
> If you previously ran this project with the original `docker-compose.yml`, the existing PostgreSQL volume was initialized with the password `payment_pass`. Set `POSTGRES_PASSWORD=payment_pass` in `.env` — PostgreSQL keeps the password a volume was created with, and editing `.env` does not change it. Do **not** delete the volume to fix a password mismatch.

### 2. Start PostgreSQL and Redis

```bash
docker compose up -d
```

Both bind to `127.0.0.1` only. If ports `5432` or `6379` are already taken, update `POSTGRES_HOST_PORT`, `REDIS_HOST_PORT`, `DB_URL`, and `REDIS_PORT` in `.env`.

### 3. Run the application

```bash
# macOS / Linux
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev

# Windows PowerShell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"
```

The app reads `.env` from the working directory. The `dev` profile enables the ledger seeding endpoint and the `loggers` actuator endpoint — omit it everywhere else.

<details>
<summary><strong>Alternative: run the entire stack in Docker containers</strong></summary>

Set `SPRING_PROFILES_ACTIVE=dev` and `APP_ENVIRONMENT=local` in `.env` (otherwise the seeding endpoint is not registered and step 4 fails), then:

```bash
docker compose --profile app up -d --build
```

Variables exported in your shell take precedence over `.env` when Docker Compose starts the stack.

</details>

### 4. Seed an account, submit a payout, and watch it settle

A fresh database has **no ledger accounts**. In local development (`dev` profile), create one with the **ADMIN** key seeding endpoint (it **sets** the available balance and records a ledger entry + audit event). Outside `local`, accounts are funded through dual-approved treasury adjustments.

All amounts are whole **paise** (see [Amounts](#amounts)): `100000` = ₹1,000.00, `5000` = ₹50.00.

**macOS / Linux:**

```bash
ADMIN=<APP_ADMIN_API_KEY>; CLIENT=<APP_CLIENT_API_KEY>

# 1. Seed ₹1,000.00 (ADMIN only)
curl -X POST "http://localhost:8080/api/v1/payouts/ledger/seed?accountId=user_123&amount=100000" \
     -H "X-API-Key: $ADMIN"

# 2. Submit a ₹50.00 payout (CLIENT key granted user_123) -> 202 Accepted (PENDING / HELD)
curl -X POST http://localhost:8080/api/v1/payouts \
     -H "X-API-Key: $CLIENT" -H "Content-Type: application/json" \
     -d '{"recipientId":"user_123","amount":5000,"currency":"INR","idempotencyKey":"payout-req-001"}'

# 3. Poll until COMPLETED, FAILED, or MANUAL_REVIEW
curl http://localhost:8080/api/v1/payouts/<id> -H "X-API-Key: $CLIENT"
```

**Windows PowerShell** (reads keys from `.env` without printing them):

```powershell
$cfg = @{}
Get-Content .env | Where-Object { $_ -match '^\s*[A-Za-z_][A-Za-z0-9_]*\s*=' } |
    ForEach-Object { $k, $v = $_ -split '=', 2; $cfg[$k.Trim()] = $v.Trim() }
$admin  = @{ 'X-API-Key' = $cfg['APP_ADMIN_API_KEY'] }
$client = @{ 'X-API-Key' = $cfg['APP_CLIENT_API_KEY'] }

Invoke-RestMethod -Method Post 'http://localhost:8080/api/v1/payouts/ledger/seed?accountId=user_123&amount=100000' -Headers $admin
$payout = Invoke-RestMethod -Method Post 'http://localhost:8080/api/v1/payouts' -Headers $client -ContentType 'application/json' `
    -Body '{"recipientId":"user_123","amount":5000,"currency":"INR","idempotencyKey":"payout-req-001"}'

$deadline = (Get-Date).AddMinutes(3)
do {
    Start-Sleep -Seconds 2
    $p = Invoke-RestMethod "http://localhost:8080/api/v1/payouts/$($payout.id)" -Headers $client
    "{0}  status={1} funds={2}" -f (Get-Date -Format T), $p.status, $p.fundsStatus
} until ($p.status -in 'COMPLETED', 'FAILED', 'MANUAL_REVIEW' -or (Get-Date) -gt $deadline)

# Inspect account balance & run reconciliation (ADMIN only)
Invoke-RestMethod 'http://localhost:8080/api/v1/payouts/ledger/accounts/user_123' -Headers $admin
Invoke-RestMethod 'http://localhost:8080/api/v1/payouts/ledger/reconciliation' -Headers $admin
```

Processing is asynchronous: `POST` returns `202` with `PENDING`, and the outbox relay and worker move it to `COMPLETED` (`SETTLED`), `FAILED` (`RELEASED`), or `MANUAL_REVIEW` (`HELD`). Never resubmit with a new idempotency key to "retry" — resending the **same** payload with the **same** key is safe and returns the original payout.

> [!TIP]
> Calling any `/api/v1/payouts/ledger/**` endpoint with the CLIENT key returns `403 Forbidden` by design — balances, audit logs, and reconciliation are **ADMIN-only** views.

### 5. Health check, tests, and safe teardown

```powershell
Invoke-RestMethod http://localhost:8080/actuator/health   # {"status":"UP"}
.\mvnw.cmd clean verify                                     # runs 146 tests (requires Docker)
docker compose config --quiet; docker compose --profile app config --quiet

# Rebuild & recreate only the app container (DB & Redis stay untouched)
docker compose --profile app build app
docker compose --profile app up -d --no-deps --force-recreate app

docker compose --profile app stop    # stop containers, keep all data
docker compose --profile app down    # remove containers, keep data volumes
```

The test suite spins up its own throwaway PostgreSQL and Redis containers and never touches your local data.

> [!CAUTION]
> **Never add `-v`** (`docker compose down -v`). It destroys the PostgreSQL and Redis volumes and permanently deletes every local payout, balance, ledger entry, and queued message. Back up with `pg_dump` first if you genuinely need a clean slate.

---

## Architecture

<p align="center">
  <img src="docs/images/architecture.svg" alt="PaySentinel System Architecture" width="100%" />
</p>

| Package | Responsibility |
| --- | --- |
| `controller/` | Payout API (account-scoped), admin ledger/DLQ/reconciliation, dev-only seeding, treasury endpoints |
| `service/` | Payouts, PostgreSQL ledger, reconciliation, legacy Redis import, provider calls, recovery, dual-control adjustments, manual review, audit |
| `service/gateway/` | `PaymentProvider` contract and the idempotent `SimulatedPaymentProvider` |
| `queue/` | Reliable Redis list queue backed by Lua scripts (`claim`, `ack`, `dead_letter`, `requeue_stale`) |
| `security/` | Constant-time SHA-256 API-key auth, principals & account grants, Redis token-bucket rate limiter |
| `scheduler/`, `worker/` | Outbox relay, recovery & reconciliation schedulers (ShedLock), concurrent queue consumer |
| `config/`, `domain/`, `dto/`, `repository/`, `exception/`, `metrics/` | Configuration, entities & enums, request/response models, persistence, RFC 7807 errors, Micrometer metrics |

The startup order guarantees safety checks run before schema changes or traffic:

```mermaid
flowchart LR
  start["Application start"] --> check["ProductionSafetyCheck<br/>refuses unsafe settings<br/>before any migration"]
  check --> flyway["Flyway migrations<br/>V1 to V5"]
  flyway --> importer["RedisLedgerImporter<br/>one-time legacy Redis import"]
  importer --> serve["HTTP server &<br/>scheduled jobs start"]
```

A companion architecture reference with full component responsibilities is in [`docs/architecture.md`](docs/architecture.md).

---

## Payout lifecycle

<p align="center">
  <img src="docs/images/payout-lifecycle.svg" alt="PaySentinel Payout Lifecycle and Atomic Ledger State Machine" width="100%" />
</p>

```mermaid
sequenceDiagram
  autonumber
  participant C as API client
  participant S as PayoutService
  participant D as PostgreSQL
  participant R as OutboxRelay
  participant Q as Redis queue
  participant W as Worker
  participant P as Provider (simulated)

  C->>S: POST /api/v1/payouts (account must be granted to the key)
  S->>D: TX: INSERT payout, lock account, HOLD entry, INSERT outbox event
  S-->>C: 202 Accepted (PENDING)
  R->>D: SELECT PENDING events FOR UPDATE SKIP LOCKED
  R->>Q: RPUSH payload, then mark event RELAYED
  W->>Q: LMOVE queue to processing
  W->>D: claim: PENDING to PROCESSING (+lease, attempts+1)
  W->>P: submit(idempotencyKey = payout-ID), retried with backoff, no DB transaction open
  W->>D: TX: PROCESSING to COMPLETED + SETTLE entry, or FAILED + RELEASE entry (fenced by attempt)
  W->>Q: ack (LREM) or dead-letter
```

| Status | Meaning |
| --- | --- |
| `PENDING` | Funds held, outbox event written, waiting for a worker |
| `PROCESSING` | Claimed by a worker holding a lease and fencing token |
| `MANUAL_REVIEW` | Provider outcome unknown after the delivery budget; funds stay **held** until the provider or a treasury operator decides |
| `COMPLETED` | Provider paid; the hold is settled (can never be refunded) |
| `FAILED` | Declined, or provider confirmed it never executed the payment; hold is released exactly once |
| `REJECTED` | Insufficient balance or unknown account; nothing held |
| `CANCELLED` | Legacy only: a request abandoned mid-way under the old Redis ledger |
| `RESERVING` | Legacy only: no longer produced |

`fundsStatus` is `HELD`, `SETTLED`, `RELEASED`, or `NONE`; `RELEASE_PENDING` appears only for refunds owed by imported legacy payouts and is completed by the recovery job.

---

## Ledger

All balances live in PostgreSQL:

- `ledger_accounts(account_id, available_balance, held_balance)` — `CHECK (... >= 0)` on both columns refuses overdrafts at the database layer.
- `ledger_entries` — append-only journal where a database trigger blocks `UPDATE` and `DELETE`. Each row stores `available_delta`, `held_delta`, resulting balances, and a unique `idempotency_key`. Entry types: `OPENING_BALANCE`, `ADJUSTMENT`, `HOLD`, `RELEASE`, `SETTLE`, `CREDIT`, `DEBIT`.
- `audit_events` — append-only trigger-protected trail recording who performed every funding adjustment, manual-review decision, and dev seed.
- Partial unique indexes allow **one `HOLD` per payout** and **one terminal entry (`RELEASE` *or* `SETTLE`) per payout**. A completed payout cannot be refunded, even by an application bug.

| Operation | `available` | `held` | When |
| --- | :---: | :---: | --- |
| `HOLD` | −amount | +amount | Payout accepted (same TX as payout + outbox rows) |
| `SETTLE` | 0 | −amount | Payout completed (same TX as status change) |
| `RELEASE` | +amount | −amount | Payout failed (same TX as status change) |
| `ADJUSTMENT` | ±delta | 0 | Dev seeding |
| `CREDIT` / `DEBIT` | ±amount | 0 | Treasury funding adjustment, after approval (debits never touch held funds) |
| `OPENING_BALANCE` | +balance | 0 | Legacy Redis import |

Every mutation locks the account row (`SELECT … FOR UPDATE`), serializing concurrent changes per account. Lock order is always **payout row → account row**, preventing deadlocks.

**Reconciliation** (`LedgerReconciliationService`, every 5 min and via `GET /api/v1/payouts/ledger/reconciliation`) verifies:
1. Every account's balances equal the sum of its journal entries.
2. Every account's held balance equals its open holds.
3. Every payout's `fundsStatus` matches its ledger entries.

Findings log at `ERROR` and update the `ledger.reconciliation.mismatches` gauge.

> **Why PostgreSQL replaced Redis for balances.** Previously, holding funds (Redis) and writing the payout (PostgreSQL) could not share a transaction — requiring a reservation saga, compensations, and making Redis data loss a financial risk. With the ledger in PostgreSQL, every money movement commits atomically with the payout state change that causes it.

---

## Manual review of uncertain payouts

A payout is **never refunded while its payment might still complete**. When the provider outcome cannot be established, the payout moves to `MANUAL_REVIEW` (audited, metric `payout.manual_review`) with funds held:

- **Automatic resolution:** the recovery job re-queries the provider every 30 s. A definitive `COMPLETED` or `FAILED` answer settles or refunds in one transaction with the status change. "Not found" is *not* enough to refund a payout already in review.
- **Manual resolution:** a `TREASURY` key granted the account calls `POST /api/v1/treasury/payout-reviews/{id}/resolution` with `COMPLETED` (requires `providerReference`) or `FAILED`, plus a mandatory evidence note. A resolution that contradicts a definitive provider answer is refused with `409 Conflict`. Each payout leaves review exactly once.

---

## Treasury: funding and adjustments

Production balances change **only** through audited, dual-controlled adjustments. The seeding endpoint remains dev-only.

1. A `TREASURY` key submits a `CREDIT` or `DEBIT` (`POST /api/v1/treasury/adjustments`) with a reason code, evidence note, optional external reference, and idempotency key. Balances do not change yet.
2. A **different** `TREASURY` key approves (`/approve`) to post the ledger entry, or rejects (`/reject`). Self-approval returns `403` — enforced in both code and a database constraint.
3. Posting executes in one transaction with the adjustment row locked, using ledger idempotency key `ADJUSTMENT:<id>`, so concurrent approvals post once. Debits can never consume held funds or drive a balance negative (`422`). Credits may open a new account.
4. Every step writes to `audit_events`. `GET /api/v1/payouts/ledger/audit/{ACCOUNT|ADJUSTMENT|PAYOUT}/{id}` (`ADMIN`) exposes the full trail.

**Separation of duties:** `ADMIN` inspects everything but cannot move money. `TREASURY` moves money only on granted accounts and cannot create payouts. Treasury is disabled until keys are configured. `payout.funding.require-approval=false` posts immediately and is strictly for single-operator dev — production startup refuses it.

---

## Reliability design

- **Atomic money movement:** Payout creation (row + hold + outbox event) is one TX. Completion/failure (status + settle/release) is one TX. Ledger methods enforce `Propagation.MANDATORY`.
- **Duplicate & concurrent protection:** Workers claim payouts with a conditional `UPDATE` plus lease. Outcomes commit only for the current claim holder using the attempt number as a fencing token.
- **Provider idempotency:** Every provider call uses `payout-<payoutId>` across backoff retries, crash redeliveries, and different workers. After the last timeout, the worker **looks up** the key before deciding:
  - Definitive result → that result stands.
  - Confirmed never executed → failed and refunded.
  - Still in flight or unreachable → retried until `max-delivery-attempts`, then `MANUAL_REVIEW` with funds **still held**. The same lookup runs when a payout's delivery budget is spent for any other reason (e.g. repeated worker crashes).
- **Idempotent API:** Keys are unique per API client. Identical retries return the original payout; different payloads return `409 Conflict`; concurrent duplicates resolve through the unique constraint.
- **Delivery semantics:** Outbox → Redis queue is *at-least-once*. Exactly-once *effects* come from database fencing, ledger unique indexes, and provider idempotency — not from Redis.

---

## Technology stack

| Layer | Technology |
| --- | --- |
| Runtime & framework | Java 21 · Spring Boot 3.5.14 (Web, Validation, Security, Data JPA, JDBC, Data Redis, Actuator) |
| Resiliency & scheduling | Spring Retry · ShedLock 5.13.0 (Redis provider) |
| Data & migrations | PostgreSQL 16 · Flyway (V1–V5) · Redis 7 (AOF `appendfsync always`, Lua scripts) |
| Observability | Micrometer · Spring Boot Actuator |
| Testing & CI | JUnit 5 · Mockito · Testcontainers · Docker Compose · GitHub Actions (SHA-pinned) |

---

## API

All endpoints except `/actuator/health` and `/actuator/info` require an `X-API-Key` header. The full OpenAPI 3 specification is in [`docs/openapi.yaml`](docs/openapi.yaml).

> [!NOTE]
> **ADMIN-only endpoints.** Every `/api/v1/payouts/ledger/**` endpoint and `/api/v1/payouts/dlq` require the ADMIN key. Calling them with a CLIENT key returns `403 Forbidden` (`type` ending in `forbidden`) by design — an unknown key returns `401`.

| Method | Path | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/v1/payouts` | `CLIENT` (or `ADMIN`) granted `recipientId` | Initiate a payout (`202 Accepted`) |
| `GET` | `/api/v1/payouts/{id}` | `CLIENT` or `ADMIN` granted the payout's account (`ADMIN` read-all requires explicit opt-in) | Fetch a payout |
| `POST` | `/api/v1/payouts/ledger/seed?accountId=&amount=` | `ADMIN`, `dev` profile only | Set an account's available balance |
| `GET` | `/api/v1/payouts/ledger/balance/{accountId}` | `ADMIN` | Available balance |
| `GET` | `/api/v1/payouts/ledger/accounts/{accountId}` | `ADMIN` | Available & held balance + last 50 ledger entries |
| `GET` | `/api/v1/payouts/ledger/reconciliation` | `ADMIN` | Read-only ledger consistency report |
| `GET` | `/api/v1/payouts/dlq` | `ADMIN` | Dead-lettered messages |
| `GET` | `/api/v1/payouts/ledger/audit/{type}/{id}` | `ADMIN` | Audit trail for `ACCOUNT`, `ADJUSTMENT`, or `PAYOUT` |
| `POST` | `/api/v1/treasury/adjustments` | `TREASURY` (account granted) | Request credit/debit (`201`, or `200` on identical retry) |
| `GET` | `/api/v1/treasury/adjustments/{id}` | `TREASURY` | Adjustment status |
| `POST` | `/api/v1/treasury/adjustments/{id}/approve` or `/reject` | A *different* `TREASURY` key | Post or reject (`{"note": "..."}`) |
| `GET` | `/api/v1/treasury/payout-reviews` | `TREASURY` | Payouts in manual review on granted accounts |
| `POST` | `/api/v1/treasury/payout-reviews/{id}/resolution` | `TREASURY` | `{"resolution":"COMPLETED","providerReference":"...","note":"..."}` or `FAILED` |
| `GET` | `/actuator/health`, `/actuator/info` | Public | Health (details for `ADMIN`), app metadata |
| `GET` | `/actuator/metrics/**` | `ADMIN` | Micrometer metrics |

### Examples (PowerShell)

These examples work in Windows PowerShell 5.1 and PowerShell 7 and load keys from `.env` into session environment variables without printing them:

```powershell
Get-Content .env | Where-Object { $_ -match '^\s*(APP_CLIENT_API_KEY|APP_ADMIN_API_KEY)\s*=' } |
    ForEach-Object { $name, $value = $_ -split '=', 2; Set-Item -Path "Env:$($name.Trim())" -Value $value.Trim() }
$base = 'http://localhost:8080'

# 1. Create a payout (CLIENT key) -> 202 Accepted: PENDING / HELD
$request = @{
    recipientId    = 'user_123'          # must be in APP_CLIENT_ACCOUNTS
    amount         = 5000                # whole paise: 5000 = INR 50.00
    currency       = 'INR'
    idempotencyKey = 'demo-payout-0001'  # same payload + same key is safe to retry
} | ConvertTo-Json
$payout = Invoke-RestMethod -Method Post "$base/api/v1/payouts" -ContentType 'application/json' `
    -Headers @{ 'X-API-Key' = $env:APP_CLIENT_API_KEY } -Body $request
$payout | Select-Object id, status, fundsStatus

# 2. Retrieve status (payouts on ungranted accounts return 404 to hide existence)
Invoke-RestMethod "$base/api/v1/payouts/$($payout.id)" -Headers @{ 'X-API-Key' = $env:APP_CLIENT_API_KEY } |
    Select-Object id, status, fundsStatus, attempts, failureReason

# 3. Run read-only ledger reconciliation (ADMIN key)
Invoke-RestMethod "$base/api/v1/payouts/ledger/reconciliation" -Headers @{ 'X-API-Key' = $env:APP_ADMIN_API_KEY }

# Inspect a 403 problem-details body in PowerShell (CLIENT key on an ADMIN endpoint)
try { Invoke-RestMethod "$base/api/v1/payouts/ledger/reconciliation" -Headers @{ 'X-API-Key' = $env:APP_CLIENT_API_KEY } }
catch { $_.ErrorDetails.Message }

# Clean up session variables when done
Remove-Item Env:APP_CLIENT_API_KEY, Env:APP_ADMIN_API_KEY
```

### Amounts

Every amount and balance (payouts, ledger balances/entries, adjustments, seeding) is a **whole number of the currency's minor unit**. For INR that is **paise**: `5000` = ₹50.00, `100000` = ₹1,000.00.

- Fractional values are rejected with `400` (`Malformed Request`), never rounded or truncated — including `50.75`, `0.99`, `5000.0`, and `5e3`. To send ₹50.75, send `5075`.
- Whole numbers sent as JSON strings (`"5000"`) are accepted.
- Maximum single amount: `1,000,000,000,000` paise (₹10,000,000,000.00).

**Request:**

```json
{ "recipientId": "user_123", "amount": 5000, "currency": "INR", "idempotencyKey": "payout-req-001" }
```

- `recipientId`: 1–64 characters from `[A-Za-z0-9_-]`
- `amount`: whole paise, `1` to `1,000,000,000,000`
- `currency`: 3 uppercase letters matching `supported-currencies`
- `idempotencyKey`: 8–128 characters from `[A-Za-z0-9._:-]`, unique per API client

**Response (`202 Accepted`):**

```json
{
  "id": "f2f6a4d7-8d7a-4d62-8d1f-3b2b7b0a1a7c",
  "recipientId": "user_123",
  "amount": 5000,
  "currency": "INR",
  "status": "PENDING",
  "fundsStatus": "HELD",
  "failureReason": null,
  "providerReference": null,
  "createdAt": "2026-07-04T04:30:00.123456Z",
  "updatedAt": "2026-07-04T04:30:00.131002Z",
  "attempts": 0
}
```

### Error responses (RFC 7807)

Application errors return `type` URNs shaped as `urn:paysentinel:errors:<slug>` (e.g. `urn:paysentinel:errors:idempotency-key-reused`). Framework errors (such as unknown routes) use `about:blank`.

| Status | Meaning |
| --- | --- |
| `400` | Validation error (with `errors` map), malformed JSON/UUID/parameter (including fractional amounts), unsupported currency |
| `401` | Missing or invalid API key |
| `403` | Role denied (`forbidden`), account not granted (`account-access-denied`), or adjustment self-approval (`four-eyes-required`) |
| `404` | Unknown route/account, or payout that doesn't exist **or belongs to an ungranted account** (existence is never leaked) |
| `405` | Unsupported HTTP method |
| `409` | `idempotency-key-reused` (same key, different payload) or `state-conflict` (already decided, not in review, or contradicts provider) |
| `422` | Insufficient balance or unknown recipient account (replays return `422` again) |
| `429` | `rate-limited`, with `Retry-After` |
| `503` | `rate-limiter-unavailable` (only when `payout.rate-limit.fail-open=false`) |
| `500` | Unexpected error (no internal details exposed) |

---

## Configuration

Environment variables (see [`.env.example`](.env.example)):

| Variable | Purpose | Default |
| --- | --- | --- |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `DB_POOL_SIZE` | Database connection | `localhost:5432/payment_db`, `payment_user`, required, `20` |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` | Redis connection | `localhost`, `6379`, none |
| `APP_CLIENT_NAME`, `APP_CLIENT_API_KEY` or `APP_CLIENT_API_KEY_SHA256`, `APP_CLIENT_ACCOUNTS` | API client identity and granted accounts | `default-client`, required, none |
| `APP_ADMIN_API_KEY` or `APP_ADMIN_API_KEY_SHA256`, `APP_ADMIN_ACCOUNTS`, `APP_ADMIN_READ_ALL_PAYOUTS` | Admin key, optional payout grants, explicit read-all opt-in | required, none, `false` |
| `APP_TREASURY_{1,2}_NAME`, `_API_KEY` or `_API_KEY_SHA256`, `_ACCOUNTS`, `_ALL_ACCOUNTS` | Treasury keys and granted accounts (none = disabled) | none |
| `APP_ENVIRONMENT` | `local` permits dev features; `production` refuses them and all safety-reducing flags; unset/other refuses dev features | unset |
| `LEDGER_REDIS_IMPORT_ENABLED` | Legacy Redis ledger import at startup | `true` |
| `POSTGRES_HOST_PORT`, `REDIS_HOST_PORT`, `APP_HOST_PORT` | Host ports for Docker Compose | `5432`, `6379`, `8080` |

In container mode (`docker compose --profile app`), `docker-compose.yml` forwards these variables with the same safe defaults, overriding DB/Redis hostnames to point at the internal `postgres` and `redis` services.

**Multiple API clients:** environment variables configure one client. For multiple clients, put the full list in an external YAML file and point `SPRING_CONFIG_ADDITIONAL_LOCATION` at it (Spring replaces lists instead of merging; mount a volume if running in Docker):

```yaml
payout:
  security:
    clients:
      - name: merchant-a
        api-key-sha256: 3f1c...          # hex SHA-256 of the key
        accounts: [merchant_a_main, merchant_a_eu]
      - name: merchant-b
        api-key-sha256: 9ab0...
        accounts: [merchant_b_main]
```

Application properties (`src/main/resources/application.yaml`, prefix `payout.`):

| Property | Default | Meaning |
| --- | --- | --- |
| `supported-currencies` | `INR` | Accepted ISO 4217 codes (ledger has no currency dimension) |
| `rate-limit.enabled` / `fail-open` | `true` / `true` | Rate limiting; Redis-down behaviour (`false` → `503`) |
| `rate-limit.create` | 50 burst, 20/s | `POST /api/v1/payouts` per client |
| `rate-limit.read` | 200 burst, 100/s | Payout reads per client |
| `rate-limit.admin` | 30 burst, 10/s | Ledger / DLQ / treasury / protected actuator per key |
| `rate-limit.auth-failure` | 20 burst, 1/s | Invalid API keys per client IP |
| `relay.interval-ms` / `batch-size` / `lock-at-most-for` | `1000` / `100` / `PT1M` | Outbox relay |
| `worker.poll-interval-ms` / `concurrency` / `batch-size` | `200` / `16` / `20` | Queue consumer |
| `worker.lease-duration` / `max-delivery-attempts` | `PT60S` / `5` | Claim lease and delivery budget |
| `queue.visibility-timeout` | `PT2M` | Age before an in-flight message is re-queued (must exceed lease) |
| `recovery.interval-ms` / `reconciliation-interval-ms` / `stuck-payout-timeout` | `30000` / `300000` / `PT10M` | Recovery and reconciliation jobs |
| `gateway.success-percent` / `failure-percent` / `processed-before-timeout-percent` | `70` / `20` / `50` | Simulator mix (remaining 10 % time out; half of those after paying) |
| `gateway.max-attempts` / `backoff-delay-ms` / `backoff-multiplier` | `3` / `2000` / `2` | Provider retry policy |
| `ledger.seed-enabled` | `false` | Enables seeding endpoint (`true` in `dev`) |
| `ledger.fail-on-unmigrated-legacy-data` | `true` | Refuse startup while legacy Redis ledger data is unimported |
| `funding.require-approval` | `true` | Dual control for funding adjustments |

---

## Database migrations

Flyway runs automatically at startup (`src/main/resources/db/migration`). `spring.jpa.hibernate.ddl-auto=validate` fails startup if entities and schema drift.

| Version | Change |
| --- | --- |
| `V1` | `payouts` table |
| `V2` | `outbox_events` table |
| `V3` | `TIMESTAMPTZ` timestamps (existing values interpreted as `Asia/Kolkata`), `funds_status`, `lease_until`, `failure_reason`, checks, indexes |
| `V4` | `ledger_accounts` and `ledger_entries` (non-negative checks, per-payout unique hold/terminal indexes); `payouts.client_id` & `provider_reference`; per-client `(client_id, idempotency_key)` uniqueness |
| `V5` | `MANUAL_REVIEW` status; `ledger_adjustments` (dual-control constraint) and `audit_events`; `CREDIT`/`DEBIT` entry types; append-only triggers on `ledger_entries` and `audit_events` |

---

## Testing

```bash
./mvnw verify          # macOS / Linux
mvnw.cmd verify        # Windows
```

Docker must be running: integration tests start real PostgreSQL 16 and Redis 7 containers via Testcontainers. The default build runs **146 tests** (including three runs of `SchedulerShutdownIntegrationTest`; pass `-Dpayout.shutdown-test.runs=N` to repeat it `N` times).

Scheduling is disabled in the `test` profile so most tests drive jobs deterministically using Mockito provider stubs and an injectable clock. `SchedulingIntegrationTest` and `SchedulerShutdownIntegrationTest` deliberately run the real schedulers.

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs `./mvnw -B -ntp verify` and builds the Docker image on every push to `main` and every pull request — zero repository secrets required.

<details>
<summary><strong>Full test class matrix (21 test classes)</strong></summary>

| Test class | Covers |
| --- | --- |
| `OutboxApplicationTests` | Context start, all five migrations, Redis/PostgreSQL wired to containers |
| `PayoutLifecycleApiIntegrationTest` | End-to-end API flow (create, replay, conflict, relay, worker, poll, balance, reconciliation, post-completion replay) for completed and declined payouts |
| `AmountFormatIntegrationTest` | Fractional amounts (`50.75`, `0.99`, `5000.0`, `5e3`, `"50.75"`) rejected with 400 and nothing created |
| `JacksonConfigurationTest` | Only diff from Spring Boot Jackson defaults is `ACCEPT_FLOAT_AS_INT` disabled |
| `SchedulingIntegrationTest` | All four jobs registered; payout processed end to end by real schedulers |
| `SchedulerShutdownIntegrationTest` | Graceful shutdown while outbox relay holds ShedLock mid-publish: Redis stays up, event published once & marked `RELAYED`, lock released, no `LockException` (3 runs by default) |
| `ProblemTypesTest` | Error `type` URIs follow `urn:paysentinel:errors:<slug>`; malformed slugs rejected |
| `SecurityConfigTest` | Key validation (length, placeholders, duplicates, reserved names, SHA-256 keys), explicit grants |
| `PayoutApiSecurityIntegrationTest` | 401/403, cross-account create (403) & read (404), shared accounts, per-client idempotency, admin ownership boundaries, actuator exposure |
| `RateLimitIntegrationTest` | Per-client create bucket with refill, read/admin buckets, invalid-key IP throttling, fail-open and fail-closed |
| `PayoutApiErrorHandlingIntegrationTest` | 400/404/405/409/422/500 responses with zero internal details leaked |
| `LedgerServiceIntegrationTest` | Idempotent hold, single refund, settle/release exclusivity (DB constraint), 25 concurrent holds never overdraw, 10 concurrent releases refund once, mixed concurrency reconciles, tamper detection |
| `PayoutServiceIntegrationTest` | Atomic creation, idempotent replay, conflict, per-client keys, insufficient balance, 8× concurrent same-key requests, rollback of payout + hold + outbox |
| `OutboxRelaySchedulerIntegrationTest` | Publishing, no double publish, Redis failure retry, bounded batches |
| `PaymentProcessingWorkerIntegrationTest` | Success, failure + refund, post-completion duplicates, concurrent delivery, crash recovery, DLQ, delivery budget, malformed messages |
| `GatewayIdempotencyIntegrationTest` | Stable key across retries, lost response not paid twice, crash redelivery not paid twice, duplicate submits, in-flight request neither failed nor refunded |
| `PayoutRecoveryServiceIntegrationTest` | Owed refunds completed once, lost messages re-published |
| `UncertainProviderOutcomeIntegrationTest` | In-flight/unreachable provider → `MANUAL_REVIEW` with funds held; exhausted paid payouts complete; auto-resolution only on definitive answers |
| `TreasuryIntegrationTest` | Role separation, dual control, idempotent/concurrent requests, single posting under race, held funds protected, append-only triggers, manual-review provider cross-check |
| `ProductionSafetyCheckTest` | Dev features require `APP_ENVIRONMENT=local`/`test`; production refuses dev & safety-reducing flags |
| `RedisLedgerImporterIntegrationTest` | Legacy import of every funds state, no money lost, idempotent re-run, conflicts preserved, crash before rename |

</details>

---

## Queue recovery and dead-letter behaviour

| Redis key | Purpose |
| --- | --- |
| `payout:queue` | Messages waiting for a worker |
| `payout:processing` / `payout:processing:claims` | Claimed messages and claim timestamps |
| `payout:dlq` / `payout:dlq:ids` | Dead-lettered payloads, deduplicated by payout ID |
| `ratelimit:*` | Distributed token buckets |
| `gateway:sim:payment:*` | Simulator's idempotency store |
| `ledger-migrated:*`, `ledger:hold:*` | Preserved legacy Redis ledger data (read-only post-import) |

The recovery job runs every 30 s on one instance at a time (ShedLock):
1. Re-queues messages abandoned in `payout:processing`.
2. Completes owed legacy refunds.
3. Re-asks the provider about payouts in `MANUAL_REVIEW` (resolving only on definitive answers).
4. Re-publishes payouts stuck idle whose message was lost.

Reconciliation runs every 5 minutes.

**After a delivery exhausts `gateway.max-attempts` retries** (all with the same idempotency key), the worker performs a status lookup:

| Provider outcome | Payout | Funds | Queue message |
| --- | --- | --- | --- |
| Completed (direct or lookup) | `COMPLETED` | settled | acknowledged |
| Declined (direct or lookup) | `FAILED` (`DECLINED`) | released | acknowledged |
| Timed out & never executed (not found) | `FAILED` (`RETRIES_EXHAUSTED`) | released | dead-lettered |
| Unknown, delivery attempts remaining | unchanged | held | not acknowledged; redelivered after lease & visibility timeout |
| Unknown on last delivery attempt | `MANUAL_REVIEW` (`PROVIDER_OUTCOME_UNKNOWN`) | held | acknowledged |

**When a message arrives for a payout whose `max-delivery-attempts` budget is already spent**, the worker asks the provider first:

| Provider reports | Payout | Funds | Queue message |
| --- | --- | --- | --- |
| Completed | `COMPLETED` | settled | acknowledged |
| Declined | `FAILED` (`DECLINED`) | released | dead-lettered |
| Never executed (not found) | `FAILED` (`MAX_DELIVERY_ATTEMPTS`) | released | dead-lettered |
| Still in flight or unreachable | `MANUAL_REVIEW` (`PROVIDER_OUTCOME_UNKNOWN`) | held | acknowledged |

Malformed messages or unknown payout IDs go straight to the DLQ. Duplicate messages for final or actively leased payouts are acknowledged safely (and finish interrupted dead-lettering if needed; DLQ entries are deduplicated by payout ID).

---

## Security

- **Authentication:** `X-API-Key` compared as SHA-256 digests in constant time; keys may be stored purely as digests. Stateless (no sessions, no cookies, CSRF disabled).
- **Per-account authorization:** each `CLIENT` key holds an explicit account grant list. Cross-account creates return `403`; cross-account reads return `404`.
- **Role separation:** `ADMIN` inspects ledger/DLQ/reconciliation/metrics (creates only in `APP_ADMIN_ACCOUNTS`; reads all only with `APP_ADMIN_READ_ALL_PAYOUTS=true`). `TREASURY` moves money under dual control on granted accounts with full append-only audit logs.
- **Environment safety check** (runs before migrations): dev-only features require explicit `APP_ENVIRONMENT=local`; `APP_ENVIRONMENT=production` additionally refuses single-approval funding, disabled rate limiting, and a disabled legacy-data guard.
- **Supply chain:** CI actions are SHA-pinned; Dockerfile base images and Compose PostgreSQL/Redis images are digest-pinned; Dependabot updates Maven, Actions, Dockerfile, and Compose. Testcontainers test images are not pinned. CI checks out with `persist-credentials: false`.
- **Rate limiting:** distributed Redis token buckets per key (create/read/admin) and per IP (invalid keys). Fails open by default; set `payout.rate-limit.fail-open=false` to fail closed (`503`).
- **Actuator & errors:** only `health`, `info`, `metrics` exposed (`loggers` only in `dev`). Health details require `ADMIN`. Errors never leak stack traces or internal details; logs never print API keys or queue payloads.
- **Container hardening:** non-root `uid 10001`, read-only root filesystem, `cap_drop: ALL`, `no-new-privileges:true`. Redis writes its password to a `077` config file (never in argv), fsyncs every write (`appendfsync always`), uses `noeviction`, and disables `FLUSHALL`, `FLUSHDB`, `DEBUG`, and `KEYS`. All ports bind to `127.0.0.1`.

**Behind a reverse proxy:** set `server.forward-headers-strategy=native` only when the proxy is trusted and overwrites `X-Forwarded-For`. Terminate TLS in front of the service.

---

## Performance

[`loadtest/benchmark.py`](loadtest/benchmark.py) (standard-library Python 3.9+) seeds a granted account, submits `N` payouts across `C` concurrent clients (retrying `429` after `Retry-After`), polls until terminal, and verifies `final_balance == seed - sum(completed)`.

```bash
python loadtest/benchmark.py --base-url http://localhost:8080 --client-key <CLIENT_KEY> \
  --admin-key <ADMIN_KEY> --account bench_account --payouts 2000 --concurrency 50
```

Raise `payout.rate-limit.create` when measuring throughput; otherwise you measure the limiter.

> [!WARNING]
> **These numbers predate V4.** Measured on 2026-10-09 against the previous Redis-ledger version (without rate limiting); they have not been re-measured on the PostgreSQL ledger.

*Setup: AMD Ryzen 5 5600H (12 threads), 15 GB RAM, Windows 11, Docker Desktop, defaults.*

| Metric | Result |
| --- | --- |
| Payouts submitted / accepted | 2,000 / 2,000 (0 errors) |
| API throughput (50 clients) | 173 req/s |
| API latency | avg 286 ms · p50 209 ms · p95 735 ms · p99 1,388 ms |
| End-to-end throughput | 31.2 payouts/s |
| Ledger check | OK |

---

## Upgrading from the Redis ledger (V3 → V4 → V5)

V5 is additive (`MANUAL_REVIEW`, `ledger_adjustments`, `audit_events`, `CREDIT`/`DEBIT`, append-only triggers) with no data migration. V4 deletes no data, but **old and new versions cannot run side by side**:

1. **Stop every old instance** (rolling upgrades are unsafe against old Redis writers and global idempotency constraints).
2. **Back up PostgreSQL and Redis** (`pg_dump` + AOF/RDB files).
3. **Start the new version.** Flyway applies V4, then `RedisLedgerImporter` runs before HTTP/schedulers start — creating PostgreSQL accounts with `OPENING_BALANCE`, adding `HOLD` entries for in-flight payouts, and normalizing `funds_status`. Imported Redis keys are **renamed** to `ledger-migrated:<accountId>` (never deleted). Existing PostgreSQL accounts are never overwritten.
4. **Verify.** `GET /api/v1/payouts/ledger/reconciliation` must return `consistent: true`. Owed refunds complete within 30 s. Unmigrated legacy data refuses startup by default (`payout.ledger.fail-on-unmigrated-legacy-data=true`).
5. **Archive** `ledger-migrated:*` and `ledger:hold:*` keys; optionally set `LEDGER_REDIS_IMPORT_ENABLED=false`.

Legacy payouts are attributed to the reserved client name `legacy`. Rollback after new payouts exist should restore backups.

<details>
<summary><strong>Recorded upgrade rehearsals (throwaway containers)</strong></summary>

- **V3 → V4 → V5:** Original version took 400 payouts and was hard-killed; backups were taken and restored/checked; V4 imported the account and was hard-killed mid-processing; a production-flagged start with dev flags was refused before migrating; V5 migrated, completed every payout, and posted a dual-approved credit. Balance equaled `seed + credits − completed` with consistent reconciliation.
- **V3 → V4:** Previous version took 800 payouts and was hard-killed mid-processing (615 in flight, 61,500 held). V4 imported the account (`available: 924,600`, `held: 61,500`), completed every payout, and reconciled exactly.

</details>

---

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `docker compose up`: "port is already allocated" | Another PostgreSQL/Redis uses 5432/6379. Update `POSTGRES_HOST_PORT` / `REDIS_HOST_PORT` (plus `DB_URL` / `REDIS_PORT` for host runs) in `.env`. |
| Compose: "required variable POSTGRES_PASSWORD is missing" | `.env` is missing in the project root. Copy `.env.example` to `.env` and fill it in. |
| App exits: "Development-only features require APP_ENVIRONMENT=local" | `dev` profile, seeding, or `loggers` is enabled without `APP_ENVIRONMENT=local`. |
| App exits: "Unsafe configuration for production" | `APP_ENVIRONMENT=production` combined with a dev or safety-reducing setting; remove it. |
| App exits: API key length / placeholder / duplicate / sha256 error | Fix keys in `.env`; generate 32+ random characters per step 1. |
| App exits: "Legacy Redis ledger data has not been imported" | Pre-V4 Redis balances could not be imported. See [Upgrading](#upgrading-from-the-redis-ledger-v3--v4--v5); do not delete Redis data. |
| PostgreSQL "password authentication failed" after editing `.env` | Volume keeps its creation password. Restore the original `POSTGRES_PASSWORD`; change via `ALTER USER` inside PostgreSQL, not volume deletion. |
| Redis `NOAUTH` / "invalid password" | Container started with another `REDIS_PASSWORD`. Restore it, or run `docker compose up -d --force-recreate redis` (volume is kept). |
| Flyway: "Migration checksum mismatch" | An applied `db/migration` file was edited. Restore it and add a new `V6__...` migration instead. |
| `401 Unauthorized` | Missing/wrong `X-API-Key`. Keys load at startup — restart host app or recreate app container after editing `.env`. |
| `403 Forbidden` on `/ledger/**` or `/dlq` | Expected with a CLIENT key — these are ADMIN-only. In PowerShell inspect `$_.ErrorDetails.Message`. |
| `403 account-access-denied` | Key is not granted that account (`APP_CLIENT_ACCOUNTS` / `APP_ADMIN_ACCOUNTS`). |
| `404` on balance with `type` ending `account-not-found` | Route exists, account doesn't — seed it (dev) or fund via treasury. |
| `404 "No static resource ...ledger/seed"` | `dev` profile is not active (step 3). |
| `422 insufficient-balance` | Account missing or available balance too low (held funds cannot be spent). |
| `400 Malformed Request` for an amount | Amounts are whole paise; send `5075` instead of `50.75`. |
| `429 Too Many Requests` | Rate limit reached; wait `Retry-After` seconds. |
| Tests fail: "Could not find a valid Docker environment" | Start Docker Desktop for Testcontainers. |
| PostgreSQL error `invalid value for parameter "TimeZone": "Asia/Calcutta"` | Newer Postgres images reject legacy zone names. App/tests force UTC; pass `-Duser.timezone=UTC` for other JVM tools. |

---

## Known limitations

- **Single-currency ledger:** no currency column on balances; amounts are paise by convention only.
- **Recipient account is debited:** original data model; a full production ledger debits a source account and credits the recipient.
- **Simulated provider:** a real integration must implement `PaymentProvider` with idempotent submission and authoritative status lookup.
- **Human-resolved manual review:** `MANUAL_REVIEW` keeps funds held until the provider answers or treasury acts — alert on `payout.manual_review`.
- **Detection-only reconciliation:** reports mismatches without auto-mutating money.
- **Static keys & grants:** no rotation, expiry, or self-service management; changes require a restart. Manual-review resolution is single-approver (audited & cross-checked with the provider).
- **Hot-account row-lock serialization:** correct under concurrency, but caps throughput on a single busy account.
- **`PayoutQueue.isInFlight` uses `LPOS`:** `O(queue length)` — very large backlogs would need an indexed structure.
- **UTC log timestamps:** JVM default time zone is forced to UTC for PostgreSQL compatibility.

## Roadmap

- Dual approval for manual-review resolutions and aging alerts
- API key rotation, expiry, and per-key audit logging
- Double-entry ledger with source/destination accounts and multi-currency balances
- Redis Streams consumer groups replacing list-based queue recovery
- DLQ re-drive endpoint with audit trail
- Prometheus registry, dashboards, and alerting on `ledger.reconciliation.mismatches > 0`
- Re-benchmark PostgreSQL ledger throughput and add k6 CI scenarios

---

## Documentation

| Document | Contents |
| --- | --- |
| [`docs/architecture.md`](docs/architecture.md) | Component breakdown, startup sequence, and source mapping |
| [`docs/openapi.yaml`](docs/openapi.yaml) | Complete OpenAPI 3 specification |
| [`docs/PORTFOLIO.md`](docs/PORTFOLIO.md) | Portfolio summary, interview talking points, and locally verified demo log |
| [`loadtest/benchmark.py`](loadtest/benchmark.py) | Reproducible end-to-end Python load-test harness |

## License

Licensed under the [MIT License](LICENSE).
