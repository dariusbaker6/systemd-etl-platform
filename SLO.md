# Service Level Objectives (SLOs) for Solana ETL Platform

These SLOs define the expected behaviour of the platform.  They are operational targets rather than marketing promises, and they guide monitoring and alerting.

| Objective            | Target                                     |
|---------------------|--------------------------------------------|
| Freshness           | New entries in `token_state` and `signals` appear within **120 seconds** of the underlying on‑chain event. |
| Non‑overlap         | At most **one** instance of `tx.service` and `score‑minute.service` is running at any time. |
| Disk headroom       | VPS maintains **>5 GB** free space; prune/retention jobs run automatically when below this threshold. |
| Cost ceiling        | `tx.service` and `score‑minute.service` execute **≤1 440 times per day** and consume **<1 CPU core** on average. |
| Recovery            | Failed jobs retry automatically on the next timer tick; idempotent upserts prevent duplicates or gaps. |

These SLOs should be monitored via timers, logs and simple metrics (e.g. job duration and last update timestamps).  Alerting thresholds can be tuned based on production experience.