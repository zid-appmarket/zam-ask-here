---
# Synced from https://docs.zid.sa/build-a-secure-embedded-app-2569153m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-build-a-secure-embedded-app
title: "Build a secure embedded app"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/build-a-secure-embedded-app-2569153m0
tags: [from-docs-site, partner-docs]
language: en
---

> Build a secure embedded app - Zid Docs
# Build a secure embedded app

The end-to-end design for an app that opens inside the Zid merchant dashboard and serves many stores: setup, OAuth install, opening the app, sessions, token rotation, OAuth refresh, uninstall and reinstall. Each step gives the security reason in a sentence, and the page ends with a checklist and fixes for the problems partners hit most. The basics of the embedded experience are in Embedded apps and the OAuth basics in Authorization ; this page builds on both. Every flow here is implemented and tested in the Zid embedded app sample (https://github.com/zidsa/embedded-app-sample).

In short

The embedded token is a value you create. Zid adds it to your App URL when the merchant opens your app, so treat it as a one-time launch credential, never as an API credential: exchange it on your server for a short-lived session, then register a new token straight away. Zid's API is called only from your server, with the store's OAuth tokens.

## How an embedded app opens #

An embedded app is your own web page that the Zid dashboard shows in an iframe. Zid does not host or proxy it. When a merchant opens your app, Zid loads your **App URL** with two query parameters:

`token`: the value you last stored with Set embedded app token . With no stored value, the URL has no `token` parameter.

`language`: `ar` or `en`, the merchant's dashboard language.

If your App URL already has a query string, Zid adds `&token=…` instead of `?token=…`.

Three different credentials take part. Keep them apart:

Credential What it does

OAuth tokens (`authorization` and `access_token`) Call Zid's Merchant API for one store. Only your server holds them.

Embedded token Tells your server which store opened your page. It has no access to Zid's API.

Your session Lets your page call your own API after launch. You issue it and choose its lifetime.

What the embedded token does not carry, so your design must not rely on it:

**No expiry.** It stays valid until you replace or delete it.

**No user.** It identifies the store, not the team member. Every team member allowed to view embedded apps receives the same value.

**No signature.** Your server recognises it only by looking up what you stored.

## Before you start #

Set these in your app in the Partner Dashboard:

Field Value

App URL The page Zid loads in the iframe, for example `https://app.example.com/embedded`

Redirection URL Your page that starts the install, for example `https://app.example.com/install`

Callback URL Your page that receives the code, for example `https://app.example.com/oauth/callback`

All three use `https` on your own domain. The `redirect_uri` you send must match the Callback URL exactly: scheme, host, path and trailing slash.

Grant the **Embedded Apps** (Read and Write) scope, then switch on **Run this app embedded inside the dashboard** in **General settings**. The switch cannot be saved without the scope.

Grant the scopes your app reads, for example **Store Core Details** (Read) to read the store's ID.

Note your app's **App Market ID**: the number in your app's address in the merchant dashboard (`dashboard.zid.sa/…/apps/<app_id>/embedded`). It is not your OAuth client ID.

In the **Webhooks** tab, subscribe to the uninstall and refund App events with a secret header of your own.

Serve the embedded page at the exact App URL. A different page there (for example a landing page that forbids framing) makes the dashboard show "refused to connect".

To test, install on a development store and expose your local server through an `https` tunnel. A tunnel address is fine while your app is a draft; submitting it for review needs your own domain. Tunnel inspectors record full URLs, launch tokens included, so use test stores only. The sample app (https://github.com/zidsa/embedded-app-sample) also runs fully on your machine against a fake Zid, with a mock dashboard and end-to-end tests.

## The recommended design at a glance #

A token copied from a URL, a log or a browser history stops working once it has been used and the grace period (Flow 3) has passed.

## Flow 1: install #

1 .

**Start at your Redirection URL.** Create a random `state` and a PKCE verifier, keep both in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie for 10 minutes, and redirect straight to Zid's authorization page: `https://oauth.zid.sa/oauth/authorize?client_id=…&redirect_uri=…&response_type=code&state=…&code_challenge=…&code_challenge_method=S256`. Show no sign-in page of your own first. Zid opens this page in a new top-level tab, so a `Lax` cookie comes back with the callback.

2 .

**Check the callback.** Refuse it when `code` is missing or `state` does not match your cookie.

3 .

**No `state` at all?** The request did not start at your Redirection URL (an old tab or a replayed link). Do not use its code: redirect to your Redirection URL to start again.

4 .

**Exchange the code once, on your server.** `POST https://oauth.zid.sa/oauth/token` with `grant_type=authorization_code`, `client_id`, `client_secret`, `redirect_uri`, `code` and `code_verifier`. A code works once and for 10 minutes; never retry the exchange.

5 .

**Keep the tokens.** Send `authorization` as `Authorization: Bearer …` and `access_token` as `X-Manager-Token` ( Credentials and headers ). Encrypt both, with the `refresh_token`, before saving.

6 .

**Find the store.** Call Get store core details with the new tokens and key everything on its `id`. Never take the store from a query parameter.

7 .

**Create the first embedded token:** 32 random bytes from a secure generator, as URL-safe text (Zid stores up to 1,500 characters). Call Set embedded app token with it; once Zid answers 2xx, save only its SHA-256 hash.

8 .

**Send the merchant into the dashboard** (next section).

PKCE (`code_challenge` with `S256`) is optional on Zid but recommended: it binds the code to the browser that started the install. If you use it, send `code_verifier` only when you sent a challenge; a verifier without a challenge is refused.

### Send the merchant back to the dashboard #

Zid does not open your app after the code exchange: the callback is your page, in the merchant's tab. End it with a redirect to your app inside the dashboard:

```
`https://dashboard.zid.sa/{language}/stores/{store_id}/apps/{app_id}/embedded`
```

`store_id`: the store's `id` from step 6.

`app_id`: your App Market ID, not your OAuth client ID.

`language`: `ar-sa` or `en-sa` switches the merchant's dashboard to that language. Any other value opens the dashboard in the language the merchant last used.

Register a token after every install

Uninstalling removes the stored value together with the installation. After a reinstall your App URL opens without `token` until your server calls Set embedded app token again.

## Flow 2: when Zid installs the app for the merchant #

Some apps are installed by Zid on the merchant's behalf. For those, Zid sends each store's credentials to a credentials address and request headers that Zid's partnerships team agrees with you, instead of running Flow 1:

```
` { "data" : [ { "store_id" : "…" , "store_name" : "…" , "store_url" : "…" ,
"authorization" : "…" , "access_token" : "…" , "refresh_token" : "…" , "expires_in" : "…" } ] } `
```

`data` holds one entry per store. Check the agreed header value before you trust the body, then confirm each store with Get store core details using its tokens, and continue from step 7 of Flow 1. Without a registered token, the merchant opens your app with no `token`.

## Flow 3: open the app #

What your server does with a launch token:

**Claim before any network call.** One database update that moves the token from current to previous only if it is still current (`UPDATE … WHERE current_hash = ?`, then check that one row changed). Two requests with the same token can then never both win; the loser takes the grace path.

**Keep the previous token for 5 minutes.** The dashboard can keep your app's URL for a few minutes (currently up to 3), so a merchant who leaves and comes back soon is sent the previous token again; two tabs opened together do the same. A shorter grace makes those launches fail. Do not go much longer: the grace is how long a copied URL keeps working.

**If registering the new token fails**, the store has no current token. Launches with the previous token still work during the grace and retry the registration; a scheduled job retries too.

Swap the URL token before anything else

Read the token, remove it from the address bar and exchange it in the first request your page makes. Send the session as a Bearer header, never as a cookie: browsers often block third-party cookies inside iframes.

## Flow 4: keep the session going #

Renew the session while the merchant is active (for example every 10 minutes, each renewal valid 15 minutes), up to a maximum such as 8 hours. Renew with the session itself, never with the launch token.

Keep the session in memory, or in `sessionStorage` if your page must survive a reload of the iframe: a reload loads your App URL without `token`, because your page removed it. Never use `localStorage`, which outlives the tab.

When the session ends, ask the merchant to open the app again from **Apps** in the dashboard.

The merchant signing out of Zid changes nothing on your side. The current embedded token stays at Zid and has not been in any URL yet; the next launch uses it.

Never call Delete embedded app token when a merchant signs out of your app: the next launch would open without `token`. Uninstalling removes the value already, so you rarely need that call.

## Flow 5: token rotation and concurrency #

**One rotation per store at a time.** Run registration under a per-store lock, and change your record only after Zid answers 2xx. Two rotations in flight can leave Zid holding one value and your record another, and every later launch then fails.

**Rotate on a schedule too**, for example every 24 hours, so a token that leaked but was never used does not stay valid for long. Keep the grace period for scheduled rotations as well.

**To cut access at once** (a "sign out everywhere" action), retire the current token without a grace period, end every session of the store, then register a new token.

Set embedded app token is limited to 60 calls a minute per app and store, far more than one call per launch needs.

## Flow 6: OAuth tokens and refresh #

Token lifetimes and the refresh request are in Authorization › Refresh on a schedule : the `refresh_token` lasts one year and is single use, so it runs out long before `authorization`.

**Refresh on a schedule, not only on expiry.** Refresh every store with `grant_type=refresh_token` well inside the refresh token's year (about every 10 months at the latest). A store left alone for a year can no longer be refreshed.

**One refresh per store at a time.** Each refresh replaces all three tokens and the old ones stop working, so two parallel refreshes with the same refresh token leave one of them failing, and any worker still holding the old tokens gets `401` until it reloads them. Refresh under a per-store lock, re-read the stored tokens inside it, and let other requests wait for the result.

**Check the response before saving.** Save the new set only when `authorization`, `access_token`, `refresh_token` and `expires_in` are present. Every refresh returns a new `refresh_token` and revokes the old one, so save all of them together.

A failed refresh with an invalid refresh token means the app needs a new install; tell the merchant rather than retrying in a loop.

## Flow 7: uninstall and reinstall #

**Check the event** before acting: your secret header (App events carry no signature), and that `app_id` is yours.

**Confirm with Zid before deleting.** Uninstall revokes the store's tokens, so an API call with them answers `401` or `403`. Delete only then: a forged event can then never wipe a working store.

**The event can arrive before the tokens are revoked.** If the check still succeeds, mark the store and check again a few minutes later; clear the mark if the tokens still work after about 30 minutes (for example, the merchant reinstalled).

**Answer first, then process**, within 30 seconds, and make the handler safe to run twice: events can arrive late, more than once or out of order.

**Delete what you no longer need:** tokens, sessions, launch logs and the store's data, as your privacy policy says.

## Many stores, one app #

Every store that installs your app is a separate tenant. One merchant can own several stores; each is its own installation with its own tokens and embedded token.

Key every record on the store's `id` from Zid, and scope every query by it.

Take the store from the session or the launch token on every request, never from the URL, body or headers.

Locks for rotation and refresh are per store, so one slow store never blocks the others.

A per-store limit applies to most Merchant API calls; see Rate limits .

## Security checklist #

**The embedded token**

32 random bytes from a secure generator, unique per store, never derived from store data.

Stored only as a SHA-256 hash, looked up by that hash.

Claimed once per launch with an atomic update; replaced at every launch and on a schedule.

**Your page and the iframe**

`Content-Security-Policy: frame-ancestors https://dashboard.zid.sa` on the embedded page. Never `*`. Send no `X-Frame-Options` header there; `frame-ancestors` replaces it.

`frame-ancestors 'none'` on every other page (install, callback, sign-in).

`Referrer-Policy: no-referrer`, so the launch token never leaves in a `Referer` header.

A strict CSP with no third-party scripts on the embedded page: any script there can read the token and the session.

Optional: if your server returns the page's HTML, accept a launch only with `Sec-Fetch-Dest: iframe`. A copied link opened in a tab then fails. Non-browser clients can send any header, so this only stops casual reuse.

**Your server**

OAuth tokens and `client_secret` encrypted at rest and never sent to the browser.

API answers marked `Cache-Control: no-store`.

Launch URLs kept out of your logs (they carry the token).

**What a session may do**

Ask for a confirmation, or your own sign-in, before destructive or sensitive actions: the token says which store, not which person.

Log each launch, and keep a way to cut a store off at once (Flow 5).

## Threats and what stops them #

Threat What stops it

A launch URL is copied from history, logs or a shared screen One-time use plus the 5-minute grace

A token leaks but is never used Scheduled rotation

Two requests race with one token Atomic claim, per-store lock

A copied link is opened outside the dashboard `frame-ancestors`, one-time use

Another site frames your page `frame-ancestors` limited to the Zid dashboard

A stolen or replayed authorization code `state`, PKCE, single-use codes

Someone guesses a token 256 random bits, lookup by hash

Your database leaks Token hashes only, OAuth tokens encrypted

A forged uninstall event Secret header, `app_id` check, confirmation with Zid

One store's request reaches another store Store taken only from the session

A team member misuses the app Confirmation or your own sign-in for sensitive actions

## Troubleshooting #

What you see Likely cause and fix

"Refused to connect" in the iframe Your App URL serves a page that forbids framing. Allow `frame-ancestors https://dashboard.zid.sa` on the exact App URL.

App URL opens without `token` No token registered (failed call, reinstall, or Zid-installed app). Register one.

401 on every launch Your record and Zid's value differ, often from two rotations at once. Claim atomically, rotate under a lock, register a fresh token.

Reopening after a minute or two fails Grace for the previous token is under 3 minutes. Use 5 minutes.

Session lost after reloading the iframe The reload has no `token`. Keep the session in `sessionStorage`.

Install ends on your own page Your callback does not redirect. Redirect into the dashboard (Flow 1).

State mismatch on every install The state cookie was dropped. Use `SameSite=Lax` on the top-level install tab.

Token exchange fails `redirect_uri` differs from the Callback URL, the code was used or is older than 10 minutes, or `code_verifier` does not match.

Refresh fails with an invalid token Two refreshes ran at once, or the refresh token is over a year old.

Set token answers 400 / 401 / 404 / 422 Not installed on the store / missing scope or expired token / token belongs to no app / empty `token`. See Set embedded app token .

## FAQ #

Is there a working example?

Do I have to create a new token every time the merchant opens the app?

Anyone with the token can open the app as that store. Is that safe?

Should I send PKCE?

Why do I need to refresh tokens that last three years?

What happens when the merchant signs out of Zid and comes back tomorrow?

Can I read the token I stored at Zid?

Can I tell which team member opened the app?

Why does the scope parameter in my authorization request make no difference?

Previous

Overview

Next

Overview
