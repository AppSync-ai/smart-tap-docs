# Users list and customer actions

**Module:** Manage Users. **Screen:** Users list and customer actions. **Status:** Implemented.

## Navigation path

Home > **Manage Users**.

## Purpose

Find customers and act on one.

![Users list](../../screenshots/customers/users.jpg) ![Customer actions](../../screenshots/customers/customer-actions.jpg)

## Controls, fields and permissions

- Search, category filter, plan filter, **Manage Categories**, add button.
- Each row: name, mobile, category, plans, last transaction, balance.
- Tap a row: **Manual Add**, **Assign Plan**, **Send SMS**, **History**, **Update**, **Block User** (or unblock), **Delete**.

## Rules and workflow

- Each action follows its permission (create, edit, delete, block, unblock, assign plan).
- Blocked customers cannot make new entries until unblocked.
- Deleting hides the record; it is not physically erased.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

The screenshot shows test customers only.

## Last updated

2026-12-02
