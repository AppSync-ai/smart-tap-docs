# Tap Your Card

**Module:** Make Entry. **Screen:** Tap Your Card. **Status:** Implemented.

## Navigation path

Home > **Make Entry**.

## Purpose

Identifies the customer, then opens the right next step.

![Tap Your Card](../../screenshots/make-entry/tap-card.jpg) ![Choice after a tap](../../screenshots/make-entry/card-chooser.jpg) ![Unregistered card](../../screenshots/make-entry/new-card.jpg)

## Controls, fields and permissions

- Tabs: **NFC Card**, **Face Recognition**, **Scan QR** (each shown only when enabled and permitted).
- OTP verification option for customers without their card, when "Make Entry via OTP" is on (needs the OTP entry permission). After the OTP, when Hourly Billing is on and permitted, the app asks: New Entry or Hourly Billing (see Billing > Hourly).
- **Last transaction** card: amount, customer, balance, loyalty points and remark of the latest entry.
- **Back**.

## Rules and workflow

- Cards are read with the phone's NFC, a USB NFC reader, or a keyboard-type (HID) reader.
- A card tapped again within the "Duplicate tap protection" seconds is ignored.
- A blocked card cannot make entries. Cards can be blocked by hand or automatically after the set days of inactivity.
- An unregistered card offers registration when billing sessions are on.
- A customer with a plan is asked first whether to use the plan (see Items & Plans > Plan use at a tap).
- When Retail or Hourly Billing is on, a chooser asks: Subscription (balance entries), Retail Session or Hourly.
- A running session is offered as "Continue ... Session".

## Services and dependencies

Phone NFC or USB reader; online service.

## Limitations

- USB smart-card-mode readers are not supported; use a keyboard-mode reader.
- Not verified: physical NFC and USB reading. Captures were made by typing card numbers into the emulator as a keyboard-type reader would.

## Last updated

2026-12-02
