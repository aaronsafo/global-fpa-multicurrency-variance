# Global FP&A: Multi-Currency Budget vs Actuals

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

![Group Overview](powerbi/group_overview.png)

## Overview

In my day job I report on budgets spread across several currencies, and one question comes up again and again: when a region comes in over budget, how much of that is real spending and how much is just the exchange rate? I built this project to answer that question properly, from the raw data through to the final report.

The company is fictional. Meridian Data Infrastructure runs eight data-centre entities across APAC, EMEA and the Americas. Each one spends in its local currency, and the group reports against an $18M budget in USD. In FY2025 it finished **$465K (2.6%) over budget**.

## What I found

- **97.5% of the overspend came from exchange rates.** Operationally, the group spent within 0.1% of its budget.
- **EMEA is the one real problem.** Power costs in the UK and Germany rose sharply over the summer and put the region $135K over budget.
- **APAC underspent by $139K**, mostly because of slower hiring, but currency movements ate into part of that saving.
- **Brazil looks like the worst performer in USD, but it isn't.** Its actual spending was only $13K over plan. The other $222K was the real strengthening against the dollar.
- **A 3.9% stronger dollar would have brought the group back on budget.**

## How I built it

1. **Data (Python in Databricks).** I generated monthly budget, actuals and FX rates for 8 entities, 8 currencies and 6 cost categories. I built specific scenarios into the data, such as the EMEA power spike and the APAC hiring delays, so the analysis had real stories to uncover.
2. **Variance logic (SQL in Databricks).** A SQL view converts every line to USD three ways and splits the variance into operational and FX. A reconciliation check confirms the two parts add back to the total exactly.
3. **Reporting (Power BI).** Three report pages built on DAX measures for the variance split, with the red/green colour logic held in measures and a what-if parameter for FX scenarios.

## The method

Each line of spend is converted to USD at the budget rate and at the actual rate. Comparing them separates the two effects:

| Measure | Formula | What it tells you |
|---|---|---|
| Operational variance | actual ÷ budget rate − budget ÷ budget rate | Real over or underspend |
| FX variance | actual ÷ actual rate − actual ÷ budget rate | The effect of currency movement alone |
| Total variance | operational + FX | What the group reports in USD |

Budget rates are fixed at the start of the year. Actual rates are monthly averages. USD and AED carry no FX variance, as the dirham is pegged to the dollar.

## Report pages

**Group Overview** – the headline numbers, a variance bridge, variance by region and the monthly trend (shown above).

**Entity Drill-Down** – the biggest operational drivers, FX impact by currency, and a matrix that drills from region to entity to cost category.

![Entity Drill-Down](powerbi/entity_drilldown.png)

**FX Sensitivity** – a slider that re-runs the year with the dollar up to 10% stronger or weaker, to show how exposed the budget is to currency.

![FX Sensitivity](powerbi/fx_sensitivity.png)

The same page with the slider moved left. A weaker dollar pushes the group further over budget, while operational variance doesn't change at all.

![FX Sensitivity with a weaker dollar](powerbi/fx_sensitivity_weaker_dollar.png)

## Repo structure

```
data/raw/          generated budget, actuals, FX rates and entities
data/processed/    variance_detail.csv (feeds Power BI)
docs/              company specification
scripts/           generate_data.ipynb (Python, Databricks)
sql/               variance_analysis.ipynb (SQL view and checks)
powerbi/           global_fpa_variance.pbix and screenshots
```

## Contact

I'm Aaron Safo, a Finance BI analyst based in London. If you'd like to talk about this project or similar work, you can reach me on [LinkedIn](https://www.linkedin.com/in/aaron-safo-429649162/).
