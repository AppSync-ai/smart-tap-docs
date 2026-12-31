# Changelog

Newest first. One line for every product change, added in the same commit as the change.

## 2026-12-31

- Daily Management (foundation only, not released): a permission-controlled side menu entry and a dashboard with sections marked Coming soon, plus four staff permissions that start off. Nothing is recorded yet. Needs the server update and the next app release.

## 2026-12-24

- Billing safety (not yet released): a business that switches on unified calendar automation will bill only with app version 4.2; older apps are told to update and nothing is charged. In that version, after an unclear reply the app asks staff to check the earlier entry or plan use, and it is saved only once. Needs the server update, one database script and the next app release. No change for other businesses.
- QR self-service (groundwork): the admin can record a full refund of a paid QR bill; reports show it as a refund. QR bill entries are now kept by every bulk delete. Needs the server update and one database script. No app update.
- QR self-service (groundwork): admins can save and share the Item Ordering QR sign. Not open to visitors. Needs the server update; download and thermal print on the card need the next app release.
- QR self-service (not yet released): a name is no longer required from the visitor, and only their own browser can see or change the details they gave. Needs the server update only.
- QR self-service (groundwork): staff counter to take Cash or PhonePe QR for a confirmed selection. Not open to visitors. Needs the server update and one database script.
- QR self-service (groundwork): one-tap confirmation of the whole QR menu, held for 15 minutes. Not open to visitors; nothing is charged. Needs the server update and one database script.
- QR self-service (groundwork): the admin can preview the menu the QR category would show right now. Not open to visitors. Needs the server update and one database script for the visitor link.

## 2026-12-23

- QR self-service (groundwork): the admin can choose the customer category it will use. QR ordering is not available yet. Needs the server update and one database script.
- Automation: two different items with the same amount and remark are no longer mistaken for a repeat of one tap. Needs the server update.
- Hourly Billing: every Hourly action now requires a signed-in login of the business. Needs the server update.
- Hourly Billing: a calendar rule can name the Hourly category to check in to (with unified calendar automation, locked until a later app release). Needs one database script.
- Retail Billing: every Retail action now requires a signed-in login of the business. Needs the server update.
- Retail Billing: a new session can start with the items of the calendar rule (with unified calendar automation, locked until a later app release). The app now says to check the bill when a payment gets no reply.
- Automation: fixed repeated charges for one card tap when the reply was lost on a weak connection. Needs the server update; the app part (no repeated sending, and no automatic entry when the plan check fails) comes with the next app release.
- Automation: opening or changing Category-wise Automation now always requires a signed-in login of the business. Needs the server update only.
- Automation: added unified calendar automation, where a card tap with no calendar rule asks what to do instead of charging. Locked until a supporting app release; needs one database script then.
- Automation: opening or changing Date-wise rules now always requires a signed-in login of the business. Needs the server update only.

## 2026-12-17

- Automation: added a Time-based execution mode beside Priority. It is locked until a supporting app release; billing stays Priority based. Needs one database script when released.
- Automation: card taps now follow the priority order, including custom events, and charge only the highest rule. Needs the server update and a new app release for custom events; older apps are asked to update when the order changes what would be charged.
- Automation: administrators can arrange a priority order for Ekadashi, holidays, custom events and month-end. Saved for a later step: card taps and charges are unchanged. Needs the server update and one database script; no new app build.
- Automation: custom events can now have items and time blocks per customer category, set up by administrators. Configuration only: card taps and charges are unchanged. Needs the server update and one database script; no new app build.

## 2026-12-15

- Automation: dates can now be added to or removed from a custom event by hand on the Date-wise calendar (administrators and staff with More Settings), next to its repeating schedules; the calendar shows which dates come from a schedule, were added by hand, or both. Display only: no billing or phone effect. Needs the server update and sql/automation_custom_dates.sql; no new app build.
- Automation: fixed the custom event schedule editor so Edit always shows and saves the schedule you chose, not a value typed earlier; typed input is still kept when you change the kind, weekdays or month. Needs the server update only.

## 2026-12-14

