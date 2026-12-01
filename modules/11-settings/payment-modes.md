# Payment modes and default payment mode

**Module:** Settings. **Screen:** Payment modes and default payment mode. **Status:** Implemented.

## Navigation path

More Settings > **Manage Payment Modes**.

## Purpose

The ways customers pay, and what checkout preselects.

![Payment modes](../../screenshots/settings/payment-modes.jpg)

## Controls, fields and permissions

- **Add payment mode**, edit, delete, Balance Offers on or off per mode.
- **Default payment mode**: Wallet, Cash or UPI. Tap the selected one again to remove it.

## Rules and workflow

- Renaming or deleting a mode never changes past entries.
- Mode names must be unique. Nothing is created automatically.
- One default for the business, preselected at Retail and Hourly checkout; staff can still choose another.
- If the default mode is no longer available, checkout behaves as if none were set.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

- The default does not apply to the deposit screen.
- No payment gateway: choosing a mode only records how the customer paid.

## Last updated

2026-12-02
