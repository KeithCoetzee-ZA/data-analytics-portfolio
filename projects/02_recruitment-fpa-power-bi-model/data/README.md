# Data

- **Source:** synthetic. All consultants, clients and placements are fictional.
- **File:** `workbook/stakeholder_reporting_model.xlsx`
- **Contents:** 220 placements from 2 Jan 2025 to 22 Aug 2026, 8 consultants, 18 clients, 2 team leads, 2 desks
- **Sheets imported into Power BI:** Raw Data (fact table) and Clients (dimension)
- **Sheets not imported:** Consultant View, Desk & Team View, Director Summary and CFO Cash Flow View. These are pre-aggregated Excel outputs. They were kept out of the model so the logic lives in DAX measures, not in two places.
- **Currency:** South African rand
