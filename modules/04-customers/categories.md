# Customer categories

**Module:** Manage Users. **Screen:** Customer categories. **Status:** Implemented.

## Navigation path

Manage Users > **Manage Categories**.

## Purpose

Groups customers for filtering, offers, suggestions and automation.

![Customer categories](../../screenshots/customers/categories.jpg) ![Attach Suggestions, Plans tab](../../screenshots/customers/attach-suggestions-plans.jpg)

## Controls, fields and permissions

- Category list with customer and suggestion counts, **Add category**, edit and delete.
- **Attach Suggestions** has three tabs: **Items**, **Plans** and **Hourly Billing**.
- Items: offered with one tap on New Entry for that category (unchanged).
- Plans and Hourly Billing (administrators only): choose which plans and Hourly Billing categories to suggest for the category, and set their order with the arrow buttons. Staff do not see these two tabs. Each of these tabs has a search box like the Items tab: type to filter the list below it by name. The suggested list at the top stays as it is, anything you picked stays picked when you search, clear the search or switch tabs, and the order and Save work as before.

![Search on the Items tab](../../screenshots/customers/suggestions-search-items.png)
![Search on the Plans tab](../../screenshots/customers/suggestions-search-plans.png)
![Search on the Hourly Billing tab](../../screenshots/customers/suggestions-search-hourly.png)

## Rules and workflow

- Category names must be unique, up to 100 characters.
- Up to 50 suggested items per category.
- Suggested plans and Hourly Billing categories are never required and never hide anything: they are shown first, in the order set, with a **Suggested** label. Every other plan or category stays available below them.
- After a card tap, **Assign Plan** lists the customer's category plans first. Starting an Hourly Billing check-in lists the category's categories first. A customer with no category sees the normal order.
- Deleting a category also removes its links.
- The items attached under Items are also the qualifying items for Hybrid plans: buying one earns tokens for a customer of this category who holds a Hybrid plan.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

A customer has at most one category.

## Last updated

2026-12-02
