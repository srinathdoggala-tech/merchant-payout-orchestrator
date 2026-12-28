<p align="center">
  <img src="docs/images/hero-banner.jpg" alt="PaySentinel — Reliable Payout Processing and Ledger Reconciliation" width="100%" />
</p>

<h3 align="center">Reliable Payout Processing &amp; Ledger Reconciliation</h3>

<p align="center">
  <strong>PaySentinel</strong> (<code>merchant-payout-orchestrator</code>) is a Spring Boot payout service that keeps money movement<br />
  correct when messages duplicate, workers crash, and payment providers time out — built on the<br />
  <strong>transactional outbox pattern</strong>, an <strong>append-only PostgreSQL ledger</strong>, and <strong>idempotency at every boundary</strong>.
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
  <a href="#testing--ci">Testing</a> ·
  <a href="#documentation">Docs</a>
</p>

> [!IMPORTANT]
> **Simulated payment provider.** All payments go to a built-in idempotent simulator (`SimulatedPaymentProvider`). No real money moves and no bank or payment network is called.

---

## Why PaySentinel?

In distributed payout systems, bugs rarely appear on the happy path — they hit when Redis restarts, a worker crashes mid-call, a client retries during a timeout, or a gateway pays a request whose response was dropped. PaySentinel pushes correctness into **PostgreSQL transactions and constraints**, not optimistic queue assumptions.

| Failure mode | How PaySentinel handles it | Enforcement |
| --- | --- | --- |
| **Dual-write crash** (DB commits, queue lost) | Payout row, ledger `HOLD`, and outbox event commit in one transaction; a relay publishes asynchronously | Single ACID TX + `outbox_events` (`FOR UPDATE SKIP LOCKED`) |
| **Duplicate request / race** | Per-client idempotency keys; identical replays return the original payout, changed payloads return `409` | `UNIQUE (client_id, idempotency_key)` |
| **Redelivery / zombie worker** | Workers claim payouts with a conditional `UPDATE`, lease duration, and attempt-number fencing token | DB lease + fencing check on outcome write |
| **Double refund / refund after settle** | At most one `HOLD` and one terminal entry (`SETTLE` *or* `RELEASE`) per payout | Partial unique indexes + append-only triggers |
| **Timeout after provider paid** | Retries and lookups reuse `payout-<ID>`. Unknown outcomes go to `MANUAL_REVIEW` with funds **held** | Never auto-refunds on uncertain status |
| **Single-operator balance edits** | Production funding requires two distinct `TREASURY` keys; `ADMIN` inspects but cannot move money | Code + DB dual-control constraint + `audit_events` |

---

## Quick start

**Prerequisites:** Java 21, Docker Desktop (or Docker Engine + Compose v2). Maven is optional (`./mvnw` / `mvnw.cmd` included).

### 1. Clone and configure `.env`

```bash
git clone https://github.com/srinathdoggala-tech/merchant-payout-orchestrator.git
cd merchant-payout-orchestrator
cp .env.example .env        # Windows PowerShell: Copy-Item .env.example .env
```

Replace every placeholder in `.env`:
- `APP_CLIENT_API_KEY` & `APP_ADMIN_API_KEY` — 32+ random characters each (or set `*_API_KEY_SHA256` hex digests instead).
  - macOS/Linux: `openssl rand -hex 32`
  - PowerShell: `$b = New-Object byte[] 32; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); -join ($b | ForEach-Object { $_.ToString('x2') })`
- `APP_CLIENT_ACCOUNTS=user_123` — accounts the client key is authorized to use.
- `APP_ENVIRONMENT=local` — required for dev-only features (`dev` profile, ledger seeding, `loggers` actuator endpoint).

> [!NOTE]
> Upgrading an existing volume from the original `docker-compose.yml`? Keep `POSTGRES_PASSWORD=payment_pass` — PostgreSQL retains the password its volume was created with.

### 2. Start PostgreSQL and Redis

```bash
docker compose up -d
```

Both bind to `127.0.0.1` only. Customize `POSTGRES_HOST_PORT` / `REDIS_HOST_PORT` (and `DB_URL` / `REDIS_PORT`) in `.env` if `5432` or `6379` are busy.

### 3. Start the application

```bash
# macOS / Linux
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev

# Windows PowerShell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"
```

