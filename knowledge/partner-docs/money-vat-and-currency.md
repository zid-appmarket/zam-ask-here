---
# Synced from https://docs.zid.sa/money-vat-and-currency-2537234m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-money-vat-and-currency
title: "Money, VAT and currency"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/money-vat-and-currency-2537234m0
tags: [from-docs-site, partner-docs]
language: en
---

> Money, VAT and currency - Zid Docs
# Money, VAT and currency

How money is written in order payloads, how VAT is applied and which settings decide it, and how the order currency relates to the store currency. Discounts have their own page, Discounts, coupons and bundle offers ; tax documents are covered in Invoicing and e-invoicing .

**In short:** compute on `value` at full precision, display `value_string`, parse every money field to a decimal type at the boundary, and read the VAT rate that was applied from the order instead of hard-coding one.

## One money model: full precision in the API, two decimals on screen #

Every line of an order's totals breakdown (`payment.invoice[]`), and of a credit note's, has the same shape:

```
` { "code" : "total" , "value" : "314.96637500000000" , "value_string" : "314.97 SAR" , "title" : "Total" } `
```

Compute on `value`, which carries up to 14 decimal places. Display `value_string`. Never parse display strings.

Branch on `code`. Never branch on `title`, which is the stored label of the line.

The storefront shows 2 decimals while the API carries full precision. For example, a catalog price of `120.0025` net is shown as `120.00`, and its VAT-inclusive line as `138.00`, while the API line holds `120.0025` and `138.002875`. Post the API total into the ERP and add a rounding line if your ERP recomputes differently; never "correct" the source figure.

Lines with code `shipping` or `zid_cod` and a zero value are left out of `payment.invoice[]`.

Orders placed before mid-2025 can also carry a `shipping_vat` line with value `0`. On later orders VAT on shipping is part of `taxable_amount` and `vat`.

Product catalog prices accept 4 fractional digits (up to 15 digits in all). Most ERPs store 2 or 3, so decide the rounding rule and direction once, and never write a rounded value back as if it were the source price.

## JSON types: parse defensively #

The payload mixes JSON types in ways that cannot be predicted from a field's name, because different fields come from different storage types. Deserialize money to a decimal type at the boundary and coerce booleans, whatever JSON type arrived. A strict typed deserializer fails on real payloads.

Pattern Examples What to do

Money as a string with 14 decimals `order_total`, `payment.invoice[].value`, line `tax_amount`, line `net_sale_price` Parse to decimal

Money as a number `transaction_amount`, line `net_price`, `total`, `discounted_total`, `discounted_tax_amount` Parse to decimal too: `91.98849999999999` is float noise

Booleans as `1` / `0` `is_guest_customer`, `has_different_consignee`, `is_gift_order`, `customer.verified` Coerce; never compare with `=== true`. POS orders send `is_guest_customer` and `is_gift_order` as `true` / `false`, and `has_different_consignee` can arrive as `true`

Booleans as `true` / `false` `requires_shipping`, line `is_taxable`, line `is_discounted`, `cod_confirmed` Same coercion helper

Empty `null` or `[]`, filled object line `discounts`: `null` or `[]` when nothing applied, `{"coupon": {...}}` when something did Treat both `null` and `[]` as "no discounts"

Object or null, by level line `weight`: `{value, unit}` in kilograms, or null; the order's own `weight` is a bare number Check the level before assuming a shape

A line's `tax_amount` is a number, not a string, on lines a Bundle Offer discounted, because it is recomputed for the discounted price. One coercion helper per type covers all of these cases.

**Dates.** `created_at` and `updated_at` are UTC, formatted `Y-m-d H:i:s`. `issue_date` is not a timestamp: it is a display string such as `05-10-2026 | 11:20 ص` (`d-m-Y | h:i A`), in the store's time zone and in Arabic digits and letters. Do not parse it, and do not compare it with `created_at`; the two differ by the store's UTC offset by design. Use `created_at` / `updated_at` for all date logic, and remember that the date-only filters of List orders use Asia/Riyadh day boundaries.

## VAT: a fraction in logic, a percent in labels #

`tax_percentage` on an order line is a fraction (`0.15` for 15%), and so are the rates returned by Retrieve VAT settings . Display layers use the percent form (`15`, `VAT (%15)`).

Older orders carry a percent

On orders placed before mid-2025, line `tax_percentage` can be a percent, such as `13.0459`, and it equals `tax_amount / net_price × 100` for that line. If you import order history, treat a value of `1` or more as a percent. Rates on these orders are not always a round 15%; use `tax_amount` as charged and do not recompute it from a rounded rate.

VAT is charged after discount: on the discounted value of the taxable lines (lines with `is_taxable: false` add nothing), plus shipping and cash-on-delivery fees when the store includes them in VAT. Each line carries its own after-discount VAT in `discounted_tax_amount`, but VAT is computed on the order as a whole and each line's share of a discount is rounded to three decimals, so the lines' VAT does not always add up exactly to the `vat` line of `payment.invoice[]` (which also includes VAT on shipping and fees). Post the `vat` line as the order's VAT. An ERP that computes VAT before discount, or rounds per line before summing, drifts by small persistent amounts.

Read the rate from the order, never assume it

Never hard-code 15%, never infer the rate from the store's own country, and never recompute a rate you were given. The rate an order was charged is on each line as `tax_percentage`; the store's configuration is in Retrieve VAT settings (scope **Vats** (Read)).

