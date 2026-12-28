---
# Synced from https://docs.zid.sa/discounts-coupons-and-bundle-offers-2537239m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-discounts-coupons-and-bundle-offers
title: "Discounts, coupons and bundle offers"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/discounts-coupons-and-bundle-offers-2537239m0
tags: [from-docs-site, partner-docs]
language: en
---

> Discounts, coupons and bundle offers - Zid Docs
# Discounts, coupons and bundle offers

Where each discount mechanism shows on an order, how Zid decides which discounts apply together, how to tell a Bundle Offer that fired from one that did not, and what to know before you create coupons or Bundle Offers through the API. Money precision and VAT are on Money, VAT and currency ; wallets and cashback have their own page, Wallets and cashback .

**In short:** post `payment.invoice[]` as the authoritative breakdown and use the mechanism fields for reporting only. Recomputing a total from mechanism inputs is how integrations end up fractions out with no explanation.

## Where each mechanism appears #

`payment.invoice[]`, `coupon` / `coupons[]` and line `discounts` are on full orders only: View order , order webhooks, and List orders with `payload_type=default`. The default List orders payload (`simple`) carries none of them, except `gift_card_details`.

Mechanism Where on the order Invoice line codes

Coupon, one or several `coupons[]` (the singular `coupon` misses a second coupon); line `discounts.coupon` `coupon`, `free_shipping_coupon`, `coupon_cod_discount`

Sale price Line fields (`net_sale_price`, `price_before`); no discount entry None of its own

Bundle Offer Line `meta.bundle_offer`; on lines it discounted, `discounts.discount_rule` and `is_discounted: true` `products_discount`

Online-payment or mobile-app discount rule Line `discounts.discount_rule`, with `is_discounted: false` `products_discount`

Automatic coupon (including online-payment coupons) `coupons[]`, like any coupon `coupon` and its siblings

Progressive (tiered) coupon `coupons[]`, like any coupon `coupon`

Loyalty points Line `discounts` entry `loyalty_points` `loyalty_redemption`

Qitaf and Mokafaa points Line `discounts` entry `qitaf_points` / `mokafaa_points` `qitaf_redemption`, `mokafaa_redemption`

Customer wallet Line `discounts` entry `customer_wallet` `wallet_redemption`

Free shipping No line entry `free_shipping_coupon` (coupon), `shipping_discount` (rule)

Cashback `cashback` (number, object or null): earned, not deducted None

Gift card `gift_card_details`, on every payload None

Each discount line that reduces the products subtotal is followed by a running-subtotal line: `sub_totals_after_coupon_discount`, `sub_totals_after_products_discount` or `sub_totals_after_loyalty_redemption_discount`. The discount-side codes are `coupon`, `shipping_discount`, `free_shipping_coupon`, `coupon_cod_discount`, `products_discount`, `loyalty_redemption`, `qitaf_redemption`, `mokafaa_redemption` and `wallet_redemption`. Handle these by code, and route any code you do not recognise to a review queue instead of dropping it.

`online_payment_discount` appears on the cart during checkout, as the discount the buyer would get for paying online. It is never an order field; once the order is placed, the discount shows as `coupon` or `products_discount` above.

## Which discounts apply together #

Zid runs two combination modes, and which one a store is in changes the totals you receive.

**Multi-discount off (the default).** Zid computes the coupon discount, the automatic discount (the larger of the Bundle Offers total and the best online-payment or mobile-app rule) and the loyalty redemption, keeps only the largest, and removes the others from the cart. Ties go to the coupon, then to loyalty. A coupon the customer entered can silently stop applying because a bundle beat it. The surviving mechanism is the one in `payment.invoice[]`; the others leave no trace.

**Multi-discount on.** `coupon`, `products_discount` and `loyalty_redemption` can all appear on the same order, each as its own invoice line.

The mode is the store setting `multi_discounts_support` together with a plan feature, so it varies per merchant and can change without any API event. A free-shipping or free cash-on-delivery coupon is kept next to an automatic discount, which is why `free_shipping_coupon` and `coupon_cod_discount` can appear next to `products_discount`. Point-of-sale carts get no automatic discount.

Never rebuild the charge from the mechanisms

Never reconstruct "what the customer should have been charged" from the mechanisms you can see, and never assume a coupon applied because it was attached to the cart. Post `payment.invoice[]`.

## Identifying Bundle Offers on an order #

Two different questions, two different field groups. Mixing them up is the most common bundle bug.

1 .

**Which offer is associated with a line?** Read `products[].meta.bundle_offer`: `{id, name, discount_percentage}`. It is on the lines the offer discounts and on the lines that qualify for it, whether or not the discount fired. Pass the `id` to View bundle offer for the offer's conditions and dates. The same shape arrives in order webhook payloads.

2 .

**Did the discount actually fire?** All three must hold: (a) the line's `discounts` has a `discount_rule` key (`{amount, percentage, unit_amount}`), (b) the line's `is_discounted` is `true`, (c) `payment.invoice[]` has a `products_discount` line. If any is missing, the offer was associated but no money moved: post the lines at face value. `coupon` and `coupons[]` stay empty on a pure-bundle order, so a bundle never hides inside the coupon fields. Remember that `discounts` is `[]` on a line where nothing fired and an object where something did.