<details>
<summary><strong>Alternative: run everything in Docker containers</strong></summary>

Set `SPRING_PROFILES_ACTIVE=dev` and `APP_ENVIRONMENT=local` in `.env`, then:

```bash
docker compose --profile app up -d --build
```

</details>

### 4. Seed, submit, poll, and reconcile

A fresh database has **no ledger accounts**. All amounts are whole **paise** (`100000` = ₹1,000.00, `5000` = ₹50.00).

**macOS / Linux (`curl` + `jq`):**

```bash
set -a; source .env; set +a
BASE=http://localhost:8080

# 1. Seed ₹1,000.00 (ADMIN only, dev profile)
curl -sf -X POST "$BASE/api/v1/payouts/ledger/seed?accountId=user_123&amount=100000" \
  -H "X-API-Key: $APP_ADMIN_API_KEY" | jq

# 2. Submit a ₹50.00 payout (CLIENT key) -> 202 Accepted: PENDING / HELD
PAYOUT_ID=$(curl -sf -X POST "$BASE/api/v1/payouts" \
  -H "X-API-Key: $APP_CLIENT_API_KEY" -H "Content-Type: application/json" \
  -d '{"recipientId":"user_123","amount":5000,"currency":"INR","idempotencyKey":"demo-payout-0001"}' | jq -r '.id')

# 3. Poll until terminal or manual review
curl -sf "$BASE/api/v1/payouts/$PAYOUT_ID" -H "X-API-Key: $APP_CLIENT_API_KEY" | jq '{id, status, fundsStatus, attempts}'

# 4. Run read-only ledger reconciliation (ADMIN only)
curl -sf "$BASE/api/v1/payouts/ledger/reconciliation" -H "X-API-Key: $APP_ADMIN_API_KEY" | jq
```

**Windows PowerShell:**

```powershell
$cfg = @{}
Get-Content .env | Where-Object { $_ -match '^\s*[A-Za-z_][A-Za-z0-9_]*\s*=' } |
    ForEach-Object { $k, $v = $_ -split '=', 2; $cfg[$k.Trim()] = $v.Trim() }
$admin  = @{ 'X-API-Key' = $cfg['APP_ADMIN_API_KEY'] }
$client = @{ 'X-API-Key' = $cfg['APP_CLIENT_API_KEY'] }
$base   = 'http://localhost:8080'

Invoke-RestMethod -Method Post "$base/api/v1/payouts/ledger/seed?accountId=user_123&amount=100000" -Headers $admin
$payout = Invoke-RestMethod -Method Post "$base/api/v1/payouts" -Headers $client -ContentType 'application/json' `
    -Body '{"recipientId":"user_123","amount":5000,"currency":"INR","idempotencyKey":"demo-payout-0001"}'

$deadline = (Get-Date).AddMinutes(3)
do {
    Start-Sleep -Seconds 2
    $p = Invoke-RestMethod "$base/api/v1/payouts/$($payout.id)" -Headers $client
    "{0}  status={1} funds={2}" -f (Get-Date -Format T), $p.status, $p.fundsStatus
} until ($p.status -in 'COMPLETED', 'FAILED', 'MANUAL_REVIEW' -or (Get-Date) -gt $deadline)

Invoke-RestMethod "$base/api/v1/payouts/ledger/reconciliation" -Headers $admin
```

**Verified demo flow** (recorded in [`docs/PORTFOLIO.md`](docs/PORTFOLIO.md), 2026-10-10, simulated provider):

```text
Seed user_123 (100000 paise)          -> HTTP 200
POST /api/v1/payouts (5000 paise)     -> HTTP 202  status=PENDING   fundsStatus=HELD
Replay (same key, same body)          -> HTTP 202  same payout id, no second hold
Replay (same key, different amount)   -> HTTP 409  urn:paysentinel:errors:idempotency-key-reused
Poll GET /api/v1/payouts/{id}         -> HTTP 200  status=COMPLETED fundsStatus=SETTLED (attempt 1)
Balance & reconciliation (ADMIN)      -> available=95000  held=0  consistent=true  mismatches=0
Fractional amount (50.75)             -> HTTP 400  rejected, no records created
```

### 5. Health check, tests, and safe teardown

**macOS / Linux:**

```bash
curl -sf http://localhost:8080/actuator/health       # {"status":"UP"}
./mvnw clean verify                                  # 146 tests (requires Docker)
docker compose config --quiet && docker compose --profile app config --quiet

