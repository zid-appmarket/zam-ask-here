---
# Synced from https://docs.zid.sa/mobile-apps-2541931m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-mobile-apps
title: "Mobile apps"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/mobile-apps-2541931m0
tags: [from-docs-site, partner-docs]
language: en
---

> Mobile apps - Zid Docs
# Mobile apps

How a native app for a Zid store fits together: which screens call the API, which open the store's web pages in a WebView, and how the two share one shopper session. This page is the whole journey; the pages under it are recipes for single tasks.

## Choose where to start #

Task Start here The one thing to know

Set up the app's session The rule that makes it work, below One cookie store per store, shared by the API client and every WebView

Choose language, market and delivery place Language, market and delivery location The store's pages do not read `Accept-Language`; open them through the locale page

Show options and input fields on a product Product options and input fields Add the chosen variant's ID, never the parent's

Build the cart screen Cart screen and its errors Call Get cart again after every change

Log in, buy as a guest, log out Login, guest and logout Log out in the WebView, not only through the API

Buy one product straight away Buy now It empties the cart first

Keep the merchant's ads and tracking working Tracking and storefront events Native screens fire nothing by themselves

Check out 5. Checkout in a WebView, below The order exists when the WebView reaches `/order-completed/<order_code>/invoice`

## The rule that makes it work #

Your API client and every WebView you open must share **one cookie store per store**, and send `Zid-Client-Platform: mobile-app` on every request, including WebView page loads. The `session` cookie then carries the same shopper and cart on both sides: items added through the API appear in the checkout page, and a login done in the login page is seen by the API. See Requests and sessions .

Screen How

App start, home, catalog, product, reviews API

Delivery location API

Cart API

Login and registration WebView: `/auth/login`

Checkout and payment WebView: `/checkout`

Order placed WebView reaches `/order-completed/{order_code}/invoice`

Orders, returns, account, addresses, wishlist, wallet API

Logout WebView: `/auth/logout`

All paths are on the store's domain.

## 1. Start the app #

1 .

Create the cookie store for the store's domain.

2 .

Get store settings for the store's name, languages, countries and contact details.

3 .

Get theme section settings with `template=home` to lay out the home screen from the store's theme sections.

4 .

Get app scripts if your app runs the store's app scripts in a WebView.

5 .

Get login status to know whether to show the account screens.

Cache the settings and theme sections for the app session.

## 2. Language, market and delivery location #

Send `Accept-Language` (`ar-SA`, `en-AE`, …) on every call to choose the language and the market; prices and currency follow the market. When the store delivers by city, call Set delivery location when the shopper picks where to deliver: the product lists then follow that place. How the choices interact, and how to keep the store's pages in the same market, is in Language, market and delivery location .

## 3. Browse and build the cart #

Use Catalog and Reviews and questions for the product screens, and Cart to add items, apply a coupon, a gift card or loyalty points. The cart is created by the first call that needs one and lives in the session. For products with options or input fields see Product options and input fields ; for the cart screen and its errors, Cart screen and its errors .

## 4. Login in a WebView #

Open `https://<store-domain>/auth/login?redirect_to=<path>` in a WebView that shares your cookie store. `<path>` is a path on the store's domain that your app recognises, for example `/account/`. The shopper logs in or registers there; on stores that use Zid's shared login, the page passes through Zid's login domain and comes back. When the WebView reaches `<path>`, close it and call Get login status : `is_authenticated` is `true`, and the shopper's cart is kept.

Prefilling the phone number or email, guest checkout, and what to do when the shopper closes the WebView early are in Login, guest and logout .

## 5. Checkout in a WebView #

When the shopper taps checkout, open `https://<store-domain>/locales/<language>-<country>?redirect_to=/checkout` in a WebView that shares your cookie store, with the same value you send in `Accept-Language` (for example `en-sa`). The store's pages do not read `Accept-Language`, so this keeps checkout in your app's language and market. The page shows the cart your app built and takes the shopper through address, shipping, payment and confirmation. If the shopper is not logged in, it sends them to the login page, or to the guest checkout on stores that send guests straight there, and then returns to checkout.

The order is placed when the WebView reaches a path containing `/order-completed/<order_code>/invoice` (a language prefix such as `/en` may come first). Read `<order_code>` from the path and show the order with Get order when the shopper comes back. Leave the thank-you page on screen until the shopper closes it: it sends the purchase to the merchant's tracking after it loads, and closing it early loses that sale in the merchant's ads (see Tracking and storefront events ).

Payment pages

During payment the WebView may visit the payment provider's pages and come back to the store's domain. Let those navigations happen inside the WebView; do not open them in an external browser, or the session is lost.

## 6. After the order #

Use Orders and returns for order details, reviews, reorder and return requests, and Account for the profile, addresses, order list, wishlist, wallet and referrals.

## 7. Logout #

Open `https://<store-domain>/auth/logout` in the WebView and close it when it reaches the store's home page. Logging out only through the API leaves Zid's shared login signed in; see Login, guest and logout .

## FAQ #

Why can't my app log the shopper in or place the order through the API?

How do I know the order was placed?

The shopper closed the checkout WebView. Is the cart lost?

Do I need anything special for the WebView?

Previous

Headless web

Next

Buy now
