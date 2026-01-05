# Postmortem – October 12 2025: Stalled Scoring Pipeline

On October 12 2025 a malformed payload from the on‑chain provider caused the scoring job to crash repeatedly.  This document records what happened, why it happened, and how we prevented it from recurring.

## Timeline

- **12:57 UTC** – The external provider returned a malformed JSON record for a high‑volume token pair.
- **12:58 UTC** – `tx.py` wrote an incomplete `features` row containing the bad payload.  When `score_minute.py` read this row, it threw a `json.JSONDecodeError` and exited.
- **12:59 UTC** – `score‑minute.timer` restarted the job on schedule; it failed again for the same reason.  No new `token_state` or `signals` rows were written.
- **13:05 UTC** – A freshness alert triggered because signals were older than 120 seconds.  An operator investigated.
- **13:10 UTC** – The malformed record was identified; the operator truncated the bad row and restarted both jobs.
- **13:12 UTC** – Jobs resumed normal operation; missed signals were backfilled automatically.

## Impact

For eight minutes no new scores or signals were emitted.  Downstream consumers (hedge fund feed and retail live view) did not receive trend or liquidity alerts, although raw events continued to be ingested.

## Root Cause

A single malformed JSON payload contained a string where a numeric field was expected.  The scorer attempted to cast the field directly and crashed instead of skipping the row.

## Remediation

- Added defensive parsing around JSON payloads in `score_minute.py`; invalid fields now default to `None` and the rest of the record is still scored.
- Added schema validation for `features` rows; invalid payloads are quarantined and logged for review.
- Wrote a unit test to cover malformed provider responses.
- Added a health check to verify that `token_state.updated_at` freshness remains under 120 seconds and to alert if not.

## Lessons Learned

- Even idempotent and retryable jobs can get stuck on unanticipated input; validate assumptions about external data.
- Monitoring freshness of downstream tables catches silent failures quickly.
- Always quarantine bad payloads instead of dropping them silently; they are valuable for debugging provider behaviour.

## Action Items

1. Instrument provider calls with structured logging to identify anomalous payloads proactively.
2. Automate a replay process for quarantined features once the scoring code is patched.
3. Review error handling across all ingestion points to ensure similar failures fail fast and are observable.