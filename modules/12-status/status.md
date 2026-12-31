# Implemented, pending and unsupported

**Module:** Product status. **Screen:** Not a screen. **Status:** Reference.

## Navigation path

Not applicable.

## Purpose

Says plainly what exists, what is not finished and what the product does not do.

## Controls, fields and permissions

| Status | Meaning |
|---|---|
| Implemented | Found in the source code of version 3.5 |
| Not verified | In the code, but not run on the emulator for this documentation |
| Pending | Planned or partly built, not available to users |
| Not supported | The product does not do this |

## Rules and workflow

**Pending**

- Daily Management: only a dashboard shell exists; collections, reconciliation, expenses, balances and reports are not built.
- A dashboard of active sessions (the permission exists, no screen was found).
- A report broken down by payment mode.

**Not supported**

- Offline entries, billing or history.
- Online payment collection from customers at checkout; payment modes only record how they paid.
- Split or partial payment of a session bill.
- Turning loyalty points into cash or wallet money.
- Dark theme, landscape layout, iOS app.
- USB readers that work only in smart-card mode.

**Not verified**

- Physical NFC and USB readers, printers, audio, QR scanning and face matching.
- Sign in, activation, renewal, demo payment, update dialog.
- SMS and OTP delivery.

## Services and dependencies

Smart Tap online service, Razorpay (subscription and SMS recharge), an SMS provider, and the phone's camera, NFC, Bluetooth and USB.

## Limitations

This list covers what was checked. If something is not mentioned anywhere in these pages, treat it as unknown rather than supported.

## Last updated

2026-12-31
