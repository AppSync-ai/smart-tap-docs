# New entry (deposit and sale)

**Module:** Make Entry. **Screen:** New entry (deposit and sale). **Status:** Implemented.

## Navigation path

Tap a card > **Subscription** > balance entry. Also Manage Users > customer > **Manual Add**.

## Purpose

Records a sale (deducts the wallet) or a deposit (adds to it).

![New entry](../../screenshots/make-entry/new-entry.jpg)

## Controls, fields and permissions

- **Sales (Out)** or **Deposit (In)** (needs the outward or inward permission).
- Sales: **Manual Amount** or **Item Wise** (add items, quantity, rate; suggested items for the customer's category).
- Optional item type, quantity, amount, remark.
- Deposit: **Payment mode** and **Balance offer** (or No offer) when set up.
- **Submit entry**.

## Rules and workflow

- The total must be more than zero.
- With "Block Insufficient Balance" on, a sale beyond the allowed balance is refused. A minimum balance and per-customer negative limits change what is allowed.
- With payment modes set up, a deposit must have one.
- With balance offers available, staff must choose an offer or No offer.
- With "OTP Verification for Outward Entries" on, the sale is saved only after the customer's OTP is verified.
- An item outside its Day & Time Settings is refused with a "Not allowed now" message.
- If the server does not answer in time, the app asks you to check History before retrying.
- After success: optional sound announcement, SMS and receipt printing, as configured.

## Services and dependencies

Online service; SMS Wallet for SMS; Sound Box; thermal printer.

## Limitations

- No offline entries.
- Not verified on screen in this pass: item day and time refusal during manual entry.

## Last updated

2026-12-02
