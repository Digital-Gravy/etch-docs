---
title: My account
sidebar_position: 7
---

# My account

The **Woo Account** starter turns WooCommerce's My account page into an Etch page. Install it under **Settings → WooCommerce → Starters**: it replaces the page's `[woocommerce_my_account]` shortcode and keeps it in the install record, so **Remove** puts it back.

## What it contains

| Component | What it shows |
| --- | --- |
| **Woo Account** | The page: WooCommerce's notices (from `woocommerce_account_content`, priority 5), then for customers the menu and the content, for guests WooCommerce's login (and registration, if the shop allows it). |
| **Woo Account Nav** | A loop over `woo.account.menu`. The link of the page shown carries `aria-current="page"`; on a single order, that is **Orders**. |
| **Woo Account Dashboard** | The account front page: a greeting with `woo.account.name`, the latest orders from `woo.account.orders` and both addresses from `woo.account.addresses`. |
| **Woo Account Order** | One order (`woo.order`): number, date and status, a **Pay now** link while payment is due, what extensions print on `woocommerce_view_order` (such as shipment tracking), the shop's updates to the customer (`woo.order.updates`), then **Woo Order Items** and **Woo Order Customer** with the lines, totals and addresses, and a link back to the orders. |

**Woo Order Items** and **Woo Order Customer** come from the **Woo Order Confirmation** starter, so the order confirmation and the account show an order the same way. Installing Woo Account installs Woo Order Confirmation too when it is missing, without placing it. See [Order confirmation](./shop-pages.md#order-confirmation).

## Which parts stay WooCommerce's

The dashboard and the single order are Etch's. The other account pages (the order list, downloads, addresses, account details, payment methods) and the login and lost-password forms are WooCommerce's own, so their fields, checks and the plugins that extend them keep working.

- On the account pages other than the dashboard and the single order, a **WooCommerce Hook** block runs `woocommerce_account_content` from priority 6, the same hook WooCommerce's own account page uses, without the notices printed above.
- For guests, the starter prints WooCommerce's `[woocommerce_my_account]`, which shows the login and lost-password forms.

![Guests see WooCommerce's login form inside the account page](img/woo-account-login.webp)

The conditions `woo.account.is_logged_in`, `woo.account.is_dashboard` and `woo.account.is_view_order` choose between them. Keep them when you rebuild the page.

## Styling WooCommerce's forms

The class `woo-account__woo` wraps WooCommerce's parts. Its style covers headings, form rows, labels, fields, buttons, tables and addresses, all inside `:where()`, so your own classes override it. With WooCommerce's stylesheets loaded, their rules win where they are more specific; leave them out under Settings → WooCommerce to style the forms only with Etch.

The style also sizes WooCommerce's searchable country and state dropdowns. That is the one rule stronger than a class: WooCommerce's stylesheets set conflicting sizes for these dropdowns, and no class of yours reaches their inside.

## Custom properties

| Property | Used for |
| --- | --- |
| `--woo-account-gap` | Space between menu and content |
| `--woo-account-accent`, `--woo-account-accent-text` | The current menu item and buttons |
| `--woo-account-border`, `--woo-account-field-border` | Panels, rows and fields |
| `--woo-account-muted`, `--woo-account-hover` | Secondary text and the menu hover |
| `--woo-account-surface`, `--woo-account-text` | The order status badge on a single order |
| `--woo-account-error` | The required-field marks in WooCommerce's forms |
