---
# Synced from https://docs.zid.sa/login-guest-and-logout-2542217m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-login-guest-and-logout
title: "Login, guest and logout"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/login-guest-and-logout-2542217m0
tags: [from-docs-site, partner-docs]
language: en
---

> Login, guest and logout - Zid Docs
# Login, guest and logout

How your app logs the shopper in, lets them buy as a guest, and logs them out, and what to do when one of these is interrupted. Login and logout run in the store's pages in a WebView; the API tells you the result. Everything here needs the shared cookie store and the `Zid-Client-Platform: mobile-app` header described in Mobile apps .

## The three ways a shopper can be #

State How it starts Get login status

Logged out App start, after logout, or a lost cookie `is_authenticated: false`

Guest The guest checkout page, or Continue as guest `is_authenticated: false`

Logged in The login page in a WebView `is_authenticated: true`

A guest is not logged in: account screens, order lists and reviews still need a login.

## Log in #

1 .

Open `https://<store-domain>/auth/login?redirect_to=<path>` in a WebView that shares your cookie store. Pick a `<path>` your app can recognise, for example `/account/`.

2 .

Let the WebView follow every redirect. On stores that use Zid's shared login, the page moves to Zid's login domain, where the shopper enters the one-time code, and then back to the store.

3 .

Watch the WebView's URL. When it reaches `<path>` on the store's domain (a language prefix such as `/en` may come first), the login is already in the cookie: you can stop that navigation and close the WebView.

4 .

Call Get login status . `is_authenticated: true` means the shopper is logged in; reload the account screens and the cart.

If the shopper is already logged in, the login page redirects straight to `<path>` without showing anything, so step 3 happens at once.

### What `redirect_to` accepts #

`redirect_to` Where the WebView ends after login

A path on the store, starting with `/` (a query string is kept) That path

A full `https://` URL on the store's own domain On shared-login stores, its path; on other stores the page may not move on

Missing, a URL on another domain, or a value not starting with `/` The store's home page on shared-login stores; on other stores the result is not dependable

Always pass a path that starts with `/`. Your app's own deep link or custom URL scheme does not work as `redirect_to`; watch for the path instead.

A checkout path can skip the login

On stores that send guests straight to the guest checkout, `redirect_to=/checkout` opens the guest checkout page instead of the login page. To log the shopper in, use a path that is not checkout, such as `/account/`.

### Prefill the phone number or email #

`/auth/prefill?phone=<number>&country_code=<code>` or `/auth/prefill?email=<email>` sends the one-time code itself and opens the code screen. The prefill page does not take your `redirect_to`: after the code is entered, the WebView lands on the store's home page. Treat reaching the home page as the end and call Get login status . When the value is missing or the store has that login method switched off, the page falls back to the normal login page, which also ends on the home page.

### Passkeys #

On stores with Zid's shared login, Zid's login page can offer the shopper to save a passkey after the code is accepted, but only when the WebView reports passkey support. Otherwise the shopper logs in with the one-time code and the page moves on as above.

## The cart across login #

The cart the shopper built while logged out stays their cart after login; you do not need to add the items again. If the shopper left an unfinished cart in an earlier logged-in session, Zid can merge it into this one, depending on the store. Only the cart of the market the shopper is browsing carries over; carts the session held for other markets are dropped. Call Get cart after login to show what is there.

## Buy as a guest #

Offer the guest option only when `settings.checkout.is_buy_as_a_guest_enabled` is `true` in Get store settings .

**In the WebView (recommended).** Open `https://<store-domain>/checkout/guest`. The page asks for the guest's name, mobile number and email, then continues the checkout, and the order is detected as in step 5 of Mobile apps . On a store that does not allow guests it redirects to the login page. The login page also shows a guest button itself when the store allows guests and the cart has items.

**Through the API.** Continue as guest is the call the guest checkout page makes. It needs at least `mobile_number` and `country_code`, creates a cart if the session has none, puts the guest's details on it and stores a guest identity in the session. It logs out a logged-in shopper. The `/checkout` page still treats a guest as logged out and asks them to log in, so open `/checkout/guest`, not `/checkout`.

## Log out #

1 .

Open `https://<store-domain>/auth/logout` in the WebView. It ends the store session and, on stores with Zid's shared login, the shared login too.

2 .

When the WebView reaches the store's home page, close it.

3 .

Show the logged-out state. The next request starts a new session with an empty cart; Get login status returns `is_authenticated: false`.

API logout keeps the shared login

Log out through the API ends only the store session. On stores with Zid's shared login, the next login page signs the shopper straight back in without a code. Use the WebView logout page, which works on every store.

## When something goes wrong #

What happened What the shopper is now What your app does

The shopper closed the login WebView before finishing Unchanged: still logged out or guest, cart untouched Call Get login status ; offer login again

They closed it after entering the code on Zid's shared login, before it returned to the store Logged out on the store, still signed in on Zid's login Open the login page again: it signs them in without a new code

The login expired: an API call returns `401` with `ERROR_SESSION_INVALID` Logged out, cart kept Show the logged-out state and offer the login page

The `session` cookie was lost or deleted A new session: logged out, empty cart Treat it as a fresh start and offer login

The logout WebView was closed early Logged out on the store if the page loaded at all Call Get login status to confirm

The `session` cookie lasts 30 days and is renewed by every response, so it only runs out when the app is not used for that long. See Requests and sessions and Responses and errors .

## FAQ #

Can I pass my app's deep link as redirect_to?

Will the shopper lose the items they added before logging in?

Can my app collect the guest's details itself and then open checkout?

The shopper logged out but the login page signs them straight back in. Why?

How do I know when the prefill login is done?

Previous

Language, market and delivery location

Next

Product options and input fields
