---
# Synced from https://docs.zid.sa/buy-now-2541932m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-buy-now
title: "Buy now"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/buy-now-2541932m0
tags: [from-docs-site, partner-docs]
language: en
---

> Buy now - Zid Docs
# Buy now

A "Buy now" button takes the shopper from a product straight to checkout with only that product. Zid's own storefront does it with the same three steps:

1 .

Empty cart .

2 .

Add cart item with the product and quantity (for a product with options, the chosen variant's ID; for input fields, `custom_fields`).

3 .

Open checkout in a WebView that shares your cookie store, through the locale page as in step 5 of Mobile apps .

If Add cart item fails or returns no `item`, show the error and do not open checkout.

Buy now replaces the cart

Step 1 removes everything the shopper had in the cart. There is no separate cart for Buy now. If you skip step 1, checkout includes the other items too.

## What the shopper sees #

The checkout page shows only the product added in step 2. If the shopper is not logged in, the page first sends them to the store's login (on stores with Zid's shared login, through Zid's login page), or lets them continue as a guest when the store allows it, and then returns to checkout. Detect the placed order as in step 5 of Mobile apps .

## FAQ #

Can I keep the shopper's cart when they tap Buy now?

Add cart item failed after the cart was emptied. What now?

Previous

Overview

Next

Cart screen and its errors
