# Staff accounts and permissions

**Module:** Staff. **Screen:** Staff accounts and permissions. **Status:** Implemented.

## Navigation path

Home > **Staff Accounts**.

## Purpose

Separate logins with limited rights.

![Staff accounts (account details hidden)](../../screenshots/staff/staff-accounts.jpg)

## Controls, fields and permissions

- List with permission count, **Add account**, edit, delete. Fields: name, username, password, permissions.

| Group | Permissions |
|---|---|
| Manage Users | create, edit, delete, block, unblock, negative balance settings, OTP registration |
| Staff Accounts | create, edit, delete |
| Make Entry | make entries, inward, outward, OTP based entry |
| History | update and delete transactions |
| Item Types Master | create, edit, delete |
| Settings | access, business details, more settings |
| Plan Management | view, create, edit, delete, assign, cancel |
| Retail & Hourly Billing | retail, hourly, manual slab, cancel, QR checkout, manual retail checkout, hourly categories, active sessions dashboard, release cards |
| Parking | manage parking QR (off by default) |
| Loyalty Points | redeem |
| Export Report | export |

## Rules and workflow

- The admin has every permission. Changes reach a signed-in staff member on refresh.
- Each staff member signs in with their own user name and password.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

- The active sessions dashboard permission exists but no dashboard screen was found (pending).

## Last updated

2026-12-02
