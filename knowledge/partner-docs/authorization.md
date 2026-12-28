---
# Synced from https://docs.zid.sa/authorization-2536541m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-authorization
title: "Authorization"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/authorization-2536541m0
tags: [from-docs-site, partner-docs]
language: en
---

> Authorization - Zid Docs
# Authorization

Every app in Zid App Market gets access to a merchant's store through **OAuth 2.0**, with the authorization code grant. It is the only way a public app is authorized: the merchant installs your app, approves the scopes you set, and your server receives that store's tokens. This page is the whole flow, in the order you build it.

**Building for one store only?** A private app can use the same flow, or get its tokens from the Zid Bridge Tool . Zid Bridge is also where you can check your Client ID, Client secret and scopes before going live. It is not a way to authorize an App Market app.

## The flow at a glance #

1 .

**Set up your app** in the Partner Dashboard: Redirection URL, Callback URL, scopes, Client ID and Client secret.

2 .

**The merchant installs your app.** Zid opens your **Redirection URL**.

3 .

**Your server sends the merchant to Zid's authorization page**, with a random `state` and a PKCE challenge.

4 .

**The merchant approves.** Zid sends a one-time code and your `state` to your **Callback URL**.

5 .

**Your server exchanges the code** for the store's tokens, within 10 minutes, once.

6 .

**Your server calls the API** with both tokens, and refreshes them on a schedule.

Two addresses are involved:

Address Used for

`https://oauth.zid.sa` Authorization (`/oauth/authorize`) and tokens (`/oauth/token`)

`https://api.zid.sa/v1` Every Merchant API call

Your app must run on a server: it keeps the Client secret and every store's tokens, and neither may reach a browser or a mobile app.

## 1. Set up your app #

