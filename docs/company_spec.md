# Company Specification: Meridian Data Infrastructure Ltd

*Fictional company created for portfolio purposes. All figures are illustrative.*

## Overview
Meridian Data Infrastructure Ltd is a global data centre operator headquartered in London,
reporting group results in **USD**. It operates eight entities across three regions,
each budgeting and spending in its local currency.

- **Financial year:** FY2025 (Jan–Dec), monthly granularity
- **Group reporting currency:** USD
- **Total annual OpEx budget:** ~USD 18.0M

## Entities

| Entity Code | Country   | Region   | Local Currency | Annual Budget (USD m) |
|-------------|-----------|----------|----------------|-----------------------|
| US01        | United States | Americas | USD | 5.0 |
| BR01        | Brazil    | Americas | BRL | 1.2 |
| UK01        | United Kingdom | EMEA | GBP | 3.0 |
| DE01        | Germany   | EMEA     | EUR | 2.4 |
| AE01        | UAE       | EMEA     | AED | 1.1 |
| SG01        | Singapore | APAC     | SGD | 2.2 |
| JP01        | Japan     | APAC     | JPY | 1.8 |
| AU01        | Australia | APAC     | AUD | 1.3 |
| **Total**   |           |          |     | **18.0** |

## Cost Categories

| Category              | Share of Budget | Notes |
|-----------------------|-----------------|-------|
| Power & Utilities     | 35% | Largest driver; sensitive to energy prices |
| Staffing              | 25% | Site engineers, operations staff |
| Facilities Maintenance| 15% | Cooling, generators, building upkeep |
| Network               | 10% | Connectivity and carrier costs |
| Security              | 8%  | Physical security and monitoring |
| Software Licences     | 7%  | DCIM, monitoring and ERP tools |

## FX Methodology
- **Budget rate:** a single fixed rate per currency, set at the start of FY2025
- **Actual rate:** monthly average rate
- Budget is converted to USD at the budget rate. Actuals are converted at both the actual rate and the budget rate,
  so the total variance can be split into:
  - **Operational variance:** actual vs budget, both at the budget rate (real over/underspend)
  - **FX variance:** the difference caused purely by currency movement

### Budget FX Rates (local currency per 1 USD)

| Currency | Budget Rate |
|----------|-------------|
| USD | 1.0000 |
| BRL | 5.0000 |
| GBP | 0.7900 |
| EUR | 0.9200 |
| AED | 3.6725 |
| SGD | 1.3400 |
| JPY | 150.00 |
| AUD | 1.5200 |
