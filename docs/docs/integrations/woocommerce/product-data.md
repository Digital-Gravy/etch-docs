---
title: Product data and loops
sidebar_position: 4
---

# Product data and loops

## Product fields

Every product carries a `woo` object. On a product page the path is `this.woo`. Inside a product loop it is `item.woo`, or whatever you named the loop item.

```html
<h1>{this.title}</h1>
<p class="price">{this.woo.price}</p>
{#if this.woo.is_on_sale}
  <span class="badge">−{this.woo.sale_percentage} %</span>
{/if}
```

Prices are plain text in the shop's format, with currency and tax as the shop displays them. Each price also exists as a number (`*_amount`) for conditions and calculations.

| Field | Content |
| --- | --- |
| `product_type`, `sku` | WooCommerce's product type (`simple`, `variable`, …) and the SKU |
| `price`, `regular_price`, `sale_price` | Formatted prices; a range for variable and grouped products |
| `price_min`, `price_max` | Lowest and highest price |
| `price_amount`, `regular_price_amount`, `sale_price_amount`, `price_min_amount`, `price_max_amount` | The same as numbers, `null` without a price |
| `price_html`, `price_suffix` | WooCommerce's price markup (for a raw HTML block) and the price suffix |
| `currency`, `currency_symbol` | ISO code and symbol |
| `is_on_sale`, `sale_percentage`, `sale_date_from`, `sale_date_to` | Sale state; the percentage is the biggest discount of any variation |
| `stock_status`, `stock_label`, `stock_quantity` | Stock; the quantity is `null` when stock is not managed |
| `is_in_stock`, `is_purchasable`, `is_featured`, `backorders_allowed` | Booleans |
| `add_to_cart_url`, `add_to_cart_text` | WooCommerce's add to cart link and button text |
| `supports_ajax_add_to_cart` | WooCommerce's ajax add to cart button can add the product from a list: a simple product that can be bought and is in stock |
| `weight`, `dimensions`, `shipping_class`, `tax_class` | Formatted with units |
| `gallery_images`, `has_gallery` | Gallery images, see [Gallery images](#gallery-images) |
| `attributes` | List of `{ name, slug, options: [{ name, slug }], visible, variation }` |
| `variations` | For variable products: `{ id, sku, attributes, price, price_amount, is_on_sale, stock_status, is_in_stock, is_purchasable, image }` |
| `upsell_ids`, `cross_sell_ids`, `related_ids` | Product IDs, with `has_upsells`, `has_cross_sells`, `has_related` |
| `related_products` | Up to four related products for cards: `id`, `title`, `permalink`, `image` (`url`, `alt`) and `woo` with prices, sale and rating |
| `quick_add` | The product is simple, purchasable and in stock, so one add to cart button can add it without choosing anything first |
| `children`, `external_url` | Grouped products' children and external products' link |

### Reviews

| Field | Content |
| --- | --- |
| `rating`, `rating_count`, `review_count` | Average rating and counts |
| `has_one_review` | The product has exactly one review, for a label like `1 review` |
| `rating_label` | The average with one decimal in the shop's number format, such as `4,5` |
| `reviews` | Up to 20 approved reviews, newest first: `{ id, author, rating, text, date, date_iso, verified }` |
| `reviews_open` | The shop takes reviews and the product is open for them |
| `can_review` | The visitor may write a review. When WooCommerce allows reviews by verified owners only, this needs a logged-in customer who bought the product. When WordPress takes comments from registered users only, guests may not review |
| `review_contact_required` | A guest reviews and WordPress requires name and email (**Settings → Discussion**) |
| `review_contact_optional` | A guest reviews and WordPress does not require name and email |

A review form is your own markup. It posts to WordPress, which validates, stores and moderates the review as for WooCommerce's own form:

```html
{#if this.woo.can_review}
<form action="{site.url}/wp-comments-post.php" method="post">
  <fieldset>
    <legend>Your rating</legend>
    <input type="radio" name="rating" id="rating-5" value="5" required />
    <label for="rating-5">5 stars</label>
    <!-- 4 to 1 the same way -->
  </fieldset>
  <label for="review-text">Your review</label>
  <textarea id="review-text" name="comment" required></textarea>
  {#if this.woo.review_contact_required}
  <label for="review-author">Name</label>
  <input type="text" id="review-author" name="author" autocomplete="name" required />
  <label for="review-email">Email</label>
  <input type="email" id="review-email" name="email" autocomplete="email" required />
  {/if}
  {#if this.woo.review_contact_optional}
  <label for="review-author-optional">Name</label>
  <input type="text" id="review-author-optional" name="author" autocomplete="name" />
  <label for="review-email-optional">Email</label>
  <input type="email" id="review-email-optional" name="email" autocomplete="email" />
  {/if}
  <input type="hidden" name="comment_post_ID" value="{this.id}" />
  <input type="hidden" name="comment_parent" value="0" />
  <button type="submit">Send review</button>
</form>
{/if}
```

`{site.url}` keeps the form working when WordPress is installed in a subdirectory. Guests get the name and email fields, required when WordPress requires them; logged-in customers get neither. **Woo Product** builds its review form this way.

## Gallery images

A product's gallery images (**Product gallery** in WooCommerce's product editor) are in `gallery_images` whenever WooCommerce is active: `this.gallery_images` on a product page, `item.gallery_images` in a loop over products. The main product image is not part of the list; it stays in `image`. A product without gallery images has an empty list. The same list is in the product's `woo` object as `this.woo.gallery_images`, next to `this.woo.has_gallery`.

