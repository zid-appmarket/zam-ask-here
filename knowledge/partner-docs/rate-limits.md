---
# Synced from https://docs.zid.sa/rate-limits-2537305m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-rate-limits
title: "Rate limits"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/rate-limits-2537305m0
tags: [from-docs-site, partner-docs]
language: en
---

> Rate limits - Zid Docs
# Rate limits

How many requests your app may send to a store, what happens when it sends more, and how to plan around the limit.

## The limits #

Limit Applies to When exceeded

60 requests per minute Each app on each store, on the endpoints whose page lists a `429` response; counted separately for `/v1/managers/…` endpoints and for product endpoints `429` with a `Retry-After` header (seconds)

10 requests per 5 minutes Each order, on List order credit notes , counting every caller of that order `429` without `Retry-After`

**Not every endpoint is limited.** An endpoint is limited when its page lists a `429` response. Pages without one (for example the loyalty program, returns and return reasons, customer wallets and referrals) are not counted.

**Per app, per store.** Another store's traffic does not use up your budget on this store, and two apps on one store do not share one.

**No remaining-budget headers.** Responses carry no `X-RateLimit-*` headers; count your own calls.

**Higher limits.** A merchant with a genuine need can ask Zid to raise the limit for an app on their store.

## When you get `429` #

Wait the number of seconds in `Retry-After`, then retry. When the header is absent, back off exponentially with jitter. The `429` body differs between the two services (a Zid envelope on `/v1/managers/…`, `{"detail": "Request was throttled. …"}` on product endpoints), so check the status, not the text.

## Staying inside the limit #

**Use webhooks for changes.** Zid sends events for orders, products, stock, locations, categories, customers, abandoned carts and failed payments. Subscribe to them instead of polling for changes; see Webhooks .

**Spread bulk work.** A first full sync of a large store takes many minutes at 60 requests per minute. Pace it rather than bursting, and use the largest page size each list allows.

**Read rarely-changing data once.** Store settings, return reasons and similar reference data can be cached.

## FAQ #

Is the limit per store or for my whole app?

How do I know how much of the limit is left?

Why does List order credit notes return 429 when my app has made few calls?

Previous

Overview

Next

Responses and errors
