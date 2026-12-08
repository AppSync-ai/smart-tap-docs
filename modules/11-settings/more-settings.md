# More Settings

**Module:** Settings. **Screen:** More Settings. **Status:** Implemented.

## Navigation path

Settings > **More Settings** (permission: access more settings). Searchable.

## Purpose

Business options. Changes save automatically.

![More Settings](../../screenshots/settings/more-settings.jpg)

## Controls, fields and permissions

| Setting | Effect |
|---|---|
| Payment Modes | Opens the payment modes page |
| Customer Image Option | Customer photo at registration |
| SMS Settings | Opens OTP and notification settings |
| Face Recognition | Face data option, with Blink Detection, Match Threshold, Real Face Confidence |
| Remark Suggestions | Suggests remarks during entry |
| Block Insufficient Balance | Refuses entries beyond the balance; optional custom minimum balance |
| Retail Billing, Hourly Billing | Adds session billing; off by default |
| Announce Retail Payments, Announce Hourly Billing | Spoken confirmations |
| Duplicate tap protection | Seconds to ignore a repeat tap, 0 to 60 |
| Hourly categories, grace & rounding | Opens hourly categories |
| Automatic Card Blocking | Blocks after N days without a transaction, 1 to 3650 |
| Sound Box Audio Setup | Voice, speed, pitch, business name, test |
| Parking Receipt Printing | Offers Print Receipt after a parking payment; off by default |
| Thermal Printer | Receipt printing, printer size, auto cutter |
| NFC Reader Machine | Reader option while making an entry |

## Rules and workflow

- Match Threshold and Real Face Confidence accept 0.30 to 0.95. Voice speed 0.70 to 1.30, pitch 0.80 to 1.20.
- Automatic blocking never unblocks a card that was blocked by hand.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

Settings apply to the whole business, not to one phone, except hardware choices.

## Last updated

2026-12-02
