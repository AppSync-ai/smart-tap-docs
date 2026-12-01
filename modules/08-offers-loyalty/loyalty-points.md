# Loyalty points

**Module:** Balance, Offers & Loyalty. **Screen:** Loyalty points. **Status:** Implemented.

## Navigation path

**Balance, Offers & Loyalty** > **Loyalty Points**.

## Purpose

Points on purchases, exchanged for reward tokens.

![Loyalty points settings](../../screenshots/offers-loyalty/loyalty-points.jpg)

## Controls, fields and permissions

- On or off. How points are earned: fixed, percentage or slabs, with a minimum purchase.
- Items that earn points (item-wise) and amount-based earning.
- Points validity and "expiring soon" days, reward tokens, redemption rules, report with Excel download.
- Per customer: points, redeem, history, adjust with a reason (permission: redeem loyalty points).

## Rules and workflow

- Deposits never earn points. A sale is rewarded only once.
- Each earning has its own expiry; points are used from the earliest expiry first.
- Points can only become reward tokens, never cash or wallet money.
- Deleting a sale removes its unspent points.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

No transfer of points between customers.

## Last updated

2026-12-02
