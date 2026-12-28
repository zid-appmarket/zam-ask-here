---
# Synced from https://docs.zid.sa/troubleshooting-2566439m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-troubleshooting
title: "Troubleshooting"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/troubleshooting-2566439m0
tags: [from-docs-site, partner-docs]
language: en
---

> Troubleshooting - Zid Docs
# Troubleshooting

Find your symptom, check the causes in order, and test again on a development store with a fresh page load. Open the browser's developer tools on the store: the console shows errors from snippets, and the network tab shows whether your script file loaded.

## Check first #

1 .

Your app is **installed** on the store you are testing.

2 .

Your app has the **Extra Addons** scope (`third_js_write`) set to **Read and Write**: see Add scripts and snippets .

3 .

You clicked **Save snippets**, and, for a published app, Zid **approved** the change.

4 .

You waited for the change to appear: up to 30 minutes on Theme Market themes, up to 24 hours on older themes.

## My snippet or script does not run at all #

Cause How to tell Fix

Not saved, or waiting for review The dashboard shows a draft or **Changes under review** Click **Save snippets**; for a published app, send the change for review and wait for the approval email

The change has not reached the store yet It was saved or approved recently Wait (see Check first ) and load the page again

Your script file is waiting for review or was rejected List app scripts shows `status` `0` or `3` Wait for Zid's review, or fix and create it again

You updated your script file through the API `status` went back to `0` An update usually sends it to review again. Change your file on your server instead of calling Update app script

Your script URL has its own query string The network tab shows a broken address Use a URL without `?...`: Zid adds its own parameters

The store's theme is missing the code that loads apps' snippets and scripts Nothing from any app runs on that store, on every page Tell the merchant to contact the theme's developer; this only happens with custom themes

Your code runs before the page is ready Errors such as "Cannot read properties of undefined" Wait for what you need: `window.customerAsync`, `DOMContentLoaded`, or the event itself

## Events stopped for every app on the store #

One snippet broke the function that holds all apps' snippets for an event. Look in the console for a `SyntaxError`.

Cause Fix

A syntax error in a snippet Fix the code. The dashboard checks event snippets, but code sent through the API is not checked

Two apps declare the same `const` or `let` name in the same event Wrap your code in `(function () { ... })();`

A snippet throws an error or uses `return` at the top level Wrap your code in a function with `try { ... } catch (e) {}`

A script assigns `window.addToCartEvent` (or another event function) itself Never assign these functions; use event snippets

## One event never fires #

Event Likely cause

Add to wishlist The store uses an older theme, which has no wishlist event

Purchase You reloaded or reopened the confirmation page: it fires once per order, in the browser that placed it. Place a new order

Purchase The order was placed elsewhere (another device, the merchant's dashboard, a marketplace). Use the order events webhooks to receive every order

Remove from cart The shopper emptied the whole cart at once: that fires nothing

Start checkout On the new checkout it runs after the page has rendered: wait a moment before checking

Category or search view, product tap in a list These have no snippet location. See Storefront events

Any event An ad blocker in your test browser blocks the store's tracking files or your own script. Test in a browser without blockers

## The data is not what I expected #

Symptom Cause

`transactionItems` is an array on some stores and an object on others Older themes send an array per product; Theme Market themes send one object. Handle both: see Storefront events

Add to cart `price` differs from the product view Add and remove from cart report the regular price on Theme Market themes; the product view reports the sale price

Remove from cart says `quantity: 1` for a line of 3 Removing a line always reports 1

The shopper is a guest, but they are signed in You read `window.customerAuthState` or `window.customer` too early. Use `window.customerAsync`

`{{customer.id}}` or another placeholder is empty Only `{{store.id}}` is supported

Language or country is wrong You read it from the address. Use `store_lang` and `customer_country_code`: see Store context in JavaScript

## My code works on some pages or stores only #

Symptom Cause

Works for Arabic shoppers, not for English or another country Your code matches the path from the start; pages also live under `/en/...` or `/ar-ae/...`

Works on `xxxxxx.zid.store`, not on the store's domain Your code compares host names; the store's address can change

Works on product pages, not on product landing pages Landing pages are `/l/<slug>`

Works on the confirmation page for some orders only There are several confirmation addresses; use the Purchase event

Your cookies disappear When a page's cookies grow too large, unknown cookies are removed first. Keep yours few and small

Works in testing, not on one store That store's theme or another app's snippet differs. Check its console

## Still stuck? #

Contact Zid's partner support with the store's address, the page, what you expected, what happened, and a screenshot of the browser console.

Previous

Store context in JavaScript
