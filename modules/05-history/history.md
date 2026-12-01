# History Check

**Module:** History. **Screen:** History Check. **Status:** Implemented.

## Navigation path

Home > **History Check**. Per customer: Manage Users > customer > **History**.

## Purpose

Day by day record of entries.

![Sales history](../../screenshots/history/history.jpg)

## Controls, fields and permissions

- Previous and next day, date picker, entry count.
- Filters: All, Inward, Outward, Plan (Plan appears when there are plan entries).
- Totals: sales and deposits.
- Per entry: customer, time, who added it, category, items, payment mode, remark, amount; update, delete and print where permitted.
- Customer view adds export for a date range and delete all entries.

## Rules and workflow

- Update and delete need their permissions.
- The admin sees every entry; a staff login sees only the entries it made.
- The amount of an item-wise entry cannot be edited; delete it and add it again.
- Deleting a sale takes back its unspent loyalty points.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

- Offline viewing is not supported.

## Last updated

2026-12-02
