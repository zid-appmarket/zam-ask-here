---
# Synced from https://docs.zid.sa/credentials-and-headers-2537308m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-credentials-and-headers
title: "Credentials and headers"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/credentials-and-headers-2537308m0
tags: [from-docs-site, partner-docs]
language: en
---

> Credentials and headers - Zid Docs
# Credentials and headers

Every Merchant API request carries the same small set of headers, but two different services sit behind the API and each checks a different credential. This page explains which header does what, which service checks which, and what each failure looks like, so you can send one header set that works everywhere and read the errors when it does not.

## The headers #

Header Value Checked by

`Authorization` `Bearer <authorization>`: the `authorization` value from the OAuth token response The order, customer, marketing, shipping, store, app and webhook endpoints

`X-Manager-Token` The `access_token` value from the OAuth token response The product, inventory, category, blog, wallet and referral endpoints, and some order and return endpoints

`Store-Id` The store's numeric `id` The same endpoints as `X-Manager-Token`

`Role` `Manager` The same endpoints; it changes what they return (see below)

`Accept-Language` `ar` or `en` All endpoints; language of messages and of single-language text fields

`Accept` `application/json` All endpoints; without it, some refusals answer with a redirect to a login page instead of a JSON error

The two tokens are different values from the same token response. Do not put `access_token` in the `Authorization` header or the reverse.

Get the store's numeric `id` once after installation from Get store core details and keep it with the installation's tokens. See Profile .

**Send all six headers on every request.** That is the one combination that works on every endpoint. The rest of this page explains why, and what goes wrong when one is missing.

## Two families of endpoints #

Family Sections and folders Credential that is checked Without it

**A: app bearer** Orders (except order vouchers), Customers and Customer tags, Coupons, Discount rules and bundle offers, Loyalty program, Shipping, Store details, branding, payment methods and tax, App integration, Webhooks `Authorization` `401` with `"Unauthenticated"` in a Zid error envelope

**B: manager token** Products (all product folders), Inventory, Blogs, Customer wallets, Customer referrals, order vouchers, and both category route families `X-Manager-Token` (or `Access-Token`, see below) together with `Store-Id` `401 {"detail": "No such user"}`, or `403` with a `detail` message or an HTML error page

Both category route families are family B: the product category routes (under `/v1/products/{id}/categories`) and the store category routes (under `/v1/managers/store/categories`). The store category routes differ from the rest of family B in a few ways:

They read the token only from `X-Manager-Token`. `Authorization`, `Access-Token` and `Role` are not read, so a call with `Authorization` alone is refused.

Send `Store-Id` on store category routes; it must be the store the token belongs to.

An invalid or expired token, a `Store-Id` the token does not belong to, or a call with neither `X-Manager-Token` nor `Store-Id`, returns `403` with an HTML error page rather than JSON. A call with `Store-Id` but no `X-Manager-Token` returns `403 {"error": "Insufficient role privileges"}`.

They check your app's Categories scopes: **Categories** (Read) for reads (**Categories** (Read and Write) also accepted) and **Categories** (Read and Write) for changes. A missing scope returns `403`.

The final `/` of the path is optional.

How each family behaves when a header is missing:

**Family A** answers with `Authorization` alone; leaving out `X-Manager-Token`, `Store-Id` or `Role` changes nothing on most folders. Returns and return reasons, return requests and order tags are the exception: they also return `401` without `X-Manager-Token`. Some route groups accept the app bearer in place of the manager token and some do not, so keep sending `X-Manager-Token` on family A as well. Where family A checks the manager token, it also accepts it under the name `Access-Token`.

**Family B** ignores `Authorization` entirely. It needs `X-Manager-Token` and `Store-Id`; without either it refuses the call. One read that serves shoppers as well (a product's custom option field) answers without `X-Manager-Token`, but in the shopper shape.

### `Access-Token` on family B #

Most family B routes (products and everything under `/v1/products/`, product categories, attributes, stock, inventory locations, order vouchers) also accept the manager token under the header name `Access-Token`, with `Role: Manager` and `Store-Id`. The two names carry the same value and differ only in what happens without `Role`:

Token header With `Role: Manager` Without `Role`

`X-Manager-Token` Merchant access, merchant shape Merchant access, but storefront shape (see below)

`Access-Token` Merchant access, merchant shape Read as a shopper token: `401 {"detail": "No such user"}`

Customer wallets, customer referrals, blogs and the store category routes read only `X-Manager-Token`: a token sent as `Access-Token` is ignored there and the call is refused with `403`. Use `X-Manager-Token` everywhere and you need not track which routes take the other name.

### What `Role: Manager` changes on family B #

The same family B endpoints also serve the storefront, and `Role: Manager` tells them the caller is the merchant. `X-Manager-Token` alone proves who you are but does not switch the response to the merchant shape; `Role: Manager` does:

Translated fields (names, descriptions) come back as `{"ar": ..., "en": ...}` objects instead of a single string in the request language.

Unpublished products and other merchant-only records are visible; without the header some of them return `404`.

Product lists return the management envelope (with counts) rather than the storefront one.

### Trailing slash on family B #

Family B paths end in `/` (for example `/v1/products/`). Without the slash the service answers `301` with a redirect, and most HTTP clients replay a redirected `POST`, `PUT` or `PATCH` as a body-less `GET`, so the write never happens. Call the path exactly as each endpoint page shows it. Metafields, product reviews and the stock export are the family B routes registered without the slash. The store category routes accept the path with or without the final slash.

## Scopes and errors #

Family A endpoints check your app's scopes on the `authorization` token. Some family B endpoints (for example blogs, customer wallets and referrals, brands, and the store category routes) check your app's scopes through the manager token; the others check only that the manager token can manage the store. Each endpoint page lists the scopes it accepts, or says that none is checked. What each refusal looks like, and the scope names and codes: Scopes and permissions . The two families' error formats: Responses and errors .

## FAQ #

Which token goes in which header?

I get 401 {"detail": "No such user"} on a product endpoint, but my token works on orders.

Why did a 403 come back as an HTML page?

Do I need Store-Id on /v1/managers/... endpoints?

My POST returned 200/301 but nothing was created.

A field is a string in one response and an object in another. Why?

Does a missing app scope stop my app from calling product endpoints?

Previous

Scopes and permissions

Next

Changelog
