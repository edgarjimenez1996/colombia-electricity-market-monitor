# Colombian Electricity Market Monitor

An end-to-end data project that tracks Colombia's wholesale electricity market every day and explains what moves the spot price: rainfall, river inflows, reservoirs, El Niño, thermal dispatch, solar growth and demand.

It combines my electrical-engineering background with analytics engineering: public data in, a tested warehouse, derived indices and a dashboard out, running on a schedule for roughly a dollar a month.

> This repository presents the project's findings, results and functional design. The full implementation lives in a private repository.

## Why it matters now
Colombia is in a very strong El Niño (ONI +2.73, the strongest in the 2000–2026 series). River inflows are about half of normal and the spot price has been above the scarcity price on 74 days so far this year. The monitor makes the chain visible: **rain → inflows → reservoirs → thermal dispatch → price → scarcity risk**.

## What I found

### 1. El Niño announces itself about two months ahead
The ocean index correlates with river inflows at **−0.60 with a two-month lag**, and price peaks follow the dry spell. Since 2000 there have been nine El Niño episodes; the monthly real price peaked at **5.5×** its prior two-year median in 2015–16 and **4.7×** in 2023–24.

![El Niño and real price](assets/01_enso_vs_real_price.png)

### 2. The duck curve reached Colombia
Solar grew from **0.2 % (2019) to 7.9 % (2026)** of generation. Until 2023 midday was a price peak; since 2024 it is a valley, and the evening ramp became the most expensive part of the day.

![Duck curve](assets/02_duck_curve.png)

### 3. Hydro carries the system, thermal covers dry years
Hydro supplies 65–86 % of the energy depending on rainfall. Thermal rises to 29–31 % in El Niño years (2015, 2024) and falls to 12–13 % in wet ones.

![Generation mix](assets/03_generation_mix.png)

### 4. Real prices tell a calmer story than nominal ones
Adjusting for inflation halves the long-run trend: **+3.7 % a year real vs +8.3 % nominal** (2000–2025). In real terms 2024 and 2015 are the most expensive years; 2026 is high but not a record.

![Real price heatmap](assets/05_real_price_heatmap.png)

### 5. A composite index of hydrological stress
I built a daily **Hydro Stress Index** that blends river inflows, reservoir level against its seasonal norm and the lagged El Niño signal. Validated against 16 years of daily prices:

| Stress level | Days | Median price (COP/kWh) | Price vs. its trend |
|---|---|---|---|
| Low | 1,443 | 106 | 0.78× |
| Normal | 2,583 | 153 | 1.06× |
| High | 1,821 | 239 | 1.39× |
| Extreme | 337 | 713 | 2.32× |

![Hydro stress index](assets/04_hydro_stress_index.png)

More detail, caveats included, in [docs/findings.md](docs/findings.md).

## How it works
A scheduled batch pipeline lands raw public data, transforms it with tested SQL, and serves a dashboard. The functional design, reliability patterns and cost are in [docs/architecture.md](docs/architecture.md); the dashboard design is in [docs/dashboard.md](docs/dashboard.md).

```mermaid
flowchart LR
    SRC[Public data providers<br/>market operator · settlement data<br/>climate · macro] --> ING[Scheduled ingestion<br/>serverless batch job]
    ING --> RAW[(Raw zone<br/>immutable responses)]
    RAW --> STG[Staging<br/>typed, deduplicated]
    STG --> MARTS[(Marts<br/>dimensions and facts)]
    MARTS --> AN[Analytics<br/>KPIs and indices]
    MARTS --> BI[Dashboard]
    AN --> BI
    TESTS[Data tests and freshness checks] -.-> STG
    TESTS -.-> MARTS
    TESTS -.-> AN
```

![Dashboard overview](assets/dashboard/01_overview.png)

The seven dashboard pages are shown in [docs/dashboard.md](docs/dashboard.md).

Highlights:
- **Reliable by design:** immutable raw layer, "latest load wins" deduplication, provisional-data flags and a rolling re-settlement window, because the market operator revises recent days.
- **Tested:** 93 data checks on every run (uniqueness, relationships, accepted values, ranges, freshness).
- **Local first:** the same transformations run on a laptop and on a cloud warehouse, which kept experiments free and made results reproducible.
- **Cheap:** about 3 minutes and about 2 GiB scanned per daily run, which is **≈ USD 1 a month at list price and inside the free tier**.

## Data sources (all public)
| Source | What it provides |
|---|---|
| XM (market operator) | Spot and scarcity prices, demand, generation by plant, reservoirs, inflows |
| SiMEM | Settlement versions, contract and market datasets |
| NOAA | Oceanic Niño Index (ONI) |
| Open-Meteo | Rainfall over the main river basins |
| OECD | Colombia's consumer price index, to deflate prices |
| datos.gov.co | Representative exchange rate (TRM) |

## Stack
Python (standard library only for ingestion), SQL, dbt, a cloud data warehouse with a local DuckDB twin for development, object storage, serverless jobs, infrastructure as code, Looker Studio.

## Disclaimer
Analysis of public data for educational and portfolio purposes. It is not investment, trading or energy-procurement advice. Correlations shown are not causal claims.

© 2026 Edgar Jimenez. All rights reserved. The material in this repository may not be reproduced without permission.
