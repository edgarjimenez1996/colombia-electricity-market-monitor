# Findings

Analysis of public data from 2000 to December 2026. Prices are nominal COP unless marked *real*. Real prices are deflated with Colombia's consumer price index (DANE series via the OECD) to pesos of the latest published month. The CPI series was checked against DANE's official December-on-December inflation for five years (6.77 % in 2015, 1.61 % in 2020, 13.12 % in 2022, 9.28 % in 2023, 5.20 % in 2024), all exact matches.

## 1. Solar is reshaping the daily price curve
Price between 10:00 and 14:00 relative to the daily mean, and in the evening ramp (19–21 h):

| Period | Midday ratio | Evening ratio |
|---|---|---|
| 2015–2022 | 1.04–1.09 | 1.10–1.16 |
| 2024 | 0.98 | 1.20 |
| 2025 | 0.87 | 1.67 |
| 2026 | 0.84 | 1.42 |

- Until 2023 midday was a price peak. Since 2024 it is a valley.
- The evening ramp, when solar output drops, became the most expensive part of the day: in 2025, 8 p.m. averaged 2.08× the daily mean.
- Hours priced above three times the 30-day median rose to 215 in 2025 and 283 in 2026, mostly in the evening.
- Solar's share of annual generation, from plant-level data:

| Year | 2019 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|
| Solar share | 0.2 % | 1.5 % | 4.0 % | 5.3 % | 7.9 % |

- Thermal generation is the El Niño backstop: 31 % in 2015 and 29 % in 2024 (El Niño) against 12 % in 2017 and 13 % in 2025 (wet years). Hydro ranges from 65 % to 86 %.

## 2. El Niño announces itself about two months ahead
- The Oceanic Niño Index correlates with river inflows at −0.54 in the same month and **−0.60 with a two-month lag**; it is still −0.45 at six months.
- Inflows correlate with the detrended price at −0.51 in the same month, and the effect fades after about three months.
- The index is therefore a useful leading signal for price work.

## 3. El Niño episodes and the price response
- Since 2000 there have been nine episodes with the index at or above 0.5 for five months or more.
- The monthly real price peak, against the prior 24-month median:

| Episode | Peak ONI | Peak real price (COP/kWh) | Multiple |
|---|---|---|---|
| 2014–16 | +2.59 | 2,052 | 5.5× |
| 2023–24 | +1.99 | 1,203 | 4.7× |
| 2026 (so far) | +2.73 | 949 | 3.3× |

- The 2026 episode has the strongest index in the series, but reservoirs entered it much fuller than in 2015 or 2023, which has damped the price response so far.

## 4. The current drought is one of the three longest since 2000
Runs of 30+ days with inflows below 80 % of the historical mean:

| Period | Length | Average inflows | Reservoir minimum |
|---|---|---|---|
| Dec 2015 – Feb 2016 | 74 days | ~50 % | 46.6 % |
| Feb – Apr 2024 | 74 days | ~49 % | 28.6 % |
| Sep – Dec 2026 | 68 days | 53 % | 73.5 % |

The difference from the past is the starting buffer: reservoirs entered this drought far fuller.

## 5. Hydro Stress Index
A daily composite that blends three standardized signals with equal weight:
- river inflows over the last 30 days against the historical mean;
- reservoir level against its seasonal norm for that day of the year;
- the El Niño index, lagged.

Higher means more stress. Validation over 2010–2026, daily:

| Stress level | Days | Median price (COP/kWh) | Price vs. its trend |
|---|---|---|---|
| Low | 1,443 | 106 | 0.78× |
| Normal | 2,583 | 153 | 1.06× |
| High | 1,821 | 239 | 1.39× |
| Extreme | 337 | 713 | 2.32× |

- The index correlates 0.51 with the detrended log price on the same day and 0.50 with the following 30 days. Inflows carry the most signal of the three components.
- It stands at 1.75 ("extreme") in early December 2026. Earlier peaks were 2.19 (February 2016), 2.00 (March 2024) and 1.49 (February 2010).

## 6. Other indicators
- **Demand** grew about 2.7 % a year from 2000 to 2025 (40.7 to 83.3 TWh). The only dip was 2020, with COVID. Sundays run about 10 % below the weekly mean in both demand and price.
- **Scarcity:** days with the average spot price above the scarcity price were 108 in 2015, 103 in 2016, 37 in 2020, 77 in 2023, 102 in 2024 and 74 in 2026. Every year in between had zero.
- **Settlement revisions:** final against provisional monthly prices differ by 0.3 % on average and 1.2 % at most over the months observed, so provisional prices are reliable enough to show.
- **Rainfall against inflows:** seven-day basin rainfall correlates with inflows at 0.50 on the same day and decays slowly (0.29 after 30 days).

## 7. Real prices
- Deflating halves the long-run trend: **+8.3 % a year nominal against +3.7 % real** (2000–2025).
- Average spot price, nominal and real (pesos of the latest CPI month):

| Year | Nominal | Real |
|---|---|---|
| 2000 | 45 | 170 |
| 2010 | 129 | 286 |
| 2015 | 378 | 706 |
| 2023 | 558 | 669 |
| 2024 | 676 | 763 |
| 2025 | 240 | 259 |
| 2026 | 510 | 515 |

- In real terms 2024 and 2015 are the two most expensive years. 2026 is high but not a record.

## Caveats
- These are correlations, not causal effects. Price also depends on gas prices, regulation, plant outages and contract coverage, which are not in the data.
- The Hydro Stress Index has in-sample bias: its seasonal norm uses all completed years and the lag was chosen on the same data. A forecast-grade version must use only the information available at each date.
- Weights are equal and scales are round numbers, chosen for readability and not optimized.
- The most recent days are provisional and may change when the operator settles them.
