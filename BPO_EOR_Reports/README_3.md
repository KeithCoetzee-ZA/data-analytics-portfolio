A# Recruitment/Staffing FP&A Reporting Model — Power BI Build

## Overview
A tiered stakeholder reporting model for a recruitment/staffing business, built on a synthetic dataset of 220 placements across 8 consultants and 18 clients. Demonstrates a single-source-of-truth architecture: one fact table, dimension tables, and DAX measures that recalculate live rather than static pre-aggregated reports.

## Data Model

**Tables imported (Excel workbook → Power BI):**
- `Raw Data` (fact table) — one row per placement, 220 rows
- `Consultants` (dimension) — 8 rows: ConsultantID, ConsultantName, Desk, TeamLead
- `Clients` (dimension) — 18 rows: ClientID, ClientName, Industry

**Excluded from import:** Consultant View, Desk & Team View, Director Summary, CFO Cash Flow View sheets — these are pre-aggregated Excel-formula outputs, kept out of the Power BI model deliberately to avoid duplicating logic that belongs in DAX measures against the single fact table.

**Power Query cleanup applied to Consultants and Clients:**
- Removed top 3 rows (title/subtitle/spacer) before promoting headers
- Promoted first row as headers

**Data type corrections applied in Power Query (Raw Data):**
- `PlacementDate` → Date
- Rate/amount fields (AnnualSalary, FeePercent, BillRate, PayRate, MarginPercent, CommissionRate, RevenueAmount, CommissionAmount) → Decimal Number
- `TimeToFillDays` → Whole Number

**Data quality note:** Raw Data contains structural (expected) blanks — permanent-placement fields (AnnualSalary, FeePercent) are blank on Contract rows and vice versa (ContractWeeks, BillRate, PayRate, MarginPercent blank on Permanent rows). This is by design, not an import defect — confirmed by cross-referencing blank rate against PlacementType.

## Relationships

| From | To | Cardinality | Cross-filter | Active |
|---|---|---|---|---|
| Raw Data.ConsultantID | Consultants.ConsultantID | Many-to-One | Single | Yes |
| Raw Data.ClientID | Clients.ClientID | Many-to-One | Single | Yes |

## DAX Measures

| Measure | Formula | Format |
|---|---|---|
| Total Revenue | `SUM('Raw Data'[RevenueAmount])` | Currency, 0 decimals |
| Total Commission | `SUM('Raw Data'[CommissionAmount])` | Currency, 0 decimals |
| Avg Time-to-Fill | `AVERAGE('Raw Data'[TimeToFillDays])` | Decimal, 1 place |
| Total Placements | `COUNTROWS('Raw Data')` | Whole Number |
| Permanent Placements | `COUNTROWS(FILTER('Raw Data', 'Raw Data'[PlacementType] = "Permanent"))` | Whole Number |
| Contract Placements | `COUNTROWS(FILTER('Raw Data', 'Raw Data'[PlacementType] = "Contract"))` | Whole Number |
| Total Perm Revenue | `CALCULATE([Total Revenue], 'Raw Data'[Desk] = "Perm Desk")` | Currency |
| Total Contract Revenue | `CALCULATE([Total Revenue], 'Raw Data'[Desk] = "Contract Desk")` | Currency |
| Total Perm Commission | `CALCULATE([Total Commission], 'Raw Data'[Desk] = "Perm Desk")` | Currency |
| Total Contract Commission | `CALCULATE([Total Commission], 'Raw Data'[Desk] = "Contract Desk")` | Currency |

*(more measures added below as the build progresses)*

## Design note: generic measures over per-person measures
Early draft (in notebook, not built in Power BI) used hardcoded per-person, per-desk measures (e.g., `Total Comm - Ana`, `Total Comm - David`). Replaced with four generic, desk-filtered measures reused across any grouping (TeamLead, ConsultantName, Desk) via DAX filter context — avoids the maintenance/error risk of one measure per person, and is the more scalable, defensible pattern.

## Report Pages
- **Director Summary** — top-line KPI cards (Total Revenue, Total Commission, Avg Time-to-Fill, Permanent/Contract/Total Placements), grouped into "Financial Performance" and "Placement Volume" sections with header text boxes on both desktop and mobile layouts.
- **Desk & Team View** — Matrix visual, Rows: TeamLead → Desk (nested), Values: Total Placements, Total Perm/Contract Revenue, Total Perm/Contract Commission, Avg Time-to-Fill. Includes a TeamLead slicer for self-service filtering (each team lead can view their own performance).

## Design note: security model for self-service views
The TeamLead slicer on the Desk & Team View page is a client-side filter — it lets a team lead view their own data, but does not prevent them from clicking to view someone else's. For a genuine production deployment where team leads should only ever see their own numbers, the correct approach is **Row-Level Security (RLS)**: a security role defined in the Power BI Service that restricts each logged-in user's visible rows (e.g., `'Raw Data'[TeamLead] = USERPRINCIPALNAME()`), enforced at the data layer rather than the UI layer. RLS requires publishing to the Power BI Service to test fully (Desktop only offers a "View As Roles" simulator). This distinction — UI-level filtering vs. data-layer security — is noted in this README and in the slicer's Alt Text field in the report itself.

## Debugging note: silent text-match typo
While building the Desk & Team View matrix, `Total Contract Commission` returned blank for both team leads despite `Total Contract Revenue` showing correct non-zero values for the same rows — a logical impossibility, since commission is calculated directly from revenue. Root cause: a typo in the measure's Desk filter string ("Contact Desk" instead of "Contract Desk"). DAX text filters fail silently on a mismatch (no error, just zero/blank rows), so the bug was only caught by noticing that non-zero revenue with blank commission couldn't be correct given the underlying formula relationship, not from any warning in the tool. Fixed by correcting the string to exactly match the Desk column's actual values.

## Design note: revenue recognition limitation (discovered via investigation)
While reviewing the January 2026 spike in the CFO Cash Flow View, investigated the underlying rows rather than assuming a cause. Found a single large contract placement (~R350K) driving much of the spike — with a Status of "Ended Early." This exposed a real limitation in the model: `RevenueAmount` is currently calculated using the full `ContractWeeks` value regardless of actual `Status`, meaning early-terminated contracts still book full contracted-term revenue at the placement date. In a production system, revenue should be recognized against actual weeks worked, not contracted weeks — otherwise revenue is systematically overstated whenever a contract ends before its full term. This is left as a known, documented limitation of the practice model rather than fixed, given time constraints — the annotation on the CFO Cash Flow View page states this explicitly rather than presenting the chart as fully accurate.

## Key Design Principles Demonstrated
- **Single source of truth**: all reporting flows from one fact table (Raw Data); formatting fixed at the measure level, not per-visual, so every visual using a measure inherits consistent formatting automatically.
- **Star schema**: fact table + dimension tables with proper relationships, rather than one flat denormalized table.
- **Tiered stakeholder reporting**: same underlying data, different audience-level views (Consultant → Desk/Team → Director → CFO Cash Flow), mirroring the reporting architecture described in interview.
