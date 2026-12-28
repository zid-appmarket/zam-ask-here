---
# Synced from https://docs.zid.sa/integration-guides-2537211m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-integration-guides
title: "Integration guides"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/integration-guides-2537211m0
tags: [from-docs-site, partner-docs]
language: en
---

> Integration guides - Zid Docs
# Integration guides

Guides for one kind of integration from start to finish: which endpoints and webhooks it needs, in what order, and the platform behaviour that decides its design. The endpoint pages say what one call does; these guides say how a whole integration fits together.

## Choose where to start #

You are building Start here The one thing to know first

An ERP, accounting, WMS or back-office integration ERP and accounting Zid pushes orders, products, stock and customers by webhook; everything else is polled within the rate limit.

Digital cards from OneCard, LikeCard or another distributor Digital cards Codes must be in the product before the shopper buys; the code email goes out when the order is Delivered.

Tax-free forms, paperless receipts, warranty certificates or other documents for a sale Sales documents Issue from paid orders; in Saudi Arabia the e-invoice can arrive after payment, so wait for `invoice_ready`.

Analytics, ad conversion tracking or server-side tagging Conversion tracking Browser events come through your app script; purchases and refunds are most reliable from order webhooks, which carry the ad click IDs.

Any other system, or you are not sure where to start Private apps Look for a ready app first; otherwise one private app connects any system to the store.

More guides will be added here, each built on the same endpoint pages.

## FAQ #

Do I need these guides if I already know the endpoints?

Is a guide the authority for request and response fields?

Next

Overview
