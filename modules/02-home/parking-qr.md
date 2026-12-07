# Parking QR

**Module:** Home. **Screen:** Parking QR. **Status:** Implemented. Needs the server update, the `sql/parking_qr.sql` table and an app build after 3.7.

## Navigation path

Home, side menu, **Parking QR**.

## Purpose

One common QR that parking customers scan to open the business's parking page in their phone browser.

![Parking QR screen](../../screenshots/parking/parking-qr.png) ![Customer parking page](../../screenshots/parking/customer-page.png)

## Controls, fields and permissions

- Preview of the sign: business name, QR, "Scan to Check In or Check Out".
- **Download** saves the sign as a PNG in a folder you choose. **Print** opens the thermal print page.
- Permission: admins always; staff only with **Manage Parking QR** (off by default). Without it the menu entry is hidden and the server refuses the request.
- Customer page: business name, **Check In** and **Check Out**. No app, login or OTP.

## Rules and workflow

- Each business has one fixed code, so every download or reprint leads to the same page.
- Opening the page creates no customer, session or payment.
- An unknown or damaged link, or a deleted business, shows "This parking link is not valid".
- The printed sign carries the business name only, not the business mobile number.
- Session bill QR codes are unchanged.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

Online check-in and check-out are not built yet: both buttons ask the customer to see the parking staff. There is no way yet to replace a business's code from the app.

## Last updated

2026-12-07
