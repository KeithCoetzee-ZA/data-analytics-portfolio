# Recruitment Operations: Monday Report

A one-page weekly report for a small recruitment agency, built in Excel and Power Query from four ATS CSV exports. Each Monday is a file drop and **Data > Refresh All**. Only the analyst notes are written by hand.

> **Data:** synthetic. The dataset was generated with AI to resemble a small agency's ATS export, and the conditional formatting rules were also set with AI assistance. All names, clients and figures are invented. Currency is USD.

![Monday report](outputs/Monday_Report.png)

[One-page PDF](outputs/Monday_Report.pdf) | [Method](docs/Method.pdf) | [Data quality log](docs/Data_Quality_Log.pdf) | [Brief checklist](docs/Brief_Checklist.pdf) | [Workbook](workbook/ATS_Report.xlsx)

## At a glance

| | |
|---|---|
| Domain | Recruitment, operations |
| Tools | Excel (tables, named ranges, dynamic arrays), Power Query |
| Status | Complete |
| Data | Synthetic, 4 CSV files, 289 rows in total |

**Headline results**
- 6 stalled searches (open 90+ days, no submissions) with $90,240 in fees on them
- 13 submissions sitting with clients, the oldest waiting 72 days
- 1 recruiter over capacity: 11 open searches against a maximum of 8
- 6 rediscovery matches from 4 previously interviewed candidates
- 3 early leavers exposing $49,150 in placement fees

## The business question

An operations leader needs to know every Monday which searches need intervention, which clients are sitting on submissions, which candidates are waiting for feedback, which recruiters are over or under capacity, who in the database already fits an open search, and what revenue is at risk.

## What was built

A single report page driven by thresholds that can be changed in one place. Power Query loads and cleans the four exports from a folder, removes duplicate candidates, and rebuilds a live rediscovery list. The report page, lists, capacity table and revenue figures are formulas, and the analyst notes are the only hand-written part.

## Findings

| Finding | Recommendation |
|---|---|
| One recruiter carries 11 open searches against a capacity of 8 and owns 3 of the 6 stalled searches ($45,940 in fees) | Move two searches to a recruiter with room |
| Three clients hold 13 submissions | Ask each client for a decision this week, or close the submissions out |
| Four previously interviewed candidates match six open searches, two of them stalled | Submit them before sourcing anyone new |
| One recruiter converts 28% of submissions to interviews, against 52% for the best | Review submission quality with them |
| Two open searches have no fee recorded | Enter the fees. Revenue at risk is understated until then |

## Method

Thresholds are inputs, so changing one recalculates every flag, count and colour. Definitions for stalled, sitting, awaiting feedback, capacity, early leaver and rediscovery are in [docs/method.md](docs/method.md) and on the workbook's Method tab.

**The Monday routine**
1. Move last week's files from `Active` to `Archive`, adding the export date to each file name.
2. Save the four ATS exports into `Active` as `ats_searches.csv`, `ats_pipeline.csv`, `ats_candidates.csv` and `ats_recruiters.csv`.
3. Type the Monday date into `AsOf` (Monday Report, D5).
4. Choose **Data > Refresh All**.
5. Review the Data Quality Log tab, write the analyst notes and export the report to PDF.

## Data and quality

The sample data was seeded with realistic faults. Duplicate records are removed by the query. Everything else is flagged and reported, never silently changed.

| Status | Items |
|---|---|
| Completed | 6 |
| Open, needs review | 10 |
| Checked, no issue | 2 |
| By design | 1 |

One assumption is stated openly: a pipeline stage labelled only `Interview` (P5032) is treated as a client interview, because the row carries a submission date, an interview date and client feedback.

[Data quality log](docs/data_quality_log.md) | [Data notes](data/README.md)

## Run it yourself

Requires Microsoft 365 Excel (dynamic arrays and XLOOKUP).

1. Download or clone the repository.
2. Open `workbook/ATS_Report.xlsx`.
3. Go to **Data > Get Data > Launch Power Query Editor > Manage Parameters**. Set `ActiveFolder` to the full path of `data\sample\Active\` on your computer, without quotes and with a trailing backslash.
4. Choose **Data > Refresh All**.

## Limits

- The submission to interview rate is indicative. It uses dates and the current stage, not stage history.
- Rediscovery matches skills on exact text, so a spelling variant is missed.
- Revenue at risk is understated while fees are missing.
- Sample data on an invented agency. It shows layout and method, not a real business.

## Folder

```
README.md
docs/        method, data quality log, brief checklist (md and PDF)
data/        sample CSVs (Active and Archive folders)
outputs/     report screenshot and one-page PDF
workbook/    ATS_Report.xlsx
```
