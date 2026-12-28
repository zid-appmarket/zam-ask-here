---
# Synced from https://docs.zid.sa/credentials-scopes-and-the-install-journey-2537233m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-credentials-scopes-and-the-install-journey
title: "Credentials, scopes and the install journey"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/credentials-scopes-and-the-install-journey-2537233m0
tags: [from-docs-site, partner-docs]
language: en
---

> Credentials, scopes and the install journey - Zid Docs
# Credentials, scopes and the install journey

Which token goes in which header for each API family, how long tokens live and what ends them, the install journey Zid requires of an ERP app, and which scopes an ERP integration needs. Field-level detail of each call stays on the endpoint pages; the OAuth flow itself is on the Authorization page in the Apps tab.

**In short:** store the two tokens under distinct names, give each API family exactly the headers it checks, refresh before expiry with a monitored job, start OAuth before anything else in the install, and request only the scopes your interface uses.

## Base URLs, API families and request headers #

One store gives you one token pair, but each API family expects it in different headers. Build your HTTP client to take the family as a parameter, and never hand a request builder for one family to another. This is the most expensive thing to get wrong, because the symptom is a `401` or `403` on a valid token.

API family Base path Headers it checks

Orders, returns, Customers, Coupons, Bundle Offers, Loyalty, Abandoned Carts, store settings, Webhooks, app management `/v1/managers/…` `Authorization: Bearer <authorization>`; `X-Manager-Token: <access_token>` on some route groups

Products, Categories, Attributes, Product Stock, Inventory Locations `/v1/products/`, `/v1/…` `X-Manager-Token` or `Access-Token`, `Store-Id`, `Role: Manager`

Customer Wallets, cashback rules, referrals, blogs `/v1/customer-wallets/…` and similar `X-Manager-Token`, `Store-Id`

All base paths are under `https://api.zid.sa`. Send `Accept: application/json` on every call in every family. The simplest safe client sends `Authorization`, `X-Manager-Token`, `Store-Id`, `Role: Manager` and `Accept-Language` on every request; see Credentials and headers for what each family does when one is missing.

### Verify a new token pair #

Call List return reasons (`GET /v1/managers/store/reverse-orders/reasons`) and assert HTTP `200` with `Content-Type: application/json`. This route checks both the bearer and the manager token, so it tests the whole pair. Without an `Accept: application/json` header, an unauthenticated call returns a `302` redirect to a login page, which HTTP clients that follow redirects turn into a misleading `200` HTML page. Always assert the content type, not just the status.

```
``
```

### Rules that never change #

1 .

The field named `access_token` in the OAuth token response is not the bearer token. It carries store context and goes in `X-Manager-Token` (or `Access-Token`). The field named `authorization` is the bearer token. Store them under distinct names (`authorization_token`, `manager_token`) with a comment recording which response field each came from. This single confusion causes more partner `401`s than anything else in the API.

2 .

`Store-Id` is the numeric store ID. The store UUID is a different identifier that also appears in payloads: keep both, never substitute one for the other.

3 .

On the Products family, `Access-Token` and `X-Manager-Token` carry the same value, and either one authenticates when `Role: Manager` is also sent. They differ without `Role`:

`Access-Token` without `Role: Manager` is read as a shopper token and fails with `401 {"detail": "No such user"}`.

`X-Manager-Token` without `Role` authenticates as the merchant, but the response comes back in the storefront shape: translated fields as single strings, unpublished products left out. So send `Role: Manager` with either header. If a Products call returns less than you expect, check `Role` before anything else.

4 .

Customer Wallets, referrals and blogs read only `X-Manager-Token`; `Access-Token` is not accepted there, and the call is refused with `403`.

5 .

On `/v1/managers/…` most route groups need only the bearer, but returns and return reasons, order tags and a few other groups also need `X-Manager-Token` (or `Access-Token`) and return `401` without it. Send it on every call.

6 .

A client built from the Orders contract returns `401` on every Products call and the reverse. If you get `401` with a fresh token, check the family first, the token second.

7 .

Response envelopes and error shapes differ by family; see Errors, limits and silent gaps .

## Authorization: OAuth 2.0, tokens and lifecycle #

Use the authorization code grant, validate `state`, exchange the code server-side, persist all four token fields with an `issued_at`, and run a monitored refresh job well before the refresh token expires. Full flow and sample code: the Authorization page in the Apps tab. The security requirements below are mandatory under the Zid App Activation & OAuth Policy (Apps tab): they are review criteria, not suggestions.

### OAuth 2.0 authorization code grant #

Required for App Market apps; works for private apps too.

1 .

Generate a `state` value (random, one-time, short-lived), bind it to the initiating session, and store it server-side.

2 .

Authorize: `GET https://oauth.zid.sa/oauth/authorize` with `client_id`, `redirect_uri` (exactly the registered value), `response_type=code` and `state`. The redirect URI must match the registered value exactly. Use PKCE where your client configuration supports it, and wherever Zid requires it.

