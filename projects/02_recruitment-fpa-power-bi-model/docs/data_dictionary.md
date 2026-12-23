# Data dictionary

## Raw Data (fact table, one row per placement, 220 rows)

| Column | Type | Description |
|---|---|---|
| PlacementID | Text | Unique placement ID |
| PlacementDate | Date | Date of placement |
| ConsultantID, ConsultantName | Text | Consultant who made the placement |
| Desk | Text | Consultant's desk: Perm Desk or Contract Desk |
| TeamLead | Text | Consultant's team lead |
| ClientID, ClientName, Industry | Text | Client and its industry |
| JobTitle | Text | Role placed |
| PlacementType | Text | Permanent or Contract |
| Status | Text | Placed, Completed, Active, Ended Early or Fell Through |
| TimeToFillDays | Whole number | Days from opening to placement |
| AnnualSalary | Decimal | Permanent only |
| FeePercent | Decimal | Permanent only. Fee as a share of salary |
| ContractWeeks | Whole number | Contract only |
| BillRate, PayRate | Decimal | Contract only. Hourly rates |
| MarginPercent | Decimal | Contract only. (BillRate - PayRate) / BillRate |
| CommissionRate | Decimal | Consultant commission as a share of revenue |
| RevenueAmount | Decimal | Calculated. See [method.md](method.md) |
| CommissionAmount | Decimal | Calculated. RevenueAmount x CommissionRate |
| Cash Collection Date | Date | Calculated column added in the model |

## Clients (dimension, 18 rows)

| Column | Type | Description |
|---|---|---|
| ClientID | Text | Unique client ID |
| ClientName | Text | Client name (fictional) |
| Industry | Text | Logistics, Tech, Healthcare, Financial Services, Retail or Manufacturing |

## Consultant View (dimension)

| Column | Type | Description |
|---|---|---|
| ConsultantID | Text | Unique consultant ID. Key to the fact table |
| ConsultantName | Text | Consultant name (fictional) |
| Desk | Text | Perm Desk or Contract Desk |
| TeamLead | Text | The consultant's team lead |
| AvgTimeToFillDays, PlacementsCount, TotalCommission, TotalRevenue | Decimal | Pre-aggregated Excel outputs. Not used by the report |

## Date table
Built in the model. Columns include Date (key to PlacementDate), MonthName, MonthNumber, MonthYear and MonthYearSort, for the monthly view.
