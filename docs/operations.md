# Operations, Queue Recovery & Configuration

Operational reference for **PaySentinel** (in `merchant-payout-orchestrator`): full environment and application configuration, Redis key layout, queue recovery and dead-letter rules, the full test matrix, and benchmark details.

---

## Configuration

### Environment variables

See [`.env.example`](../.env.example) for the annotated template.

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

### Multiple API clients

Environment variables configure one client. For multiple clients, put the full list in an external YAML file and point `SPRING_CONFIG_ADDITIONAL_LOCATION` at it (Spring replaces lists instead of merging; mount a volume if running in Docker):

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

### Application properties (`src/main/resources/application.yaml`, prefix `payout.`)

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

### Outcome after `gateway.max-attempts` retries

Every retry uses the same idempotency key (`payout-<payoutId>`). After the last timeout, the worker performs a status lookup:

| Provider outcome | Payout | Funds | Queue message |
| --- | --- | --- | --- |
| Completed (direct or lookup) | `COMPLETED` | settled | acknowledged |
| Declined (direct or lookup) | `FAILED` (`DECLINED`) | released | acknowledged |
| Timed out & never executed (not found) | `FAILED` (`RETRIES_EXHAUSTED`) | released | dead-lettered |
| Unknown, delivery attempts remaining | unchanged | held | not acknowledged; redelivered after lease & visibility timeout |
| Unknown on last delivery attempt | `MANUAL_REVIEW` (`PROVIDER_OUTCOME_UNKNOWN`) | held | acknowledged |

### Outcome when `max-delivery-attempts` is already spent

| Provider reports | Payout | Funds | Queue message |
| --- | --- | --- | --- |
| Completed | `COMPLETED` | settled | acknowledged |
| Declined | `FAILED` (`DECLINED`) | released | dead-lettered |
| Never executed (not found) | `FAILED` (`MAX_DELIVERY_ATTEMPTS`) | released | dead-lettered |
| Still in flight or unreachable | `MANUAL_REVIEW` (`PROVIDER_OUTCOME_UNKNOWN`) | held | acknowledged |

Malformed messages or unknown payout IDs go straight to the DLQ. Duplicate messages for final or actively leased payouts are acknowledged safely (and finish interrupted dead-lettering if needed; DLQ entries are deduplicated by payout ID).

---

## Security hardening notes

- **Authentication:** `X-API-Key` compared as SHA-256 digests in constant time; keys may be stored purely as digests. Stateless (no sessions, no cookies, CSRF disabled).
- **Supply chain:** CI actions are SHA-pinned; Dockerfile base images and Compose PostgreSQL/Redis images are digest-pinned; Dependabot updates Maven, Actions, Dockerfile, and Compose. Testcontainers test images are not pinned. CI checks out with `persist-credentials: false`.
- **Rate limiting:** distributed Redis token buckets per key (create/read/admin) and per IP (invalid keys). Fails open by default; set `payout.rate-limit.fail-open=false` to fail closed (`503`).
- **Actuator & errors:** only `health`, `info`, and `metrics` are exposed (`loggers` only in `dev`). Health details require `ADMIN`. Errors never leak stack traces or internal details; logs never print API keys or queue payloads.
- **Containers:** non-root `uid 10001`, read-only root filesystem, `cap_drop: ALL`, `no-new-privileges:true`. Redis writes its password to a `077` config file (never in argv), fsyncs every write (`appendfsync always`), uses `noeviction`, and disables `FLUSHALL`, `FLUSHDB`, `DEBUG`, and `KEYS`. All ports bind to `127.0.0.1`.
- **Behind a reverse proxy:** set `server.forward-headers-strategy=native` only when the proxy is trusted and overwrites `X-Forwarded-For`. Terminate TLS in front of the service.

---

## Full test class matrix (21 classes · 146 tests)

Run `./mvnw verify` (or `mvnw.cmd verify` on Windows) with Docker running. Pass `-Dpayout.shutdown-test.runs=N` to repeat `SchedulerShutdownIntegrationTest` `N` times (default `3`).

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

---

## Benchmarks

[`loadtest/benchmark.py`](../loadtest/benchmark.py) (standard-library Python 3.9+) seeds a granted account, submits `N` payouts across `C` concurrent clients (retrying `429` after `Retry-After`), polls until terminal, and verifies `final_balance == seed - sum(completed)`.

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
