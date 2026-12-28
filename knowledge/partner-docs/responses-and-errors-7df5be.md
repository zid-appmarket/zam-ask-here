---
# Synced from https://docs.zid.sa/responses-and-errors-2537163m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-responses-and-errors-7df5be
title: "Responses and errors"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/responses-and-errors-2537163m0
tags: [from-docs-site, partner-docs]
language: en
---

> Responses and errors - Zid Docs
# Responses and errors

What successful responses and errors look like, how lists are paged, and what an expired login means for your app.

## Errors #

Read the HTTP status first, then the body. Each endpoint page lists the shapes it can return:

Shape When Example

`{"message": {"code": "...", "description": "..."}}` Zid refused the request (stock, coupon, cart and account rules, and most `400`, `403`, `404` and `409` answers) `{"message": {"code": "...", "description": "..."}}`

`{"status": "validation_error", "message": {"code": "...", "description": "...", "validations": [{"field": "...", "errors": ["..."]}]}}` Zid refused a value you sent; `validations` names each field

`{"detail": "..."}` or `{"<field>": ["..."]}` Catalog, reviews, blogs, wishlist, wallet and referral answers: one message, or messages per field `{"detail": "..."}`

`{"message": "..."}` The request could not be handled before reaching Zid: unknown store, a route that needs a logged-in shopper, a feature that is off `{"message": "Unauthorized"}`

`{"detail": [{"loc": [...], "msg": "...", "type": "..."}]}` `422`: a path, query or body value is missing or has the wrong type `loc` names the field, for example `["body", "quantity"]`

A JSON string `500`: an unexpected error. Retrying later can help `"Internal Server Error: ..."`

A store that is closed answers `540` on calls that need it open (cart and orders, for example). Show the store-closed state; the body explains it in the store's language.

`description` and `detail` are written for the shopper, in the language of the request; you can show them as they are. Match on `code` where there is one, not on the text.

## When the login expires #

A logged-in shopper's login can expire before the session cookie does. Zid then answers `401` with `code` `ERROR_SESSION_INVALID`. The session keeps its cart but is no longer logged in, and Get login status returns `is_authenticated: false`. Send the shopper to the login page again (see Mobile apps ).

Routes that need a logged-in shopper answer `401` with `{"message": "Unauthorized"}` when there is none.

## Pagination #

Paged lists take `page` (from 1, default 1) and `page_size` (default 24) and return:

```
` { "results" : [ ] , "count" : 0 , "page" : 1 , "page_size" : 24 , "pages_count" : 0 } `
```

An invalid `page` or `page_size` (not a number) falls back to the default instead of failing. Lists that use another shape say so on their page.

## Rate limits and caching #

No request quota is published for the Storefront API. Keep calls to what a screen needs and cache what rarely changes (store settings, theme sections, countries) for the app session. Countries and cities are served with a one-day cache; login status is never cached.

## FAQ #

Why do some errors have message as text and others as an object?

Is description translated?

What should my app do on 401?

Previous

Requests and sessions

Next

Headless web
