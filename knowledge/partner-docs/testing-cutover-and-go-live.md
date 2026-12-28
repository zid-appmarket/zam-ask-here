---
# Synced from https://docs.zid.sa/testing-cutover-and-go-live-2537247m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-testing-cutover-and-go-live
title: "Testing, cutover and go-live"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/testing-cutover-and-go-live-2537247m0
tags: [from-docs-site, partner-docs]
language: en
---

> Testing, cutover and go-live - Zid Docs
# Testing, cutover and go-live

What to test before an ERP integration touches a real store, how to switch over without losing events, what to monitor, how to escalate a problem to Zid, and the checklist to clear before go-live.

**In short:** never run a first pass against a production store. Create order allocates stock, Create return issues a credit note, refunds can call payment providers, and wallet credits move real money. Use a development store, set up as described in Create your First App in the Apps tab.

## Test matrix #

**Authorization and headers**

The full OAuth flow on a fresh store, including `state` validation and a replayed callback. See Credentials, scopes and the install journey .

Both tokens stored under distinct names; deliberate header swaps across the API families; a missing `Role: Manager`; token refresh; uninstall.

A scope change on an installed store, proving that you show a reconnect prompt instead of retrying the 403.

**Catalogue and customers**

Every product class in scope; variants; options and input fields with prices; several locations and unlimited stock; real Arabic content. See Products, variants and stock .

The documented limits: 32-character names on Create order, a duplicate customer mobile number answered with 409, tag writes from two systems at once. See Customers .

**Orders**

Storefront orders end to end.

List orders with and without `payload_type=default`; your code must fail loudly when lines are missing.

Allowed and refused status moves, a custom sub-status, and `indelivery` refused on an order that needs no shipping. See Order status and order sync .

Validate, then create; multi-currency; business (B2B) customers.

**Returns and wallets**

A full return, then a second partial return on another order, with mixed received, not received and damaged quantities, checking stock and `refund_total` separately.

Provider-handled and merchant-recorded refunds posting differently, and a second refund on the same return refused. See Returns, credit notes and refunds .

Wallet credit, debit, expiring credit, bulk partial success, and a store outside the supported currencies or without the wallet feature answering 403. See Wallets and cashback .

**Discounts and VAT**

Every discount mechanism in scope, with multiple discounts both on and off, proving that your reconciliation survives when only the largest discount applies.

A card or online-payment promotion asserted as not a bundle offer.

VAT-inclusive and VAT-exclusive prices; option additions included in line values; grouped products counted once. See Discounts, coupons and bundle offers and Money, VAT and currency .

Turning VAT on depends on the store's plan. If the VAT option is locked in your development store, Retrieve VAT settings shows that the plan does not include it: ask Zid partner support to enable VAT on that store, with its store ID.

**Failure injection**

Expired tokens and 429 answers.

Your webhook receiver answering 500, 206 or timing out; duplicate and out-of-order delivery; a bad signature. See Webhook receiver .

Write timeouts proving search-before-resend, with no double order, refund or credit.

An offline downstream system with a paced drain afterwards.

## Cutover #

1 .

Freeze master data on both sides.

2 .

Run the final load and reconcile it.

3 .

Register webhooks and check that they are healthy with Get webhook health summary .

4 .

Enable the delta sync in one direction, verify it, then the other.

5 .

Process a few real orders under observation, then release.

Keep acknowledging while you pause

To stop safely, keep your receiver answering and queueing events while you pause the downstream work. A receiver that fails moves its webhooks to degraded and then broken; a broken webhook gets no further deliveries, and events that were waiting are not sent again, even after Recover broken webhooks .

## Monitor #

Token expiry countdown and refresh success, per installation.

Webhook health, from Get webhook health summary .

Dead-letter queue depth.

401 and 429 rates.

Sync lag per object.

Reconciliation variance.

## Escalating to Zid #

Send:

the store ID and the App ID;

the endpoint, or the exact event name;

a redacted cURL of the request;

the full response, with its status, body and the `X-Request-ID` response header;

the time, with its timezone;

the behaviour you expected, with a link to the reference page;

how often it happens.

Redact every credential completely and never paste customer payloads. Channels: the Partner Help Center, the Zid developer Slack workspace, and your Partner Dashboard. Platform changes are announced in the Zid partner changelog (https://changelog.partner.zid.sa/); subscribe to it.

## Go-live checklist #

Eligibility confirmed.

Install journey matches the Zid App Activation & OAuth Policy in the Apps tab: `state` validated, OAuth before onboarding, no token pasting, "service ready" set only when the integration is really ready.

Scopes final, minimal and consented.

Tokens stored separately, with the mapping documented.

One request wrapper per API family, including `Role: Manager` and `Store-Id`. See Credentials and headers .

Refresh job scheduled from `expires_in` and run once; a named owner recorded.

Webhook signature verified over the raw bytes; every acknowledgement path answers 200, 201, 202 or 204.

Idempotency key reserved before business work; search-before-resend on every non-idempotent write.

Full payload wherever lines or money are needed.

Cross-reference table backed up; initial load reconciled.

Reconciliation scheduled and reporting; alerting live.

Rollback documented and tested.

## FAQ #

Can I test against a merchant's production store if I am careful?

Which response codes count as a successful webhook delivery?

What should I include when I report a failed request?

If my receiver was down, will Zid resend the events I missed?

Previous

Invoicing and e-invoicing

Next

Overview
