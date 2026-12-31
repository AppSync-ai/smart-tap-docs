# Smart Tap Product Knowledge Base

> Smart Tap is an Android app (with its web pages) for mess, canteen and small businesses: customers hold an NFC card or register by mobile, and staff record deposits, sales, plan use, retail bills and hourly stays. This documents app version 3.5.

**Platform:** Android 7.0 or newer, portrait. **Version:** 3.5 (build 52). **Last updated:** 2026-12-02.

## How to read this

- Each page covers one screen: navigation, purpose, controls, rules, dependencies, limits and date.
- The Status section at the end lists what is pending, unsupported or not verified.
- Screenshots show test data. Some personal details are hidden.
- Behaviour comes from the source code; anything not run is marked "Not verified".

## Modules and features


### Access

- [Activation and sign in](modules/01-access/sign-in.md): Connects the phone to one business and signs in an admin or staff member.
- [Permissions, no-internet screen and error reports](modules/01-access/device.md): Handles what the phone must provide.
- [Subscription, demo and app updates](modules/01-access/renewal-demo.md): Keeps the business on an active plan and the app up to date.

### Home

- [Home dashboard and side menu](modules/02-home/home.md): Starting point for every task.
- [Daily Management](modules/02-home/daily-management.md): Pending; a dashboard shell for daily money work.
- [Parking QR](modules/02-home/parking-qr.md): A common QR customers scan to open the parking page.

### Make Entry

- [Automatic entries on a card tap](modules/03-make-entry/automation.md): Adds the usual entry without typing.
- [Face recognition](modules/03-make-entry/face-recognition.md): Identifies a registered customer with the phone camera instead of a card.
- [New entry (deposit and sale)](modules/03-make-entry/new-entry.md): Records a sale (deducts the wallet) or a deposit (adds to it).
- [Receipt printing and Sound Box](modules/03-make-entry/receipts-sound.md): Confirms payments with a printout and a spoken amount.
- [Tap Your Card](modules/03-make-entry/tap-card.md): Identifies the customer, then opens the right next step.

### Customers

- [Add or edit a customer](modules/04-customers/add-edit-customer.md): Registers a customer and their card.
- [Customer categories](modules/04-customers/categories.md): Groups customers for filtering, offers, suggestions and automation.
- [Users list and customer actions](modules/04-customers/users.md): Find customers and act on one.

### History

- [Customer history link](modules/05-history/customer-link.md): Lets a customer see their own balance and transactions without the app.
- [History Check](modules/05-history/history.md): Day by day record of entries.

### Items and Plans

- [Hourly categories](modules/06-items-plans/hourly-categories.md): Prices for time based billing such as parking or gaming.
- [Items](modules/06-items-plans/items.md): The list of things the business sells, with default prices.
- [Plan use at a card tap](modules/06-items-plans/plan-use.md): Uses a plan, or skips to a normal entry.
- [Plans (Plan Master)](modules/06-items-plans/plans.md): Token and validity memberships.

### Billing

- [Hourly check-in and checkout](modules/07-billing/hourly.md): Times a stay and charges it at checkout.
- [QR checkout](modules/07-billing/qr-checkout.md): Opens a running session from the code on the customer's bill page.
- [Retail session](modules/07-billing/retail.md): A running item bill paid at the end.

### Offers and Loyalty

- [Balance offers](modules/08-offers-loyalty/balance-offers.md): Bonus balance for recharges in an amount range.
- [Loyalty points](modules/08-offers-loyalty/loyalty-points.md): Points on purchases, exchanged for reward tokens.

### Reports

- [Analytics](modules/09-reports/analytics.md): Charts for the business.
- [Export reports](modules/09-reports/reports.md): Excel exports and live summaries.

### Staff

- [Staff accounts and permissions](modules/10-staff/staff-accounts.md): Separate logins with limited rights.

### Settings

- [Automate Process, Category-wise and Date-wise](modules/11-settings/automate.md): What a card tap adds automatically.
- [Delete Data](modules/11-settings/delete-data.md): Bulk removal for the business.
- [More Settings](modules/11-settings/more-settings.md): Business options. Changes save automatically.
- [Payment modes and default payment mode](modules/11-settings/payment-modes.md): The ways customers pay, and what checkout preselects.
- [Settings home and business details](modules/11-settings/settings.md): Business details and entry to other settings.
- [SMS and OTP settings](modules/11-settings/sms-settings.md): OTP checks and customer messages.
- [SMS Wallet](modules/11-settings/sms-wallet.md): Prepaid credit for SMS.

### Status

- [Implemented, pending and unsupported](modules/12-status/status.md): Says plainly what exists, what is not finished and what the product does not do.

## History

- [Changelog](CHANGELOG.md)
