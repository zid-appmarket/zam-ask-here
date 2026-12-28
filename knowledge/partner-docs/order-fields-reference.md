---
# Synced from https://docs.zid.sa/order-fields-reference-2537236m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-order-fields-reference
title: "Order fields reference"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/order-fields-reference-2537236m0
tags: [from-docs-site, partner-docs]
language: en
---

> Order fields reference - Zid Docs
# Order fields reference

The order fields an ERP mapper needs, where each one appears, and what to do with it. The schemas on List orders and View order stay the authority for types and every key; this page groups the fields by the job they do in an ERP.

**In short:** key on the order `id`, branch on codes and never on display names, compute on the bare money fields and display their `_string` twins, and read the full payload whenever you need lines or money.

## Where a field appears #

Letter Payload

S List orders with the default `payload_type=simple`

D List orders with `payload_type=default`

V View order

W Order webhooks (`order.create`, `order.status.update`, `order.payment_status.update`, ...)

Order webhooks carry the full order, built like View order. So a field marked "V W" is in the webhook too: an `order.*` delivery includes `histories`, `refunds`, `payments`, `payment_summary` and `can_request_order_due_payment`. If you react to a webhook you usually already hold what you would otherwise call View order for; spend the request only for what the event lacks. Three keys are added by View order alone and are never in a webhook: `invoice_settings`, `previous_order` and `next_order`. On `order.status.update`, `order_status` is the new status of that change, and `order.payment_status.update` adds `payment_status_change: {old, new}`.

Two conventions apply throughout and are not repeated per row:

**`_string` twins.** Most money fields have a formatted sibling (`order_total` / `order_total_string`, `net_price` / `net_price_string`). Compute on the bare field, display the `_string`. Some line tax fields add a `_per_item` variant too. See Money, VAT and currency for the JSON types.

**Code vs display name.** Where a field pairs a code with a label (`order_status.code` / `order_status.name`, `source_code` / `source`, `payment.method.code` / `name`), branch only on the code.

Keys an app never receives

`store_uuid`, `store_logo` and `product_ids` need options the Merchant API does not pass, and `marketplace_meta`, `marketplace_commission`, `service_fee_invoice_link` and `consignee.address_collection_link` are returned only to Zid's own dashboard. None of them appear on an order your app reads or receives. Take the store UUID from your install record.

## Identity, status, dates #

Field Where ERP note

`id` S D V W Numeric order ID. Your primary cross-reference key

`code` S D V W Human-readable order number: what the merchant quotes you

`invoice_number` S D V W Falls back to `id` when none is set, so it does not prove an invoice was issued ( Invoicing )

`invoice_ready` S D V W `false` while a Saudi e-invoice waits for its ZATCA number and QR; `true` otherwise

`order_status` S D V W `{code, name}`. Map on `code` ( Order status )

`display_status` S D V W `{id, code, color, name}`: the merchant-facing status, where a custom sub-status shows

`source`, `source_code` S D V W Label / raw key. Filter and branch on `source_code`; values in Codes

`created_at`, `updated_at` S D V W UTC. Delta sync on `updated_at`

`issue_date` S D V W Display string in the store time zone and Arabic. Never parse it

`delivered_at` D V W A third date. Revenue recognition usually keys off this one

`store_id` S D V W Numeric store ID: the tenant key of a multi-store integration

`store_name`, `store_url` S D V W As stored on the order

`order_url` S D V W The order's invoice page on the storefront (`{store_url}o/{code}/inv`)

`import_id` S D V W Set when the order was imported, not placed. Useful to exclude from sales reporting

`language` D V W Buyer's language (`ar` when not stored): pick the side of every `{ar, en}` map

`tags` S D V W Order tags. The ZATCA posting status shows here ( Invoicing )

`edits_count` D V W Non-zero means the order was edited after placement: reconcile, do not assume

`is_reactivated` D V W This cancelled order was reopened into a copy with the same `code`; the copy is the order to sync ( Reopening a paid cancelled order )

`display_status` mirrors `order_status` on stores without custom statuses. Branch on `order_status.code` for lifecycle logic; read `display_status` to show the merchant what they see.

## Money, currency, payment #

Field Where ERP note

`order_total` S D V W Order-currency total: the headline figure

