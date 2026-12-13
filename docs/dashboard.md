# Dashboard design

Seven pages, built as a prototype in Looker Studio on top of a thin view layer.

| Page | Question it answers |
|---|---|
| Overview | Where are prices, reservoirs and inflows today, and how fresh is the data? |
| Prices | Nominal against real, in dollars, by day type, and a year-by-month heatmap |
| Hydrology | Reservoir level against its seasonal band, the stress index with thresholds, drought streaks |
| Generation | Technology mix, yearly generation and share in the selected period |
| Intraday price | How the shape of the day changed between 2019 and 2026 (duck curve) |
| ENSO and scarcity | El Niño index above, real price below, and the table of episodes |
| Yearly KPIs | Price, volatility, scarcity days, demand and intraday ratios by year |

## Design principles
- **One identity.** Navy and amber, one font, the same header and grid on every page, fixed margins and gutters.
- **Colors keep their meaning.** Each series and each technology has one color across all pages; status colors (low, normal, high, extreme) are reserved for stress levels only.
- **Accessible palette.** The technology palette was checked under normal vision and the three common color-blindness types, with a minimum perceptual distance (ΔE) of 18 between any pair.
- **No dual axes.** When two units are shown, they go in two charts stacked on the same time axis.
- **Honest data.** Provisional days are labeled, and charts that should show the full history do not depend on the date control.
- **Cheap to open.** Charts read a thin view layer, and a full report load scans about 100 MB, cached for 12 hours.
- **Built to grow.** A new chart starts as a new view and a spec entry; the layout system keeps additions aligned.

## Screenshots
The real prototype dashboard, in view mode. The date control shows a rolling 12-month window; tables and the year-by-month and yearly views always show the full history.

**Overview**
![Overview](../assets/dashboard/01_overview.png)

**Prices**
![Prices](../assets/dashboard/02_prices.png)

**Hydrology**
![Hydrology](../assets/dashboard/03_hydrology.png)

**Generation**
![Generation](../assets/dashboard/04_generation.png)

**Intraday price**
![Intraday price](../assets/dashboard/05_intraday_price.png)

**ENSO and scarcity**
![ENSO and scarcity](../assets/dashboard/06_enso_scarcity.png)

**Yearly KPIs**
![Yearly KPIs](../assets/dashboard/07_yearly_kpis.png)
