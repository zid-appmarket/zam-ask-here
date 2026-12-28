---
# Synced from https://docs.zid.sa/erp-and-accounting-2537232m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-erp-and-accounting
title: "ERP and accounting"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/erp-and-accounting-2537232m0
tags: [from-docs-site, partner-docs]
language: en
---

> ERP and accounting - Zid Docs
# ERP and accounting

What an ERP, accounting, WMS or back-office integration needs from Zid, in the order you need it. Zid pushes orders, products, stock and customers to you by webhook; everything else you poll inside a 60-requests-per-minute budget, so decide push or pull per object before you write code.

## About this guide #

This guide is for developers, solution architects and functional consultants connecting one or more Zid stores to an ERP, accounting system, WMS or internal backend, as a private app (one store) or a public App Market app (many stores). It is system-neutral: it describes Zid's side of the contract and the decisions any ERP forces, not one vendor's connector.

**What it is.** A task-oriented companion to the endpoint pages. An endpoint page tells you what one call accepts and returns; this guide tells you which endpoints an ERP integration needs, in what order, and which behaviours break integrations in month three. Example values are labelled as examples: your store's IDs, codes and totals will differ; the shapes will not.

**What it is not.** Tax, legal or compliance advice. The VAT and invoicing pages describe platform configuration and field semantics only.

**Markets.** Zid stores operate in several countries; the platform is not Saudi-only. Rules that apply only to Saudi Arabia are marked "Saudi Arabia only", chiefly e-invoicing and the national short address. Everything else (money precision, order status, catalog, customers, discounts, wallets, webhooks) is market-independent. VAT is not a fixed 15%: it resolves per destination country (see Money, VAT and currency ), and the worked examples here happen to come from a Saudi store at 15%. If you build for stores outside Saudi Arabia, read that page closely and treat the e-invoicing half of Invoicing and e-invoicing as out of scope until a store tells you otherwise.

**Terminology.** Zid's own names are used throughout: Order, Order Status, Reverse Order (return), Credit Note, Inventory Location, Product Stock, Product Variant, Custom Option, Coupon, Bundle Offer, Customer Wallet. A note in brackets appears only where the Zid name does not convey the stock or accounting behaviour (for example Digital Products: non-stock items that need no shipping).

## Pick your reading path #

You are Doing Read in this order

Architect Designing the integration Push or pull (below) → Interface design and mapping → Errors, limits and silent gaps

Developer Writing the connector Credentials, scopes and the install journey → Order status and order sync → Webhook receiver

Finance consultant Mapping money and VAT Money, VAT and currency → Discounts, coupons and bundle offers → Invoicing and e-invoicing

## Five mistakes that break integrations in month three #

1 .

Putting `access_token` in the `Authorization: Bearer` header. It goes in `X-Manager-Token`; see Credentials, scopes and the install journey .

2 .

No monitored refresh job for the refresh token, which expires after one year; see Credentials, scopes and the install journey .

3 .

Recomputing totals instead of posting `payment.invoice[]`; see Discounts, coupons and bundle offers .

4 .

Triggering invoice logic off Order Status instead of payment status; see Invoicing and e-invoicing .

5 .

Retrying non-idempotent writes without searching first; see Webhook receiver .

## Before you start #

Read these pages first; this guide assumes them and does not repeat them.

Page Why it matters to an ERP integration

Start Here and Create your First App (Apps tab) Partner account, app registration, and how to get a development store to build against

Authorization (Apps tab) The OAuth flow and the two tokens every call needs

Zid App Activation & OAuth Policy (Apps tab) Mandatory install-flow rules; an ERP app that ignores them fails review

Rate Limiting (Apps tab) 60 requests per minute per app per store; this number shapes your whole sync design

Credentials and headers Which header each API family checks

Also worth knowing before you build: Zid publishes official SDKs, an MCP server and an AI agent skill. If your app needs a merchant-facing settings screen (connection details, field mapping), build it as an Embedded App with Zid MUI rather than as an external portal (see Embedded Apps in the Apps tab).

**Conventions used in this guide:**

Every endpoint links to its page. The endpoint page is authoritative for the complete request and response schema; this guide carries only the fields that change integration design.

`GET /v1/managers/store/orders` means `https://api.zid.sa` plus that path. Required headers differ by API family; see Credentials, scopes and the install journey .

Money fields: compute on `value` (full precision), display `value_string`. Never parse display strings.

Status and type codes are lowercase (`new`, `preparing`, `indelivery`, `product`, `coupon`). Display names are localized and must never drive logic.