`currency_code` S D V W Order currency. Required on every ledger posting

`currency` D V W Order currency and store currency, each with its rate at the time

`transaction_amount` S D V W Order total converted to the store currency at the order's own rates

`has_different_transaction_currency` S D V W ZidPay-only flag, not a multi-currency test

`transaction_reference` S D V W Gateway reference: your settlement key, and a List orders filter

`payment_status` S D V W A refund does not change it; read refunds and credit notes

`payment.method` S D V W `{name, code, type}`; adds bank-transfer details on D V W. Branch on `code`; values in Codes

`payment.invoice[]` D V W The authoritative totals breakdown. Post this, never a recomputation

`payment.split_payments` S D V W Point-of-sale orders paid with split tender only: one `{name, code, amount, amount_string}` per tender

`payments[]` V W Individual payment records: order-to-payment is one-to-many. See Payments and refunds on an order

`payment_summary` V W Paid and remaining amounts. Use it for partial-settlement logic

`can_request_order_due_payment` V W Whether a due-payment request can be sent for the order

`payment_link` D V W Payment-link data when the order was placed that way

`payment_network` D V W Card network, where the gateway reports one

`invoice_link` D V W Zid-rendered PDF; which document depends on payment status ( Invoicing )

`return_invoice_number` D V W Point-of-sale orders with a transaction only

`cashback`, `nd_cashback` D V W Reporting fields ( Discounts )

`coupon`, `coupons[]` D V W Always read the array

`refunds[]` V W Refund records against the order. See Payments and refunds on an order

On D V W, `payment.method` adds `transaction_bank`, `transaction_slip` and `transaction_sender_name` for bank-transfer orders; `transaction_status` is on every payload for those orders. Currency rules and the `transaction_amount` formula are on Money, VAT and currency .

## Payments and refunds on an order #

### Payment records #

Every order gets one `checkout` payment when it is placed, for the order total. A paid order that the merchant edits upward gets an `additional` payment for the difference, collected with a ZidPay payment link that the merchant sends from the dashboard.

Key Meaning

`type` `checkout` (the payment at placement) or `additional` (the difference after an edit)

`status` `pending`, `paid`, `failed` or `voided`. Only `paid` is collected money

`code`, `name` Payment method, as in `payment.method.code`; an `additional` payment is `payment_link.zidpay`

`amount` The amount of this payment, in the order currency

`transaction_reference` The gateway reference, or null when there is none (cash on delivery, bank transfer, a checkout payment still pending)

`payment_link` The payment link data of an `additional` payment, with `is_expired`

`created_at` When the record was created, `Y-m-d H:i:s`

What the records do not carry, and what to use instead:

**No payment ID.** Key a payment on the order `id` plus `type` plus `transaction_reference`. An order has one `checkout` payment, so a null reference there is still unambiguous; an `additional` payment carries its payment link's reference.

**No completion date.** `created_at` is when the record was made, not when the money was taken. Use the time you received `order.payment_status.update` with `new` `paid`.

**Point-of-sale split tender** is not in `payments[]`: read `payment.split_payments`.

`payment_summary` adds up the records: `paid_amount` is the sum of the `paid` records, `remaining_amount` what is still due, and `is_multi_payment` is true when there is more than one record.

### Which events follow a payment #

`order.payment_status.update` fires when the order's own `payment_status` changes, with `payment_status_change: {old, new}`. The event sends only two values: `paid`, or `unpaid` for every other status (`pending`, `partially_paid`, `refunded`, `voided`). Read `payment_status` on the order for the exact value.

Moment Order `payment_status` `payment_status_change`

A pending order is paid (bank transfer confirmed, payment link paid, cash on delivery collected by the shipping company) `pending` → `paid` `{"old": "unpaid", "new": "paid"}`

A paid order is edited upward and the difference is requested `paid` → `partially_paid` `{"old": "paid", "new": "unpaid"}`

The difference is paid `partially_paid` → `paid` `{"old": "unpaid", "new": "paid"}`

An `additional` payment fails, is voided or its link expires unchanged No event: read the order again

**Cash on delivery becomes paid on its own only when an integrated shipping company reports the order delivered.** When the merchant (or an app) sets `delivered` by hand, `payment_status` stays `pending` until someone marks the order paid, which then sends the event. Until then the order has no tax invoice.

