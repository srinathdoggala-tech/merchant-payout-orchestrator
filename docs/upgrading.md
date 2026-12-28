# Upgrading from the Redis Ledger (V3 → V4 → V5)

V5 is additive (`MANUAL_REVIEW` status, `ledger_adjustments`, `audit_events`, `CREDIT`/`DEBIT` entry types, and append-only triggers) with no data migration and can be applied after V4 or together with it.

V4 deletes no data, but **old and new versions cannot run side by side**.

## Upgrade steps

1. **Stop every old instance.** They write balances to Redis and rely on the old global idempotency constraint, so a rolling upgrade is unsafe.
2. **Back up PostgreSQL and Redis** (`pg_dump`, plus the Redis AOF/RDB files).
3. **Start the new version.** Flyway applies V4, then `RedisLedgerImporter` runs before the HTTP server and scheduled jobs start. For every legacy account, it:
   - creates the PostgreSQL account with an `OPENING_BALANCE` equal to the Redis balance plus the funds still held for in-flight payouts;
   - adds one `HOLD` entry per such payout;
   - normalizes each payout's `funds_status`. Hold markers decide whether a `RELEASE_PENDING` or abandoned `RESERVING` payout is still owed its refund.

   Imported Redis keys are **renamed** to `ledger-migrated:<accountId>`, never deleted; hold markers remain untouched. The import is idempotent and safe if multiple instances start simultaneously. An account already existing in PostgreSQL is never overwritten — it is reported as a conflict for manual review.
4. **Verify.** `GET /api/v1/payouts/ledger/reconciliation` must return `consistent: true`. Owed refunds complete within one recovery cycle (30 s).

   If legacy data cannot be imported, **the application refuses to start** (`payout.ledger.fail-on-unmigrated-legacy-data=true`). It also refuses if import is disabled while legacy data remains. Each account imports in one transaction, so an interrupted import resumes cleanly on restart.
5. **Archive** the `ledger-migrated:*` and `ledger:hold:*` keys, and optionally set `LEDGER_REDIS_IMPORT_ENABLED=false`.

## Behavioural notes

- Existing payouts are attributed to the reserved client name `legacy`. Payouts are readable by any key granted their account.
- Responses gain `providerReference`.
- All payout calls now require an API key granted the account.
- **Rollback** after new payouts exist requires copying balances back to Redis — prefer restoring the backups.

## Recorded upgrade rehearsals (throwaway containers)

- **V3 → V4 → V5:**
  1. The original version took 400 payouts and was hard-killed.
  2. PostgreSQL and Redis were backed up; the PostgreSQL backup was later restored and checked.
  3. The V4 version imported the account and was hard-killed mid-processing, then backed up again.
  4. A production-flagged start with dev settings was refused before migrating.
  5. V5 migrated, finished every payout, and posted a dual-approved credit.
  - Result: balance equaled `seed + credits − completed payouts`, and reconciliation was consistent.

- **V3 → V4:**
  1. The previous version took 800 payouts and was hard-killed mid-processing, leaving 615 payouts in flight and 61,500 held.
  2. The new version imported the account (`available: 924,600`, `held: 61,500`), finished every payout, and reconciled exactly.
  - Result: final balance equaled the seed minus every completed payout across both versions.
