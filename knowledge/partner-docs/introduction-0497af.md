---
# Synced from https://docs.zid.sa/introduction-2537304m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-introduction-0497af
title: "Introduction"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/introduction-2537304m0
tags: [from-docs-site, partner-docs]
language: en
---

> Introduction - Zid Docs
# Introduction

The Merchant API lets your app read and change a Zid store's data for the merchant who installed it: products, stock, orders, customers, marketing, shipping, store settings and webhooks. This section covers what every call has in common. Each endpoint page then covers one call.

## How a request looks #

**Base URL:** `https://api.zid.sa`. Every endpoint path starts after it, for example `GET https://api.zid.sa/v1/managers/store/orders`. The store is identified by your tokens and the `Store-Id` header, not by the host.

**Credentials:** the OAuth token response for the installation gives two tokens. Send both on every request, with the store's numeric ID and `Role: Manager`. See Credentials and headers .

**`Accept: application/json`:** send it on every request. Without it, some refusals answer with a redirect to a login page instead of a JSON error.

**Language:** `Accept-Language: ar` or `en` chooses the language of messages and of single-language text fields. Without it, responses are in Arabic.

**Paths:** call each path exactly as its endpoint page shows it, including a final `/` where there is one: without it, product endpoints answer with a redirect that most clients replay as a body-less `GET`. See Credentials and headers .

There is one production host and no separate sandbox host. Build and test against a development store from your partner account (see Development stores ), then install on merchants' stores.

## Your first integration, step by step #

1 .

**Create your app** in the Partner Dashboard and choose its scopes: Create your First App .

2 .

**Get tokens** through the OAuth flow, and refresh them on a schedule: Authorization .

3 .

**Send the right headers** on every call: Credentials and headers .

4 .

**Make your first call**: read the store's `id` with Get store core details and keep it with the tokens.

5 .

**Subscribe to changes** instead of polling: Webhooks .

6 .

**Handle limits and errors**: Rate limits and Responses and errors .

7 .

**Follow changes to the API** in the Changelog .

## Choose where to start #

You need to Read The one thing to know

Send the right headers Credentials and headers Two tokens from one response; they go in different headers

Choose and request scopes Scopes and permissions A missing scope returns `401` on `/v1/managers/…` endpoints and `403` on the others; refreshing the token does not add it

Read results and errors Responses and errors Two error formats; branch on the status code first

Stay inside the limits Rate limits 60 requests per minute per app per store

Connect your own system to one store Private apps Check the App Market first; a private app needs no review

Build a whole integration Integration guides Webhooks for changes, polling only within the limit

Getting the tokens (the OAuth flow, refreshing and revoking them) is explained on the Authorization page in the Apps tab.

## API changes #

Every change partners see in the API is listed in the Changelog . Check it before you upgrade your integration; product releases for merchants are announced separately in the Zid partner changelog (https://changelog.partner.zid.sa/). To ask for an endpoint that does not exist yet, use Partner feedback (https://changelog.partner.zid.sa/feedback).

## FAQ #

Is there a sandbox or test environment?

Do I call a different host for each store?

Why do some paths start with /v1/managers/ and others do not?

Next

Rate limits