**Payment changes that send no event.** These orders change `payment_status` without `order.payment_status.update`; re-read them on a schedule:

Point-of-sale Tamara and Tabby sales become `paid`, or `voided` when cancelled or expired (see Order status and order sync ).

An online order paid at the cashier ("pay in store") becomes `delivered` and `paid`, and its `payment.method.code` changes to the tender used, with no status or payment event.

A marketplace order can move from `pending` to `paid` when the marketplace updates it.

A payment that does not change the order's status sends no event. When you need the state of each record, read View order after the event, or on a schedule for orders in `partially_paid`.

### Refund records #

`refunds[]` lists the money sent back on the order:

Key Meaning

`id` The refund's ID: unique, use it as your key

`source` `order_reverse` (from a return), `direct` (made at the payment provider), `pos_return`, `pos_exchange`

`order_reverse_id` The return it belongs to, or null

`payment_method` The refund method ( Refund rules )

`amount` The amount refunded

`gateway_refund_id` The provider's refund reference, for automatic methods

`payment_reference` The provider's reference of the payment the refund was sent against. For ZidPay it is the order's `transaction_reference`; for Tabby it is Tabby's payment ID

`created_at` When the refund was recorded

A refund record has no status: it exists only once the refund is accepted. See Returns, credit notes and refunds .

### Examples #

These show the shape with example values; other order keys are left out.

A card order, paid at checkout:

```
` {
"id" : 50112345 ,
"payment_status" : "paid" ,
"transaction_reference" : "a1b2c3d4-0000-4000-8000-000000000001" ,
"payments" : [
{
"name" : "Credit card" ,
"code" : "zidpay" ,
"type" : "checkout" ,
"status" : "paid" ,
"amount" : 230 ,
"amount_string" : "230.00 SAR" ,
"transaction_reference" : "a1b2c3d4-0000-4000-8000-000000000001" ,
"payment_link" : null ,
"created_at" : "2025-03-02 14:05:11"
}
] ,
"payment_summary" : {
"is_multi_payment" : false ,
"total" : 230 ,
"total_string" : "230.00 SAR" ,
"paid_amount" : 230 ,
"paid_amount_string" : "230.00 SAR" ,
"remaining_amount" : 0 ,
"remaining_amount_string" : "0.00 SAR"
} ,
"refunds" : [ ]
} `
```

The same order after the merchant added a product worth 115 and sent the payment link, before the customer paid it:

```
` {
"id" : 50112345 ,
"payment_status" : "partially_paid" ,
"payments" : [
{
"code" : "zidpay" ,
"type" : "checkout" ,
"status" : "paid" ,
"amount" : 230 ,
"transaction_reference" : "a1b2c3d4-0000-4000-8000-000000000001" ,
"created_at" : "2025-03-02 14:05:11"
} ,
{
"code" : "payment_link.zidpay" ,
"type" : "additional" ,
"status" : "pending" ,
"amount" : 115 ,
"transaction_reference" : "e5f6a7b8-0000-4000-8000-000000000002" ,
"payment_link" : { "is_expired" : false } ,
"created_at" : "2025-03-03 09:40:27"
}
] ,
"payment_summary" : {
"is_multi_payment" : true ,
"total" : 345 ,
"paid_amount" : 230 ,
"remaining_amount" : 115
}
} `
```

When the customer pays the link, the second record turns `paid`, `remaining_amount` becomes `0` and `order.payment_status.update` arrives with:

```
` "payment_status_change" : { "old" : "unpaid" , "new" : "paid" } `
```

The order itself now shows `payment_status` `paid`.

A return of one product worth 115, refunded to the card. `order.refund.create` carries the whole order with this entry in `refunds`; `payment_status` stays `paid`:

```
` "refunds" : [
{
"id" : "9b1f3c2e-0000-4000-8000-000000000003" ,
"source" : "order_reverse" ,
"order_reverse_id" : "7c2d4e6f-0000-4000-8000-000000000004" ,
"payment_method" : "zidpay" ,
"amount" : 115 ,
"currency_code" : "SAR" ,
"gateway_refund_id" : "f0e1d2c3-0000-4000-8000-000000000005" ,
"payment_reference" : "a1b2c3d4-0000-4000-8000-000000000001" ,
"created_at" : "2025-03-10 11:22:03"
}
] `
```

