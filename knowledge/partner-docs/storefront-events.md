---
# Synced from https://docs.zid.sa/storefront-events-2566437m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-storefront-events
title: "Storefront events"
product: theme_market
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/storefront-events-2566437m0
tags: [from-docs-site, partner-docs]
language: en
---

> Storefront events - Zid Docs
# Storefront events

The storefront runs your event snippets when a shopper views a product, changes the cart, adds to the wishlist, starts checkout or buys. This page explains how your code receives the event's data, when each event fires, and what the data contains. To add a snippet, see Add scripts and snippets .

## How your snippet receives the data #

For each event, the storefront builds one function from the snippets of **every app** installed on the store, and calls it when the event happens. Your code runs inside that function, and the event's data is a variable with a fixed name:

Location Function the storefront calls Variable your code reads

**Product details event** `productDetailsEvent` `productViewd`

**Add to cart event** `addToCartEvent` `productCart`

**Remove from cart event** `removeFromCartEvent` `productCart`

**Add to wishlist event** `addToWishlistEvent` `productWishlist`

**Start checkout event** `startCheckoutEvent` `cart`

**Purchase event** `purchaseEvent` `transactionItems`

`productViewd` is spelled that way: use it exactly.

So with two apps installed, the add-to-cart function the storefront runs is, in effect:

```
``
```

The storefront puts `;` after each app's snippet, so a snippet that does not end with one cannot run into the next. If you build these functions yourself, for example in a mobile app's hidden page, separate the snippets with `;` the same way.

## Rules for event snippets #

Because every app's snippets share one function, a mistake in yours can stop other apps' code, and theirs can stop yours.

1 .

**Wrap your code in a function**, so your variable names cannot clash with another app's. Two apps declaring the same `const` or `let` name break the whole page's events.

2 .

**Catch your own errors**, and never `return` or `throw` at the top level: that skips the apps after yours.

3 .

**Check before you read**: fields can be missing or `null`.

4 .

**No `<script>` tags** in event snippets.

5 .

**Never assign these functions yourself** (`window.addToCartEvent = ...`) from a script: that replaces every app's snippets for the event.

6 .

**Keep it short and quick**: hand the data to your library and return.

A safe template:

```
``
```

Load `myApp` itself with a **Document head** snippet or your script file.

## Product details event #

**Fires:** once when a product page or a product landing page loads. Choosing another variant on the page does not fire it again.

`productViewd`:

Field Type Value

`id` string The product ID (the parent product's ID for a variant), with dashes

`name` string The product name, cut to the first 50 characters

`price` number The sale price when there is one, otherwise the price

`sku` string The SKU

`category` string or null The name of the product's first category

`position` number or null The product's display order

## Add to cart event #

**Fires:** when a product is added to the cart, and when a cart line's quantity is increased (with the increase as `quantity`).

`productCart`: the fields of `productViewd`, plus `quantity` (number added). On stores with Theme Market themes, `price` is the **regular** price, not the sale price.

## Remove from cart event #

**Fires:** when a product is removed from the cart, and when a cart line's quantity is decreased (with the decrease as `quantity`).

`productCart`: as for add to cart. Removing a whole line reports `quantity: 1` whatever the line held. Emptying the cart in one go fires nothing.

## Add to wishlist event #

**Fires:** when a product is added to the wishlist, once per product. **Only on stores with Theme Market themes.**

`productWishlist`: `id`, `name`, `sku`, `price` (sale price when set), `currency`, `category`, and `quantity` (always `1`).

## Start checkout event #

**Fires:** once when the checkout page opens. If the shopper's cart changes to another cart during checkout, it fires again for that cart.

`cart` is the cart as the checkout holds it. The main fields:

Field Value

`id`, `session_id` The cart ID

`products` The cart lines: `id`, `product_id`, `parent_id`, `name`, `sku`, `price`, `sale_price`, `currency`, `quantity`, `category`

`products_subtotal` Subtotal of the products

`totals` Lines of the summary: `code`, `title`, `value`, `value_string`

`currency` `code` and `cart_currency.code`

`coupon` The applied coupon's `code`, if any

On the new checkout your snippet runs a moment after the page appears, once the checkout has rendered.

## Purchase event #

**Fires:** once per order, on the order confirmation page, in the browser that placed the order. Reloading the page or opening it again later does not fire it again, and it does not fire for orders placed elsewhere (another device, the merchant's dashboard, a marketplace). To receive **every** order, use the order events webhooks.

If the payment went through but the shopper did not come back from the payment page, the new checkout finds the order and opens its confirmation page, and the event fires there. An unpaid SADAD order does not fire it.

It does not fire when the confirmation page gets the order more than 24 hours after it was placed (for a SADAD order, after the bill was paid, when that is later), even if it was never sent.

If the page cannot reach the store to get the order, it tries again after 2 seconds and then after 5 more.

The data in `transactionItems` depends on the store's theme. Handle both:

**Stores with Theme Market themes:** one object.

Field Value

`transaction_id` The order ID

`value` The order total

`currency` The currency code, for example `SAR`

`items` One entry per product: `item_id`, `item_name`, `item_sku`, `price` (sale price when set), `quantity`, and `item_category` when known

`order` The full order

**Stores with older themes:** an array, one entry per product.

Field Value

`id` The order ID

`product_id` The product ID, with dashes

`name`, `sku`, `category` The product's name, SKU and first category

`price`, `quantity`, `total` Unit price, quantity and line total

`currency` The currency code

`order.total` The order total

```
``
```

## Events you cannot add a snippet to #

Category and search result views (view item list), taps on a product in a list (select item), cart page views, and the shipping and payment steps of checkout go only to the store's own pixels (Meta, Snapchat, TikTok, Google). There is no snippet location for them.

## FAQ #

### My purchase snippet did not run when I reloaded the confirmation page. #

That is expected: it runs once per order, in the browser that placed it. Place a new test order on a development store to test again.

### My purchase snippet did not run for an order I opened a day later. #

The purchase event fires only within 24 hours of the order (for SADAD, of the bill's payment), so that ad networks do not count one sale twice. Test with a new order.

### Why is `price` different in the product view and the add-to-cart event? #

The product view reports the sale price when there is one. On Theme Market themes, add to cart and remove from cart report the regular price.

### Can I tell which app's snippet broke the events? #

Open the browser console on the store: a syntax error in the inline script that defines these functions means one snippet is invalid. Follow the rules above so it is never yours, and see Troubleshooting .

Previous

Add scripts and snippets

Next

Store context in JavaScript
