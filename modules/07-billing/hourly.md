# Hourly check-in and checkout

**Module:** Billing. **Screen:** Hourly check-in and checkout. **Status:** Implemented.

## Navigation path

Tap a card > **Hourly**; later **Continue Hourly Session**. Without the card: **Make Entry** > **OTP Verification** > verify > **Hourly Billing Session** or **Continue Hourly Session**.

## Purpose

Times a stay and charges it at checkout.

![Choose category, Suggested first](../../screenshots/billing/hourly-suggested.jpg) ![Running session](../../screenshots/billing/hourly-session.jpg) ![Checkout](../../screenshots/billing/hourly-checkout.jpg)

![Choice after OTP](../../screenshots/billing/otp-choice.png) ![Session opened without a card](../../screenshots/billing/otp-hourly-session.png)

## Controls, fields and permissions

- Choose a category to check in (search). Live timer and "if checked out now" amount.
- **Checkout**: change slab (permission), pay with Wallet or a payment mode, default preselected.
- **Cancel session** (permission). Send details by SMS.

## Rules and workflow

- Every Hourly action (check-in, view, checkout, pay, cancel, share) needs a signed-in login of the business with the matching permission. Parking and the public customer pages keep their own rules.
- **Category by calendar (Pending a later app release):** an admin can set an Hourly category on a saved Date-wise rule. With unified calendar automation, choosing Hourly then checks the customer in to the category of the applying rule; nothing is paid at check-in. No rule or no category: staff choose as usual. A category that cannot be used shows an error. A running session is never changed.
- If a payment gets no reply, check the bill before collecting or paying again (from the next app release).
- Needs "Hourly Billing" on and at least one active category with slabs.
- A mobile number is not needed: a customer or walk-in with only a name and a card can check in, and their running session can be opened by its session number on Scan QR. Without a number no SMS is sent for the session.
- The category picker lists first the hourly categories an administrator linked to the customer's customer category, in the order set, with a **Suggested** label. All other active categories follow by name and can still be chosen. Search and paging work as before.
- A category outside its allowed days or times refuses check-in with a message; checkout is never blocked by it.
- **Without the card (OTP):** needs Hourly Billing and Make Entry via OTP switched on, a signed-in login with the Make Entry, OTP entry and Hourly Billing permissions, and the customer's registered mobile. One OTP opens either one New Entry or one Hourly check-in or continue, never both. The session carries no card; categories, day and time limits, checkout, payment, receipts and SMS settings are the same as with a card.
- When the wallet cannot pay and no payment mode exists, deposit first.

## Services and dependencies

Online service; SMS Wallet; Sound Box.

## Limitations

A customer can have only one running hourly session (and one retail session) at a time.

## Last updated

2026-12-23
