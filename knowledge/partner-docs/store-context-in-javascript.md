---
# Synced from https://docs.zid.sa/store-context-in-javascript-2566438m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-store-context-in-javascript
title: "Store context in JavaScript"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/store-context-in-javascript-2566438m0
tags: [from-docs-site, partner-docs]
language: en
---

> Store context in JavaScript - Zid Docs
# Store context in JavaScript

Your snippets and scripts often need to know who the shopper is, which store they are on, and in which language, country and currency. Read these from the page, never from the address: the same store can be reached on several addresses, and every page also exists under a language or country prefix.

## The shopper #

Global What it holds

`window.customerAsync` A Promise that resolves with the shopper's details, or `null` for a guest. It never rejects. **Use this one.**

`window.customer` The same details, once they are loaded. Undefined before that

`window.customerAuthState` `{isAuthenticated, isGuest}`. It starts as a guest and is updated after the page checks the login, so an early read shows signed-in shoppers as guests

For a signed-in shopper the details include `id`, `name`, `firstname`, `lastname` (the first and last words of `name`), `email` and `mobile`. For a guest, `window.customer` has only `firstname`, `lastname`, `email` and `mobile`, all `null`.

```
``
```

## The store #

Where What

`{{store.id}}` in a snippet Replaced with the store's ID (a UUID) on each store, on every theme

`store` in your script file's address The store's ID, which Zid adds to your script URL on Theme Market themes

`window.store_uuid` The store's ID, on Theme Market themes

The store's ID is the same `store_uuid` that your app receives in App events , so you can match the page to the store in your records.

## Language, country and currency #

On stores with Theme Market themes these variables are set on every page:

Variable Example Meaning

`store_lang` `ar` The language the shopper is viewing

`customer_country_code` `SA` The country (market) the shopper is shopping in

`store_currency` `SAR` The currency of that country's prices

A store can sell in several countries, each with its own currency and its own cart, and sometimes a different theme. The shopper's choice is remembered, so it can differ from the address they first opened. Always read these values when you need them instead of keeping them from a first page.

## Addresses: what to expect #

A store's pages can live under several addresses:

Case Example

The store's main language and country `https://example.com/products/linen-shirt`

Another language `https://example.com/en/products/linen-shirt`

Another country `https://example.com/ar-ae/products/linen-shirt`

The store's Zid subdomain `https://xxxxxx.zid.store/...` redirects to the store's own domain when it has one

So:

**Do not match the start of the path.** `location.pathname.startsWith('/products/')` misses `/en/products/...` and `/ar-ae/products/...`.

**Do not store or compare host names.** A merchant can connect a domain or change the subdomain at any time. The store URL your app receives from the API and in events (`store_url`) is the store's current main address, with no language or country.

**Search is not its own page**: it is `/products?q=...`.

**There are several order confirmation addresses**, for example `/order-completed/<code>/invoice`, `/orders/<code>/invoice` and `/o/<code>/inv`. Use the Purchase event instead of watching for an address.

## Knowing which page the shopper is on #

The page does not state its type. Prefer the events (a **Product details event** means a product page). When you must use the address, remove the language or country prefix first:

```
``
```

Page Path, after the prefix

Home `/`

Product `/products/<slug>`; product landing pages `/l/<slug>`

All products and search `/products`, `/products?q=...`

Category `/categories/<id>/<slug>`

Cart `/cart`

Checkout `/checkout` (a single page: the address does not change between steps)

These paths are for Theme Market themes. Stores with older themes can use different addresses: rely on the events there.

## Things to keep in mind #

**Every page is a full page load**, except checkout. Your code runs again on each page.

**Your script file loads `async`**: it can run before or after the theme's code and the shopper details.

**Cookies:** when a page's cookies grow too large, the storefront deletes unknown cookies first, which can include yours. Keep cookies few and small, and prefer `localStorage` for data that does not need to reach a server.

**Development stores and theme previews run your code too**, including inside the theme editor.

## FAQ #

### How do I get the shopper's email for my service? #

From `window.customerAsync` once it resolves, for signed-in shoppers only. Guests have none.

### Can I get the language from `<html lang>`? #

On checkout and order pages, yes. On theme pages it depends on the theme: use `store_lang`.

### My script worked on `/products/...` but not for English shoppers. #

It matched the path from the start. Remove the language prefix first, as above.

Previous

Storefront events

Next

Troubleshooting
