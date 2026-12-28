# Troubleshooting

Common startup, authentication, database, queue, and testing issues for **PaySentinel** (`merchant-payout-orchestrator`).

| Symptom | Cause and fix |
| --- | --- |
| `docker compose up` fails with "port is already allocated" | Another PostgreSQL/Redis uses 5432/6379. Set `POSTGRES_HOST_PORT` / `REDIS_HOST_PORT` (and `DB_URL` / `REDIS_PORT` for host-run apps) in `.env`. |
| Compose: "required variable POSTGRES_PASSWORD is missing" | `.env` is missing or not in the project directory. Copy `.env.example` to `.env` and fill it in. |
| App exits: "Development-only features require APP_ENVIRONMENT=local" | The `dev` profile, seeding, or `loggers` endpoint is on without `APP_ENVIRONMENT=local`. Set it in `.env` (local machines only). |
| App exits: "Unsafe configuration for production" | `APP_ENVIRONMENT=production` combined with a dev or safety-reducing setting; remove that setting. |
| App exits: "API key ... must be at least 32 characters", "placeholder", "set exactly one of api-key or api-key-sha256", or "Every API key must be different" | Fix the keys in `.env`; generate 32+ random characters per the [Quick Start](../README.md#quick-start). |
| App exits: "Legacy Redis ledger data has not been imported" | Pre-V4 Redis balances could not be imported. See [Upgrading](upgrading.md); do not delete Redis data. |
| PostgreSQL "password authentication failed" after editing `.env` | The volume keeps the password it was created with. Restore the original `POSTGRES_PASSWORD`; changing it requires `ALTER USER` inside PostgreSQL, not deleting the volume. |
| Redis `NOAUTH` / "invalid password" | Redis container was started with a different `REDIS_PASSWORD`. Restore the original value, or run `docker compose up -d --force-recreate redis` (volume and data are kept). |
| Flyway: "Validate failed: Migration checksum mismatch" | An already-applied file under `src/main/resources/db/migration` was edited. Restore its original content and add a new `V6__...` migration instead; never edit applied migrations or delete rows from `flyway_schema_history`. |
| `401 Unauthorized` | Missing or wrong `X-API-Key`. Keys load at startup — restart a host-run app or recreate the app container after editing `.env`. |
| `403 Forbidden` (`type` ending `forbidden`) on `/api/v1/payouts/ledger/**` or `/api/v1/payouts/dlq` | Expected with a CLIENT key: these endpoints are ADMIN-only. Use the ADMIN key. In PowerShell, inspect `$_.ErrorDetails.Message`. |
| `403 account-access-denied` | Key is not granted that account (`APP_CLIENT_ACCOUNTS`). Admin keys cannot create payouts unless granted via `APP_ADMIN_ACCOUNTS`. |
| `404` on ledger balance with `type` ending `account-not-found` | The route exists, the account does not — seed it (`dev`) or fund it via treasury. |
| `404 "No static resource ...ledger/seed"` | The seeding route is not registered: `dev` profile is not active. |
| `422 insufficient-balance` | Account has no ledger row yet or too little available balance (held funds are not spendable). |
| `400 Malformed Request` for an amount | Amounts are whole paise; `50.75` is rejected. Send `5075` for ₹50.75. |
| `429 Too Many Requests` | Rate limit hit; wait for `Retry-After` seconds. |
| Tests fail with "Could not find a valid Docker environment" | Start Docker Desktop; integration tests require Testcontainers. |
| PostgreSQL error `invalid value for parameter "TimeZone": "Asia/Calcutta"` from a custom launcher | Recent PostgreSQL images reject that legacy zone name. The app and tests force UTC; pass `-Duser.timezone=UTC` for other JVM tools. |
