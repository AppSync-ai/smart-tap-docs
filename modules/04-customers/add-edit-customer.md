# Add or edit a customer

**Module:** Manage Users. **Screen:** Add or edit a customer. **Status:** Implemented.

## Navigation path

Manage Users > add button, or customer > **Update**.

## Purpose

Registers a customer and their card.

![Add customer](../../screenshots/customers/add-customer.jpg) ![Edit customer](../../screenshots/customers/edit-customer.jpg)

## Controls, fields and permissions

- Photo (when Customer Image Option is on), **Name**, **Mobile**, **Gender**, **Category**.
- **Register via NFC Card** (Assign NFC Card, then tap; or type the ID from a reader) or **Register via OTP**.
- **SMS Notifications** for this customer.
- **Face data** (when Face Recognition is on): add, update, remove.
- **Negative balance** exception: unlimited or a limit in rupees (needs its permission).
- **Submit**.

## Rules and workflow

- Name is required; a mobile number must be 10 digits; OTP registration needs a mobile and allows one registration per number.
- A card belongs to one customer. A customer keeps the same card for Subscription, Retail and Hourly.
- OTP registration is paid from the SMS Wallet and needs enough balance.

## Services and dependencies

NFC or reader; camera; SMS Wallet.

## Limitations

Not verified: physical card assignment and OTP delivery.

## Last updated

2026-12-02