- Automation: the custom event schedule panel and calendar markers now stay in step with the server. Switching an event on or off or renaming it refreshes the open panel and the calendar markers, late answers can no longer fill another event's panel, changes are saved one at a time, and a change that could not be confirmed reloads the saved state with a clear message. Server update only; no new app build.
- Automation: recurring schedules for custom events (weekdays, day of month, month-end, yearly date, nth or last weekday) with a month preview and calendar markers, administrators only. Preview only: no billing or phone effect. Needs the server update and sql/automation_custom_schedules.sql; no new app build.
- Automation: administrators can add, rename and switch custom event types (off by default, unlimited, unique names). Definitions only; schedules, dates and billing for them come later. Needs the server update and sql/automation_custom_events.sql; no new app build.
- Automation: ten master switches (Monday to Sunday, Month-end, Ekadashi, Holiday), all on by default, that pause a whole family without changing its rules or dates. Needs the server update and sql/automation_master.sql; no new app build.
- Automation: Ekadashi and holiday rules are now only for chosen customer categories (no All Categories; older All Categories event rules stay stored but are not used). A failed date mark is now reported as failed.
- Automation: Ekadashi and National / Gazetted Holiday rules (off by default) on dates that staff mark on the calendar. Priority: date rule, Ekadashi, holiday, month-end, weekday, then the regular automation. Needs the server update, sql/weekday_automation.sql then sql/event_automation.sql, and an app build after 3.9.
- Automation: recurring Month-end rules (off by default) run on the last calendar day of every month in India time, leap February included. Priority: date rule, then month-end, then weekday, then the regular automation. Needs the server update, sql/weekday_automation.sql and an app build after 3.9.
- Automation: the Automate Entry choice now adds exactly what it shows; if a time block ends, the day changes, the rules sync or the active process changes while it is open, nothing is added and the new preview is shown. Needs an app build after 3.9.
- Automation: weekly recurring rules for Monday to Sunday on the Date-wise tab (off by default). A date rule wins over the weekly rule, which wins over Category-wise and the Automate Process. An automatic entry is refused, with nothing added, when the rules changed since the phone last synced. Needs the server update, one database change (sql/weekday_automation.sql) and an app build after 3.9.

## 2026-12-10

- Parking: Parking Operating Hours are now enforced. New check-ins outside the opening and closing time (India time, opening included, closing not) are refused with the hours shown; vehicles already parked can still check out, pay and exit. Switching the hours off now always works, and switching on checks the saved times first. Needs the server update only.
- Parking: new Parking Operating Hours setting (off by default) with a daily opening and closing time, same-day or overnight. It is only saved for now; check-ins are not limited yet. Needs the server update and one database change (sql/parking_operating_hours.sql).
- Parking capacity: a vehicle counts under the type it checked in as, even if billing moves its bill to another type; check-ins and changes to the switch or a maximum are now decided one after the other; with the switch on but the database change missing, check-ins pause with a clear message and the switch cannot be turned on. Needs the server update only.
- Parking: new Parking Capacity Restriction switch in Settings (off by default). When on, check-in is refused with a Parking is full message once a vehicle type reaches its Maximum Parking Capacity; paid vehicles keep their space until the gate confirms their exit. Needs the server update and one database change (sql/parking_capacity_restriction.sql, after sql/hourly_category_capacity.sql).
- Hourly categories: new optional Maximum Parking Capacity for each vehicle type (empty = unlimited, whole numbers only). It is only stored for now; check-ins are not limited yet. Needs the server update and one database change (sql/hourly_category_capacity.sql).
- Reports: the Hourly Billing Excel report now shows, for parking sessions, the session type, vehicle type, vehicle number (leading zeros kept), mobile saved on the session, parking status (paid is separate from exited), payment reference and exit time, on the Sessions and Running Now sheets. Ordinary Hourly sessions, totals and dates are unchanged. Needs the server update only.
- Parking Desk: staff with Manual Parking Check-in can check a vehicle in by hand (type, last 4 digits, optional mobile) and see its ticket; the same digits with no mobile number cannot be parked twice. Needs the server update only.
- Parking: QR checkout, bill link, bill SMS and customer details SMS use Parking Payment Confirmation for parking sessions; releasing a card cancels a parking session only with Cancel Parking Session and records the signed-in staff; the desk no longer shows a connection error when a confirmation is open and the vehicle leaves or the permission is removed. Needs the server update and an app build after 3.8.
- Parking: new staff permissions Manual Parking Check-in, Parking Payment Confirmation and Cancel Parking Session (off by default) open the Parking Desk independently of Hourly Billing permissions; the desk can cancel an unpaid parking session. Staff who only had Hourly Billing no longer manage parking sessions. Needs the server update and an app build after 3.8.

