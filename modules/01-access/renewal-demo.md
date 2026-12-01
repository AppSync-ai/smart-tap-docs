# Subscription, demo and app updates

**Module:** Access. **Screen:** Subscription, demo and app updates. **Status:** Implemented.

## Navigation path

Appears automatically when a demo or subscription is ending or has ended. Updates: side menu > **Update App**.

## Purpose

Keeps the business on an active plan and the app up to date.

## Controls, fields and permissions

- Renewal screen: current status, choice of validity plans, a button to subscribe, and a way back to the app.
- Payment page opens in the browser and is processed by Razorpay (UPI, cards, net banking, wallets).
- Demo registration web page: business name, your name, mobile number, email.
- Update dialog: shows the current and new version.

## Rules and workflow

- States shown: demo ending soon, demo ended, subscription ending soon, subscription expired.
- Renewing adds the plan's days to the current expiry if it is still in the future, otherwise to today. Data is kept.
- A demo is created only after the payment is confirmed, one demo per mobile number.

## Services and dependencies

Razorpay for payments; Google Play or a direct download for updates; SMS for demo login details.

## Limitations

- Not verified: renewal, demo payment and the update dialog were not run or captured (they need a real payment or an expired account).

## Last updated

2026-12-02
