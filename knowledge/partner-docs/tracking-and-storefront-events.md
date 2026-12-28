---
# Synced from https://docs.zid.sa/tracking-and-storefront-events-2553637m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-tracking-and-storefront-events
title: "Tracking and storefront events"
product: theme_market
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/tracking-and-storefront-events-2553637m0
tags: [from-docs-site, partner-docs]
language: en
---

> Tracking and storefront events - Zid Docs
# Tracking and storefront events

## How it works on the website #

Each tracking app the merchant installs gives the store two things: a script file, and a short piece of code (a snippet) for each event it wants. When a shopper does something on a page, the page calls that event's snippets with the details. Nobody writes any code for this. The fields of each event's data, and how apps add snippets, are in Storefront events .

Event Fired by the website when the shopper Data the snippets get

Product view Opens a product page `productViewd`

Add to cart Adds a product `productCart`

Remove from cart Removes a product `productCart`

Add to wishlist Adds a product to the wishlist `productWishlist`

Start checkout Opens checkout `cart`

Purchase Reaches the order's thank-you page `transactionItems`

The page also loads the store's own pixels (Meta, Snapchat, TikTok, Google) and fires the same events to them.

## What changes in a mobile app #

Your product and cart screens are native: they call the API and never load one of the store's pages, so nothing fires. The pages you open in a WebView are the store's own pages, so they still fire by themselves.

Shopper action Happens in Fires by itself? What you do

Views a product Your screen No Step 3

Adds or removes a cart item Your screen No Step 3

Adds to the wishlist Your screen No Step 3

Starts checkout Checkout page (WebView) Yes Nothing

Buys Thank-you page (WebView) Yes, once the page has finished Step 2

## Step 1: Say that the requests come from your app #

Send `Zid-Client-Platform: mobile-app` on every API call and every WebView page load, as described in Mobile apps . Why: without it the store ignores your language and market choice, and orders placed in your app are not recorded as app orders, so the merchant cannot tell how much the app sells.

## Step 2: Let the thank-you page finish #

After payment, checkout moves to the thank-you page (`/order-completed/<order_code>/invoice`). That page sends the purchase: once it has loaded, it asks the store for the order, then fires the store's pixels and the apps' purchase snippets. It does this only once per order. If it cannot reach the store, it tries again after 2 seconds and then after 5 more.

If the payment went through but the shopper did not come back from the payment page, the new checkout finds the order and opens its page, which sends the purchase as usual. An unpaid SADAD order is not sent.

The purchase is not sent when the page gets the order more than 24 hours after it was placed (for a SADAD order, after the bill was paid, when that is later).

Read `<order_code>` from the address as soon as the page is reached, and show the order with Get order when the shopper comes back.

Leave the thank-you page on screen and let the shopper close it with your own Done or Close button. Do not close the WebView or navigate away by yourself when the address appears.

Closing too early loses the sale

If your app closes the WebView as soon as the thank-you address appears, the page may not have sent the purchase yet. The merchant's ads then never see that sale, and it cannot be sent again later.

## Step 3: Fire the events of your native screens #

You reproduce what the website does: one hidden page that holds the tracking apps' scripts, and a call into it each time the shopper does something on a native screen.

### Build the hidden page #

Call Get app scripts and Get store settings (for the store's `uuid`). Build one HTML page, in this order, inside `<head>`:

1 .

These lines, which the apps' scripts expect to find:

```
``
```

2 .

One `<script async src="...">` per entry in `external_scripts`, with this address: `<url>?v=<version>&store=<store uuid>&vitrin=true`.

3 .

The snippets under `app_scripts_bundle.scripts.global_head_script`, then those under `head`, as they are (they are complete `<script>` tags).

4 .

One function per event, holding that event's snippets (found under `app_scripts_bundle.scripts`). The function's name and its parameter's name are fixed, because the snippets use them:

Snippets under Function Parameter

`product_details_event` `productDetailsEvent` `productViewd`

`add_to_cart_event` `addToCartEvent` `productCart`

`remove_from_cart_event` `removeFromCartEvent` `productCart`

`add_to_wishlist_event` `addToWishlistEvent` `productWishlist`

```
``
```

Put `;` after each snippet, as the website does. A snippet that does not end with `;` would otherwise run into the next one and break the whole function.

Leave out `purchase_event` and `start_checkout_event`: the checkout and thank-you pages fire those.

Load the page in a WebView that the shopper never sees, with the store's address (`https://<store-domain>/`) as its base address and your shared cookie store. Load it when the app starts and keep it while the app is open.

### Send an event #

When the shopper does something on a native screen, run one line of JavaScript in the hidden page, for example:

```
``
```

Fill the object from the response you already have, the way the website does:

Field Product view (from Get product ) Cart events (from the cart line) Wishlist

`id` `parent_id` if set, else `id` `parent_id` if set, else `product_id` As for product view

`name` `name`, first 50 characters `name`, first 50 characters As for product view

`price` `sale_price` if set, else `price` `price` As for product view

`sku` `sku` `sku` `sku`

`category` Name of the first entry in `categories`, or `null` Name of the product's first category, or `null` As for product view

`position` `display_order` The product's `display_order`, or `null` Not sent

`quantity` Not sent The quantity added or removed `1`

`currency` Not sent Not sent `currency`

Write IDs with dashes (`4fbda7c9-3cd1-...`). Call the function only if it exists: a store whose apps do not track an event has no function for it.

### Which events carry the cart ID #

Only **start checkout**. It fires on the checkout page in your WebView and passes the whole cart, so `cart.id` reaches the tracking apps as on the website. The product view, cart and wishlist events carry product fields only, and the purchase event carries the order ID (`transaction_id`) with no cart ID. You can add your cart ID to the objects you send from the hidden page, but the apps' snippets read only the fields in the table above, so they ignore it. To link a purchase to a cart, use the order ID.

## What the hidden page does not cover #

**The store's own pixels.** The website also fires the merchant's own Meta, Snapchat, TikTok and Google pixels and sends a server copy of each event to them. The hidden page runs only the tracking apps' scripts. If the merchant wants those networks to see app activity, add the networks' own mobile SDKs to your app.

**Who the shopper is.** The events carry no shopper details and no ad click ID, so the networks match fewer app shoppers to ads than web shoppers.

**List views and product taps** (view item list, select item) have no app snippet; the website sends them only to the store's own pixels.

## Telling app orders apart #

Orders placed in your app, with the header from step 1, are recorded with the mobile app as their source. Tracking apps that need every purchase, including those from apps, can also use the order webhooks of the Merchant API, which do not depend on any page.

## FAQ #

Do I have to build the hidden page?

Can I call the snippets directly in my app's code instead of a WebView?

The shopper closed the app on the thank-you page right after paying. Is the purchase lost?

The shopper opened the thank-you page a day after buying. Why was no purchase sent?

Is start checkout tracked when I open checkout?

Previous

Product options and input fields

Next

Overview
