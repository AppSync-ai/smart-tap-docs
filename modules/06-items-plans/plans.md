# Plans (Plan Master)

**Module:** Items & Plans. **Screen:** Plans (Plan Master). **Status:** Implemented.

## Navigation path

Items & Plans > **Plans**.

## Purpose

Token and validity memberships.

![Plan list](../../screenshots/items-plans/plans.jpg) ![Assign a plan, with Block plan and Cancel plan](../../screenshots/items-plans/assign-plan.jpg)

## Controls, fields and permissions

- **Create plan**: name, description, price (for records; assigning never changes the wallet), maximum customers.
- Type: **Token-Based** (number of tokens) or **Validity-Based** (days; taps unlimited, 1 per day or limited).
- **Day & Time Blocker**, balance offers linked to the plan.
- Edit, delete, assign, cancel (separate permissions). Block and unblock are for administrators only.
- **Block plan** / **Unblock plan** on a plan already assigned to a customer; only an administrator can do this; staff never see the buttons and the server refuses them. A blocked plan cannot be used until it is unblocked, and the change is recorded in History.

## Rules and workflow

- One token is used on every card tap; a validity plan records an attendance entry and no money or token is deducted.
- A plan at its maximum cannot be assigned to more customers; cancelled, expired or used up memberships free a place.
- Outside its days and times a tap is refused with a message (end minute included, India time).

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

Plan price is informational only; no payment is collected on assignment.

## Last updated

2026-12-02
