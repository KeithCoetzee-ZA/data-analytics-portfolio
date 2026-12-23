# Recruitment FP&A Reporting Model (Power BI)

A tiered Power BI report for a recruitment and staffing business: one set of placement data, five views for different readers, from director summary to consultant performance and monthly cash flow.

> **Data:** fictional. I used AI to generate a deliberately dirty placement dataset (220 placements, 8 consultants, 18 clients) so I could build the report end to end and learn how recruitment businesses report on their work. Currency is South African rand (R).

![Director summary](outputs/Director_Summary.png)

## At a glance

| | |
|---|---|
| Domain | Recruitment and staffing, finance (FP&A) |
| Tools | Power BI, DAX, Power Query, Excel |
| Status | Complete |
| Data | Synthetic, 220 placements (Jan 2025 to Aug 2026), 8 consultants, 18 clients |

**Headline results**
- R24.23M revenue and R2.20M commission across 220 placements
- Contract work is 58% of revenue (R14.07M against R10.16M for permanent placements)
- 84.09% success rate: 35 of 220 placements fell through, and three consultants account for 21 of them
- Monthly revenue ranges from R0.54M to R2.18M, so cash timing is uneven
- Revenue on contracts still Active or Ended Early is booked at full contracted term: R5.84M, 24% of total revenue

## The business question

A director, two team leads, a CFO and the consultants all need different cuts of the same placement data. Pre-aggregated Excel summaries show one cut each and drift apart over time. The question was how to serve every audience from one set of data so that every number agrees.

## What was built

Five report pages, all driven by measures that recalculate live against the placement data:

| Page | Reader | Shows |
|---|---|---|
| Director Summary | Director | Revenue, commission, time-to-fill and placement volume by type |
| Desk & Team View | Team leads | Placements, revenue, commission and time-to-fill by team lead and desk, with a team lead slicer |
| CFO Cash Flow View | CFO | Monthly revenue split by permanent and contract |
| Performance by Client | Account managers | Revenue, placements and contract share by client, filterable by industry |
| Consultant Performance | Desk managers | Placements, revenue, commission, time-to-fill, success rate and a breakdown by placement status |

The report opens on the CFO Cash Flow View. The CFO presents it to the director, so the monthly revenue picture comes first and the other pages support it.

| Desk & Team View | CFO Cash Flow View |
|---|---|
| ![Desk and team view](outputs/Desk_and_Team_View.png) | ![CFO cash flow view](outputs/CFO_Cash_Flow_View.png) |

| Performance by Client | Consultant Performance |
|---|---|
| ![Performance by client](outputs/Performance_by_Client.png) | ![Consultant performance](outputs/Consultant_Performance.png) |

The model view, with the fact table, three dimensions and a date table: [outputs/Model_View.png](outputs/Model_View.png)

## Findings

| Finding | What it means |
|---|---|
| Contract revenue is R14.07M against R10.16M permanent, 58% of the total | The business leans on contract income, which is steadier month to month |
| Monthly revenue swings between R0.54M and R2.18M | Permanent fees arrive in lumps, so cash planning needs a monthly view, not an annual one |
| January 2026 peaks at R2.18M. Four contract placements account for R1.63M of it, the largest R586K | One month can look like a trend. Read the spike against the placements behind it |
| 35 placements fell through. Ryan Walsh has 8, Liam O'Connor 7 and Thabo Nkosi 6 | Fall-through is concentrated in three consultants and worth a review of how they qualify candidates |
| 18 placements ended early and 27 are still active. Together they carry R5.84M of revenue booked at full contracted term | Revenue is overstated until it is recognised against weeks actually worked |

## Method

Revenue and commission are calculated per placement in the workbook. Permanent: salary times fee percent, booked when the status is Placed. Contract: (bill rate minus pay rate) times 40 hours times contracted weeks, booked when the status is Completed, Active or Ended Early. Commission is revenue times the consultant's commission rate. Measures in Power BI aggregate these. Full detail: [docs/method.md](docs/method.md)

## Data and quality

Built as a star schema: a placement fact table (a row per placement) related to a Clients table, a Consultant View table and a Date table, each one-to-many and single direction. Blanks in permanent-only and contract-only fields are expected. Totals shown in the report were recomputed independently from the raw columns and match. [Data dictionary](docs/data_dictionary.md) | [Data quality log](docs/data_quality_log.md)

## Run it yourself

Requires Power BI Desktop.

1. Download or clone the repository.
2. Open `workbook/BPO_Report.pbix`.
3. If Power BI cannot find the data, choose **Home > Transform data > Data source settings > Change Source**, and point it at `workbook/stakeholder_reporting_model.xlsx` on your computer.
4. Choose **Refresh**.

## Limits

- Revenue is booked at full contracted term for Active and Ended Early contracts. Production reporting should recognise revenue against actual weeks worked, and would need invoicing terms and the real commission structure.
- The team lead slicer is a convenience filter, not security. Restricting each team lead to their own rows needs row-level security in the Power BI Service. See [docs/method.md](docs/method.md).
- Monthly figures follow the placement date, not the date cash is collected.
- Success rate counts only Fell Through as a failure, so Ended Early placements count as successes.
- In the sample data, desks and placement types do not line up (46 contract placements sit on the permanent desk and 68 permanent placements on the contract desk). The report splits revenue by placement type, not by desk.

## Folder

```
README.md
docs/        method, data dictionary, data quality log
data/        data note
outputs/     report page screenshots
workbook/    BPO_Report.pbix and stakeholder_reporting_model.xlsx
```
