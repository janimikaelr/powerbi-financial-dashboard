# Financial Performance Dashboard (Power BI)

An income statement and KPI report built in Power BI from about 29,000 general ledger entries of a fictional IT consulting company. It answers one question: what changed the result between 2019 and 2020?

![Dashboard with revenue, EBIT, EBIT margin, monthly sales, income statement and cost trends](dashboard-overview.png)

## Key results

| | 2019 | 2020 | Change |
|---|---:|---:|---:|
| Revenue | 68.5 M | 103.9 M | +51.6% |
| EBIT | 2.2 M | 10.5 M | +371% |
| EBIT margin | 3.3% | 10.1% | +6.9 percentage points |

The green 210.75% under EBIT Margin in the picture is the relative change of the margin. In percentage points the margin rose by 6.9.

## What lifted the margin

- **The company moved from external consultants to its own staff.** Consultant costs fell by 53% while salary expenses rose by 137%.
- **Together, services and staff became cheaper in relation to sales.** Raw materials, services and staff expenses fell from 80% to 68% of revenue.
- **Depreciation took back part of the gain.** It rose from 5.0 M to 11.9 M. The IT Investment Trend chart shows depreciation together with IT and software costs, and about nine tenths of that sum is depreciation.

## What the report contains

- Revenue, EBIT and EBIT margin with their change from the previous year
- An income statement whose lines open into more detail
- Monthly sales for both years
- Monthly trends for salaries, external consultants and IT investments

## How it is built

- **Data model.** The ledger is joined to an account mapping, the mapping to the layout of the income statement, and the dates to a calendar table.
- **Measures.** 24 DAX measures calculate the subtotals, the yearly changes and the cost trends. They are in [measures.dax](measures.dax), and some of their names are in Finnish.
- **Check.** The key results above were recalculated straight from the ledger, and they match the report.

## Data

The ledger is course material, so it is not included. The company is fictional.

## Background

University coursework. The MIT licence covers the author's own work, not the course data.
