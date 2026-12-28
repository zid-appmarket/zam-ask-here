---
# Synced from https://docs.zid.sa/requests-and-sessions-2537162m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-requests-and-sessions
title: "Requests and sessions"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/requests-and-sessions-2537162m0
tags: [from-docs-site, partner-docs]
language: en
---

> Requests and sessions - Zid Docs
# Requests and sessions

How to address a store, keep the shopper's session, and choose the language, market and delivery location for your calls.

## Base URL #

`https://<store-domain>/api/v1`, where `<store-domain>` is the domain the store's website runs on. Zid finds the store from the domain the request is sent to, so the same path on another store's domain reaches that store. A domain that no store uses answers `404` with `{"message": "Store not found"}`.

### Use the store's primary domain #

A store can have more than one domain, for example a domain the merchant used before. Use the domain the store's website opens on now. Store pages opened on another domain of the same store (the login page, checkout, any page in a WebView) redirect with `301` to the primary domain, while API calls on that domain answer without a redirect. Your API client and the WebView would then keep two different `session` cookies, and a login or cart from one would not show in the other.

## The session cookie #

The Storefront API has no tokens. The shopper is identified by a `session` cookie:

The first response sets it (`Set-Cookie: session=...`), whether or not the shopper is logged in.

It is `HttpOnly` and `Secure`, lasts 30 days, and is renewed by every response: always keep the latest value.

It holds the shopper's login, the guest identity, and one cart per market. Losing it means a new, empty, logged-out session.

Logging in happens in the store's login page in a WebView (see Mobile apps ). The page writes the login into the same cookie, so the WebView and your API client must share one cookie store.

One cookie store per store

Keep a separate cookie store for each store domain and share it with every WebView you open on that store. Never copy cookies between stores.

## Headers #

Header Value When

`Zid-Client-Platform` `mobile-app` Every request from a native app, including the pages opened in a WebView. Orders and carts are then recorded as coming from a mobile app.

`Accept-Language` `language-COUNTRY`, for example `ar-SA`, `en-AE` With `Zid-Client-Platform: mobile-app`: sets the language of the response and the market (country, prices and currency). Send one value, not a weighted list.

`Content-Type` `application/json` Requests with a body, unless the endpoint page says the body is form-encoded.

`Accept` `application/json` Recommended on every request.

## Language, market and currency #

**Language:** from `Accept-Language` when the app header is sent. A language the store does not offer falls back to the store's default language.

**Market:** the country part of `Accept-Language`. Without one, or with a country the store does not sell to, the store's own country is used.

**Currency:** follows the market; there is no separate currency setting.

**Carts per market:** the session keeps one cart per country. Changing the country in `Accept-Language` switches to that country's cart.

## Delivery location #

Prices, shipping options and stock can depend on where the shopper wants delivery. Set it with Set delivery location : the choice is stored in a cookie of the same session and applies to the calls that follow.

## FAQ #

Why does every call return a new Set-Cookie?

Can I call the API for several stores from one app?

How do I switch the app to Arabic?

Previous

About the Storefront API

Next

Responses and errors
