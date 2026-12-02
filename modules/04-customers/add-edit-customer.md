# Add or edit a customer

**Module:** Manage Users. **Screen:** Add or edit a customer. **Status:** Implemented.

## Navigation path

Manage Users > add button, or customer > **Update**.

## Purpose

Registers a customer and their card.

![Add customer, mobile optional](../../screenshots/customers/add-customer-optional-mobile.jpg) ![Add customer](../../screenshots/customers/add-customer.jpg) ![Edit customer](../../screenshots/customers/edit-customer.jpg) ![Card tap, no mobile number](../../screenshots/customers/card-tap-no-mobile.jpg) ![Users without a mobile number](../../screenshots/customers/users-no-mobile.jpg)

## Controls, fields and permissions

- Photo (when Customer Image Option is on), **Name**, **Mobile**, **Gender**, **Category**.
- **Register via NFC Card** (Assign NFC Card, then tap; or type the ID from a reader) or **Register via OTP**.
- **SMS Notifications** for this customer.
- **Face data** (when Face Recognition is on): add, update, remove.
- **Negative balance** exception: unlimited or a limit in rupees (needs its permission).
- **Submit**.

## Rules and workflow

- Name is required. The **mobile number is optional** for a customer registered with an NFC card (in-house cards, walk-ins): the card's serial number identifies them. A number that is typed must be 10 digits. A customer saved without a number can have it added later by editing; a saved number is never cleared by an empty field.
- **Register via OTP** is built on a mobile number, so it still needs a valid one and allows one registration per number.
- A customer with no mobile number gets no SMS (balance, receipts, check-in notices): they are skipped, never an error. When OTP for outward entries is on, it does not apply to a customer with no number, because there is nowhere to send a code.
- Customers are found by card tap, by searching the Users list by card number or name and using Manual Add, by face recognition when it is on, and Hourly sessions by their session number on Scan QR. None of these needs a mobile number.
- A card belongs to one customer. A customer keeps the same card for Subscription, Retail and Hourly.
- OTP registration is paid from the SMS Wallet and needs enough balance.

## Services and dependencies

NFC or reader; camera; SMS Wallet.

## Limitations

Not verified: physical card assignment and OTP delivery.

## Last updated

2026-12-02
