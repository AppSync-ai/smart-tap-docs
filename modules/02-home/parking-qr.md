# Parking QR

**Module:** Home. **Screen:** Parking QR. **Status:** Implemented. Needs the server update, the `sql/parking_qr.sql` and `sql/parking_vehicles.sql` tables and, for the app screen, a build after 3.7.

## Navigation path

Home, side menu, **Parking QR**.

## Purpose

One common QR that parking customers scan to open the business's parking page in their phone browser.

![Parking QR screen](../../screenshots/parking/parking-qr.png) ![Customer parking page](../../screenshots/parking/customer-page.png) ![Check in form](../../screenshots/parking/check-in-form.png) ![Parking ticket](../../screenshots/parking/parking-ticket.png)

## Controls, fields and permissions

- Preview of the sign: business name, QR, "Scan to Check In or Check Out".
- **Download** saves the sign as a PNG in a folder you choose. **Print** opens the thermal print page.
- Permission: admins always; staff only with **Manage Parking QR** (off by default). Without it the menu entry is hidden and the server refuses the request.
- Customer page: business name, **Check In** and **Check Out**. No app, login or OTP.

## Rules and workflow

- Each business has one fixed code, so every download or reprint leads to the same page.
- Opening the page creates no customer, session or payment.
- **Check In**: vehicle type (the active Hourly Billing categories with prices), vehicle number and mobile. No OTP and no verification SMS. Hourly Billing must be switched on.
- The parking time starts at once (server time) and the price rules are frozen into the session. The customer gets a ticket page with the vehicle number, entry time, running amount and a check-out QR.
- One running session per vehicle number per business; spaces and dashes are ignored.
- A check-in is saved completely or not at all. If it fails, the form stays filled with a retry message. If it was saved but the ticket could not be opened, sending the same form again opens that session's ticket; it never creates a second one.
- Each vehicle gets its own guest customer record (named by the vehicle number, no card, no mobile). The typed mobile is kept on the session only and never opens an existing customer account.
- Staff check the vehicle out with the existing Hourly Billing flow (scan the ticket QR or use the ticket number).
- An unknown or damaged link, or a deleted business, shows "This parking link is not valid".
- The printed sign carries the business name only, not the business mobile number.
- Session bill QR codes are unchanged.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

Online check-out and payment are not built yet: Check Out asks the customer to see the parking staff. The mobile and vehicle number are not verified, so anyone with the link can check a vehicle in. There is no way yet to replace a business's code from the app.

## Last updated

2026-12-07
