# Export reports

**Module:** Reports. **Screen:** Export reports. **Status:** Implemented.

## Navigation path

Home > **Export Reports** (permission: export reports).

## Purpose

Excel exports and live summaries.

![Reports](../../screenshots/reports/reports.jpg) ![Sales report](../../screenshots/reports/sales-report.jpg)

## Controls, fields and permissions

| Report | What it contains | Output |
|---|---|---|
| Sales Report | Daily and monthly sales, revenue and dues | View, Excel, PDF |
| Transactions Report | Every entry with bill, kind and payment mode, for a date range | Excel |
| Retail Sessions Report | Paid and cancelled bills, items sold, totals | Excel |
| Hourly Billing Report | Check-ins, stays, categories, peak hours, running sessions; parking sessions also list vehicle type, vehicle number, mobile, parking status (paid vs exited) and payment reference | Excel |
| Users Report | Customer list with card and balance | Excel |
| Analytics | Daily and hourly trends, top items | View |

## Rules and workflow

- Revenue is outward entries; recharges collected are inward entries; dues are customers below zero now.
- Files are saved to the phone's Download folder.

## Services and dependencies

A spreadsheet or PDF viewer to open files.

## Limitations

No scheduled or emailed reports.

## Last updated

2026-12-02
