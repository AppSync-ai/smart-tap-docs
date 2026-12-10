# Parking QR

**Module:** Home. **Screen:** Parking QR. **Status:** Implemented. Needs the server update, the `sql/parking_qr.sql`, `sql/parking_vehicles.sql` and `sql/parking_checkout.sql`, `sql/parking_exit_pass.sql` and `sql/parking_options.sql` changes and, for the app screen, a build after 3.7.

## Navigation path

Home, side menu, **Parking QR**.

## Purpose

One common QR that parking customers scan to open the business's parking page in their phone browser.

![Parking QR screen](../../screenshots/parking/parking-qr.png) ![Customer parking page](../../screenshots/parking/customer-page.png) ![Check in form](../../screenshots/parking/check-in-form.png) ![Check out requested](../../screenshots/parking/checkout-requested.png) ![Parking Desk](../../screenshots/parking/parking-desk.png) ![Paid ticket](../../screenshots/parking/ticket-paid.png)

## Controls, fields and permissions

- Preview of the sign: business name, QR, "Scan to Check In or Check Out".
- **Download** saves the sign as a PNG in a folder you choose. **Print** opens the thermal print page.
- Permission: admins always; staff only with **Manage Parking QR** (off by default). Without it the menu entry is hidden and the server refuses the request.
- Customer page: business name, **Check In** and **Check Out**. No app, login or OTP.

## Rules and workflow