3 .

On the callback, validate `state` before doing anything else and reject the request if it does not match the initiating session. Never log the authorization code, and never forward it into another URL.

4 .

Exchange promptly and server-side (a server component is mandatory): `POST https://oauth.zid.sa/oauth/token`, form-encoded, with `grant_type=authorization_code`, `client_id`, `client_secret`, `redirect_uri` and `code`. Do not hold a code while you provision anything: exchange first, provision after.

5 .

The response contains `access_token`, `authorization`, `refresh_token` and `expires_in`. Persist all four plus an `issued_at` timestamp immediately. Keep client secrets and tokens server-side only: never in browsers, mobile apps, client-side storage, logs, analytics or repositories.

6 .

Refresh with `grant_type=refresh_token`. Each refresh returns a new set of tokens, including a new `refresh_token`; store all of them.

Zid Bridge

Zid Bridge (`https://bridge.zid.dev`) walks the flow in a browser and hands you tokens without implementing callbacks. It is for testing and private apps only, never for an App Market app's install flow, where the policy requires OAuth to begin when the merchant selects Activate and forbids asking a merchant to paste tokens or type a Store ID. Expiry still applies.

### Token lifetimes #

Token Field in the token response Lifetime from issue

Bearer token `authorization` Three years; `expires_in` counts down to this one

Manager token `access_token` At least as long as the bearer token it was issued with

Refresh token `refresh_token` One year

The refresh token is the one that runs out first, and `expires_in` does not describe it. If it expires, the bearer token keeps working until its own expiry, but you can no longer renew it: the merchant has to authorize the app again. Long lifetimes make the failure mode silence: the integration runs correctly for months and stops on a day nobody is watching. Refresh well inside the refresh token's year (around the ten-month mark), keyed on your stored `issued_at` rather than on `expires_in`.

Three controls, not one:

1 .

A scheduled refresh job keyed on the stored `issued_at`, refreshing every connection whose refresh token is inside its last 30 to 60 days.

2 .

An alert on refresh failure: an unmonitored refresh job is a second silent failure.

3 .

A named owner in the runbook.

Zid also emails the partner account about bearer tokens approaching expiry: at 60, 30 and 15 days before, then daily through the final 14 days. Treat that as a safety net, not a control: it reaches a mailbox, not your scheduler, it cannot act on your behalf, and it is about the bearer token, not the refresh token.

On `401`, attempt one refresh-and-retry; if that fails, surface an explicit reauthorization-required state. Never loop retries against `401`. Your app must survive token renewal, reauthorization, reinstall and permission changes without creating duplicate or cross-store connections. When the merchant authorizes again, Zid revokes the store's older tokens for your app, so replace the stored pair at once.

### Uninstall and lost eligibility #

On uninstall, every token your app holds for that store is revoked: the bearer token, the refresh token and the manager token. Zid sends the `app.market.application.uninstall` event to the webhook URL set for your app in the Partner Dashboard (shipping apps do not receive it). Mark the tokens revoked, stop jobs, stop retrying, and stop processing that store's data.

A store that loses what the app needs is uninstalled the same way, with the same event:

a private app's store loses the API access add-on (expired, revoked, or a plan downgrade that drops it);

the store's subscription to a paid app plan expires.

A working token can die without an event you saw

A sudden `401` on a store that worked yesterday has three causes, in order of likelihood: expiry, an uninstall event you missed or failed to process, and an administrative revocation (for example a store that was closed). Surface a reauthorization-required state and tell the merchant which one it is. Do not retry, and do not assume a missing uninstall event means the install is still live.

## The install journey Zid requires #

OAuth comes first: before any partner registration, ERP credentials or tenant provisioning. Report "Service ready" only once setup is complete and the service can actually operate.

An ERP integration is the hardest case for Zid's Activation & OAuth Policy, because the app cannot sync anything until the merchant supplies ERP connection details and a field mapping. Read the policy before you design the first screen: the common ERP-vendor install flow (collect ERP credentials, provision a tenant, then connect Zid) is the exact pattern the policy rejects unless you have prior written approval.

**The standard journey:** merchant selects Activate → app starts OAuth → Zid requests consent → redirect to the registered callback → validate `state`, exchange the code → identify the store, record the connection → ERP linking, configuration, mapping → service ready.

What this means in practice for an ERP app:

OAuth comes first. Partner registration or login must not precede it.

The callback must process the OAuth result and continue the journey. Landing the merchant on a generic homepage, marketing page, or a settings area where they must hunt for the Zid integration is a rejection reason.

Never ask the merchant to paste a Zid access token, refresh token, manager token, API key, client secret or password, and never ask them to type a Store ID or store URL to establish the connection. The OAuth result tells you which store you are connected to: call Get store core details with the new tokens.

