# Home dashboard and side menu

**Module:** Home. **Screen:** Home dashboard and side menu. **Status:** Implemented.

## Navigation path

Opens after sign in.

## Purpose

Starting point for every task.

![Home dashboard](../../screenshots/home/home.jpg) ![Side menu](../../screenshots/home/side-menu.jpg)

## Controls, fields and permissions

- Counters (admin only): **Customers Today** and **Total Sale**. Attendance-type businesses show "Users Today" and no sale card.
- Tiles: **Make Entry**, **History Check**, **Manage Users**, **Items & Plans**, **Export Reports**, **Balance, Offers & Loyalty**, **Staff Accounts**, **Settings**.
- Side menu: **Parking Desk** (Hourly Billing), **Parking QR** (with its permission, see [Parking QR](parking-qr.md)), **Update App**, **Logout**.

## Rules and workflow

- Make Entry needs the make-entry permission plus inward or outward entry.
- Export Reports needs the export permission; Settings needs settings access; Staff Accounts needs any staff-account permission.
- Items & Plans is shown only for mess-type businesses with item or plan permissions.
- Balance, Offers & Loyalty is for the admin of a mess-type business only.
- Pull down to refresh.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

Counters cover today only; other periods are in Reports and Analytics.

## Last updated

2026-12-07
