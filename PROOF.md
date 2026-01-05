# Solana ETL and Signals Platform on a Single VPS

This VPS hosts a self‑contained platform that ingests on‑chain events, computes windowed features, scores tokens and emits real‑time signals.  It runs unattended, at low cost, and can be rebuilt quickly on fresh hardware.

**What it does** – Converts noisy Solana blockchain activity and social feeds into three data surfaces: (1) a firehose of atomic events (swaps, liquidity events, listings, socials), (2) minute‑level feature aggregates, and (3) real‑time token state and signals.

**Scheduling & execution** – All jobs are defined as oneshot systemd services triggered by timers.  `tx.service` runs `tx.py` each minute to fetch and normalize transaction data; `score‑minute.service` runs `score_minute.py` each minute to compute scores; `dex.service` refreshes DEX metadata; housekeeping and retention jobs run periodically.  Long‑lived streams such as `ws.py` run as independent services.  Timers enforce non‑overlapping execution via `OnUnitInactiveSec`; disabling a timer pauses a job without uninstalling it.

**Data surfaces** – The platform writes hot, structured data to Supabase Postgres, optionally using Timescale for hypertables.  Raw websocket frames and backfill artifacts are stored in an S3‑compatible bucket.  Consumers can query events, features and signals via Supabase/PostgREST or read S3 artifacts for replay.

**Reliability & cost controls** – Jobs upsert idempotently, with bounded retries and explicit retention policies (via `clean_data.py` and `purge.py`).  Timers prevent overlapping runs, and streaming capture is decoupled from batch.  Dead tokens and old artifacts are pruned quickly to keep compute and storage costs low.  Service definitions restrict privileges and run under dedicated working directories.

**Verification** – Within five minutes you can verify that the system is alive: `systemctl list‑timers | grep sol` shows active timers; `journalctl ‑u tx.service ‑n 50` shows clean runs; querying `token_state` or `signals` tables in Supabase yields fresh rows; and the S3 bucket contains recent raw websocket files.  The `evidence/` folder in this repo includes sample outputs and logs.

**Repository layout** – Systemd unit files live in `infra/systemd/`; pipelines live in `pipelines/`; SQL schema and retention scripts live in `sql/`; runbooks and operational docs live in `ops/`.  A redacted `.env.example` and fake provider are included for safe cloning.  The `deploy/` directory contains scripts to bootstrap, install dependencies, enable services and verify a new VPS.

This snapshot is designed as a product handoff: clone it, set environment variables, run the deploy scripts and enable the timers.  No secrets or proprietary endpoints are included.