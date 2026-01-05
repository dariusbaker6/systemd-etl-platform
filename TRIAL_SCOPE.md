# Trial Scope for Platform Teams (1 Week, Async Only)

This trial is designed to demonstrate my ability to improve and harden an existing platform asynchronously.  All communication is via issue trackers and pull requests; no meetings or calls are required.

## Objectives (choose one or propose your own)

1. **Harden Timers and Services** – Add explicit timeouts and success/failure metrics to the systemd units, centralise logging, and ensure that failures are detectable via automated health checks.
2. **Implement Backfill Guardrails** – Detect missed ingestion windows and automatically replay them using the raw S3 websocket archive.  Include tests that simulate gaps and verify that data consistency is restored.
3. **Improve Retention Logic** – Enhance `clean_data.py` and `purge.py` to adjust pruning thresholds dynamically based on disk usage.  Add unit tests for pruning edge cases and document the policies.
4. **Add Observability Hooks** – Integrate a lightweight metrics exporter (e.g. Prometheus client) into ETL jobs.  Expose counters for runs, failures and latencies, and create a sample dashboard.

## Deliverables

- A pull request containing code changes, unit tests and updated systemd unit files.
- Updated documentation and runbooks reflecting the new behaviour.
- Evidence of the changes in action: logs, metrics or screenshot of the dashboard.
- A short written summary describing the work done, any trade‑offs made, and suggested next steps.

This scope can be adjusted to fit your stack.  The goal is to produce a meaningful improvement that reflects real platform engineering work and demonstrates autonomous execution.