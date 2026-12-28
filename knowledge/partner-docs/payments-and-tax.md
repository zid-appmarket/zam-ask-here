---
# Synced from https://docs.zid.sa/payments-and-tax-2535321m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-payments-and-tax
title: "Payments and tax"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/payments-and-tax-2535321m0
tags: [from-docs-site, partner-docs]
language: en
---

> Payments and tax - Zid Docs
# Payments and tax

Read-only views of how the store's customers can pay and how the store charges VAT: the store's enabled payment methods, the individual payment options a customer picks from at checkout, and the store's VAT configuration. Enabling, disabling or configuring payment methods and changing tax settings are not available through the API. Payments and tax charged on a particular order are part of the order, not this folder.

## What the resources are #

A **payment method** is one enabled way of paying in the store: a card gateway, bank transfer, a payment link, a prepaid wallet, cash on delivery or cash on pickup. Each has a numeric `id` and a `type` (`cc`, `zid_bank_transfer`, `payment_link`, `prepaid`, `zid_cod`, `zid_pickup`).

A **payment option** is one choice shown to a customer. A card gateway contributes one option per card network or wallet it offers (for example Apple Pay, mada, Visa/Mastercard), so several options share the gateway's `id`. Cash on delivery and cash on pickup contribute one option per shipping method that offers them.

**Store-wide VAT settings** under `tax_settings`: whether the plan includes VAT (`can_use_vat`), whether VAT is turned on (`vat_activate`), whether product prices include VAT, whether shipping fees are included in the VAT calculation, the "VAT self-paid" setting, and the rate for countries without their own settings (`other_countries_tax_percentage`).

**Per-country VAT settings** in `countries`: one entry per country the merchant configured, with its `tax_percentage`, VAT registration number, certificate link and visibility settings.

## Endpoints by sub-folder #

### Payment methods #

List payment methods : what the merchant has enabled, with fees and icons.

List payment options : the checkout choices built from those methods, each with an option code in `value`.

### Tax settings #

Retrieve VAT settings

## Which payment list to use #

Question Use

Which gateways and methods has the merchant enabled, and with what fees? List payment methods

Which choices does a customer see at checkout (card networks, wallets, cash per shipping method)? List payment options

Is a prepaid wallet or payment link enabled? List payment methods : the options list leaves both out.

## Rules for payment methods #

**Scope.** Both lists need **Payments** (Read).

**No paging, no filters.** Each returns the whole list in one response.

**Different envelopes.** List payment methods returns `code`, `message` and the items under `payload`. List payment options returns `status`, `message` and the items under `payment_options`. Read each page's schema.

**IDs are not unique keys in the options list.** The same `id` appears once per option of a gateway and once per shipping method for cash on delivery. Key options by `id` and `value` together (and by name for cash options, whose `value` is always `direct`).

**Plan filter.** The methods list leaves out bank transfer, online gateways and buy-now-pay-later gateways when the store's plan does not cover them. The options list applies no plan filter.

## Rules for tax settings #

**Scope.** **Vats** (Read).

**Percentages are fractions.** `0.15` means 15%; a 15% rate for Saudi Arabia comes back as `0.15`.

**Plan limits shape the answer.** When the plan does not include VAT, `can_use_vat` is false and the other switches hold their defaults. Check `vat_activate` as well: a plan can include VAT that the merchant has not turned on. When the plan does not include per-country tax, `countries` is empty; otherwise it is cut to the number of countries the plan allows.

**Caching.** The result is cached per store and the cache is cleared when the merchant saves tax settings, so a change made in the dashboard shows on the next read.

## Behaviour to expect #

On the two prepaid methods, `name` is an object with `ar` and `en`, while other methods return a string. Handle both.

Card and payment link methods carry an `icons` array; prepaid methods carry `icon`, which can be null.

In the options list, one Zid Pay gateway ID can appear several times (for example Apple Pay, Visa/Mastercard, mada, KNET, Amex), and cash on delivery appears once per shipping method with `value` `direct`.

## FAQ #

Why does the same ID appear several times in the payment options?

Why is name sometimes an object?

In what currency is fees_string?

Can my app enable a payment method or change its fees?

How do I turn the tax percentage into a multiplier?

Why is countries empty although the merchant charges VAT?

Can my app change the VAT rate?

Previous

Delete store logo

Next

List payment methods