```html
{#loop this.gallery_images as picture}
  <etch:img mediaId="{picture.id}" loading="lazy" />
{/loop}
```

With `mediaId`, the [Dynamic Image](../../elements/dynamic-image.mdx) element renders the image with `srcset` and `sizes` and takes the alt text from the media library. Each image has the same fields as `image`:

| Field | Content |
| --- | --- |
| `id` | The attachment ID |
| `url`, `filename` | The full-size image's URL and file name |
| `alt`, `title`, `caption`, `description` | The texts from the media library |
| `width`, `height`, `filesize`, `mime_type` | Size in pixels, file size in bytes and the file type |
| `srcset` | WordPress's `srcset` for responsive images |
| `sizes` | Every registered image size by name, plus `full`, each with `url`, `width` and `height`, for example `picture.sizes.woocommerce_gallery_thumbnail.url` |

## Shop-wide data

These keys work on every page:

| Key | Content |
| --- | --- |
| `woo.cart` | `items`, `count`, `is_empty`; `subtotal`, `discount_total`, `shipping_total`, `tax_total` and `total`, as numbers `subtotal_amount`, `discount_amount`, `shipping_amount`, `tax_amount` and `total_amount`; `coupons` (`code`, `discount`, `discount_amount`, `remove_url`); `needs_shipping`, `shipping_rates` and `shipping_address`; `cross_sells` (product IDs); `url`; `nonce` for cart forms; `currency`, `currency_symbol` |
| `woo.shipping` | `countries` (the countries the store ships to, each with `code` and `name`), `states` (the states of the shopper's shipping country, if it has any), `calculator` (WooCommerce offers the shipping calculator on the cart) |
| `woo.checkout.url` | Link to the checkout |
| `woo.account` | `url`, `orders_url` (the account's order list), `endpoint`, `is_dashboard`, `is_view_order` (a single order is shown), `menu` (`endpoint`, `label`, `url`, `is_current`), `is_logged_in`, and for customers `name` (first name, else display name), `orders` (the latest five, newest first, each like `woo.order`) and `addresses` (`billing` and `shipping` as formatted HTML, `billing_edit_url`, `shipping_edit_url`) |
| `woo.shop` | On shop, category, tag and search pages: `url`, `title`, `description`, `products` (cards like `related_products`, with `quick_add`), `total`, `has_one_product` (for `1 product`), `pages` (`number`, `url`, `is_current`), `previous_url`, `next_url`, `sorting` (`value`, `label`, `is_current`), `search` and `categories` (`name`, `url`, `count`, `is_current`); elsewhere `url` and empty lists |
| `woo.order` | The order on the order confirmation and on the account's order view, or nothing when the visitor may not see it. See [Orders](#orders) |
| `woo.order_check` | On the order confirmation, when WooCommerce asks a returning guest for the order's email first. See [Orders](#orders) |

Loop over the cart with `woo.cart.items`. Each item is one line:

| Field | Content |
| --- | --- |
| `key` | The line's key, for the quantity field `cart[{item.key}][qty]` |
| `product_id`, `variation_id` | The product, and the variation or `0` |
| `name`, `permalink`, `image` | Name, link and image (`url`, `alt`) |
| `variation_label` | The chosen attributes the name doesn't already show, such as `Color: Blue`. WooCommerce usually puts the attributes of a variation with one or two attributes into its name (`T-shirt - Blue, M`), so the label is then empty |
| `quantity`, `quantity_max` | Quantity, a decimal such as `1.5` when a plugin sells by fractions; `quantity_max` is `1` for products sold individually |
| `price`, `line_subtotal`, `line_total` | Unit price, line before and after discounts, as numbers `price_amount`, `line_subtotal_amount` and `line_total_amount` |
| `item_data` | Details plugins attach to the line, see below |
| `remove_url` | WooCommerce's link that removes the line |
| `woo` | The product's fields, as on a product page |

`woo.cart.shipping_rates` lists one entry per shipping package, with `package_id`, `name` and `rates`. Each rate has `id`, `method_id` (such as `flat_rate`), `name`, `price` (`Free` without cost), `price_amount` and `selected`. `woo.cart.shipping_address` holds the `country`, `state`, `postcode` and `city` the rates are estimated for. See [Shipping](./cart-and-checkout.md#shipping).

Plugins attach details to a line, such as a booking date, an add-on choice, or Germanized's delivery time and unit price. They are in `item.item_data`, each with `key`, `value` and `slug` (the key as a class name). Show them with a loop:

```html
<dl>
  <!-- loop over item.item_data as detail -->
  <div class="detail detail--{detail.slug}">
    <dt>{detail.key}</dt>
    <dd>{detail.value}</dd>
  </div>
</dl>
```

Germanized's values already contain their label ("Delivery time: 2–3 days"), so the Woo Cart starter hides the key of details whose slug starts with `gzd-`.

Germanized's lines under the totals of WooCommerce's classic cart are table rows for that table, so the Woo Cart starter leaves them out: the tax shows in its own row (`woo.cart.tax_total`). A shop that sells second-hand goods under differential taxation adds that notice as text.

A page that renders a filled cart is marked as not cacheable, as WooCommerce does for its cart and checkout.

## Orders

`woo.order` holds the order the page shows, with WooCommerce's access rules:

- On the order confirmation (`/checkout/order-received/…`), the order key in the URL must match. A customer's order shows only to that customer when logged in. A guest order shows right after checkout; later, WooCommerce first asks the visitor for the order's billing email (see `woo.order_check` below).
- On the account's order view (`/my-account/view-order/…`), the logged-in owner sees the order.

Everywhere else, and for a visitor who may not see the order, `woo.order` is empty, so `{#if woo.order}` decides what to show. The entries of `woo.account.orders` have the same fields.

| Field | Content |
| --- | --- |
| `id`, `number`, `date` | Order ID, the order number as WooCommerce shows it, and the date in the shop's date format |
| `status`, `status_label` | WooCommerce's status (`processing`, `completed`, …) and its name |
| `is_failed`, `needs_payment`, `pay_url` | The payment failed; payment is still due; WooCommerce's link to pay the order |
| `subtotal`, `shipping`, `total` | Formatted, with the numbers `subtotal_amount`, `shipping_amount` and `total_amount` |
| `totals` | WooCommerce's totals rows (subtotal, discount, shipping, fees, taxes, refunds, total), each with `key`, `label` and `value`, without the payment method |
| `items`, `items_count` | The product lines, see below, and the number of items |
| `payment_method` | The payment method's title |
| `email`, `first_name` | The billing email and first name |
| `addresses` | Billing, then shipping when the order ships to a different address: `address_type` (`billing` or `shipping`), `is_billing`, `is_shipping` and `lines` (each with `text`) |
| `billing_lines`, `shipping_lines`, `has_shipping_address` | The same addresses as lines of text, and whether there is a shipping address |
| `customer_note` | The note the customer left at checkout |
| `updates` | The shop's notes to the customer, oldest first, each with `date` and `text` |
| `url`, `can_view` | The order in the account, and whether the visitor is the logged-in customer who may open it there |

Each line in `woo.order.items` has `item_id`, `name`, `quantity`, `product_id`, `variation_id`, `total` and `total_amount`, `image` (as on products), `meta` (the variation and what extensions attach, as one line of text, such as `Color: Blue, Size: M`) and `quantity_note` (what extensions add next to the quantity, such as Germanized's labels).

```html
{#if woo.order}
  <h1>Order {woo.order.number}</h1>
  {#loop woo.order.items as line}
    <p>{line.quantity} × {line.name} – {line.total}</p>
  {/loop}
  {#loop woo.order.totals as row}
    <p>{row.label}: {row.value}</p>
  {/loop}
  {#if woo.order.needs_payment}
    <a href="{woo.order.pay_url}">Pay now</a>
  {/if}
{/if}
```

Hook blocks for WooCommerce's order hooks run with the same order, and inside these loops with the line or the address. See [Hook block](./woocommerce.md#hook-block).

### The email check

When WooCommerce wants a returning guest to confirm the order's email, `woo.order` is empty and `woo.order_check` holds what the form needs: `nonce`, `is_wrong` (the email entered last did not match) and `login_url`. Otherwise `woo.order_check` is empty. The form posts to the same page:

```html
{#if woo.order_check}
  <form method="post">
    <input type="hidden" name="check_submission" value="{woo.order_check.nonce}" />
    {#if woo.order_check.is_wrong}<p role="alert">That email address does not match this order.</p>{/if}
    <label for="order-email">Email address</label>
    <input type="email" id="order-email" name="email" autocomplete="email" required />
    <button type="submit" name="verify" value="1">Show my order</button>
  </form>
  <a href="{woo.order_check.login_url}">Or log in to your account</a>
{/if}
```

## Product loops

The **Products** loop type in the **WooCommerce** group (`woo-products`) lists products. Every item carries `item.woo`. All arguments are optional; without any, the loop lists the catalog.

| Argument | Meaning |
| --- | --- |
| `mode` | `custom` (default) or `inherit`: on shop, category and search pages, use the page's own products with WooCommerce's sorting, filters and paging |
| `per_page`, `page`, `offset` | Paging; `per_page` defaults to 12, `-1` for all |
| `orderby`, `order` | `menu_order`, `date`, `title`, `price`, `price-desc`, `popularity`, `rating`, `rand`, `id` |
| `category`, `tag`, `brand`, `type`, `stock_status` | Slugs, as a string, a comma list or a list |
| `attribute` | For example `{ "pa_color": ["blue"] }` |
| `on_sale`, `featured` | Booleans |
| `price_min`, `price_max` | Numbers |
| `include`, `exclude` | Product IDs |
| `relation` with `product_id` | `related`, `upsells`, `cross_sells` (without `product_id`: the cart's cross-sells) or `children` |
| `include_in_cart` | With the cart's cross-sells: also list those the cart already holds, which WooCommerce leaves out. For order bumps, see [Cart and checkout](./cart-and-checkout.md#your-own-order-bump) |
| `respect_visibility` | `true` (default) leaves out products whose catalog visibility hides them from the shop. `false` lists them too. "Hide out of stock items" applies either way, unless you set `stock_status` |

Arguments take loop parameters, so one loop serves many places. A loop with `include: "$ids"` shows the products you pass in:

```html
{#loop productList($ids: '90,87,86') as part}
  <a href="{part.permalink.relative}">{part.title} – {part.woo.price}</a>
{/loop}
```

Catalog visibility and the shop's "Hide out of stock items" setting apply. A limiting argument (`include`, `relation`, `on_sale`) that matches nothing returns no products, never all of them.
