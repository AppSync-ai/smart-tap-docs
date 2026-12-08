# SMS and OTP settings

**Module:** Settings. **Screen:** SMS and OTP settings. **Status:** Implemented.

## Navigation path

More Settings > **Open SMS Settings**.

## Purpose

OTP checks and customer messages.

![SMS settings](../../screenshots/settings/sms-settings.jpg)

## Controls, fields and permissions

- OTP-based customer registration; OTP-based Make Entry; OTP verification for outward entries.
- SMS on card tap; SMS on plan assignment. All off by default.
- Parking SMS: message with the paid ticket link after a parking payment. Off by default. See [Parking QR](../02-home/parking-qr.md).

## Rules and workflow

- Every SMS is paid from the SMS Wallet. Codes expire, allow only a few wrong tries and can be used once.
- A customer with SMS notifications off gets none even when these are on.

## Services and dependencies

SMS Wallet and SMS provider.

## Limitations

India mobile numbers (10 digits). Delivery was not tested.

## Last updated

2026-12-02
