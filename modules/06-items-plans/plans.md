# Plans (Plan Master)

**Module:** Items & Plans. **Screen:** Plans (Plan Master). **Status:** Implemented.

## Navigation path

Items & Plans > **Plans**.

## Purpose

Token and validity memberships.

![Hybrid plan form](../../screenshots/items-plans/hybrid-plan-form.jpg) ![Hybrid plan set to Taps](../../screenshots/items-plans/hybrid-taps-form.jpg) ![Assign Plan with Suggested plans first](../../screenshots/items-plans/assign-plan-suggested.jpg) ![Token validity on a token plan](../../screenshots/items-plans/token-validity-form.jpg) ![Plan list](../../screenshots/items-plans/plans.jpg) ![Assign a plan, with Block plan and Cancel plan](../../screenshots/items-plans/assign-plan.jpg)

## Controls, fields and permissions

- **Create plan**: name, description, price (for records; assigning never changes the wallet), maximum customers.
- Type: **Token-Based** (number of tokens) or **Validity-Based** (days; taps unlimited, 1 per day or limited).
- Type **Hybrid**: a timed plan whose tokens are earned by buying. Set the price, **tokens earned per qualifying purchase**, the **duration** (7, 14, 31 or custom days) the **daily cutoff** time and **Redeem as**: **Tokens** or **Taps**. Both are earned per qualifying purchase and used one per card tap; Taps are shown as available taps, taps used and taps expired. It works with the Day & Time Blocker and customer limit like other plans. See Rules below.
- **Token validity (days)** on a Token-Based plan: optional. Tokens expire at the end of that many days after the plan is assigned (server date). Blank means the tokens never expire. It applies to plans assigned from then on; tokens already assigned keep their dates and balances.
- **Day & Time Blocker**, balance offers linked to the plan. When every plan of a customer is outside its allowed days or hours, an error sound plays once as Plan Details opens, and the plan shows **Not allowed now**.
- Edit, delete, assign, cancel (separate permissions). Block and unblock are for administrators only.
- **Assign Plan** shows the plans an administrator linked to the customer's category first, with a **Suggested** label; all other plans stay selectable below (see Customer categories).
- **Block plan** / **Unblock plan** on a plan already assigned to a customer; only an administrator can do this; staff never see the buttons and the server refuses them. A blocked plan cannot be used until it is unblocked, and the change is recorded in History.

## Rules and workflow

- Hybrid plans: active the moment they are assigned, with no tokens at first.
- Tokens are earned only when a saved purchase contains an item attached to the customer's Customer Category (Attach Suggestions > Items). Each such purchase earns the plan's tokens once, whatever the quantity, and earns again for every later qualifying purchase, even after earlier tokens are used up. Purchases from New Entry, automated entries and Retail bills count.
- A purchase earns only if it is made on the plan's allowed days and hours (Day & Time Blocker) and strictly before that day's cutoff, judged by the server's India time when the purchase is saved. At or after the cutoff nothing is earned, also not for the next day. Such a purchase is still saved and charged as usual.

![Cutoff rules on the plan form](../../screenshots/items-plans/hybrid-cutoff-rules.png)

- Each purchase that earns also moves the end of the plan out to the purchase date plus the plan duration, if that is later. A purchase that earns nothing does not extend the plan. An expired, blocked or cancelled hybrid plan earns nothing.
- Tokens are used one per card tap, the one expiring first. Unused tokens expire at the cutoff on the day they were earned and are never carried forward. If a sale is deleted in History, its tokens are removed.
- Taps follow the same rules as tokens: each qualifying purchase earns the configured number of taps, even after earlier taps are used up. Unused taps expire at the daily cutoff and are never carried forward. Available, used and expired taps are counted separately.
- Existing hybrid plans stay on Tokens. Existing validity and token plans are not changed by Hybrid plans.

- One token is used on every card tap; a validity plan records an attendance entry and no money or token is deducted.
- A plan at its maximum cannot be assigned to more customers; cancelled, expired or used up memberships free a place.
- Outside its days and times a tap is refused with a message (end minute included, India time).

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

Plan price is informational only; no payment is collected on assignment.

## Last updated

2026-12-07
