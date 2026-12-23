# Retail session

**Module:** Billing. **Screen:** Retail session. **Status:** Implemented.

## Navigation path

Tap a card > **Retail Session**.

## Purpose

A running item bill paid at the end.

![Retail session](../../screenshots/billing/retail-session.jpg) ![Retail checkout](../../screenshots/billing/retail-checkout.jpg) ![Item picker](../../screenshots/billing/item-picker.jpg)

## Controls, fields and permissions

- **Add item**, **Custom item** (name and price), quantity 1 to 999, remove.
- Send details to the customer by SMS, **Checkout**, **Cancel session**.
- Pay with Wallet or a payment mode. The default mode from Payment Modes is preselected and can be changed.
- Permission: Retail sessions; manual checkout has its own permission.

## Rules and workflow

- Needs "Retail Billing" on in More Settings.
- Every Retail action needs a signed-in login of the business with Retail Billing permission.
- **Calendar items (Pending a later app release):** with unified calendar automation, a new session starts with the items, quantities and saved prices of the applying Date-wise rule. Staff can edit them; nothing is charged before checkout. No rule: the session starts empty. A rule that cannot be used in full: an error, and no session. A running session is never filled again.
- If a payment gets no reply, check the bill before collecting or paying again (from the next app release).
- The wallet is only used when Wallet is chosen; other modes record the payment without touching the balance.
- Cancelling discards the items and charges nothing. A completed session cannot be cancelled.
- Pressing Pay again after a network failure never charges twice.
- A session changed on another phone is refreshed before you continue.
- Items outside their Day & Time Settings cannot be added.

## Services and dependencies

Online service; SMS Wallet; printer; Sound Box.

## Limitations

No partial or split payment was found. No offline billing.

## Last updated

2026-12-23
