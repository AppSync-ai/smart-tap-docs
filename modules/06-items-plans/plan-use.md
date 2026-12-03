# Plan use at a card tap

**Module:** Items & Plans. **Screen:** Plan use at a card tap. **Status:** Implemented.

## Navigation path

Tap the card of a customer who has a plan.

## Purpose

Uses a plan, or skips to a normal entry.

![Plan at a tap](../../screenshots/items-plans/plan-use.jpg) ![All balance offers](../../screenshots/items-plans/balance-offers-sheet.jpg) ![Blocked and expired warning](../../screenshots/items-plans/plan-alert.jpg) ![Hybrid plan card](../../screenshots/items-plans/hybrid-plan-details.jpg) ![Token used](../../screenshots/items-plans/hybrid-token-used.jpg) ![Token-Based plan used](../../screenshots/items-plans/token-plan-used.jpg) ![Plan outside allowed hours](../../screenshots/items-plans/blocked-hours-plan.jpg) ![Hourly check-in refused](../../screenshots/items-plans/blocked-hours-hourly.jpg) ![Item refused](../../screenshots/items-plans/blocked-hours-item.jpg) ![Taps available, used and expired](../../screenshots/items-plans/hybrid-taps-details.jpg) ![Tap used](../../screenshots/items-plans/hybrid-tap-used.jpg) ![Token expiry on plan cards](../../screenshots/items-plans/token-expiry-details.jpg) ![Plans shown as blocked and expired](../../screenshots/items-plans/plan-blocked-details.jpg)

## Controls, fields and permissions

- Choose a plan when there is more than one. Plan card shows validity or tokens, last tap and linked balance offers.
- Up to 3 offers are shown; **+ N more** opens all of them in a scrollable sheet.
- **Skip Plan Entry**.
- A warning appears before this screen, only when the customer has no valid plan (see Rules).

## Rules and workflow

- Blocked and expired plan alerts: when the customer has no valid plan (a plan that is active and not blocked), a warning is shown and a sound plays, then Plan Details opens as usual. If the customer has any valid plan, nothing is shown.
- Blocked plans show a **Plan blocked** warning and a low three-beep sound. Expired plans show **Plan expired** and a soft two-note sound. If both apply, one combined **Plan blocked and expired** warning is shown with the blocked sound.
- A blocked plan shows a **Blocked** label, cannot be used, and its place cannot be renewed over until it is unblocked.
- Every confirmed redemption (Token-Based tokens, Hybrid tokens and Hybrid taps) plays the normal success sound once, the Sound Box chime when Sound Box is on. It plays only after the server confirms the use, never for a refusal (no tokens or taps left, blocked, expired or outside allowed hours), and a repeated tap cannot sound twice.
- Hybrid plans show **N tokens available now** and the date the plan is valid till. With no tokens the plan cannot be used and the message says to buy a suggested item; using a token shows **Tokens left today**. A Hybrid plan set to Taps says **taps** instead, and also shows taps used and, when some ran out unused at the cutoff, taps expired.
- Token plans with a validity show **valid till** (or **expired**) beside the tokens left. An expired token plan cannot be used; its unused tokens stay recorded but can no longer be redeemed, and the Plan expired warning applies when no valid plan is left.
- Refusals: plan blocked, tokens finished, plan expired, daily limit reached, outside allowed days or times, plan deleted.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

A plan is used one tap at a time.

## Last updated

2026-12-02
