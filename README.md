# Export Market Research Dashboard

Helps an Indian fruit exporter decide **which countries to target next**. It compares 8 import markets on demand, growth, tariffs, competition and India's current market share (2019-2024).

**Live dashboard:** https://bhagyashri-pawar0029.github.io/export-market-research-dashboard/

![Dashboard overview](screenshots/01-overview.png)

## Questions it answers
- Which countries import the most, and how fast is demand growing?
- Where is India's market share still small?
- Where do tariffs make exports costly?
- Which markets should be a priority?

## What I did in Power BI
- **Power Query:** set data types, trimmed text, added `Opportunity_Gap_Pct` and `Tariff_Level`.
- **DAX:** Import Value, CAGR, India Share %, Avg Tariff %, Demand Index, Market Score, Market Tier.
- **Visuals:** KPI cards, import demand by country, trend by region, growth vs share bubble chart, ranking table.

![Power Query steps](screenshots/02-power-query-steps.png)

## Market score (out of 100)
| Factor | Points | Rule |
|---|---|---|
| Growth (CAGR) | 30 | full points at 8% a year or more |
| Market size | 25 | import value compared with the biggest market |
| Demand index | 20 | index out of 5 |
| Low tariff | 15 | zero points at 25% tariff or more |
| Room for India | 10 | 100 minus India's market share |

**75 or more = Target, 60 to 75 = Watch, below 60 = Low priority.** These weights are my own judgement for practice and can be changed.

## Live tracking
The page reads `data/market_research.csv` when it opens and every 60 seconds. Edit the CSV on GitHub and the dashboard updates after GitHub Pages rebuilds (1-2 minutes).

## Key insights
1. [Top-ranked market and why]
2. [Market with high growth but low India share]
3. [Market held back by tariffs]

## Data note
Synthetic practice dataset, not real trade statistics. For real analysis, use APEDA AgriExchange or UN Comtrade.

## Tools
Power BI, Power Query, DAX, HTML, JavaScript, Chart.js, GitHub Pages. The web page was built with AI assistance (Claude).

**Author:** Bhagyashri Satish Pawar, B.Voc. Agri Business Management
