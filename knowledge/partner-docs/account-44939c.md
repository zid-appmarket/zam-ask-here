---
# Synced from https://docs.zid.sa/account-2541930m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-account-44939c
title: "Account"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/account-2541930m0
tags: [from-docs-site, partner-docs]
language: en
---

> Account - Zid Docs
# Account

The Account section covers the logged-in shopper's own data in the store: profile and account deletion, order list, saved addresses, wishlist, store wallet, referrals and business profile. Logging in and out happen in the store's web pages in a WebView (see Mobile apps ); one order's details and returns are in Get order .

## Choose where to start #

Task Start here The one thing to know

Show the shopper's details Get profile A guest has no profile and gets `401`.

Delete the account in the app Delete account Cannot be undone; it also logs the shopper out.

Show past orders List my orders Open one with Get order by its `code` for return options.

Manage saved addresses List addresses Saved addresses are offered at checkout and used for returns.

Show the wishlist Get wishlist Check the store's wishlist switch yourself.

Show the store wallet Get wallet balance `404` when the store's plan has no wallet.

Show the referral code Get my referral code `404` when the store has no active referral program.

Buy as a business Get B2B profile `403` unless the store sells to businesses.

## The endpoints #

### Profile #

Get profile and Update profile . `name` and `email` are required on every update; read them from Get profile first. They belong to the shopper's Zid account, so a change also shows in other Zid stores.

Delete account , for the in-app deletion app stores require.

### Orders #

List my orders : the shopper's orders in this store, newest first, a page at a time.

Check if I bought a product : whether the product was received in a delivered order, for example before offering a review form.

### Addresses #

List addresses and Get address .

Create address , Update address and Delete address . Country and city IDs come from List countries and List cities of a country ; some fields depend on the store's settings and the country (district, Saudi national address, national ID, map pin).

### Wishlist #

Get wishlist , also for a shared wishlist with `share_token` and no login.

Add products to wishlist and Remove product from wishlist .

Get wishlist share link .

### Wallet and referrals #

Get wallet balance and List wallet transactions .

Get my referral code , Get my referral statistics and Get referral of an order .

### B2B profile #

Get B2B profile and Update B2B profile : individual or business, with the business details. An update also applies to the shopper's current cart.

## Usual order of calls #

1 .

After the login WebView returns, call Get login status . Show the account screens only when `is_authenticated` is `true`.

2 .

Read Get store settings once and hide the parts the store does not offer (see the next table).

3 .

Get profile for the account screen, then load each part when the shopper opens it.

## Store features each part needs #

Read the flags from `settings` in Get store settings :

Part Show it when `true` Otherwise

Wishlist `products.wishlist_enabled` The API still answers; hide it yourself

Wallet `checkout.is_customer_wallets_enabled` `404`

Referrals `checkout.is_customer_referral_enabled` `404`

B2B profile `checkout.is_buy_as_b2b_enabled` `403`

Profile, orders and addresses need no store feature.

## Rules across the section #

**Login needed.** Every call needs a logged-in shopper and answers `401` with `{"message": "Unauthorized"}` without one, including for a guest who used Continue as guest . The one exception is Get wishlist with a `share_token`.

**Cached reads.** Get profile , List my orders and List addresses send `Cache-Control: private, max-age=120`. Read them without your HTTP client's cache right after a change.

**The wallet can be briefly unavailable.** The wallet calls answer `503`; let the shopper continue without the wallet and retry later.

**Validation errors** from Zid use `422` with `code` `ERROR_POPUP_OK` and a `validations` list of `{field, errors}`; a value of the wrong JSON type gets a `detail` list instead.

## FAQ #

How do I add account deletion to my app?

Why does the wallet or referral screen return 404 for a logged-in shopper?

Can my app show a wishlist someone shared with the shopper?

Why does the order list not show return options?

Where does the store's loyalty points balance live?

Previous

Log out

Next

Delete account
