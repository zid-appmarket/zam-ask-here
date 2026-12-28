---
# Synced from https://docs.zid.sa/store-2537167m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-store-f37689
title: "Store"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/store-2537167m0
tags: [from-docs-site, partner-docs]
language: en
---

> Store - Zid Docs
# Store

The Store section returns what an app needs to know about the store itself: its identity and settings, the theme's home sections, app scripts, the WhatsApp chat button, shipping and payment information, and the closed-store sign-up. It does not cover the catalog, the cart or the shopper's account.

## Choose where to start #

Task Start here The one thing to know

Name, logo, languages, markets, menus, feature switches Get store settings Call it at start and when the language or market changes.

Lay out the home screen like the website Get theme section settings Only `template=home`; section keys depend on the theme.

Run the store's app and tracking scripts Get app scripts It only returns the scripts; your WebView runs them.

Show a WhatsApp chat button Get WhatsApp widget Show it only when `status` is `enabled` and a number is set.

A delivery and payment info screen Get shipping and payment info The list includes methods switched off (`enabled: false`).

Closed store: "tell me when it opens" Ask to be notified when the store opens Offer it only when `notify_customer` is `true`.

## Usual order of calls #

1 .

Get store settings when the app starts. Build the language and market picker from `languages` and `countries`, and read the closing settings in `settings.general.availability` before showing the catalog.

2 .

Get theme section settings with `template=home` to build the home screen. Show the `components` in order and skip those with `display: false`.

3 .

Get app scripts if your app runs the store's app scripts in WebViews.

4 .

Get WhatsApp widget if your app shows a chat button.

5 .

Later, on demand: Get shipping and payment info for an information screen, and Ask to be notified when the store opens on the closed-store screen.

The full start-up sequence of an app is in Mobile apps .

## Rules across the section #

**No login needed.** Every call works for guests and logged-in shoppers alike. Send the shared `session` cookie and `Zid-Client-Platform: mobile-app` as on every call; see Requests and sessions .

**Language and market.** Store settings, theme sections and shipping and payment info answer in the language of `Accept-Language`, with amounts in the currency of its market. Fetch them again when the shopper changes either.

**Caching.** Store settings and theme sections rarely change: cache them for the app session. Changes the merchant makes to the WhatsApp button can take a few minutes to appear.

**Fields beyond this reference.** The settings body also carries fields used by the store's own web pages. Rely only on the documented ones; the others may change without notice.

### Feature switches #

Store settings tell your app which features the store has on. Check them before showing a screen whose calls would otherwise fail or return nothing:

Switch in `settings` What it gates

`products.wishlist_enabled`, `reviews_enabled`, `questions_enabled` Wishlist, product reviews and product questions

`blog.is_enabled` The blog; see Content

`brands.is_enabled` The brands page

`checkout.is_customer_wallets_enabled`, `is_customer_referral_enabled`, `is_loyalty_enabled` Wallet, referrals and loyalty points

`checkout.is_buy_as_a_guest_enabled`, `reorder_enabled`, `is_gift_order_enabled` Guest checkout, reorder and gift orders

`products.filter_by_city`, `zones` How the delivery location is chosen; see Delivery area

Closed stores

Read `settings.general.availability` rather than working out the schedule yourself: `closed_now` says whether the store is closed at this moment, and `is_store_browsable` is `false` only while the whole store is closed. With `closing_type` `orders_hold`, shoppers can browse but cannot order.

## FAQ #

How does my app know which features to show?

What should my app show when the store is closed?

Can I build my home screen from the store's theme?

Why does the payment methods list include methods the store does not offer?

Previous

Tracking and storefront events

Next

Ask to be notified when the store opens
