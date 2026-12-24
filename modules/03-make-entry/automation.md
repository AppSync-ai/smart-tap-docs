# Automatic entries on a card tap

**Module:** Make Entry. **Screen:** Automatic entries on a card tap. **Status:** Implemented.

## Navigation path

Set up in Settings > Automate Process; runs at Tap Your Card.

## Purpose

Adds the usual entry without typing.

## Controls, fields and permissions

- Three kinds: **Automate Process**, **Category-wise**, **Date-wise** (see Settings > Automate Process).
- While an automatic entry is being added: an automation screen; when only offered: **Automate Entry** or **Skip Automation**.

## Rules and workflow

- A family switched off with its master switch (a weekday, month-end, Ekadashi or holiday) is skipped and the next rule that applies decides.
- Ekadashi and holiday rules are only for the categories they are set up for. Other customers, and customers without a category, get the next rule that applies.
- On a date marked as Ekadashi or holiday, that rule replaces month-end, weekly and the other automations (Ekadashi before holiday); a date rule still wins over it.
- On the last day of a month a month-end rule replaces the weekly rule and the other automations; a date rule still wins over it.
- A date rule for the day replaces the weekly rule and the other automations for the customers it covers; a weekly rule replaces Category-wise and the Automate Process; a rule for the customer's own category wins over All Categories.
- Category-wise automation turns the single Automate Process off while it is on.
- On the Automate Entry choice, the card adds exactly what it shows. If the automation changed while it was open, nothing is added and the new one is shown.
- If the rules changed since the phone last synced, nothing is added and the card must be tapped again.
- Balance rules and item Day & Time Settings still apply; a refusal shows an automation error and nothing is added.
- A repeat tap just after an automatic entry adds nothing.
- **Billing safety (Pending a later app release):** a business with unified calendar automation on takes entries, plan use and new Retail or Hourly bills only from app version 4.2. Older apps see a message to update and nothing is charged; running bills can still be viewed. Parking is not affected.
- **Unclear reply (Pending a later app release):** if the answer to an entry or plan use does not arrive, the app keeps it, also after a restart, and asks staff to **Check now** before billing that customer again. Checking saves it only if it was not saved, so it is never charged twice. **Discard** is for staff who have already looked in History.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

Weekly, month-end, Ekadashi and holiday rules need an app update; an older app refuses automatic entries on a day when such a rule applies.

## Last updated

2026-12-24