# Rebuild only the app container (DB & Redis stay untouched)
docker compose --profile app build app
docker compose --profile app up -d --no-deps --force-recreate app

docker compose --profile app stop                    # stop containers, keep data
docker compose --profile app down                    # remove containers, keep volumes
```

**Windows PowerShell:**

```powershell
Invoke-RestMethod http://localhost:8080/actuator/health
.\mvnw.cmd clean verify
docker compose config --quiet; docker compose --profile app config --quiet

docker compose --profile app build app
docker compose --profile app up -d --no-deps --force-recreate app

docker compose --profile app stop
docker compose --profile app down
```

> [!CAUTION]
> **Never pass `-v`** (`docker compose down -v`). It deletes the PostgreSQL and Redis volumes and wipes every local payout, balance, ledger entry, and queued message. Back up with `pg_dump` first if you need a clean slate.

---

## Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture.svg" />
    <source media="(prefers-color-scheme: light)" srcset="docs/images/architecture-light.svg" />
    <img src="docs/images/architecture-light.svg" alt="PaySentinel System Architecture" width="100%" />
  </picture>
</p>

Startup enforces safety checks before migrations or traffic: `ProductionSafetyCheck` → Flyway `V1–V5` → `RedisLedgerImporter` → HTTP server & schedulers.

See [`docs/architecture.md`](docs/architecture.md) for the full package/component breakdown and Mermaid source.

---

## Payout lifecycle

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/payout-lifecycle.svg" />
    <source media="(prefers-color-scheme: light)" srcset="docs/images/payout-lifecycle-light.svg" />
    <img src="docs/images/payout-lifecycle-light.svg" alt="PaySentinel Payout Lifecycle and Ledger State Machine" width="100%" />
  </picture>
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

  C->>S: POST /api/v1/payouts (account granted to key)
  S->>D: TX: INSERT payout, lock account, HOLD entry, INSERT outbox event
  S-->>C: 202 Accepted (PENDING)
  R->>D: SELECT PENDING events FOR UPDATE SKIP LOCKED
  R->>Q: RPUSH payload, then mark event RELAYED
  W->>Q: LMOVE queue to processing
  W->>D: claim: PENDING to PROCESSING (+lease, attempts+1)
  W->>P: submit(idempotencyKey = payout-ID), retried with backoff, no DB TX open
  W->>D: TX: COMPLETED + SETTLE, or FAILED + RELEASE (fenced by attempt)
  W->>Q: ack (LREM) or dead-letter
```

`fundsStatus` is `HELD`, `SETTLED`, `RELEASED`, or `NONE` (`RELEASE_PENDING` exists only for owed refunds from imported legacy payouts). `CANCELLED` and `RESERVING` are legacy-only statuses no longer produced.

---

## Ledger

Balances live in PostgreSQL (`ledger_accounts` + append-only `ledger_entries` + append-only `audit_events`):

| Operation | `available` | `held` | When |
| --- | :---: | :---: | --- |
| `HOLD` | −amount | +amount | Payout accepted (same TX as payout + outbox rows) |
| `SETTLE` | 0 | −amount | Payout completed (same TX as status change) |
| `RELEASE` | +amount | −amount | Payout failed (same TX as status change) |
| `CREDIT` / `DEBIT` | ±amount | 0 | Dual-approved treasury adjustment (debits never touch held funds) |
| `ADJUSTMENT` | ±delta | 0 | Dev seeding |
| `OPENING_BALANCE` | +balance | 0 | Legacy Redis ledger import |

- `CHECK (available_balance >= 0)` and `CHECK (held_balance >= 0)` block overdrafts at the DB layer.
- Partial unique indexes guarantee **1 `HOLD`** and **1 terminal entry (`SETTLE` *or* `RELEASE`)** per payout.
- Database triggers block `UPDATE` and `DELETE` on `ledger_entries` and `audit_events`.
- Consistent lock order (**payout row → account row**) prevents deadlocks.
- **Reconciliation** (every 5 min and via `GET /api/v1/payouts/ledger/reconciliation`) verifies balances vs. journal sums, held balances vs. open holds, and payout `fundsStatus` vs. entries — exporting `ledger.reconciliation.mismatches`.

