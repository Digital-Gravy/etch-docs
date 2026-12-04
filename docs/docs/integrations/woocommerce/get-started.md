---
title: Get started with WooCommerce
sidebar_position: 2
---

# Get started with WooCommerce

This page walks through setting up a shop with Etch: what you need, what Etch does by itself once WooCommerce is active, and how to install the ready-made shop pages.

## Requirements

- Etch and the Etch theme (or a child theme of it).
- WordPress 6.5 or newer.
- WooCommerce 9.0 or newer, with its setup finished so that the Shop, Cart, Checkout and My account pages exist (WooCommerce → Settings → Advanced lists them).
- To build with WooCommerce in the builder: an Etch plan that includes it. Every plan except Freelancer does. See [Plans](#plans).

There is nothing to switch on. The integration starts as soon as Etch and WooCommerce are active. On an older WordPress or WooCommerce it stays off, and WooCommerce renders the shop as it does without Etch.

### Plans

Every Etch plan except the Freelancer plans includes the WooCommerce integration in the builder. On a plan without it, the shop renders as usual and its pages and templates stay editable. What needs the plan is creating WooCommerce content: the starters can't be installed, placed or removed, and the **WooCommerce** button in the element bar shows a notice instead of the elements. `wp etch starter install` and `wp etch starter remove` stop with the same message.

The **License** tab of Etch's settings in wp-admin shows whether your license includes the integration. After upgrading your plan, click **Check again** there, then reload the builder.

### Switch it off

To run WooCommerce on a site without Etch's integration, turn off **WooCommerce Integration** under **Settings → Experimental** in the builder, save and reload the builder.

With the integration off, WooCommerce works as without Etch: the WooCommerce tab in the settings, the elements, the loop type and the WooCommerce templates don't appear, `wp etch starter` refuses to run, and WooCommerce elements already in your content render nothing, while the content itself is kept. Turn the setting back on and reload the builder to switch the integration back on.

The [feature flag](../../feature-flags/index.md) `ENABLE_WOOCOMMERCE_INTEGRATION`, **on** by default, also switches it off, setting included. Turn it off in `wp-content/uploads/etch/flags.user.json`:

```json
{
  "ENABLE_WOOCOMMERCE_INTEGRATION": "off"
}
```

## What happens when WooCommerce is active

Etch adds the integration and leaves your content alone. Nothing is created or placed in your pages until you install a starter.

| Where | What you get |
| --- | --- |
| Dynamic data | `this.woo` on products, and `woo.cart`, `woo.checkout`, `woo.shop`, `woo.account`, `woo.order` and `woo.shipping` everywhere. See [Product data and loops](./product-data.md). |
| Loops | The **Products** loop type in the **WooCommerce** group (`woo-products`). |
| Elements | A **WooCommerce** button in the element bar, with **Store Notices**, **Cart Region**, **Product Region**, **Checkout**, the four checkout pieces and **WooCommerce Hook**; all but the hook in the command bar (search "woo"). See [Elements](./woocommerce.md#elements). |
| Templates | A **WooCommerce** group in the template hub with cart, checkout, order confirmation, product search, category, tag and attribute archives, and WooCommerce's coming soon page. Single product and shop archive are under **Products**. Etch supplies the cart, checkout and order confirmation templates. See [Shop pages and templates](./shop-pages.md). |
| Settings | A **WooCommerce** tab in Etch's settings with the starters and the option to remove WooCommerce's styles, and the **WooCommerce Integration** switch under **Experimental**. |

Your shop keeps working as before. The cart and checkout pages show WooCommerce's own Cart and Checkout blocks inside Etch's templates until you replace them.

The template hub lists the templates the theme and WooCommerce provide. When you open it, Etch saves them as editable templates, so they appear in the list.

## Install the starters

The seven starters are complete, working designs built from regions, dynamic data and WooCommerce's own forms. They are never installed automatically, and Etch never removes WooCommerce's blocks or shortcodes by itself: you install the starters when you want them, and after that they are your own components.

Install them under **Settings → WooCommerce → Starters** in the builder. Each starter has an **Install** button. A starter that belongs on a page or template is placed there when you install it. The page's or template's previous content is kept, and **Remove** puts it back.

Installing and removing take effect in the open builder right away. Nothing is saved for you and the builder doesn't reload, so your undo history, selection and panels stay. Your unsaved edits stay unsaved, and undo doesn't take the starter's components and styles away again. A page the starter changed loads again, unless you have unsaved edits on it: then your version stays, and a message tells you that saving it replaces the starter's content.

**Set up shop** at the top of the list installs every missing starter in one go and places each one. It shows first what goes where. The steps below install them one by one.

![The Starters in Settings → WooCommerce, none installed yet, with Set up shop above the list](img/woo-settings-starters.webp)

![Set up shop lists each starter and where it goes before anything is installed](img/woo-set-up-shop.webp)

### 1. Install the cart

Click **Install** next to **Woo Cart**. This adds the components **Woo Cart**, **Woo Cart Empty**, **Woo Cart Lines**, **Woo Cart Totals**, **Woo Cart Shipping**, **Woo Order Bump**, **Woo Cart Drawer** and **Woo Cart Button**, their styles, two loops for the order bump and one for the products of the empty cart. It puts **Woo Cart** on WooCommerce's cart page in place of WooCommerce's Cart block, inside a section and container with the page title as heading. The component holds only the cart; the section, container and title are ordinary elements of the page.

Then put **Woo Cart Button** and **Woo Cart Drawer** in your header, or install **Woo Header**, which contains both. See [Cart and checkout](./cart-and-checkout.md#the-woo-cart-starter).

### 2. Install the checkout

Click **Install** next to **Woo Checkout**. This adds **Woo Checkout** and **Woo Checkout Summary** and puts **Woo Checkout** on WooCommerce's checkout page in place of WooCommerce's Checkout block, framed like the cart: billing and shipping details in one column, order review and payment in the other.

:::caution Classic checkout
The Etch checkout is WooCommerce's classic checkout. Payment methods and checkout extensions that only support WooCommerce's block checkout do not show in it. Check your payment methods before you replace the Checkout block. See [Checkout](./cart-and-checkout.md#checkout).
:::

### 3. Install the order confirmation

Click **Install** next to **Woo Order Confirmation**. This adds **Woo Order Confirmation**, **Woo Order Items** and **Woo Order Customer** and puts **Woo Order Confirmation** into the **Order Confirmation** template, below WooCommerce's notices. After checkout, shoppers see a confirmation with the email it went to (or, for a failed payment, a **Pay now** link), order number, date, total and payment method, the payment method's instructions such as bank details, the order's lines and totals, and the addresses. See [Order confirmation](./shop-pages.md#order-confirmation).

### 4. Install the account

Click **Install** next to **Woo Account**. This adds **Woo Account**, **Woo Account Nav**, **Woo Account Dashboard** and **Woo Account Order** and puts **Woo Account** on the My account page, framed like the cart. Customers get a menu of the account pages, a dashboard with their latest orders and addresses, and a single order laid out like the order confirmation; the other account pages and the login for guests stay WooCommerce's, styled by the starter. Woo Account uses the order components of Woo Order Confirmation, so it installs that starter too when it is missing, without placing it in the template. See [My account](./account.md).

![The My account dashboard from Woo Account: account menu, recent orders and addresses](img/woo-account.webp)

### 5. Install the product page

Click **Install** next to **Woo Product**. It puts **Woo Product** into the **Single product** template: WooCommerce's breadcrumb, a gallery that slides and opens images large, price and stock, WooCommerce's add to cart form with its variation choices as buttons, description and reviews in panels that fold, and related products. Germanized's price notes and similar output of other plugins show in it. See [Product pages](./product-pages.md#the-woo-product-starter).

### 6. Install the shop pages

Click **Install** next to **Woo Shop**. It puts the product list into the shop, category, tag and search templates: WooCommerce's breadcrumb, sorting, categories, product cards with **Add to cart** and paging. See [Shop pages and templates](./shop-pages.md#shop-categories-and-search).

![The shop page from Woo Shop: categories, product count, sorting and product cards with sale badges](img/woo-shop.webp)

### 7. Add the header

Click **Install** next to **Woo Header**. It adds **Woo Header** with the site name, a product search, a link to My account (**Log in** for guests) and the cart button and drawer of **Woo Cart**. Woo Header needs Woo Cart, so it installs Woo Cart too when it is missing, without placing it on the cart page.

A header has no fixed place, so put **Woo Header** at the top of your templates yourself. To build your own header instead, use its parts: **Woo Product Search**, **Woo Account Link**, **Woo Cart Button** and **Woo Cart Drawer**.

![Woo Header: site name, product search, account link and cart button with the item count](img/woo-header.webp)

### 8. Check the result

- Add a product to the cart from a product page and from a shop card: the count in the header and the cart drawer update without a reload.
- Change a quantity, apply a coupon and remove a line on the cart page.
- Open the checkout: your payment methods and the fields plugins add (legal checkboxes, newsletter opt-ins) are there. Place a test order.
- After the test order, the order confirmation shows its number, lines and addresses, and the order opens in My account.

The starters work on phones too: the header puts the search on its own row, the categories wrap and the cart drawer takes the full width.

## Good to know

- **Starters belong to you after installing.** Restyle and change them like any component. Updating Etch does not change installed starters.
- **No update in place.** The settings show which starters are installed. To get a newer version of a starter, remove it and install it again; **your changes to the starter are lost**.
- **Remove** deletes the starter's components, the styles and loops it added, and puts back what its pages and templates held before. The dialog asks first. It names the pages edited since installing, whose edits are lost, and other content that uses the starter, which loses those elements. Styles that another installed starter also uses stay. A starter that another installed starter needs (Woo Cart while Woo Header is installed, Woo Order Confirmation while Woo Account is installed) can only be removed after that one.
- **Where a starter sits.** On the cart, checkout and My account pages, a starter is placed inside a section and a container with the page title. In the product and shop templates, it goes straight into the template's `main` and section: **Woo Product** and **Woo Shop** are Etch containers themselves, so they keep the content width when you drop them into a section by hand.
- **Side gutter.** The section a starter is placed in carries the class `woo-section`, with `padding-inline: var(--gutter, clamp(1rem, 5vw, 2.5rem))`. With Automatic.css that is ACSS's gutter, so nothing changes; without it, content keeps a margin to the screen edge. Woo Header has its own class, with `padding-inline: clamp(1rem, 5vw, 2.5rem)`. Change the classes to set your own.
- **Text comes from your site.** The starters set no color, size, weight, line height or margin on headings and paragraphs, so they take your framework's text colors, type scale and spacing as placed. Without a framework, headings and paragraphs show the browser's defaults; style them once for the whole site.
- **Corners and motion.** The starters' own values are plain CSS, such as `0.5rem` corners, and read only their own `--woo-*` custom properties. To use your framework's tokens, set those properties to them. The cart drawer and the product panels animate with `--woo-motion-duration` and `--woo-motion-easing`, and the animation is off when the visitor's system asks for reduced motion.
- **With WP-CLI**, the same works from the command line: `wp etch starter install woo-cart --place` (without `--place` the components are added but not placed), `wp etch starter remove woo-cart` (`--force` when other content uses it) and `wp etch starter list` for what is installed.
- **Existing styles win.** If your site already has a class with the same selector as a starter style, the starter uses your class and keeps its CSS.
- **Your own design instead of a starter.** Everything the starters do is available as elements and dynamic data. Start from an empty page and use the elements from the element bar. See [Cart and checkout](./cart-and-checkout.md) and [Product pages](./product-pages.md).
- **WooCommerce's styles.** Once your templates style the shop themselves, you can leave WooCommerce's stylesheets out under Settings → WooCommerce. See [Remove default WooCommerce styles](./woocommerce.md#remove-default-woocommerce-styles).
