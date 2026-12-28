---
# Synced from https://docs.zid.sa/shopper-session-2537166m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-shopper-session
title: "Shopper session"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/shopper-session-2537166m0
tags: [from-docs-site, partner-docs]
language: en
---

> Shopper session - Zid Docs
# Shopper session

This section has the three API calls around the shopper's login: checking whether the session is logged in, continuing as a guest, and ending the session. Logging in and registering are not API calls: they happen in the store's login page in a WebView, as described in Mobile apps .

## Choose where to start #

Task Start here The one thing to know

Know which account screens to show Get login status A guest is not logged in: `is_authenticated` is `false`.

Let the shopper buy without an account Continue as guest Returns `400` unless the store allows buying as a guest.

End the session Log out On stores with Zid's shared login, log out in the WebView instead.

## How the calls fit the WebView login #

The login, the guest identity and the cart all live in the one `session` cookie that your API client and your WebViews share (see Requests and sessions ). The calls in this section read or change that same session:

**After the login page.** When the WebView login finishes, call Get login status ; `is_authenticated` tells you the login reached the session. Call it at app start too.

**Guest instead of login.** The usual way is the store's guest checkout page in the WebView, `/checkout/guest`, which collects the guest's details itself. Continue as guest is the call that page makes: it puts the guest's name, mobile and email on the session's cart, creating the cart if there is none. After it, open `/checkout/guest`, not `/checkout`: the checkout page still treats a guest as logged out. See Login, guest and logout .

**Logout.** The WebView logout page ends the store session and, on stores that use Zid's shared login, the shared login too. Log out through the API ends only the store session.

## Usual order of calls #

1 .

At app start, Get login status .

2 .

If the shopper is logged out, either open the login page in the WebView and then call Get login status again, or, when the store settings have `settings.checkout.is_buy_as_a_guest_enabled` `true` ( Get store settings ), offer guest checkout by opening `/checkout/guest` in the WebView.

3 .

When an API call returns `401`, call Get login status and offer the login page again if the shopper is no longer logged in (see Responses and errors ).

4 .

To log out, open the store's logout page in the WebView, or call Log out on stores without shared login.

## Rules across the section #

**No login needed to call them.** All three work with or without a logged-in shopper.

**A guest is not a login.** After Continue as guest , Get login status still returns `is_authenticated: false`, and the endpoints that need a login, such as the account and review endpoints, return `401`.

**Continuing as a guest logs out.** Calling Continue as guest while a shopper is logged in logs them out of this session.

**Logout empties the session.** Log out removes the login, the guest identity and the cart reference and deletes the `session` cookie, so the next request starts a new session with an empty cart. It answers with a `302` redirect, not JSON: treat the `302` as success and do not follow it.

**Never cached.** Login status and logout responses are never cached, so you can call Get login status whenever a screen needs it.

Guest attempts are limited

Continue as guest returns `429` after too many attempts with the same mobile number; `message.description` says when to retry. A mobile number the store has blocked gets `404`.

## FAQ #

How do I know the WebView login worked?

Can a guest see their orders or write reviews?

Should my app log out through the API or the WebView?

Does logging out keep the shopper's cart?

Previous

Remove redeemed points

Next

Continue as guest