## 2026-12-08

- Release 3.8 (versionCode 55) built for Google Play: Parking QR, check-in without card, Parking Desk, check out alerts, Exit Gate Scanner and parking receipt printing.
- Parking Desk: four live lists (currently parked, payment pending, paid awaiting exit, exited); cancelling a parking session updates the desk at once.
- Parking: separate switches for receipt printing and payment SMS, both off by default. Needs sql/parking_options.sql and an app build after 3.7.
- Parking: Exit Gate Scanner with a new Exit Verification permission; each exit pass can be used once.
- Parking: a Digital Exit Pass with its own QR code appears on the ticket after payment.
- Parking: charge and duration are fixed at the moment of payment; a changed charge must be confirmed again.
- Parking: customers can cancel a checkout request; staff get an in-app alert with sound on any screen.

## 2026-12-07

- Paid bills show a PAID stamp; the parking ticket shows it live with animation and sound.
- Added: parking check-out. Customers find their ticket by mobile and the last 4 digits and request check out; staff see it live on the new Parking Desk and confirm Cash or PhonePe QR. Charges run until confirmation. Check-in now asks only for the 4 digits and mobile. Parking Desk in the app menu needs a build after 3.7.
- Fixed: parking check-in is saved as one unit, so a database failure leaves nothing half-done; the customer sees a retry message, and a ticket that failed to open is recovered by sending the same form again.
- Added: parking check-in from the Parking QR page. The customer picks the vehicle type, enters vehicle and mobile number without OTP and gets a digital parking ticket; one running session per vehicle. Check-out stays with the staff.
- Added: Parking QR. A common QR per business, previewed, downloaded and printed from the side menu (new permission Manage Parking QR), opening a browser page with Check In and Check Out; the two actions themselves are not built yet. Needs the server update, sql/parking_qr.sql and an app build after 3.7.
- Fixed: Hybrid plans earn tokens or taps only for purchases made on the allowed days and hours and before that day's cutoff, and they expire at that same cutoff. A later purchase no longer earns rewards for the next day. Earlier rewards are not changed.
- Added: a customer verified by OTP can check in to Hourly Billing, or continue a running session, without a card. One OTP serves one New Entry or one Hourly operation. Needs the server update and an app build after 3.7.

## 2026-12-03

- Added: search boxes on the Plans and Hourly Billing tabs of Attach Suggestions. Typing filters the list by name; picked suggestions, their order and Save are not affected.
- Fixed: the success sound after redeeming a token or tap (Token-Based and Hybrid plans) now plays once, only after the use is confirmed, and falls back to the plain success sound if the chime cannot play.
- Added: an error sound now plays when Items, Plans or Hourly Billing are refused for blocked days or hours. It is the same sound as a blocked plan, plays once per refusal, and the warning dialog and time rules are unchanged.
- Added: Hybrid plans can now be set to earn Tokens or Taps. Every qualifying purchase earns the configured number of taps, available, used and expired taps are counted separately, and unused taps expire at the daily cutoff. Existing plans are unchanged.

## 2026-12-02

- Updated: the mobile number is now optional for customers registered with an NFC card (in-house cards and walk-ins). It can be added later; OTP registration still needs one, and outward OTP does not apply to customers with no number.
- Added: Hybrid plans. A timed plan whose tokens are earned by buying an item linked to the customer's category, with a duration (7, 14, 31 or custom days), a daily cutoff for unused tokens and day and time windows.
- Updated: Attach Suggestions on a customer category now has Items, Plans and Hourly Billing tabs. Administrators can link plans and Hourly Billing categories; they appear first with a Suggested label in Assign Plan and at hourly check-in.
- Added: configurable token validity on token plans. Tokens expire at the end of the validity period and expired tokens cannot be used. Existing token balances never expire.
- Added: Blocked and Expired Plan Alerts. Administrators can block and unblock an assigned plan (staff cannot). At a card tap a warning and a sound appear only when the customer has no valid plan (blocked, expired, or both).
- Fixed: a customer's History opened from the Users list no longer shows a blank "No role" page.
- Product knowledge base created for app version 3.5.

## Version 3.5

- Balance offers on a plan: **+ N more** opens the full list.
- Default payment mode (Wallet, Cash or UPI) preselected at session checkout.
- Day and Time Settings for hourly categories.
- Day and Time Settings for items.
