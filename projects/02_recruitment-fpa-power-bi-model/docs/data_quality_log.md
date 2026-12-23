# Data quality log

Status values: Completed, Open - needs review, Checked - no issue, By design.

| Sheet or table | Status | Column or range | Issue type | Description | Action taken |
|---|---|---|---|---|---|
| Raw Data | Completed | PlacementDate, rate and amount fields, TimeToFillDays | Data types | Imported with the wrong types | Set to Date, Decimal Number and Whole Number in Power Query |
| Clients | Completed | Header rows | Structure | Title, note and spacer rows above the headers | Removed the top 3 rows and promoted headers |
| Raw Data | By design | AnnualSalary, FeePercent, ContractWeeks, BillRate, PayRate, MarginPercent | Missing values | Permanent-only and contract-only fields are blank on the other type | None. Checked: no permanent row is missing salary and no contract row is missing weeks |
| Raw Data | Checked - no issue | PlacementID | Duplicates | No duplicate or blank placement IDs across 220 rows | None needed |
| Raw Data | Checked - no issue | Revenue and commission totals | Reconciliation | Totals recomputed from the raw columns match the report | None needed |
| Raw Data | By design | Desk and PlacementType | Inconsistent values | 46 contract placements sit on the Perm Desk and 68 permanent placements on the Contract Desk | Report splits revenue by PlacementType, not Desk. Synthetic data artefact |
| Raw Data | Open - needs review | Status, RevenueAmount | Revenue recognition | Active and Ended Early contracts are booked at full contracted term (R5.84M) | Documented as a limitation. Needs actual weeks worked to correct |
