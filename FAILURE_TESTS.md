# Failure Injection Tests for Solana ETL Platform

These scenarios validate that the system behaves predictably under adverse conditions.  Each test is based on actual runs against the pipeline.

## 1. Kill `tx` mid‑run and verify idempotency

1. Start a normal ingestion by waiting for `tx.service` to fire via its timer.  Observe via `journalctl -u tx.service` that it begins fetching transactions.
2. While it is running, abruptly stop the service: `sudo systemctl kill tx.service`.
3. Wait for the next scheduled run (`tx.timer` fires after `OnUnitInactiveSec=60s`).  `tx.service` will start again and process the same minute of data.
4. Verify in the database that no duplicate rows exist in `swaps` or `liquidity_events`.  Idempotent upserts keyed by (tx_id, pair_id, minute) prevent duplication.

## 2. Simulate provider rate‑limit and check backoff

1. Replace the provider module in `provider/` with a stub that returns HTTP 429 errors for two minutes (or configure the real provider with a very low rate‑limit).
2. Trigger an ingestion run manually: `sudo systemctl start tx.service`.
3. Observe logs via `journalctl -u tx.service`: the service retries with exponential backoff, logs the failures, and eventually exits gracefully when the rate limit window passes.
4. Once the provider resumes returning data, the next run completes and fills the gap without human intervention.

## 3. Fill disk near threshold to trigger pruning

1. Create large dummy files under `/opt/sol/etl/tmp` (e.g. use `dd if=/dev/zero of=/opt/sol/etl/tmp/filler bs=1M count=6000`) until free space drops below 5 GB.
2. Run `clean_data.py` manually or wait for its timer; it deduplicates and compacts staging files.  Follow with `purge.py` to rotate logs.
3. Check `df -h` before and after; free space should recover above the threshold.  The prune logic deletes expired raw objects and compresses logs.

Each test demonstrates that jobs fail predictably, retry automatically, and never leave the system in an inconsistent state.