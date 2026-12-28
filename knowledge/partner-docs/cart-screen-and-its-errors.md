---
# Synced from https://docs.zid.sa/cart-screen-and-its-errors-2542215m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-cart-screen-and-its-errors
title: "Cart screen and its errors"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/cart-screen-and-its-errors-2542215m0
tags: [from-docs-site, partner-docs]
language: en
---

> Cart screen and its errors - Zid Docs
# Cart screen and its errors

How to build the app's cart screen: which call gives the lines and totals, how quantity changes and removals work, and what to do with each error a cart call can return. The calls themselves are described in Cart .

## Show the cart #

1 .

Call Get cart when the screen opens. Draw one row per entry in `products`, and the summary from `totals`: each entry has a `title` in the request's language and a formatted `value_string`, in display order. `total` is the entry to show as the amount to pay.

2 .

Change a line's quantity with Update cart item (form-encoded `quantity`) and remove a line with Remove cart item . Both take the line's `products[].id`, not the product ID. Sending `quantity` `0` also removes the line; the response then has `item` `null`.

3 .

After every change, call Get cart again. Add, update and remove return only the changed line (`item`) and the number of lines (`cart_items_quantity`), not the new totals. Apply coupon, Add gift card and Redeem points return no body at all.

4 .

Before opening checkout, call Refresh cart products when a line has `is_product_price_updated` `true`, or when the cart sat for a while. It brings the lines up to date with the products' current data, such as a new price, and returns the whole updated cart, so you can redraw the screen from its response.

5 .

Open checkout as in step 5 of Mobile apps .

Refresh cart products and Duplicate cart return the cart without the store's extra discount rules. If your screen shows offers such as free shipping progress from `discount_rules`, call Get cart after them instead.

## Lines with a problem #

A line can go wrong after it was added: the product was unpublished or deleted, it sold out, or its stock dropped below the line's quantity. Get cart still returns the line, with:

Field Meaning

`is_original_product_available` `false` The product was unpublished or deleted

`is_original_quantity_finished` `true` The product is out of stock

`is_requested_quantity_enough` `false` Stock is lower than `quantity`; `original_product_quantity` is what is left

`is_product_price_updated` `true` The price changed since the line was added

For the first three, `error_message` holds the text to show under the line, in the request's language (empty otherwise). It can contain `<br/>` line breaks. Offer to remove the line, or to lower the quantity to `original_product_quantity`. For a changed price, call Refresh cart products and show the new price.

The cart never takes more than the stock: Add cart item or Update cart item with a quantity above it fails with `ERROR_CART_PRODUCT_QTY_NOT_ENOUGH` and leaves the line as it was, so put your quantity picker back to the old value.

## What to show the shopper #

Errors from cart calls have the shape `{"message": {"code": "...", "name": "...", "description": "..."}}` (see Responses and errors ). Match on `code`, and show:

the first entry of `message.validations[].errors` when there is one (it names the problem with the value), else `message.description`. `name` is a short title such as "Sorry".

the text in the language of the request when the store offers it, else in the store's default language.

your own text for a `422` with a `detail` list (a value of the wrong type, written for developers), and for a `500`.

Error What the app does

`ERROR_CART_IS_RESERVED` (`400`) Repeat the call once; see below

`ERROR_CART_HAS_ORDER` (`400`) or `ERROR_CART_NOT_FOUND` (`404`) The session dropped the cart; see below

`ERROR_CART_PRODUCT_QTY_NOT_ENOUGH` (`400`) Show `description`; keep the old quantity

`ERROR_POPUP_BACK` (`400`) Show `description` and reload with Get cart: the line is gone, or a per-order limit was hit

`ERROR_POPUP_OK` (`400` or `422`) Value refused, such as a quantity below 1: show the message

`ERROR_SESSION_MISSING` (`401`) Gift card for a guest: send the shopper to log in

`{"message": "Store not found"}` (`404`) Wrong store domain; not a cart problem

The stock code also comes in forms ending `_FOR_DESTINATION` and `_FOR_LOCATION` when the product cannot be served from the shopper's delivery location; treat them the same way.

## The cart is reserved #

`ERROR_CART_IS_RESERVED` means a payment was started for this cart in the checkout page (Get cart shows `is_reserved` `true`), so the cart is locked. When a call that changes the cart gets this error, the session is moved to an editable copy of the cart in the same response: keep that response's `Set-Cookie` like any other, then:

For Add cart item, Apply coupon, Redeem points and the other calls without a line ID, repeat the call once.

For Update cart item and Remove cart item, call Get cart first. The copy has new line IDs: find the line by `product_id` and repeat the call with its new `id`.

Then call Get cart and draw the screen from it.

If the repeated call fails with `ERROR_CART_IS_RESERVED` again, show `description` and stop.

Switch before the shopper edits

When Get cart returns `is_reserved` `true` (for example after the shopper closed the checkout WebView on the payment step), call Duplicate cart right away and draw the screen from its response. The shopper's first change then works without an error. Duplicate cart answers `400` `ERROR_POPUP_OK` for a cart that is not reserved.

## The cart became an order #

`ERROR_CART_HAS_ORDER` (`400`) or `ERROR_CART_NOT_FOUND` (`404`) means the cart no longer exists as a cart, for example because the shopper paid for it. The session forgets it in the same response, so there is nothing to clean up:

1 .

Do not repeat the call.

2 .

Call Get cart: it returns an empty cart with an empty `id`. Show the empty cart screen.

3 .

The next Add cart item starts a new cart.

A shopper who chose SADAD in checkout gets the order as soon as the bill is issued, before paying it. The next Get cart then returns an empty cart and the session forgets the old one, even when the shopper closed the WebView on the bill page: show the order with Get order rather than the old cart.

You can also start over on purpose with Delete cart : the session forgets the cart for this market, and the next cart call starts a new one.

## FAQ #

Why doesn't the total change after Update cart item?

After an ERROR_CART_IS_RESERVED, the repeated Update cart item still fails. Why?

The shopper placed an order in checkout. Why is the cart screen empty now?

Can I show description and error_message to the shopper as they are?

What happens if the shopper picks more than is in stock?

Previous

Buy now

Next

Language, market and delivery location