- Each business has one fixed code, so every download or reprint leads to the same page.
- Opening the page creates no customer, session or payment.
- **Check In**: vehicle type (active Hourly Billing categories with prices), the last 4 digits of the vehicle number and the mobile number. No OTP. Hourly Billing must be switched on.
- A guest is identified by business, mobile and vehicle digits together; the same combination cannot be checked in twice. The same digits with another mobile is a separate record. A typed mobile never opens an existing customer account.
- A check-in is saved completely or not at all, with a retry message on failure.
- **Check Out**: the customer enters mobile and digits to open the ticket, then taps **Request Check Out**. Time and charge keep running until staff confirm payment.
- **Parking permissions** (Staff Accounts, group Parking; all off by default for new and existing staff, admins always have them): **Manage Parking QR**, **Exit Verification**, **Manual Parking Check-in**, **Parking Payment Confirmation** and **Cancel Parking Session**. The last three each open the Parking Desk and do not depend on the ordinary Hourly Billing permissions; the desk shows only the actions the account holds, and the server checks each action again, also on the Hourly Billing routes of the app. Parking Payment Confirmation covers Cash and PhonePe QR, checkout and payment of a parking session and its receipt; Cancel Parking Session covers unpaid sessions only (a paid session is never cancelled); Manual Parking Check-in adds a **Check In** button to the desk (see below). Staff with only the ordinary Hourly Billing permission no longer see or change parking sessions. Business and staff always come from the signed-in account. For a parking session, QR checkout, the bill link, the bill SMS status and resend, and the customer details SMS all need Parking Payment Confirmation instead of the ordinary Hourly Billing permissions, decided from the stored session; ordinary sessions keep their usual permissions and SMS limits. Releasing a card that has a running parking session cancels it only for an account with Cancel Parking Session (judged on the sessions really cancelled), and the cancellation is recorded under the signed-in account. On the desk, a confirmation that is open is closed with a message when its vehicle leaves the list or its permission is removed.
- **Parking Desk** (side menu, needs one of Manual Parking Check-in, Parking Payment Confirmation or Cancel Parking Session): four lists with their counts. **Currently parked** (unpaid, no request), **Payment pending** (unpaid, check out requested), **Paid, awaiting exit** (paid, no exit confirmed at the gate) and **Exited**. Cancelled sessions are in none. Each visit is kept separately, so earlier visits stay listed when a vehicle parks again. Cards show vehicle number, type, mobile, ticket, entry time, duration and amount, plus payment time and mode and exit time where they apply; a number that was never recorded shows **Not recorded**. Unpaid amounts keep running; paid amount and duration are fixed. The desk opens on Payment pending when requests are waiting. 20 per page; search by digits or mobile (press **Search**) within the lists. **Cash** or **PhonePe QR** (recorded under the PhonePe or UPI payment mode) and **Cancel session** (asks again before cancelling) are offered only on unpaid cards, and only with the matching permission. The stay and charge are worked out at the moment of confirmation, while the session is locked, using the prices saved at check-in. If the charge differs from the amount staff are confirming, nothing is recorded; the card shows the old and new amounts and staff tap **Use new amount**, then confirm. A session can be paid only once, and a paid ticket's amount and duration never change. The same rule applies when a parking session is paid from Hourly Billing in the app (a manually picked slab stays payable there).
- **Check In at the desk** (needs Manual Parking Check-in; no Hourly Billing permission is needed): **Check In** opens a small form with the vehicle type (the business's Hourly Billing categories that have prices), the last 4 digits of the vehicle number (required) and a mobile number (optional, 10 digits, checked when given). After saving, the digital ticket opens on the desk and the lists refresh live; **Done** closes it. It is the same check-in as the public page: server time, prices frozen at check-in, saved completely or not at all, and the form's one-time id means a repeated tap or a retry opens the same ticket. The business and the staff member come from the signed-in account and are recorded on the session. A vehicle with no mobile number cannot be looked up on the public page, so it is paid and checked out by staff on the desk (a payment SMS is only possible when a mobile number exists). Because such a vehicle could be confused with another one, a check-in is refused when the same last 4 digits are already parked and either of the two has no mobile number (the same digits with two different mobile numbers is still allowed). The public page and the desk use the same lock per business and digits, so two check-ins at the same moment are decided one after the other.
- **Cancel Request** on the ticket takes back a request sent by mistake, until payment. Time and charge are unaffected.
- **Staff alert** (app, while it is open): a new request shows a dialog on any screen with the phone's notification sound, for accounts with Hourly Billing permission. **Open Parking Desk** goes to the desk; **Later** closes it. Several requests share one dialog with a count, and it closes when they are paid or cancelled. Requests made while the app was closed show when it is next opened. There is no alert while the app is closed or in the background.
- On the desk, a new request that the current list, page or search does not show gets a **New check out request. Show** button.
- **Digital Exit Pass**: once payment is saved, the parking ticket shows a pass with the vehicle number, final duration, paid amount, PAID status and an exit QR code ("Show this QR code at the exit gate."). It appears live and after reconnecting. Each paid session has one code that never changes; unpaid and cancelled sessions get none. Exit codes are separate from checkout codes. The pass has no expiry of its own, but the ticket link it is shown on closes 30 days after payment. At the gate it is scanned with the Exit Gate Scanner (below).
- **Exit Gate Scanner** (side menu): staff with the **Exit Verification** permission (off by default; admins always have it) scan the pass. Scanning only checks it and shows vehicle number, payment status, paid amount and duration; **Confirm Exit** records the exit once, with server time and the staff account. Results: Payment verified, Exit successful, Already exited (with time), Invalid exit pass, Permission denied. Without a connection nothing is approved. The customer ticket changes to **Exited** and the QR is removed. The bill is not changed.
- **Receipt printing** (**More Settings > Parking Receipt Printing**, off by default): when on, **Print Receipt** is offered right after payment, on the Parking Desk and in app Hourly Billing, and opens the thermal print page with vehicle number, ticket number, payment time, final duration, amount and payment mode. Nothing prints automatically. When off, no parking receipt button is offered.
- **Payment SMS** (**SMS Settings > Parking SMS**, off by default): when on, the existing Completed status message with the paid ticket link is sent to the session's mobile after payment, under the usual SMS rules and wallet. A session is messaged and charged at most once. A failure shows the reason and the payment stays recorded. Parking never sends the card tap message.
- A paid ticket carries a red **PAID** stamp. On an open parking ticket it drops in with an animation and a short sound as soon as payment is confirmed, without reloading. Phones play sound only after the page has been touched; otherwise it plays on the first touch, and a silent phone stays silent.
- The desk and the ticket update live (Rappid Socket), and re-read the current status after reconnecting, with a 20 second fallback.
- An unknown or damaged link, or a deleted business, shows "This parking link is not valid".
- The printed sign carries the business name only, not the business mobile number.
- Session bill QR codes are unchanged.

- **Parking Capacity Restriction** (Settings, off by default): when on, a vehicle type with a Maximum Parking Capacity accepts no more check-ins, public or by staff, once that many vehicles hold a space, and shows "Parking is full". A space is held by every running session and every paid vehicle that has not yet exited at the gate. Cancelled sessions and confirmed exits free their space; payment or scanning the QR alone does not. Types with no maximum stay unlimited. Lowering a maximum never cancels parked vehicles. Check-ins are decided one after the other, so two cars cannot take the last space together. A vehicle always counts under the type it checked in as, even if billing later moves its bill to another type. Changing the switch or a maximum waits for any check-in being decided, and the next check-in sees the change. If the switch is on but the server update that stores the maximums is missing, check-ins are paused with a clear message (never unlimited); checkout, payment and exit keep working, and the switch cannot be turned on until the update is applied.

- **Parking Operating Hours** (Settings, off by default): the daily opening and closing time of the parking. Closing before opening means overnight hours (for example 22:00 to 06:00); equal times are refused; switching on needs both times. Opening time is included and closing time is not. Switching off keeps the saved times. For now the hours are only saved: check-ins are not refused outside them yet.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

No online payment yet. A paid vehicle whose pass was never scanned at the gate stays in Paid, awaiting exit. A vehicle checked in without a mobile number has no public lookup. Mobile and vehicle digits are not verified: anyone who knows both can open that ticket or request its check out, and anyone with the parking link can check a vehicle in. There is no way yet to replace a business's code from the app.

## Last updated

2026-12-08