If you build an AI assistant, search index or support playbook on this guide, treat each page section as one retrievable unit: it holds the claim, the field paths and one example.

## Push or pull: the one decision that shapes everything #

For every object your integration touches, answer one question: does Zid push changes to you (webhook), or must you poll (API)? Objects with webhook events run near real time at low request cost. Objects without events must be polled out of a capped budget (60 requests per minute per app per store, see Errors, limits and silent gaps ). Settle this map before sizing anything. Subscribe with Create webhook .

Object Webhook events Integration pattern

Orders `order.create`, `order.status.update`, `order.payment_status.update`, `order.tagged` (point of sale only), `order.refund.create`, `payment.failed` Event-driven, with `updated_at` polling as a backstop

Products `product.create`, `product.update`, `product.publish`, `product.delete` Event-driven

Product stock `product.stock.create`, `product.stock.update`, `product.stock.delete` Event-driven; read in full for the initial load

Inventory locations `location.create`, `location.update`, `location.delete`, `location.shipping-zone.attach`, `location.shipping-zone.detach` Event-driven, rarely polled

Product categories `category.create`, `category.update`, `category.delete` Event-driven

Customers `customer.create`, `customer.update`, `customer.merchant.update`, `customer.login` Event-driven

Abandoned carts `abandoned_cart.created`, `abandoned_cart.completed` Event-driven

Returns None Poll: trigger off the order reaching `reverse_in_progress`, or off `order.refund.create`

Credit notes None of their own Poll per order: trigger off an order status change; read after returns, cancellations, edits

Coupons None Poll on your own schedule

Bundle offers None Poll; read before order reconciliation

Customer wallets and cashback None Poll; treat as money movements, never as a mirrored balance

Loyalty None Read for reconciliation; never synchronize balances

Shipping, tax settings, store identity, brands, tags None Cache at startup; re-read periodically

What the Merchant API offers per object:

**Orders:** list, view, create, status, tags, comments.

**Products, stock, locations, categories:** full read and write.

**Customers:** list, view, profile, create, update, tags, bulk, import.

**Abandoned carts:** read, plus reminder messages.

**Returns:** the full lifecycle (view, calculate, create, waybill, update products, refund, reasons).

**Credit notes:** read per order.

**Coupons:** list, view, create, update, delete, bulk. **Bundle offers:** list, view, create, update, delete.

**Customer wallets:** balance, credit, debit, bulk, transactions, cashback rules (see Wallets and cashback ).

**Loyalty:** read the configuration, manage rules.

**Shipping, tax, store, brands:** read; no change events exist for them.

The exact events and their conditions are listed on Create webhook ; there are no other event names for these objects.

Two events finance must not miss

`order.refund.create` is the only push signal anywhere in the returns flow, and `payment.failed` is the only one for failed payments: subscribe to both. `order.tagged` fires only from point-of-sale edits, not from the Merchant API order tag endpoints, so do not use it to confirm your own tag calls.

## Where to find each topic #

ERP concern Page

Which data is pushed and which is polled; exact event names This page

Base URLs, headers per API family, `401`s; OAuth, `state`, token storage and expiry; install flow and app review; scopes, `403`s, eligibility Credentials, scopes and the install journey

Order and invoice totals, VAT maths, rounding; VAT rate per country; multi-currency; JSON types, string or number money, UTC timestamps Money, VAT and currency

Status mapping; order pull, order create, fulfillment locations, tags and comments Order status and order sync

Which fields are on List, View and the webhook, and what to map Order fields reference

Product, variant and stock sync, catalog load; options, kits, promotions and recipes Products, variants and stock

Customer matching, B2B fields, tags Customers

Any discount question; coupons, bundles, progressive rules Discounts, coupons and bundle offers

Store credit, wallet balances, cashback Wallets and cashback

Marketplace order typing, invoicing, returns, personal data Marketplace orders

Sync direction, ownership, reconciliation design; mapping Zid objects to ERP objects Interface design and mapping

Returns trigger, credit notes, refunds Returns, credit notes and refunds

Webhook receiver, signature code, retries, idempotency Webhook receiver

Errors, limits, silent gaps Errors, limits and silent gaps

When the invoice is generated, invoice settings, invoice issuer, finance fields Invoicing and e-invoicing

Testing, cutover, go-live, escalation Testing, cutover and go-live

## FAQ #

Which objects can I keep in sync with webhooks alone?

Is there a webhook for a new return or credit note?

Do I need a private app or an App Market app?

Does this guide apply to stores outside Saudi Arabia?

Previous

Overview

Next

Credentials, scopes and the install journey