For example, a 3-line order carried `meta.bundle_offer` (`{id, name, discount_percentage: 15}`) on every line, yet each line had `is_discounted: false` and `discounts: []`, and `payment.invoice[]` had no `products_discount`: subtotal `256.4925`, VAT `38.473875`, shipping `15.00`, cash-on-delivery fee `5.00`, total `314.966375`, nothing discounted. The offer's conditions were not met. Posting a 15% reduction from the meta block alone would have under-billed the merchant on all three lines.

`discount_rule` plus `products_discount` alone does not mean "bundle". An online-payment or mobile-app discount rule also writes `discounts.discount_rule` on every line and a `products_discount` invoice line. Two things separate them: a Bundle Offer line carries `meta.bundle_offer`, and only a line a Bundle Offer discounted has `is_discounted: true`. Branch on those, not on the invoice code, or card promotions land in your reports as phantom bundles.

Bundle badges show on every product the offer names, but the discount fires only when the cart meets the offer's conditions on its configured products: a mixed cart may get nothing while the qualifying pair gets the cut. Never infer eligibility from badges; the line that fired carries the bundle name with a struck price in the cart and `discount_rule` in the API.

## Three conventions to internalize #

1 .

`discount_percentage` on a line is a fraction (`0.1` for 10%, with float noise on 4-decimal prices), while `discounts.coupon.percentage` and `discounts.discount_rule.percentage` are percents (`10`, `15`), on the same line.

2 .

`is_discounted` is `true` only on lines a Bundle Offer discounted. It is `false` on coupon lines and on lines of other automatic discounts. It does not mean "has any discount".

3 .

A coupon's own discount (`coupons[].discount`) is the sum of everything it caused: line cut, free shipping and free cash-on-delivery fee.

## Worked examples #

These are example orders. Your store's IDs and totals will differ; the shapes will not.

**One coupon doing three things.** Subtotal `79.99` (a sale-price line), coupon `freeship` (10% plus free shipping plus free cash-on-delivery fee). Invoice lines: `sub_totals_before_vat 79.99`, `coupon -7.999`, `sub_totals_after_coupon_discount 71.991`, `taxable_amount 71.991`, `vat 10.79865` (after discount), `sub_totals_after_vat 82.78965`, `shipping 15.00`, `free_shipping_coupon -15.00`, `zid_cod 5.00`, `coupon_cod_discount -5.00`, `total 82.78965`. The coupon's own discount, `-27.999`, is the sum of the three effects.

**Bundle, 15% off one item.** Lines VAT-inclusive `150.64` and `77.22` (struck from `90.85`, with the bundle name on the line). On the `79.00` net line: `sub_totals_before_vat 209.99`, `products_discount -11.85`, `sub_totals_after_products_discount 198.14`, `taxable_amount 198.14`, `vat 29.721`, total `247.861` with shipping and fee. The line carries `discount_rule` with `percentage: 15` and `is_discounted: true`.

**Single coupon.** Coupon `ERP10PCT`, 10% on `120.0025`: discount `-12.00025`, VAT `16.2003375` after discount, total `144.2025875`. The line shows `discount_percentage: 0.09999…` next to `discounts.coupon.percentage: 10`.

**Automatic progressive coupon.** Subtotal 200 or more gives 10%, capped. It applies without a code once the cart crosses the tier, and appears in `coupon` / `coupons[]` with no code typed by the buyer.

## Creating coupons and Bundle Offers #

Coupons and Bundle Offers are fully writable, but for an ERP they are reporting inputs: the money you post comes from `payment.invoice[]`.

**Coupons** ( Create coupon , scope **Coupons** (Read and Write)):

`name` 3 to 128 characters; `code` up to 20 characters with no whitespace, unique in the store, and required unless `applying_method` is `AUTOMATIC`.

`discount_type` is `f` (fixed amount), `p` (percentage) or `n` (no discount).

Dates are `YYYY-MM-DD`, with `date_start` not after `date_end`.

Condition operators are only `in`, `=` and `type`.

A progressive coupon (`discount_strategy: progressive`) needs `applying_method: AUTOMATIC` and `apply_to: all`, cannot use `discount_type: n`, and must not overlap the dates of another active progressive coupon: one at a time per store. Tier `threshold` and `value` are decimal strings, with 1 to 3 tiers.

One coupon can combine a line cut, free shipping and a free cash-on-delivery fee; its discount is the sum of all three.

For campaign volumes, use Generate coupons in bulk .

**Bundle Offers** ( Create bundle offer , Update bundle offer , Delete bundle offer ) are written with **Bundle Offers** (Read and Write); they are not read-only. To identify bundle orders in your sync, use the rule above: the associated offer from `products[].meta.bundle_offer.id`, the money that moved from the `discounts.discount_rule`, `is_discounted` and `products_discount` triple.

**Discount rules** (free shipping, online payment, mobile app) are covered in Discount rules .

## FAQ #

The customer entered a coupon but the order shows no coupon. Why?

How do I tell a bundle discount from an online-payment discount?

Can I read which Bundle Offer discounted a line?

Why is discount_percentage 0.0999… when the coupon is 10%?

Previous

Customers

Next

Wallets and cashback