Keep the verified store pinned through signup, login and account linking. Do not attach a store to an existing ERP account just because an email address matches: require authenticated access and explicit merchant confirmation.

Do not start background synchronization before required terms and setup are complete, and do not describe the service as ready while mandatory setup is outstanding.

If your product truly requires service prerequisites before OAuth, that is the partner-managed setup model and it needs prior written approval from Zid. A free listing, no Zid plans or external billing does not grant it.

If you ship a settings or mapping screen inside the Zid dashboard, build it as an Embedded App (see Embedded Apps in the Apps tab) and do not require a separate login for it.

Apps that do not comply may be returned for correction, rejected at review, suspended or removed. If your app charges through Zid, plans and usage are handled by App subscription : see Get subscription details and Create or update usage-based charge . For an app with paid plans, the token exchange is refused (`400`, "App installation is not allowed") until the store has an active subscription to one of them.

## Scopes #

Request only the scopes your interface uses. Scopes are configured on the app, not on the authorize URL, and any change after install means the merchant must authorize again.

Select scopes per app in the Partner Dashboard; the merchant approves them at authorization. Request only what the interface uses: the policy requires it, and over-asking is a review finding.

A `scope` parameter on the authorize URL is ignored: Zid builds the consent request from the scopes configured on your app, and that list is the only thing that decides what a token can do.

**Who can change scopes, and when.** While your app is not published (Draft, Rejected or any other non-published status), you can select and change any available scope in the Partner Dashboard yourself. Once the app is published, scope changes require Zid's approval.

**Changing scopes after install forces re-authorization.** The authorize endpoint skips the consent screen only when the store's existing valid token carries exactly the scope set your app is now configured for. Add or remove one scope and that match fails, so the merchant sees consent again. Until they complete it, the old token stays alive with its old scope set, and every call needing the new scope returns `403`. Plan for this: ship a scope change as a prompted reconnect, not as a silent deploy, and detect it by `403` on a call you know is correct rather than by assuming your dashboard change took effect.

**What an ERP integration usually needs.** In the Partner Dashboard each group is picked as Read, or as Read and Write, which includes Read. Pick Read and Write for every group your app changes.

Scope codes What they cover

**Order Create** (Read and Write) Validate and create orders

**Orders** (Read), **Orders** (Read and Write) Orders, order tags, order fulfillment inventories, order credit notes

**Reverse Orders** (Read), **Reverse Orders** (Read and Write) Return reasons; creating and managing returns, refunds and return totals

**Abandoned Carts** (Read) Abandoned carts and reminders

**Products** (Read), **Products** (Read and Write) Product reviews and product questions; most product calls check no app scope

**Categories** (Read), **Categories** (Read and Write) Store categories

**Customers** (Read), **Customers** (Read and Write) Customers, customer tags, customer import

**Customer Wallet** (Read), **Customer Wallet** (Read and Write) Customer wallets and cashback rules

**Coupons** (Read), **Coupons** (Read and Write) Coupons and discount rules

**Bundle Offers** (Read), **Bundle Offers** (Read and Write) Bundle offers, including creating them

**Loyalty** (Read), **Loyalty** (Read and Write) Loyalty program

**Vats** (Read) Tax settings

**Payments** (Read) Payment methods

**Countries & Cities** (Read) Countries and cities

**Webhooks** (Read), **Webhooks** (Read and Write) Webhooks and their health

Points to plan around:

**Returns need the Read and Write level for almost everything.** Only listing return reasons accepts **Reverse Orders** (Read); creating a return, refunding it, and even calculating its totals (a read-like call) need **Reverse Orders** (Read and Write).

**Products, Product Stock and Inventory Locations check no app scope** on most calls: they check that the manager token can manage the store. Each endpoint page says which scopes it checks, or that none is checked. Request the product scopes anyway if your interface uses products: they are what the merchant approves at install.

**Read endpoints differ in what they accept.** Orders, customers, coupons, categories and store details accept either code of the group on their read endpoints. Customer wallets, referrals, loyalty, bundle offers, blogs and app subscription accept only the Read code on theirs. A dashboard selection of Read and Write carries both codes, so this matters only if you inspect token scopes yourself.

**OneSignal Notifications** (Read and Write) is the only scope for push notification settings, and it is needed to read them too.

Scopes are not the only gate

A `403` on a correctly scoped call usually means the merchant's plan does not include the feature, the store is outside the feature's supported market, or the manager lacks the permission. Private-app eligibility is commercial: the store needs the API access add-on, and an ineligible store cannot install the app. Verify eligibility before debugging OAuth.

## FAQ #

Which token goes in which header?

My product call returns fewer products than the dashboard shows. Why?

How long do tokens last, and which one should my refresh job watch?

I added a scope to my app. Why do calls that need it return 403?

Do I get an event when a store's API access ends?

Previous

Overview

Next

Money, VAT and currency