A full refund looks the same with the full amount. The credit note for the return is read with List order credit notes .

## Parties #

Three different parties can appear on one order; an ERP that collapses them prints the wrong name on a document.

Block Where Fields and note

`customer` S D V W `id`, `name`, `email`, `mobile`, `note`, `verified`, `type`; see below

`shipping.address` S D V W `formatted_address`, `street`, `district`, `city`, `country`, `lat`, `lng`, `short_address`, `meta`

`consignee` D V W `name`, `email`, `mobile`, `requires_recipient_address`. Only when `has_different_consignee` is true

`is_guest_customer` S D V W Answers the guest-checkout design question directly

`inventory_address` D V W Pickup address or inventory location the order ships from, or null. On a point-of-sale order, the branch of the sale

`customer` adds `business_name`, `tax_number` and `commercial_registration` only when `type` is `business`; that trio is what makes a tax invoice claimable ( Customers ). `orders_count` and `order_total_payments` are added only when you send `include_customer_order_stats=true` to List orders or View order. `verified` is present only when the customer record was loaded.

`shipping.address.city` and `country` are always objects; their `id` and `name` can be null when the city or country was not resolved.

`consignee` means the recipient is not the buyer, which changes who the delivery document names.

## Fulfillment, flags and the rest #

Field Where ERP note

`requires_shipping` S D V W False for all-digital orders: no shipping line, and `indelivery` is refused

`shipping.method` S D V W Chosen method. The raw key is also in a field of its own (below)

`should_merchant_set_shipping_method` S D V W The merchant still has to pick a method

`expected_shipping_method_type` D V W Intended type before selection

`weight`, `weight_cost_details` D V W Billable weight and how the cost was derived

`packages_count` D V W Defaults to 1

`cod_confirmed` S D V W Cash-on-delivery or cash-on-pickup order that is or was marked paid

`reverse_order_label_requests[]` S D V W Returns on the order itself: a cheap trigger for the returns flow

`return_policy` D V W Store return policy text stored with the order

`histories[]` V W Status and comment history

`products[]`, `products_count` D V W Lines. Absent on S

`is_potential_fraud` S D V W The fraud flag

`is_gift_order`, `gift_card_details` S D V W `gift_card_details` is the one money-like block on S

`gift_message` D V W Gift card text

`is_preorder`, `is_preorder_allocated`, `preorder_campaign` D V W Pre-orders allocate stock later: do not post as shippable

`is_on_demand` S D V W Made to order

`is_quick_checkout_order` S D V W Quick-checkout cart

`is_referral_order` D V W Placed with a customer-referral coupon

`is_marketplace_order`, `reseller_meta` D V W Marketplace markers ( Marketplace orders )

`is_reseller_transaction` S D V W Reseller marker, on every payload

`pos_transaction_data`, `pos_invoice_number` D V W Point-of-sale orders with a transaction

`zidship_ticket_number` D V W Shipping support reference

`customer_note` D V W Buyer's note: often delivery instructions a warehouse needs

`digital_products_access_token` D V W Grants download access. Never log or forward it

`marketing_source` S D V W Attribution block; see below

`point_type` S D V W Integrated loyalty points: `1` earned, `2` redeemed, null for none

`shipping_method_code` (S D V W) is the raw key of the chosen shipping method.

`reverse_order_label_request` (singular) sits next to `reverse_order_label_requests[]`: one return of the order, or null ( Returns ).

`histories[]` from View order is empty when the store's plan does not include order update history.

`marketing_source` carries the UTM fields, `referer`, `referer_code`, `platform`, `ip`, `ip_country`, `click_ids` and `visitor_id`; D V W add device, browser and location details, and `click_timeline` (the ad networks clicked before the order, with `first_touch`, `last_touch` and `touches`). On S it is null when the order has no referrer record; on D V W it is `{ip}` when only the IP is known, and null when there is neither.

`pos_payment_method_editable` is on V W only.

## Codes #

**`source_code`** (the sales channel):

Code Channel

`catalog` The online store

`pos` Zid POS, in a branch; see Point-of-sale orders

`api` Created through the API

