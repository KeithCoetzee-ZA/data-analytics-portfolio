# Method

## Revenue and commission (calculated in the workbook, Raw Data sheet)

| Field | Rule |
|---|---|
| RevenueAmount, Permanent | AnnualSalary x FeePercent when Status is Placed, otherwise 0 |
| RevenueAmount, Contract | (BillRate - PayRate) x 40 x ContractWeeks when Status is Completed, Active or Ended Early, otherwise 0 |
| CommissionAmount | RevenueAmount x CommissionRate |
| MarginPercent (contract) | (BillRate - PayRate) / BillRate |

The 40 in the contract rule is an assumed working week of 40 hours.

## Power Query steps
- Raw Data: PlacementDate set to Date. AnnualSalary, FeePercent, BillRate, PayRate, MarginPercent, CommissionRate, RevenueAmount and CommissionAmount set to Decimal Number. TimeToFillDays set to Whole Number.
- Clients: top 3 rows removed (title, note and spacer), then the first row promoted to headers.

## Model

Star schema: one fact table (Raw Data, a row per placement) and three dimension tables. Every relationship is one-to-many from the dimension to the fact table, with single-direction filtering.

| Dimension | Key | Fact table column | Cardinality | Filter direction |
|---|---|---|---|---|
| Clients | ClientID | ClientID | One to many | Single |
| Consultant View | ConsultantID | ConsultantID | One to many | Single |
| Date | Date | PlacementDate | One to many | Single |

Measures sit on the fact table, so formatting and logic are set once at the measure and every visual inherits them.

**Model notes**
- Consultant View is a workbook sheet used as the consultant dimension. It also carries four pre-aggregated columns (AvgTimeToFillDays, PlacementsCount, TotalCommission, TotalRevenue). They are Excel outputs, and the report's numbers come from the measures on the fact table instead, so the logic lives in one place.
- The fact table still carries client and consultant attributes (ClientName, Industry, ConsultantName, Desk, TeamLead), and the report uses them. A stricter star schema would hide those columns and use the dimension tables' attributes.
- The Date table supplies MonthName, MonthNumber, MonthYear and MonthYearSort for the monthly view. Monthly revenue follows the placement date.

## Measures

| Measure | Definition |
|---|---|
| Total Revenue | `SUM('Raw Data'[RevenueAmount])` |
| Total Commission | `SUM('Raw Data'[CommissionAmount])` |
| Avg Time-to-Fill | `AVERAGE('Raw Data'[TimeToFillDays])` |
| Total Placements | `COUNTROWS('Raw Data')` |
| Permanent Placements | Placements where PlacementType is Permanent |
| Contract Placements | Placements where PlacementType is Contract |
| Client Total Revenue, Client Perm Revenue, Client Contract Revenue, Client Placement Count | Client-level revenue and placement measures for the Performance by Client page |
| Total Perm Revenue, Total Contract Revenue | Total Revenue split by PlacementType |
| Total Perm Commission, Total Contract Commission | Total Commission split by PlacementType |
| % Contract Revenue | Total Contract Revenue divided by Total Revenue |
| Fell Through Count | Placements with Status Fell Through |
| Success Rate | 1 minus Fell Through Count divided by Total Placements |

## Checks against the data

Recomputed from the raw columns outside Power BI, and matching the report:

| Figure | Value |
|---|---|
| Total revenue | R24,227,762.31 |
| Permanent revenue | R10,162,703.91 |
| Contract revenue | R14,065,058.40 |
| Permanent commission | R921,635.75 |
| Contract commission | R1,280,085.52 |
| Success rate | 84.09% (185 of 220) |

## Design note: generic measures over per-person measures
An early draft used a measure per person and desk (for example `Total Comm - Ana`). It was replaced by a small set of generic measures reused across any grouping (team lead, consultant, desk) through filter context. This removes the maintenance and error risk of one measure per person and scales to new consultants without new measures.

## Design note: self-service filtering is not security
The team lead slicer on the Desk & Team View is a client-side filter. It lets a team lead see their own numbers, but does not stop them selecting someone else's. Where each team lead must only ever see their own rows, the correct approach is row-level security: a role defined in the Power BI Service that restricts rows at the data layer, for example `'Raw Data'[TeamLead] = USERPRINCIPALNAME()`. Desktop offers only a View As Roles simulator, so full testing needs publishing to the Service.

## Debugging note: a silent text-match typo
Total Contract Commission returned blank for both team leads while Total Contract Revenue showed correct values for the same rows. That cannot be right, because commission is calculated from revenue. The cause was a typo in the measure's filter text ("Contact Desk" instead of "Contract Desk"). DAX text filters fail silently on a mismatch, with no error and no warning, so it was caught by reasoning about the relationship between the two figures. Fixed by matching the column's actual values exactly.

## Limitation: revenue recognition
Revenue is booked in full at the placement date, using contracted weeks, whatever the status. Of the R14.07M of contract revenue, R2.66M sits on 18 placements that Ended Early and R3.18M on 27 that are still Active. Together that is R5.84M, 24% of total revenue, booked at full term though not completed. A production model should recognise revenue against weeks actually worked. This is a known, documented limitation of the sample model, and the CFO Cash Flow page says so on the page.

## The January 2026 spike
January 2026 shows R2.18M, the highest month. Four contract placements account for R1.63M of it: R586K, R364K, R350K and R329K. One of them (R350K) has the status Ended Early, which is why the revenue recognition limitation matters for reading the spike.
