# Hourly categories

**Module:** Items & Plans. **Screen:** Hourly categories. **Status:** Implemented.

## Navigation path

Items & Plans > **Hourly Categories** (needs the manage hourly categories permission).

## Purpose

Prices for time based billing such as parking or gaming.

![Hourly categories](../../screenshots/items-plans/hourly-categories.jpg) ![Day and Time Settings](../../screenshots/items-plans/hourly-day-time.jpg)

## Controls, fields and permissions

- Default grace period and rounding.
- Per category: name, time slabs (up to N minutes costs a flat price), own grace and rounding, Smart Billing for long stays, **Day & Time Settings**, an optional **Maximum Parking Capacity**, test a stay.
- Add, edit, disable, delete.

## Rules and workflow

- Charge = minutes stayed, minus grace, then rounded, then priced by slab. Beyond the last slab the last price applies.
- A stay inside the grace period is charged the first slab.
- Smart Billing: each full 24 hours costs the day rate; the rest is priced by slabs plus extra blocks, never more than the day rate.
- Maximum Parking Capacity is a whole number from 1 to 100000 for each category. Empty means unlimited, and clearing the box makes it unlimited again. For now it is only saved: check-ins are not refused because of it yet. Editing it never changes prices or running sessions.
- Day & Time Settings limit only new check-ins. A running session can always be checked out. A refused check-in shows **Not allowed now** and plays an error sound once.
- A session keeps the prices it started with, even if the category is changed.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

Prices are flat per slab; there is no per-minute rate.

## Last updated

2026-12-02
