---
# Synced from https://docs.zid.sa/changelog-2564580m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-changelog
title: "Changelog"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/changelog-2564580m0
tags: [from-docs-site, partner-docs]
language: en
---

> Changelog - Zid Docs
# Changelog

What changed in the API and in these docs, newest first. Start with **Action needed**: those changes can break an existing integration. Product releases for merchants are announced on the Zid partner changelog (https://changelog.partner.zid.sa/).

Action needed

These changes can break an existing integration:

27 December 2026: Store category endpoints now need X-Manager-Token and Store-Id

24 December 2026: Order events are no longer sent to the app that made the change

15 December 2026: theme removed from the store profile and branding

14 December 2026: Discount rules no longer change carts

14 December 2026: Free shipping discount rules are retired on newer stores

All

Action needed

New endpoint

New field

Changed

New guide

Docs fix

27 December 2026

Action needed Merchant API · Categories **Store category endpoints now need X-Manager-Token and Store-Id**

Store category endpoints now require the `X-Manager-Token` and `Store-Id` headers. `Authorization` alone and `Access-Token` are no longer accepted on these endpoints. Validation errors now return `400` with the errors listed per field, a missing or invalid token or scope returns `403`, and another store's category returns `404`. Replace category products, which sets the full list of products in a category in one call, is now documented. Read more →

24 December 2026

Action needed Webhooks **Order events are no longer sent to the app that made the change**

When your app creates or changes an order with its own access token, your app no longer receives that order event; other apps and the merchant's webhooks still do. Product, stock and customer events are unchanged. If your app waited for its own event, use the API response instead. Read more →

Changed Merchant API · Coupons

**Update coupon keeps the status you leave out**

If you leave status out of Update coupon, the coupon now keeps its current status instead of being switched off. Other fields you leave out are still reset, so keep sending the whole coupon. Read more →

Changed Merchant API · Orders

**Validate order request answers 422 without a shipping method**

A body without shipping_method, its id or its type now returns 422 naming the field, instead of 500. Read more →

Changed Merchant API · Orders

**A failed payment link no longer hides the order**

When ZidPay cannot create the payment link, Create order still creates the order and answers 400 with its number. Do not send the order again; find it with List orders. Read more →

Changed Merchant API · Returns

**The last return of an order is a full return**

is_partial is now decided against the lines not yet returned, so a return that takes every remaining line is full. Read more →

Changed Merchant API · Returns

**Create return waybill answers 404 for an unknown order or return**

Create return waybill now returns 404 when order_id is not an order of your store or the order has no return. Read more →

Changed Merchant API · Products

**Variant prices are saved on stores that do not use market pricing**

On a store that has a market but does not use market pricing, the price and sale price you send for a variant are now saved on the variant itself. Read more →

Changed Merchant API · Products

**List badges works without Role Manager**

List badges no longer fails with 500 when the store has its own badges and the request has no Role: Manager header. Keep sending it to get badge texts in both languages. Read more →

Changed Merchant API · Products

**Product imports skip bad cells instead of failing**

Rows without an images cell, category images that are not links and images without alt text no longer stop a product import. An unreadable Excel file fails with "The file is not a valid xlsx file." Read more →

Changed Merchant API · Products

**Ids in the wrong format get 400 or 404 instead of a server error**

List order vouchers, Rename variant option value, the selection group endpoints, Export blog posts and Add product to category now answer 404 or 400 for ids in the wrong format. Price filters that are not numbers and bulk attribute items without attribute_data are reported as validation errors. Read more →

Changed Storefront API · Cart

**Cart line prices include the selected options**

products[].price and price_before in cart responses now include the line's selected options, and so does total on stores that show prices without tax. additions_price still gives the options alone. Read more →

Changed Storefront API · Cart

**Free shipping progress follows checkout on stores with automatic coupons**

On stores whose free shipping offer runs as an automatic coupon, free_shipping_rule status, remaining and progress percentage now match what checkout checks. Other stores are unchanged. Read more →

Changed Storefront API · Products

**A product's categories list only published categories**

The categories of a product now leave out categories the merchant has not published, and a variant lists its product's categories. Read more →

Changed Storefront API · Products

**A variant is on sale while its own or its product's sale period is open**

A variant's sale price applies while its own sale period or its product's is open, and always when neither has one. Before, a variant without its own period stayed on sale after its product's ended. Read more →

Changed Storefront API · Products

**Variants show their parent product's bundle offers**

Bundle offers for a variant now return the offers of its parent product, matched on the parent's categories too. Read more →

Changed Storefront API · Wishlist

**Get wishlist shows newly added products right away**

Get wishlist now includes products added after an earlier read, and Add products to wishlist ignores ids that are not product ids. Read more →

Changed Storefront API · Orders

**Orders leave out the shopper's IP, and masked orders hide more**

Orders no longer include the shopper's IP address. A masked order now also leaves out the buyer's note, business and tax details, map location, payment and invoice links and history. Read more →

Changed Storefront API · Requests and sessions

**A language in the page address wins over the saved one**

Store pages opened with a language in the address, such as /en/, show that language even when the shopper saved another, and do not replace the saved choice. /locales/ still saves it. Read more →

Changed Storefront API · Events

**When the purchase event fires, and snippets separated with a semicolon**

The purchase event now also fires when checkout recovers a paid order whose shopper never came back from the payment page, and no longer fires when the order page first opens more than 24 hours after the order. The storefront now puts a semicolon after each app's event snippet. Read more →

18 December 2026

New guide Merchant API · Introduction **A step-by-step path for your first integration, and Authorization rewritten**

The Introduction now walks you from creating your app to your first call, webhooks, limits and this changelog. The Authorization page in the Apps tab was rewritten around the OAuth flow, in the order you build it, with state and PKCE, the token exchange, scheduled refresh, scope changes and uninstall. Read more →

Docs fix Merchant API · Introduction

**Adding a scope, headers and token refresh corrected**

After you add a scope, a token that holds every scope is refused on all endpoints until the merchant approves, and other tokens need a new authorization to get the new scope. Send Accept: application/json with the other five headers. Every refresh returns a new refresh token; save the whole set. Read more →

Docs fix Merchant API · Introduction

**Which endpoints the rate limit applies to**

The limit of 60 requests per minute applies to the endpoints whose page lists a 429 response; the loyalty program, returns, customer wallets and referrals are not limited. Twelve order endpoints now list their 429 response. Read more →

Docs fix Merchant API · Webhooks

**No webhook clean-up needed when a merchant uninstalls**

When a merchant uninstalls your app, Zid deletes the webhooks your app created on that store and revokes your tokens. Delete webhooks by subscriber is not needed on uninstall. Read more →

17 December 2026

New guide Apps · Embedded apps **Embedded apps has its own section in the Apps tab**

A new overview explains how an embedded app works in six steps, with its endpoints, the sample app and common questions. It replaces the Embedded Apps page. Read more →

New guide Apps · Embedded apps

**New guide to building a secure embedded app**

Covers setup, OAuth install with state and PKCE, launch, sessions, token rotation, OAuth refresh, uninstall and reinstall for apps serving many stores, with diagrams, a security checklist and troubleshooting. Read more →

Docs fix Merchant API · Orders

**Reopening a paid cancelled order, direct refunds and exchange rates explained**

Reopening a paid cancelled order copies it into a new order with the same code, and no order.create is sent for the copy: the status guide now says how to find it. The docs also now say that direct provider refunds issue no credit note, where exchange rates come from, that a credit note's transaction_amount uses the current rate, and when refunded and voided are set. Read more →

Changed Merchant API · Orders

**Damaged returned items are now refunded, and only items that never came back get a debit note**

Update return products now counts damaged items in refund_total like received ones; they are still not restocked. A debit note is issued only for items recorded as not received. Read more →

Docs fix Merchant API · ERP and accounting guide

**Payment events, cash on delivery, cancellations and wallet lines corrected**

The payment event sends only paid or unpaid, and the example now shows that. The guide now explains when cash on delivery becomes paid, which payment changes send no event, how cancellation and return credit notes differ (cancelling never refunds, including Tabby and Tamara), the wallet line entries, and why line VAT may not add up exactly to the vat line. Read more →

Changed Merchant API · Orders

**Completing a Zid Ship order that was never shipped makes it a Manual Delivery order**

Moving a Zid Ship order that has no shipment to delivered now switches its shipping method to Manual Delivery (code manual_delivery) and charges the store's wallet a fee. If the wallet does not hold the fee, Change order status returns 422 and the order stays as it was. Read more →

15 December 2026

New guide Webhooks **Webhook events and payloads, checked against the code**

The Webhooks section now lists every store event, when it is sent and what it carries, with a page per group: orders, products, stock, categories, locations, customers, abandoned carts and failed payments. Receive webhooks gathers the delivery rules: headers, signature, retries and duplicates. Read more →

Action needed Merchant API · Store

**theme removed from the store profile and branding**

Get full user and store profile no longer returns store.theme, and Get store branding no longer returns theme. Both were sent only to stores on legacy themes. store.malls is now always an empty array. The theme-market theme is in store.storefront_theme of Get full user and store profile. Read more →

New field Webhooks

**New webhook event order.address.update**

Sent when an order's shipping address changes after the order was created: the shopper or a gift recipient completes the address, the merchant edits the order, or a marketplace updates it. It carries the same payload as order.create. Shipping apps can use it only as fulfillment apps with sync orders on. Read more →

Changed Merchant API · Products

**A variant over 256 KB is refused with 400**

Adding or updating variants now answers 400 "Variant N is too large to save." when one variant's data is over 256 KB, instead of failing with 500. Shorten that variant's description or other long fields and send it again. Read more →

Changed Merchant API · Products

**Product options with icons load**

List product options no longer fails for products with an icon option: an icon value comes back as its image object, a colour value as its colour code. Read more →

14 December 2026

Action needed Merchant API · Marketing **Discount rules no longer change carts**

Free shipping, online payment and mobile app discounts now run as the store's automatic coupons. Creating or changing a discount rule no longer changes what shoppers pay: update the matching automatic coupon with Update coupon instead. Read more →

Action needed Merchant API · Marketing

**Free shipping discount rules are retired on newer stores**

On stores whose free shipping offers run as automatic coupons, including every newly created store, creating or updating a `free_shipping` discount rule returns `422`. Create an automatic coupon with free shipping instead. Read more →

Changed Merchant API · Products

**Changing a voucher PIN no longer needs its code**

You can change a voucher's `pin_code` without sending its `key` in the same request or item. Read more →

Changed Storefront API · Products

**Back-in-stock alerts follow the delivery location**

When the shopper has chosen a delivery location, a back-in-stock alert is sent only when the product is back in stock in an inventory that delivers there. Set the delivery location before requesting the alert. Read more →

New field Storefront API · Orders

**SADAD bill on orders**

Orders paid through SADAD include `sadad_bill`, with the bill number, amount, expiry and status, so your app can show the shopper how to pay the bill. Read more →

Changed Storefront API · Cart

**Get cart forgets a cart that became a SADAD order**

A SADAD order is placed as soon as its bill is issued. Get cart then returns an empty cart and the session forgets the old cart, even if the shopper did not come back through checkout. Read more →

New field Storefront API · Products

**Images on extra-option choices**

Each choice of a product's extra options has `image_url`, the image the merchant set for that choice, or null. Show it next to the choice; the cart item is unchanged. Read more →

Changed Storefront API · Requests and sessions

**Store pages redirect to the primary domain**

Store pages opened on another domain of the same store redirect to the store's primary domain, while API calls do not. Use the primary domain for both, so your app and its WebView share one session. Read more →

Docs fix Storefront API · Store

**Get store settings no longer repeats a key**

The checkout settings in Get store settings sent one key twice, which strict JSON parsers rejected. Each key now appears once. Read more →

Action needed Merchant API · Brands

**Brand endpoints now need product scopes**

Reading brands needs **Products** (Read); creating, changing, deleting, assigning and uploading logos needs **Products** (Read and Write). Apps without them get `403`. Read more →

New endpoint Merchant API · Products

**Upload custom option choice image**

Upload an image, then send its `id` as a choice's `image_id` when you save a custom option field. Choices return `image_url`. Read more →

New endpoint Merchant API · Customers

**Customer portal tickets**

Read the support tickets customers raise from the customer portal: cancellations, returns, order edits, issues and suggestions. Read more →

New field Merchant API · Products

**Product HS code**

`hs_code`, the customs code, can be set on create, update, bulk update and import, and is returned on products and in product webhooks. Variants take the parent's code. Read more →

New field Merchant API · Orders

**New order and order line fields**

Order lines carry `hs_code` and, for point-of-sale sales, `added_via`. Orders carry `national_address_review_reason`, and order webhooks carry `sadad_bill` for SADAD payments. Read more →

New field Merchant API · Orders

**Price override when creating an order**

Send `is_price_override` and `override_price` on a product line to charge your own unit price. Read more →

New field Merchant API · Orders

**Affiliate filters on List orders**

Filter orders by `affiliate_id`, by the store's current affiliates (`all_affiliates`) or by any affiliate it has had (`affiliated_referral`). Read more →

New field Merchant API · Customers

**Filter customers by last order date**

`last_order_date_from` and `last_order_date_to` on List customers. `date_from` and `date_to` now also work on their own. Read more →

Changed Merchant API · Coupons

**Coupons managed by Zid are locked**

Coupons with a `purpose` (cashback, affiliate or store program) cannot be changed or deleted through the API, and bulk changes skip them. Read more →

Changed Merchant API · Returns

**Return reasons must be a list**

Create return answers `422` when `reason` is not an array. Read more →

New guide Merchant API · Introduction

**Dashboard permissions by endpoint**

Scopes and permissions now lists the dashboard permissions endpoints check, with the endpoints that check each one. Read more →

13 December 2026

Docs fix Integration guides · ERP and accounting **Payment records, refunds and settlement explained**

How payment records, partial payments and refunds appear on an order, which events follow them, and how to reconcile them. Includes example payloads. Read more →

10 December 2026

New guide Integration guides **Sales documents**

Issue tax-free forms, paperless receipts and warranty certificates for sales made online or at the till. Read more →

New guide Integration guides

**Conversion tracking**

Send storefront and purchase events to server-side tag containers and ad platforms, with attribution and without counting a sale twice. Read more →

Docs fix Merchant API · Introduction

**Rate limits corrected**

Limits are counted per fixed one-minute window per app and store, with `Retry-After` on `429`. The earlier description of a queue that retries for you was wrong. Read more →

## FAQ #

What counts as "Action needed"?

Is every change listed here?

Previous

Credentials and headers
