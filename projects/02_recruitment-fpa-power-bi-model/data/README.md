# Data

- **Source:** fictional, AI-generated with deliberate quality problems. All consultants, clients and placements are invented.
- **File:** `workbook/stakeholder_reporting_model.xlsx`
- **Contents:** 220 placements from 2 Jan 2025 to 22 Aug 2026, 8 consultants, 18 clients, 2 team leads, 2 desks
- **Sheets imported into Power BI:** Raw Data (fact table), Clients (dimension) and Consultant View (consultant dimension)
- **Sheets not imported:** Desk & Team View, Director Summary and CFO Cash Flow View. These are pre-aggregated Excel outputs. They were kept out of the model so the logic lives in DAX measures, not in two places. The pre-aggregated columns inside Consultant View are not used for the same reason.
- **Date table:** built in the model
- **Currency:** South African rand
