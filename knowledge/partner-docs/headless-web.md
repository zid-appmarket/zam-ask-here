---
# Synced from https://docs.zid.sa/headless-web-2537159m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-headless-web
title: "Headless web"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/headless-web-2537159m0
tags: [from-docs-site, partner-docs]
language: en
---

> Headless web - Zid Docs
# Headless web

What you can build today when a Zid store's catalog is shown on a website other than the store's own: which parts work from your server, and where the shopper must go to the store to buy.

## What works and what does not #

The Storefront API is made for the store's own website and for native apps. It keeps the shopper in a `session` cookie that belongs to the store's domain, and it does not answer browser calls from other domains. So:

Part From another website

Catalog, product pages, categories, brands, store pages, blogs Works, called from your server

Cart, login, checkout Not from your website: the shopper buys on the store's own site

Browser JavaScript on your domain cannot call the Storefront API directly: the browser blocks the response, and the store's session cookie is not sent to or readable from your domain.

## Pattern 1: catalog on your site, purchase on the store #

1 .

From your server, read the catalog with the Catalog endpoints, and pages and blogs with the Content endpoints, on the store's domain. These reads need no logged-in shopper.

2 .

Render your pages from that data and cache it.

3 .

Send the shopper to the product's page on the store's own website to add it to the cart and buy.

Call the API from your server only. To choose the language and market of the data, send the cookie `locale=<language>-<country>` in lower case, for example `Cookie: locale=ar-sa`; without it you get the store's default language and country. See Requests and sessions .

## Pattern 2: your own checkout for one merchant #

When you build a complete custom shop for one merchant, take orders with the Merchant API from your server, through a private app installed on that store:

1 .

Price and check the order with Validate order request .

2 .

Create it with Create order .

3 .

Let the customer pay through Create order payment link .

Your server holds the app's credentials; the shopper never sees them. See Create order for the full flow.

## FAQ #

Can my React or Next.js site call the Storefront API from the browser?

Can I keep the shopper's cart on my site and hand it to the store's checkout?

Do catalog reads need a session?

Previous

Responses and errors

Next

Overview