**Uncertain outcomes & manual review:** when provider status cannot be confirmed after retries, payouts enter `MANUAL_REVIEW` with funds **held** (never auto-refunded). Recovery re-polls every 30 s; `TREASURY` operators can resolve via `POST /api/v1/treasury/payout-reviews/{id}/resolution` with an evidence note (contradicting a definitive provider answer returns `409`).

**Dual-control treasury:** `TREASURY` key #1 requests `CREDIT`/`DEBIT`; a **different** `TREASURY` key approves or rejects (self-approval returns `403`, enforced in code and DB). `ADMIN` inspects but cannot move money.

---

## API

All routes except `/actuator/health` and `/actuator/info` require `X-API-Key`. Full schema: [`docs/openapi.yaml`](docs/openapi.yaml).

| Method | Path | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/v1/payouts` | `CLIENT` / `ADMIN` (account granted) | Initiate a payout (`202 Accepted`) |
| `GET` | `/api/v1/payouts/{id}` | `CLIENT` / `ADMIN` (account granted) | Fetch payout (`404` for ungranted accounts) |
| `POST` | `/api/v1/payouts/ledger/seed?accountId=&amount=` | `ADMIN` (`dev` only) | Set an account's available balance |
| `GET` | `/api/v1/payouts/ledger/balance/{accountId}` | `ADMIN` | Available balance |
| `GET` | `/api/v1/payouts/ledger/accounts/{accountId}` | `ADMIN` | Balances + last 50 ledger entries |
| `GET` | `/api/v1/payouts/ledger/reconciliation` | `ADMIN` | Read-only ledger consistency report |
| `GET` | `/api/v1/payouts/dlq` | `ADMIN` | Dead-lettered messages |
| `GET` | `/api/v1/payouts/ledger/audit/{type}/{id}` | `ADMIN` | Audit trail (`ACCOUNT`, `ADJUSTMENT`, `PAYOUT`) |
| `POST` | `/api/v1/treasury/adjustments` | `TREASURY` (account granted) | Request credit/debit (`201`, or `200` on replay) |
| `GET` | `/api/v1/treasury/adjustments/{id}` | `TREASURY` | Adjustment status |
| `POST` | `/api/v1/treasury/adjustments/{id}/approve` · `/reject` | Different `TREASURY` key | Post or reject (`{"note": "..."}`) |
| `GET` | `/api/v1/treasury/payout-reviews` | `TREASURY` | Payouts in `MANUAL_REVIEW` on granted accounts |
| `POST` | `/api/v1/treasury/payout-reviews/{id}/resolution` | `TREASURY` | Resolve with `COMPLETED` + `providerReference`, or `FAILED` |
| `GET` | `/actuator/health`, `/actuator/info` | Public | Health (details for `ADMIN`), app metadata |
| `GET` | `/actuator/metrics/**` | `ADMIN` | Micrometer metrics |

**Amounts & validation:** Whole **minor units** (paise for INR: `5000` = ₹50.00). Fractional values (`50.75`, `5000.0`, `5e3`) are rejected with `400`. Max single amount: `1,000,000,000,000` paise. Errors follow RFC 7807 using `urn:paysentinel:errors:<slug>` (`about:blank` for framework errors).

```json
// POST /api/v1/payouts -> 202 Accepted
{ "recipientId": "user_123", "amount": 5000, "currency": "INR", "idempotencyKey": "payout-req-001" }
```

| Status | Meaning |
| --- | --- |
| `400` | Validation error, malformed JSON/UUID, fractional amount, unsupported currency |
| `401` / `403` | Missing/invalid key (`401`); role denied, ungranted account, or self-approval (`403`) |
| `404` / `405` | Unknown route/account or ungranted payout (`404`, no leak); unsupported method (`405`) |
| `409` / `422` | `idempotency-key-reused` / `state-conflict` (`409`); insufficient balance / unknown recipient (`422`) |
| `429` / `503` / `500` | Rate limited with `Retry-After` (`429`); limiter unavailable when fail-closed (`503`); internal error (`500`) |

> [!TIP]
> Calling `/api/v1/payouts/ledger/**` or `/dlq` with a `CLIENT` key returns `403 Forbidden` by design. In PowerShell, read the JSON body via `$_.ErrorDetails.Message`.

---

## Security

- **Auth & isolation:** constant-time SHA-256 `X-API-Key` verification (plaintext or digest config), stateless (no sessions/CSRF), explicit per-account grants (`403` on cross-account create, `404` on cross-account read).
- **Separation of duties:** `ADMIN` reads/operates; `TREASURY` moves money under dual control; every manual money action is recorded in `audit_events`.
- **Fail-safe startup:** dev-only features require explicit `APP_ENVIRONMENT=local`; `APP_ENVIRONMENT=production` refuses dev flags, single-approval funding, disabled rate limiting, and disabled legacy-data guards before migrations run.
- **Supply chain & hardening:** SHA-pinned CI actions (`persist-credentials: false`), digest-pinned Docker/Compose images, non-root `uid 10001` read-only container with `cap_drop: ALL`, password-protected AOF-fsync Redis with dangerous commands disabled, and `127.0.0.1`-only port bindings.

Full rate-limit, reverse-proxy, and container details live in [`docs/operations.md`](docs/operations.md#security-hardening-notes).

---

## Testing & CI

- **146 automated tests** across 21 test classes (`./mvnw verify` / `.\mvnw.cmd verify`) running against real PostgreSQL 16 and Redis 7 via **Testcontainers** — covering concurrency, crashes, retries, duplicate delivery, idempotency, authorization, dual control, tamper detection, legacy migration, and graceful shutdown mid-relay.
- **GitHub Actions CI** ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs `./mvnw -B -ntp verify` and builds the Docker image on every push to `main` and pull request with zero repository secrets.
- **Full test class matrix:** [`docs/operations.md`](docs/operations.md#full-test-class-matrix-21-classes--146-tests).

---

## Technology stack & migrations

**Stack:** Java 21 · Spring Boot 3.5.14 · PostgreSQL 16 · Redis 7 (Lua scripts, AOF fsync) · Flyway (`V1–V5`) · ShedLock 5.13.0 · Spring Retry · Micrometer · Testcontainers · Docker Compose · GitHub Actions.

**Flyway schema (`src/main/resources/db/migration`, `ddl-auto=validate`):** `V1` `payouts` → `V2` `outbox_events` → `V3` `TIMESTAMPTZ`, `funds_status`, leases & checks → `V4` `ledger_accounts`, `ledger_entries`, per-client idempotency & unique hold/terminal indexes → `V5` `MANUAL_REVIEW`, dual-control `ledger_adjustments`, `audit_events`, append-only triggers.

---

## Known limitations & roadmap

**Current limitations:** single-currency ledger (paise by convention) · recipient account debited instead of source→recipient double-entry · simulated provider · human-resolved `MANUAL_REVIEW` · detection-only reconciliation · static API keys/grants · hot accounts serialize on row lock · `LPOS` is `O(queue length)` · published benchmark predates V4 (PostgreSQL ledger).

**Roadmap:** dual approval for manual-review resolutions · API key rotation & expiry · double-entry multi-currency ledger · Redis Streams consumer groups · audited DLQ re-drive endpoint · Prometheus dashboards & alerts · PostgreSQL ledger re-benchmark & k6 CI scenarios.

---

## Documentation

| Guide | Contents |
| --- | --- |
| [`docs/architecture.md`](docs/architecture.md) | Component diagram, startup sequence, and source map |
| [`docs/openapi.yaml`](docs/openapi.yaml) | Complete OpenAPI 3 specification |
| [`docs/operations.md`](docs/operations.md) | Full env/YAML config, Redis keys, queue recovery/DLQ tables, security hardening, 21-class test matrix, and pre-V4 benchmark |
| [`docs/upgrading.md`](docs/upgrading.md) | Upgrading from the legacy Redis ledger (V3 → V4 → V5) and recorded rehearsals |
| [`docs/troubleshooting.md`](docs/troubleshooting.md) | Common startup, auth, DB, Flyway, and Testcontainers fixes |
| [`docs/PORTFOLIO.md`](docs/PORTFOLIO.md) | Portfolio summary, interview talking points, and locally verified demo log |
| [`loadtest/benchmark.py`](loadtest/benchmark.py) | Reproducible end-to-end Python load-test harness |

## License

Licensed under the [MIT License](LICENSE).
