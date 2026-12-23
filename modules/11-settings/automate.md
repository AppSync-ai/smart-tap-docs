# Automate Process, Category-wise and Date-wise

**Module:** Settings. **Screen:** Automate Process, Category-wise and Date-wise. **Status:** Implemented.

## Navigation path

Settings > **Automate Process** (permission: access more settings).

## Purpose

What a card tap adds automatically.

![Automate Process](../../screenshots/settings/automate.jpg) ![One process](../../screenshots/settings/automate-edit.jpg) ![Category-wise](../../screenshots/settings/category-automation.jpg) ![Date-wise](../../screenshots/settings/date-automation.jpg)

## Controls, fields and permissions

- **Automate Process**: up to 5 processes (name, item type, amount, remark); only one on at a time. Stored for the device.
- **Category-wise**: master switch, then items per customer category.
- **Date-wise**: calendar; per date and category, items with quantity and rate, optional time block, on or off.
- **Ekadashi and holidays** (on the Date-wise tab): set the Ekadashi items and the holiday items once for each customer category that should get them (same editor, off until switched on; there is no All Categories choice, and a category must be chosen before saving), then tap "Mark Ekadashi dates" or "Mark holidays" and tap dates on the calendar, up to 2 years ahead. Tapping a marked date removes it. E and H markers show the dates, both on an overlapping one. Nothing is calculated, imported or copied to later years.
- **Custom events** (on the Date-wise tab, administrators only): add your own event types, rename them and switch each on or off. A new one starts off, there is no limit on how many, and names must be unique and different from the built-in ones. This only keeps the list of event types for now: it does not add dates, items or automatic entries, and switching one on changes no billing. Staff with the More Settings permission do not see it.
- **Custom event schedules** (administrators only): each custom event can have several repeating schedules: chosen weekdays every week, a fixed day of the month, month-end, a fixed date every year, or the 1st to 5th or last weekday of the month. Dates that do not exist are skipped (day 31 in April, 29 February in a common year, a fifth Friday that is not there), month-end is always the real last day, and a date matched by several schedules counts once. A month preview in the editor and markers on the calendar (solid for a switched-on event, outlined for a switched-off one) show the dates; switching an event off changes nothing about its schedules. Up to 50 schedules per event.
- **Custom event dates** (administrators and staff with the More Settings permission): choose a custom event from a searched list (20 at a time), then tap dates on the calendar to add or remove them, from today to the end of the 24th month ahead. A date added by hand stands next to the event's repeating schedules and does not replace them: the calendar shows C for a schedule date, M for a date added by hand and CM for both, outlined when the event is switched off, and a date counts once per event. Removing a hand-added date leaves any schedule date on that day. Adding the same date twice changes nothing, nothing is copied to the next year, and a date that has passed cannot be changed. Defining events and editing schedules stays administrator-only. For now these dates only show on the calendar: they add no automatic entries and nothing is sent to phones.
- **Custom event items** (administrators only): each custom event can have items with quantities and rates for chosen customer categories, all day or in time blocks, each rule with its own on/off switch, using the same editor as the other Date-wise rules. A rule is always for a specific category. A card tap adds them when the event is switched on, falls on that day and this rule has the highest priority. Needs an app version that supports custom events.
- **Priority order** (on the Date-wise tab, administrators only): a saved list, highest first, of the date-specific override (always first), Ekadashi, national or gazetted holiday, each custom event, month-end and weekday automation (always last). The entries in between move with up and down arrows; a new custom event is placed below the holiday and the other custom events; renaming keeps an event's place. Switched-off entries can be arranged and are not switched on. Card taps follow it: when several rules apply at once, only the highest one is charged, never a mix. An older app is asked to update, and nothing is charged, whenever the answer differs from the earlier fixed order; manual entries keep working. **Limit:** app versions up to 3.9 running the device's own Automate Process send an ordinary entry, which the server cannot tell apart from a manual one.
- **Execution mode** (administrators only, above the priority order): **Priority** (the default) lets the saved order decide. **Time-based** puts every event or month-end rule that is running inside a time block ahead of all their all-day rules, with the saved order deciding between blocks; the date-specific override stays first and weekday rules last. Only one rule is ever charged, only on a card tap. **Pending:** Time-based cannot be switched on until an app release that supports it is available.
- **Who can change Date-wise rules and Category-wise Automation:** a signed-in login of the same business with More Settings (custom events, priority order and execution mode: the admin). Phones still receive the rules to apply them on card taps.
- **Unified calendar automation** (administrators only, on the Priority order card; off unless switched on): only date, event, month-end and weekday rules add items by themselves. When none applies, the card tap shows the usual choice (Subscription, Assign Plan, Retail or Hourly as permitted) and nothing is charged; Category-wise Automation and a phone's Automate Process do not run by themselves. A rule that applies but cannot run shows an error instead. A customer with a plan still opens Plan Details. **Pending:** it cannot be switched on until an app release that supports it is available.
- **The five device processes:** saved on the phone, separately for each business, and one can be on at a time. With unified calendar automation on they do not run and the screen says so; they are kept and work again when it is off (the screen notice comes with the next app release). Logging out of the app erases them.
- **One tap, one entry:** an identical automatic entry (same item, quantity, amount and remark) for the same customer is refused for 10 seconds after it is saved, so a repeated send cannot charge twice. Manual entries are not affected. If the app gets no reply it says the entry may already be saved: check History before adding it again (from the next app release).
- **Retail with unified calendar automation:** when staff choose Retail, a new session starts with the items, quantities and saved prices of the calendar rule that applies, which staff can change before checkout. Nothing is charged until checkout. With no rule the session starts empty; a rule that cannot be used in full shows an error. A running session is never filled again. **Pending:** available with unified calendar automation, in a later app release.
- **QR self-service category** (administrators only, on the Date-wise tab): one customer category per business that QR self-service will use for every visitor, new or existing. No customer's own category changes. Without a valid choice, QR item automation is unavailable; another category is never used. **Pending:** QR ordering itself is not available yet.
- **QR menu (read only):** shows the items, quantities and saved prices of the calendar rule that applies right now to the QR self-service category, using only rules made for that category (never All Categories). No rule, or a rule with a missing or unavailable item: no menu. Administrators can preview it from the QR self-service category card. It takes no orders. **Pending:** visitors cannot open it until QR ordering is released.
- **QR one-tap selection:** on the QR menu a visitor confirms the whole menu with one tap; items cannot be changed. The selection is held for 15 minutes for the later counter payment. It is not an order or a payment and nothing is charged. If the menu changed, nothing is confirmed and the visitor taps again. **Pending:** visitors cannot open the menu until QR ordering is released.
- **QR counter payment:** after confirming, a visitor gives a mobile number (and a name, needed only if they are new) and shows a short code at the counter. Only the browser that confirmed can see that the details were saved or change them. A signed-in login that may make outward entries finds it (QR counter), checks the person, and after receiving Cash or PhonePe QR marks it paid. The bill appears in History as a deposit in that mode and a sale with its items, so the wallet does not change; it cannot be edited or deleted there. A new mobile creates a customer without a category (needs the create-user permission); existing customers keep their category. No plan, loyalty, offer or SMS effect. If the menu changed or 15 minutes passed, it cannot be paid. **Pending:** not available until QR ordering is released.
- **Reversing a paid QR bill** (administrators only): after returning the full amount yourself, open the paid bill at the QR counter, choose **Reverse Bill**, give the reason and confirm. It only records the refund; no money is sent. The original bill stays, matching refund entries bring sales, collection and wallet back to zero on the refund date, and neither can be edited or deleted. There is no part refund and a reversal cannot be undone.
- **Item Ordering QR sign** (administrators only): from **Settings > Item Ordering QR** or the QR self-service category card. It shows the business name and one stable code, separate from the parking QR. From Settings the app saves and shares the picture; a later app release adds download, share and thermal print on the card. Scanning it shows "not available" until QR ordering is released, so do not put it out for customers yet.
- **Master switches** (on the Date-wise tab): one beside Ekadashi, Holiday, Month-end and each weekday, ten in all, on by default. Off skips that whole family and keeps its rules, their own on/off settings and the marked dates; on runs only the rules that are individually on. Date rules have no master switch. Needs the More Settings permission; phones pick up a change at their next sync.
- **Month-end** (on the Date-wise tab): one reusable rule set for the last day of every month (28 to 31, leap February included), with the same editor; starts off until switched on.
- **Every week** (on the Date-wise tab): the same rule editor for Monday to Sunday; a weekly rule recurs every week and starts off until switched on.

## Rules and workflow

- A process that is on needs an amount.
- Category-wise adds one of each chosen item at its current price.
- Order on a card tap (India time): a date rule, else (on a marked date) the Ekadashi rule, else the holiday rule, else the month-end rule on the last day of a month, else the weekly rule of the day, else Category-wise or the Automate Process.
- Date rules: today or later, up to two years ahead; past dates cannot be changed; time blocks of a category must not overlap.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

Outward entries only.

## Last updated

2026-12-23
