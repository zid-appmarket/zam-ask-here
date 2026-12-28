---
# Synced from https://docs.zid.sa/conversion-tracking-server-side-tagging-ad-platforms-2560255m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-conversion-tracking-server-side-tagging-ad-platforms
title: "Conversion tracking (server-side tagging, ad platforms)"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/conversion-tracking-server-side-tagging-ad-platforms-2560255m0
tags: [from-docs-site, partner-docs]
language: en
---

> Conversion tracking (server-side tagging, ad platforms) - Zid Docs
# Conversion tracking (server-side tagging, ad platforms)

Send a store's shopping and purchase events to analytics and ad platforms, from the shopper's browser, from your server, or both: server-side tag containers, conversion APIs, attribution and customer data platforms. This guide covers how your code gets onto the storefront, the events it receives, the order data your server receives, attribution, and how to avoid counting a sale twice. It does not cover your own tag container or the ad platforms' APIs.

## Five facts that shape every design #

Fact What it means for you

Your code reaches the storefront as an app script One JavaScript file per app per store, hosted by you and loaded on every page. Scripts from partners Zid has not marked as trusted wait for Zid's review

The storefront calls your code on shopping events Purchase, product view, add to cart, remove from cart and start checkout call the event scripts you register

Order webhooks carry attribution `order.create` and the other order events send the full order, including `marketing_source` (UTM values, ad click IDs and the click timeline) and the customer's email and mobile

Zid already sends some events server-side Zid's own Meta, TikTok and Snapchat apps send storefront events from Zid's servers to those platforms' conversion APIs

The storefront sets no consent signals It does not show a cookie banner or set Google consent mode. If your setup needs consent, your script handles it

## Choose your setup #

Setup How it works Use it for

**Browser to your container** Your app script loads your tag loader, ideally from a subdomain of the merchant's own domain, and forwards the storefront events to your container Funnel events (product views, carts, checkout), analytics

**Server from orders** Your server receives the order webhooks and sends purchases and refunds to the platforms Purchases that must count even when the shopper never reaches the order confirmation page

**Both (recommended)** Browser events for the funnel; order webhooks for purchases and refunds, matched to the browser purchase by order ID Complete funnels with reliable purchase counts

## Set up, step by step #

1 .

**Create the app** with **Extra Addons** (Read and Write) for the app script and **Orders** (Read) for orders. See Credentials, scopes and the install journey .

2 .

**Register the script** on each store with Create app script : the `https` URL of your file. Read `status` in the response: `2` is live, `0` waits for Zid's review. One script per app per store; put everything in that file.

3 .

**Register the event scripts** once, with the `*_event` fields of the same call. They belong to your app, not to one store: a change applies to every store that has the app. See App scripts .

4 .

**Subscribe to order webhooks** with Create webhook : `order.create`, `order.payment_status.update`, `order.status.update` and `order.refund.create`, sent to your server or to the merchant's tag container. Build the receiver as described in Webhook receiver .

5 .

**Use the merchant's own domain** for first-party collection: the merchant adds the DNS record for your subdomain with whoever manages their domain's DNS, then your script loads from it.

6 .

**Match purchases** sent from the browser and from webhooks by the order ID, so the platforms count each sale once.

## Storefront events #

Event script Called when Common platform event

`purchase_event` The order confirmation page loads `purchase`

`product_details_event` A product page is viewed `view_item`

`add_to_cart_event` A product is added to the cart `add_to_cart`

`remove_from_cart_event` A product is removed from the cart `remove_from_cart`

`start_checkout_event` Checkout starts `begin_checkout`

The parameters each event receives (order, items, cart, product) and the logged-in customer object (`window.customer`, with name, email and mobile) are described on the StoreFront Events page in the Apps tab.

If the merchant also uses Zid's Google Tag Manager app, that container reads `window.gtmDataLayer`. Anything pushed to `window.dataLayer` is forwarded to it, so a push from your script also reaches the merchant's own container.

## Attribution and customer matching #

The order, in the webhook and in View order , carries `marketing_source`:

`utm_source`, `utm_medium`, `utm_campaign` and the other UTM values of the visit that led to the order;

`click_ids`: the ad click IDs by network, such as Google's `gclid`, Meta's `fbclid` and TikTok's `ttclid`;

`click_timeline`: the first and last ad click and every click in between, each with its network, parameter, value and time;

`referer`: the source Zid credits the order to.

The storefront keeps these in first-party cookies for 30 days and attaches them when the order is confirmed. For matching, the order carries the customer's name, email and mobile; hash them as each platform requires before you send them. The fields are described in Order fields reference .

## Counting each sale once #

Two senders double the count

Zid's own Meta, TikTok and Snapchat apps already send events server-side. If the merchant uses one of them and your setup sends the same events to the same ad account, each sale is counted twice. The storefront events do not carry Zid's event ID, so the platforms cannot remove the duplicates.

For Meta, TikTok and Snapchat, agree with the merchant which sender owns each ad account: Zid's app or yours.

Between your own browser and server events, use the order ID as the event ID (or `transaction_id`) for the purchase, so each platform keeps one.

Send refunds and cancellations from `order.refund.create` and `order.status.update`, with the same order ID.

## When a purchase is a purchase #

`order.create` fires when the order is placed. Its `payment_status` can still be `pending`, for example for cash on delivery or bank transfer; `order.payment_status.update` follows when it is paid.

Decide with the merchant whether a purchase counts when the order is placed or when it is paid, and send the same order ID either way.

`purchase_event` runs only when the order confirmation page loads in the shopper's browser. If the shopper never reaches it, for example after leaving the payment page, the webhook still arrives.

Point-of-sale sales are orders too (`source_code` `pos`). Leave them out of online conversions unless the merchant wants them; see Point-of-sale orders .

## FAQ #

Can I add my own tag container to the storefront?

Why does my purchase event not fire for some orders?

Can I get the ad click IDs and UTM values of an order?

Do my event scripts change on every store when I update them?

Can my app change the store's caching or proxy settings?

Does Zid set Google consent mode?

Previous

Overview