`mobile_app` The store's mobile app

`md` A draft order from the merchant dashboard

`mazeed`, `mazeed_marketplace`, `mazeed_channels` Zid's Mazeed channels

`external.{id}` A connected marketplace; see Marketplace orders

**`payment.method.code`**, and the `type` Zid derives from it:

Group Codes `type`

Card gateways `zidpay`, `hyperpay`, `payfort`, `paytabs`, `moyasar`, `tap` `cc`

Buy now, pay later `tamara`, `tabby`, `mispay`, `madfu`, `emkan` `cc`

Cash on delivery `zid_cod` `zid_cod`

Pay at pickup `zid_cop` `zid_cop`

Bank transfer `zid_bank_transfer` `zid_bank_transfer`

Manual `manual` `manual`

Zid POS `POS-CASH`, `POS-CC`, `POS-SPLIT`, `POS-NEARPAY`, `POS-TERMINAL-SUREPAY`, `POS-TAMARA`, `POS-TABBY`, `POS-PAYMENT-LINK` `pos`

Paid elsewhere (marketplace, subscription) Contains `prepaid` `prepaid`

Map payment methods on `code`. `type` puts card payments, buy now pay later and payment links together under `cc`.

## Order line fields #

`products[]` is on D V W only. The line money model is the densest part of the payload and the most common source of ERP drift.

Group Fields What to post

Identity `id`, `order_product_id`, `sku`, `barcode`, `name`, `short_description`, `product_class`, `weight`, `images`, `review_url` `order_product_id` is the key partial returns quote

Parent `parent_id`, `parent_name`, `parent_sku` Present on variant lines. Map the line, not the parent

Base price `price`, `price_before`, `net_price`, `gross_price`, `net_sale_price`, `gross_sale_price` Net is before VAT, gross includes it. Pick one convention

Additions `additions_price`, `net_additions_price`, `gross_additions_price` Custom options and input fields

With additions `price_with_additions`, `net_price_with_additions` The unit price to post (see below)

Quantity, totals `quantity`, `total`, `total_before`, `discounted_total` See below

Discount `discount_percentage`, `discounts`, `is_discounted` Read Discounts first

Tax `tax_percentage`, `tax_amount`, `discounted_tax_amount`, `is_taxable` `discounted_tax_amount` ties to the invoice

Configuration `custom_fields`, `vouchers`, `downloadables`, `downloadables_zipped` Carry onto the ERP line

Fulfillment `inventory_allocations` Per-line stock location

Meta `meta`, `is_external_product` `meta.bundle_offer` names the Bundle Offer

**Unit price.** `net_price_with_additions` is the sale price when there is one, otherwise the list price, plus additions. For example, a line with `net_price: 99.99` (list) and `net_price_with_additions: 79.99` (the sale price charged): posting bare `net_price` overstates the line by 20.00.

**Totals.** `total_before` is the price before the sale price or Bundle Offer discount, times the quantity, and null when neither applies. `discounted_total` is the VAT-inclusive line total after every line discount (coupon, bundle, loyalty).

**Tax.** `tax_percentage` is a fraction (a percent on orders placed before mid-2025; see Money, VAT and currency ). `tax_amount` is VAT before order-level discounts; `discounted_tax_amount` is VAT after them and is the figure that ties to the `vat` invoice line.

**Nullable identity.** `product_class`, `barcode` and `weight` can be null; line `weight` is `{value, unit}` in kilograms or null.

**Configuration.** `options` is also present but always `[]`: buyer selections arrive in `custom_fields`, never in `options` ( Products ). Without the configuration fields the document loses what the buyer actually ordered. `vouchers` and `downloadables` are present only when the line has them.

**Stock location.** `inventory_allocations` is empty on List orders; read it from View order, a webhook, or List order fulfillment inventories .

**Grouped and bundle products.** Grouped products add `group_products`; dynamic bundles add `bundle_products`.

Invoice line shape (`payment.invoice[]`): each entry is `{code, value, value_string, title}`. Branch on `code`, compute on `value`.

## FAQ #

Do I need View order if I already receive the order webhook?

Why are products missing from List orders?

Which unit price do I post for a line?

Is invoice_number the tax invoice number?

Previous

Order status and order sync

Next

Products, variants and stock
