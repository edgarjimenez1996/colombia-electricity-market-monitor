# Architecture (functional view)

A small, serverless batch pipeline: land raw public data, transform it with tested SQL, derive indicators and serve a dashboard. This page describes the functional design and the decisions behind it, not the deployment.

```mermaid
flowchart LR
    SCH[Scheduler] --> JOB[Batch job]
    JOB --> ING[1 · Ingest]
    ING --> RAW[(Raw zone)]
    RAW --> STG[2 · Staging]
    STG --> MARTS[(3 · Marts)]
    MARTS --> AN[4 · Analytics]
    MARTS --> BI[Dashboard]
    AN --> BI
```

## Layers
| Layer | Purpose | Shape |
|---|---|---|
| Raw | Immutable copy of every API response, never edited | Files, partitioned by source, dataset and time window |
| Staging | Typed, deduplicated, normalized views over raw | One view per dataset |
| Marts | Conformed dimensions and facts at a stable grain | Date, plants, reservoirs and rivers dimensions; daily and hourly facts; seasonal bands; CPI; ENSO |
| Analytics | Derived KPIs and indices | Yearly KPIs, intraday profile, stress index, episodes, drought streaks |
| Dashboard layer | Thin views that the BI tool reads, never the base tables | One view per chart family |

## Refresh cadence
| Process | Frequency | Why |
|---|---|---|
| Incremental load (last 7 days of every dataset, plus reference snapshots) | Daily, morning | The operator publishes the previous day in the morning and corrects recent days, so a rolling window picks up late data |
| Re-settlement window (last 120 days) | Weekly | Settlement versions keep changing for months after the fact |
| Monthly series (climate index, CPI) | Checked daily | They publish once a month; polling is nearly free and avoids another schedule |
| Transformations and tests | Right after ingestion, same job | One job, one failure signal |
| Dashboard cache | 12 hours | The data changes once a day |

## Reliability patterns
- **Immutable raw.** Every response is kept with its load timestamp. Any model can be rebuilt and any revision audited.
- **Latest load wins.** Staging keeps the most recent value per period and entity, so re-downloads simply supersede older ones.
- **Provisional data is flagged.** Recent days carry an `is_provisional` flag that the dashboard shows instead of hiding.
- **Idempotent writes.** Re-running a window never duplicates data.
- **Incremental facts.** The largest table (about 18 million hourly plant rows) is rebuilt only for a lookback window, which cut that step from about 25 s to under 2 s locally.
- **Alerts on outcomes.** A failed run after its retry is the alert, not every transient error.

## Data quality
93 checks run on every build: uniqueness of keys, relationships between facts and dimensions, accepted values, numeric ranges, freshness and row-count guards. Known data oddities (duplicated listings, out-of-range early readings, mixed-case labels) are handled in staging and documented.

## Calendar logic in SQL
The Colombian holiday calendar (fixed dates, dates moved to Monday, and Easter-based dates) is computed in SQL, which lets demand and price be compared by day type. The 2026 result matches the official calendar.

## Local first
The same transformations run on a laptop against a local analytical database and on a cloud warehouse. Development and experiments were therefore free and fast, and results were verified to match across both engines (same row counts on every table).

## Runtime and cost
Measured on a short-lived deployment of the complete pipeline:

| Item | Result |
|---|---|
| One daily run | About 3 minutes (about 1 minute of start-up, 45 s ingestion, 65 s transformations) |
| Data scanned per run | About 2 GiB |
| Monthly usage | About 60–70 GiB scanned, about 8,500 vCPU-seconds, under 1 GB stored |
| Cost | About USD 1 a month at list price, inside the free tier |

Cost controls: partitioned and clustered large tables, incremental models, a hard cap on bytes billed per query, a small dashboard layer with a 12-hour cache, and no always-on resources.