In the Partner Dashboard (https://partners.zid.sa), go to **Apps → All Apps** and open your app (or create one with **Create application**, then open it).

On the **App details** tab, under the app links:

Field What Zid does with it

**App URL** Your app's address. For an embedded app, the page Zid loads inside the dashboard

**Redirection URL** Zid opens it when a merchant installs your app. It starts the OAuth flow (step 3)

**Callback URL** Where Zid sends the code after the merchant approves. The `redirect_uri` you send must be exactly this address

The **Callback URL** is labelled optional, but the OAuth flow needs it: Zid compares the `redirect_uri` of every authorization request with it, character for character (scheme, host, port, path and trailing slash).

On the **General settings** tab:

**Scopes**: choose what your app may read and write. Zid grants the scopes set here, whatever the authorization request asks for, so you do not send a `scope` parameter. See Justifying your scopes .

**API keys**: **OAuth 2.0 endpoint** (`https://oauth.zid.sa`), **Client ID** and **Client secret**. Copy them with the copy icon: a truncated or padded secret fails at the token exchange with "Client authentication failed".

## 2. The merchant installs your app #

The flow starts when a merchant installs your app from App Market in their dashboard. Zid opens your **Redirection URL**, and that page sends the merchant on to step 3 straight away.

Start the flow from the installation, not from a link of your own. If your app has plans, Zid shows the consent screen only to a store with an active subscription to one of them (the merchant picks the plan when installing); any other store gets `EC4`.

## 3. Send the merchant to Zid's authorization page #

Generate a new random `state` and a PKCE verifier for every request, keep both in the merchant's session (or an `HttpOnly`, `Secure`, `SameSite=Lax` cookie) for 10 minutes, and redirect:

```
``
```

Parameter Required Value

`client_id` Yes Your Client ID

`redirect_uri` Yes Your Callback URL, exactly as saved

`response_type` Yes `code`

`state` Yes, always send it A random value. Zid returns it unchanged with the code. Refuse a callback whose `state` does not match

`code_challenge` Recommended Base64url of the SHA-256 of your PKCE verifier

`code_challenge_method` With `code_challenge` `S256`

PKCE is optional for a server app, but Zid verifies it whenever you send a challenge, and it protects the code if it leaks. Use it.

```
``
```

What the merchant sees:

**Signed in to their dashboard**: the consent screen, with your app's scopes.

**Not signed in**: Zid sends them to their dashboard (your app's page) instead of a sign-in form. Ask them to sign in to their store and install or open your app again.

**Already approved the same scopes**: no consent screen; Zid sends the code to your Callback URL at once.

When something is wrong, or the merchant declines, Zid does **not** call your Callback URL. The merchant lands on their dashboard with an `error_code` (`EC1` to `EC5`, or `UNKNOWN`), and your server receives nothing. A `redirect_uri` that differs from your Callback URL ends this way too. Each code is explained in OAuth Errors & Troubleshooting .

## 4. Receive the code and exchange it #

Zid redirects the merchant to your Callback URL with `code` and `state`. In that same request:

1 .

Refuse it if `state` is missing or differs from the one you stored.

2 .

Exchange the code on your server. **The code is valid for 10 minutes and works once**: do not queue the exchange, and do not retry it with the same code. If it fails, start again at step 3.

```
``
```

```
``
```

Send the fields in the request body (form-encoded), not in the query string. `redirect_uri` must be the same value you sent in step 3. Send `code_verifier` only if you sent a `code_challenge`: a verifier without a challenge is refused.

The response:

```
` {
"token_type" : "Bearer" ,
"expires_in" : 94608000 ,
"authorization" : "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9..." ,
"access_token" : "eyJpdiI6Ii8vZ..." ,
"refresh_token" : "def5020035c1f..."
} `
```

Field What it is Where it goes

`authorization` The app token for this store (a JWT) `Authorization: Bearer <authorization>`

`access_token` The store's manager token `X-Manager-Token: <access_token>`

`refresh_token` Gets a new set of tokens Your token store only

`expires_in` Seconds until `authorization` expires (about 3 years) Save `now + expires_in`

`token_type` Always `Bearer` —

Save all three tokens together, encrypted, with the store's `id`. Read the `id` with the new tokens from Get store core details , and key every record on it: each store that installs your app is a separate installation with its own tokens.

Zid does not open your app after the exchange. End the callback by sending the merchant where they should be: your app, or, for an embedded app, your app inside their dashboard (see Embedded apps ).

## 5. Call the API #

Send both tokens on every request, with the store's `id`, the language you want and `Accept: application/json`:

```
``
```

Some endpoints check `Authorization`, others `X-Manager-Token` and `Store-Id`, so send the same set everywhere. Without `Accept-Language: en`, messages come back in Arabic. Which header each endpoint checks, and what a missing one looks like: Credentials and headers . Every call must use HTTPS.

## 6. Refresh on a schedule #

Token Lifetime

Authorization code 10 minutes, one use

`authorization` 3 years (always read `expires_in`)

`access_token` Replaced with every refresh; keep it with `authorization`

`refresh_token` **1 year**

🚨 **The refresh token expires two years before the `authorization` token.** An app that refreshes only after a `401` never refreshes: no `401` arrives in the first year, the refresh token expires unused, and when the `authorization` token expires the only way back is for the merchant to reinstall your app. **Refresh every store on a schedule, about every 10 months at the latest**, whether or not anything failed.

```
``
```

The response has the same fields as the code exchange. Three rules:

1 .

**Save the whole new set at once.** A refresh returns a new `refresh_token` and revokes the old one; keep the old one and your next refresh fails.

2 .

**Replace `access_token` too**, not only `authorization`.

3 .

**One refresh per store at a time.** Two parallel refreshes spend the same refresh token and one fails. Refresh under a per-store lock.

A refresh that fails because the merchant uninstalled your app never succeeds: stop and mark the installation inactive (see below).

## When you change scopes #

Your tokens keep the scopes the merchant approved.

**You add a scope**: every installed store keeps working with the scopes it already approved. Endpoints that need the new scope return `403` with `APP_PERMISSIONS_PENDING_APPROVAL` until the merchant approves it. The merchant sees your new permissions when they open your app in their dashboard and chooses **Continue allowing access** (or **Deactivate app**, which uninstalls it). A token that holds every scope (`*`) is refused on all endpoints until the merchant approves, then works at once. Any other token keeps the scopes it was issued with, and a refresh does not add the new one: after the merchant approves, send them through the authorization flow again (step 3) and store the new tokens.

**Do not refresh on a scope error.** A refreshed token carries the same scopes, so refreshing loops.

## When the merchant uninstalls #

Zid sends the `app.market.application.uninstall` event ( App events ) and revokes every token you hold for that store: `authorization`, `access_token` and `refresh_token`. Zid also deletes the webhooks your app created on that store, so there is nothing to clean up on Zid's side. Calls then return `401` ("Unauthenticated", or "The authentication token has been revoked"), and a refresh fails with "The refresh token is invalid". A refresh that fails is the sign of an uninstall. A reinstall runs the whole flow again and gives you new tokens.

## Errors #

Where it fails What you get

Authorization page (step 3) The merchant lands on their dashboard with `?error_code=EC1` to `EC5` or `UNKNOWN`; your server gets nothing

Token endpoint (steps 4 and 6) A JSON error body

An API call Zid's error envelope, with a code in `message.code`

Every code, its cause and the fix: OAuth Errors & Troubleshooting . API error formats: Responses and errors . Branch on `message.code`, never on the text: messages are translated and can change. On `429`, wait as long as the `Retry-After` header says: limits are per app and store ( Rate limits ).

## Security checklist #

A new random `state` for every authorization request, checked before the code is used.

PKCE with `S256`.

`redirect_uri` exactly equal to your Callback URL.

Client secret on your server only, never in a browser, a mobile app or a repository. If it leaks, ask Zid to rotate it.

Tokens encrypted at rest, stored per store, never sent to a browser.

Refresh on a schedule, one refresh per store at a time.

On uninstall, stop calling the API for that store.

Requirements Zid checks when it reviews your app: Public Apps OAuth Requirements .

## Sample apps #

Zid embedded app sample (https://github.com/zidsa/embedded-app-sample): Express and React, with `state`, PKCE, scheduled refresh, many stores and safe uninstall. The most complete reference.

Previous

Monitor your integration

Next

Public Apps OAuth Requirements