**The rate depends on the destination, not only the store.** A store can hold a tax row per country (rate, VAT number, registration certificate), and destinations without a row of their own use the single `other_countries_tax_percentage`. At checkout the rate is taken from the country of the order's currency, and taken again from the shipping-address country when the order is shipped to another country. So one store legitimately charges different rates to different destinations, and a store can also have VAT switched off altogether (`vat_activate: false`). A country row set to 0% is not a reliable way to predict a 0% order: when the store also has a non-zero other-countries rate, checkout can apply that rate instead. The line's `tax_percentage` is the record of what was charged.

**Net or gross catalog prices.** Two store-wide switches in the VAT settings matter here:

Setting What it decides

`is_vat_self_paid` `true`: the catalog price already contains VAT and the merchant absorbs it, so the buyer pays the catalog price and Zid carves the VAT out of it. `false`: the catalog price is net and VAT is added on top.

`is_vat_included_in_product_price` Whether prices are shown to buyers including VAT. A display setting; it does not change what the buyer is charged.

Read both before you map catalog prices to ERP prices: getting the self-paid switch wrong puts every document off by the VAT rate. Order lines carry both forms (`net_price` and `gross_price`, and the other net/gross pairs), so order posting does not depend on the switch; see Order fields reference . There is no webhook for VAT setting changes; read the settings again before tax-sensitive processing.

## Currency: order currency vs store currency #

Every money figure on an order is in the order currency (`currency_code`), not necessarily the store's. Record both currencies and both rates, and decide once which figure posts to the general ledger. After VAT, this is the most common source of wrong numbers in an ERP, and it matters for every store outside Saudi Arabia and for any store selling in more than one currency.

An order is in the currency the buyer used. `currency_code` is the order currency, and every money figure on the order (line prices, `payment.invoice[]`, `order_total`) is in it. Post with `currency_code` attached, or you book the right number against the wrong unit.

Two currencies and two rates are recorded on every order, in the `currency` block (full order only):

Block Meaning

`currency.order_currency` `{id, code, exchange_rate}`: what the buyer saw and paid in. All order money is in this currency.

`currency.order_store_currency` `{id, code, exchange_rate}`: the store's base currency, with its rate when the order was placed.

`exchange_rate` is null when no rate was stored for that currency on the order.

Every rate is against US dollars, so a rate means "units of this currency per 1 USD". Zid takes the rates from an exchange-rate provider twice a day, at 08:00 and 18:00 Riyadh time, and the order keeps the rates of the moment it was placed. The API has no way to set or override a rate.

`transaction_amount` is derived, in the store currency. When the two currencies differ it is `order_total × store rate ÷ order rate`, using the two rates stored on the order when it was placed, so the conversion is historical and reproducible: it does not move when rates change. Do not re-convert at today's rate, and do not expect `transaction_amount` to equal what the payment gateway settled to the bank.

A credit note's `transaction_amount` is different: it is converted at the current rate each time you read the note, not at the order's rates. For a foreign-currency order, convert the note's `total` yourself with the two rates stored on the order, so the note matches the invoice it corrects.

`order_total_string` is formatted in the order currency and `transaction_amount_string` in the store currency. As everywhere, display the strings and compute on the numbers.

Decide once per deployment which figure posts to the general ledger: the order-currency total with its currency code, or the converted store-currency amount. Record both, plus both rates, so a later audit can reproduce the arithmetic.

A store that sells in several markets can hold its own product prices per market, each market with its own currency. Do not assume a single price list converted at checkout.

has_different_transaction_currency is not a multi-currency test

`has_different_transaction_currency` is true only when the order was paid with ZidPay and the order currency differs from the store currency. An order paid any other way in a foreign currency still has two currencies while the flag stays `false`. Compare `currency_code` with `currency.order_store_currency.code` yourself.

## Worked examples #

These are example orders. Your store's IDs and totals will differ; the shapes will not.

**Plain and variant order.** Lines VAT-inclusive `138.00` (net `120.0025`) and `64.98` (net `56.50`): subtotal `176.50`, VAT `26.48`, shipping `15.00`, cash-on-delivery fee `5.00`, total `222.98`. Invoice codes: `sub_totals_before_vat`, `taxable_amount`, `vat`, `sub_totals_after_vat`, `shipping`, `zid_cod`, `total`. The API carries the unrounded values: `120.0025 × 1.15 = 138.002875` and a total of `222.977875`.

**Single coupon order.** Coupon `ERP10PCT`, 10% on `120.0025`: discount `-12.00025`, VAT `16.2003375` (on `108.00225`, after discount), total `144.2025875` with the same shipping and fee. The line shows `discount_percentage: 0.09999…` next to `discounts.coupon.percentage: 10`.

**No shipping, no VAT.** An order of digital lines (a downloadable and a voucher) with `is_taxable: false`: `taxable_amount: 0` against a subtotal of `255.591`, `vat: 0`, no shipping line, and `requires_shipping: false`.

## FAQ #

Why does the order total differ from my ERP's total by a fraction?

Should I compute VAT myself from the store's rate?

Which amount do I post for a foreign-currency order?

How do I know whether catalog prices include VAT?

Previous

Credentials, scopes and the install journey

Next

Order status and order sync
