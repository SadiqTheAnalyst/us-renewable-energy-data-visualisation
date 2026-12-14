# U.S. Renewable Energy: Data Visualisation (Google Sheets)

## Overview
Data visualisation project using a U.S. renewable energy dataset (50 states, 2015–2024, five energy types: Biomass, Geothermal, Hydroelectric, Solar, Wind). Each chart answers one business question, using the chart type best suited to it.

## Dataset
- 2,500 records: State, Year, Renewable Energy Type, Installed Capacity (MW), Annual Generation (GWh), Investment ($ million), Number of Projects, % Contribution to Total Energy Supply
- Data quality: one blank in Number of Projects (Alabama, 2016, Solar); no duplicates

## 1. Comparison: Top 5 states by Biomass capacity, 2024 (bar chart)
**Method:** Filtered to Biomass and 2024, sorted by Installed Capacity (descending), charted the top 5.

| Rank | State | Installed Capacity (MW) |
|---|---|---|
| 1 | Maryland | 467.6 |
| 2 | West Virginia | 443.5 |
| 3 | Pennsylvania | 442.9 |
| 4 | Indiana | 438.0 |
| 5 | California | 428.9 |

**Insight:** Maryland leads by 38.7 MW (about 9%) over 5th place. The gap among the top 5 is small, and South Dakota (428.3 MW) is only 0.6 MW behind 5th place.

## 2. Composition: California capacity mix, 2020–2024 (100% stacked area chart)
**Method:** Filtered to California and 2020–2024, built a pivot table (Year × Energy Type, SUM of Installed Capacity, shown as % of row), charted as a 100% stacked area chart.

| Technology | 2020 | 2024 | Change (points) |
|---|---|---|---|
| Biomass | 22.26% | 20.48% | -1.78 |
| Geothermal | 22.73% | 21.58% | -1.16 |
| Hydroelectric | 18.45% | 20.76% | +2.31 |
| Solar | 18.90% | 17.36% | -1.54 |
| Wind | 17.66% | 19.82% | +2.16 |

**Insight:** The mix is balanced (every source stays between about 17% and 24%). Hydroelectric and Wind gained share; Biomass lost the most. Solar peaked at 22.62% in 2022, then fell to the lowest share in 2024.

## 3. Relationships: Capacity, generation, investment and projects, 2022
**Scatter chart (Installed Capacity vs Annual Generation):** correlation = 0.736 (R² ≈ 0.54), a moderate-to-strong positive relationship. Capacity explains about half of the variation in generation.

**Bubble chart (Investment vs Generation, bubble size = Number of Projects, one bubble per energy type):**
- Investment and generation: moderate positive correlation (about 0.41)
- Return is similar across technologies, about 2.0–2.2 GWh per $ million invested; Solar is slightly the lowest
- Number of projects has almost no relationship with generation (about 0.09), so project size matters more than project count

## Skills demonstrated
Filtering and sorting, pivot tables, "show as % of row", chart-type selection (bar, 100% stacked area, scatter, bubble), trendlines, CORREL, chart formatting and interpretation.

## Tools
Google Sheets
