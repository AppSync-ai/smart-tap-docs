# Items

**Module:** Items & Plans. **Screen:** Items. **Status:** Implemented.

## Navigation path

Home > **Items & Plans** > **Items**.

## Purpose

The list of things the business sells, with default prices.

![Items](../../screenshots/items-plans/items.jpg) ![Item Day and Time Settings](../../screenshots/items-plans/item-day-time.jpg)

## Controls, fields and permissions

- Search, add item type, edit, delete.
- Fields: name, default amount, **Day & Time Settings**.
- Permissions: create, edit, delete item type.

## Rules and workflow

- Day & Time Settings (optional, per item): allowed weekdays and time ranges. No time range means all day; unticked days are blocked. When an item is refused for its blocked days or hours, the **Not allowed now** warning appears and an error sound plays once.
- Checked when the item is added: manual entry, item picker, retail session, automations and reward use. Outside the window it is refused with a message.
- Items without limits work as before.
- Times are India time, taken from the server.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

Not verified on screen: refusal during automations, quantity increase and reward use.

## Last updated

2026-12-02
