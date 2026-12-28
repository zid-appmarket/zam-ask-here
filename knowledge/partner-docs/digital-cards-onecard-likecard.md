---
# Synced from https://docs.zid.sa/digital-cards-onecard-likecard-2553774m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-digital-cards-onecard-likecard
title: "Digital cards (OneCard, LikeCard)"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/digital-cards-onecard-likecard-2553774m0
tags: [from-docs-site, partner-docs]
language: en
---

> Digital cards (OneCard, LikeCard) - Zid Docs
# Digital cards (OneCard, LikeCard)

Sell gift cards, game cards, app store credit and phone recharge cards from a distributor such as OneCard or LikeCard, with the codes delivered automatically. This guide covers how Zid sells a code, the models you can choose from, the setup step by step, and the use cases merchants ask for. It does not repeat the distributors' own API documentation: you get it, and your credentials, when you sign a reseller agreement with them.

Before you build, search the Zid App Market (https://apps.zid.sa) for your distributor: a ready app may already do what you need.

## How Zid sells a code #

Zid has a product type for codes: the **voucher** product. Six facts shape every design.

Fact What it means for you

Codes live in the product Each code (key, PIN, serial number, expiry) is stored in a voucher product or one of its variants, one code per unit sold. See Digital products

Stock is the number of available codes You never set the quantity. Add codes and the product is in stock; when they run out it shows as out of stock

Codes must be there before the shopper buys Checkout takes a code from the product. Zid does not fetch one from another system at the moment of purchase

The code email goes out on Delivered When the order moves to `delivered`, Zid emails the codes to the shopper (by email and SMS when the order goes to another recipient). The order must be at most 15 days old

Online payment sells the code at once After an online payment the codes show in the shopper's account straight away. For cash on delivery and bank transfer they show once the order is delivered

Cancelling returns the codes to the product A cancelled order puts its codes back on sale, including codes the shopper may already have seen

## Choose your model #

Model How it works Choose it when

**Keep stock topped up** Buy a few codes per product in advance; after each order, buy more when the count runs low Recommended for most stores. Zid delivers the codes and the shopper sees them in their account

**Buy on order** Sell a regular product with no shipping. When an order is paid, buy the code and send it yourself by email, SMS or WhatsApp You do not want to hold any codes in advance, and you can run your own delivery and support

**Direct top-up** Ask the shopper for an account ID (game player ID, phone number). When the order is paid, call the distributor's top-up; there is no code The card is charged straight to an account, such as game credit or a phone balance

You can mix them in one store: topped-up stock for popular cards, buy on order for rare ones, top-up for game credit.

## Step by step: keep stock topped up #

1 .

**Map your products.** For each distributor product, create one voucher product, or one variant per value and region (for example Apple KSA 100, 250, 500). Keep the distributor and its product ID with each Zid product or variant, for example in the SKU (`OC-` for OneCard, `LC-` for LikeCard). Create the variants before adding codes: a product with codes cannot get new variants.

2 .

**Load the first codes.** Buy a starting quantity from the distributor and add them with Create voucher (send an array to add many at once; if one fails, none is saved). Send `key`, `pin_code`, `serial_number` and `expires_at` from the distributor's response. Codes go on a variant's ID, not on the parent's.

3 .

**Listen to orders.** Subscribe to `order.create`, `order.payment_status.update` and `order.status.update` with Create webhook . Each order line carries `product_class`, so you know which lines are codes.

4 .

**Refill.** After each order, count the product's available codes with List vouchers . Below your threshold, buy more and add them. Use a unique reference of your own on every distributor purchase, so a retried request does not buy twice.

5 .

**Deliver.** When the order is paid, move it to `delivered` with Change order status . That sends the code email. Read the codes of an order with List order vouchers (several orders in one call) if you also send them by SMS or WhatsApp.

6 .

**Record what was sold.** At payment, save the codes of each order from List order vouchers. You need them if the order is cancelled (below) and for reconciliation.

7 .

**Handle cancellations.** On `order.status.update` to `cancelled`, the codes go back on sale. Mark the codes you recorded for that order `RETURNED` with Update vouchers in bulk , or delete them, so they are not sold again.

8 .

**Remove expired codes** every day: an expired code still counts in the product's stock, but checkout will not sell it.

9 .

**Reconcile daily.** Compare your purchases from the distributor with the codes sold in Zid and with the distributor's balance.

Cancelled orders put codes back on sale

Cancelling an order makes its codes available again, even if the shopper already saw them. Record each order's codes when it is paid, and mark them returned when it is cancelled.

## Step by step: buy on order #

1 .

Create a regular product with `requires_shipping: false` (not a voucher product), with stock you keep in step with the distributor's, or unlimited.

2 .

On `order.payment_status.update` to paid, buy the code from the distributor with a unique reference.

3 .

Send the code to the shopper yourself (email, SMS or WhatsApp), from the order's contact details.

4 .

Move the order to `delivered` with Change order status .

5 .

If the purchase fails (out of stock, low balance), keep the order open and retry, or refund and cancel it. Tell the shopper.

The code does not appear in the shopper's Zid account or in Zid's email: your message is the only place they find it. Keep a record of every code you sent, for support.

## Step by step: direct top-up #

1 .

Add a custom input field to the product for the account ID, with Create custom input field .

2 .

On payment, read the value from the order line's `custom_fields` and call the distributor's top-up for that account.

3 .

Confirm to the shopper through your own message, then move the order to `delivered`.

## Use cases #

Use case How

Two distributors in one store Map each product to a distributor and its product ID. Refill from one, and fall back to the other when it is out of stock

Price sync with a margin Read the distributor's cost daily; set the Zid price to cost plus your margin with Update product

Regions and values One product per card brand, one variant per region and value. Say the region in the name: codes work only in their region

Stop selling when the distributor runs out Do not refill; the product goes out of stock when its last code is sold

Back-in-stock alerts Shoppers ask to be told when a card returns. See Availability notifications

Low distributor balance Check the balance before each refill; alert the merchant before it runs out

Gift to someone else When the shopper sends the order to another recipient, Zid sends the codes by email and SMS

Delivery by WhatsApp or SMS too Read the codes with List order vouchers and send them through your channel after payment

Rewards and apologies Buy a code and send it to a loyal or unhappy customer yourself, outside an order

Large business orders Make sure the product holds enough codes before the order is placed

Redemption instructions Put the steps (for example the recharge dial code) in the product description

## Risks to plan for #

**Fraud:** codes can be used within seconds. An online-paid order shows its codes at once, so your app cannot hold them back after payment. Keep fewer codes in stock for high-value cards, watch for many orders from one customer, and cancel suspicious orders quickly (then mark their codes returned).

**Codes are secrets.** Every voucher read returns the key and PIN in clear text. Store them encrypted, keep them out of logs, and send exports only to an address the merchant approved.

**Rate limit:** 60 requests per minute per app per store. Add codes in arrays, and read several orders' codes in one call ( Rate limits ).

**Missed webhooks:** Zid tries each delivery up to three times (again after about 5 minutes, then about 15 minutes later); after the third failure the event is dropped. Re-check recent orders on a schedule ( Webhook receiver ).

**VAT:** distributors state each card's VAT treatment. Follow it, and confirm with your tax adviser.

## FAQ #

Can Zid fetch a code from OneCard or LikeCard when the shopper pays?

Why did the shopper not get the email with the code?

Can I add a code to an order after it was placed?

Can one product sell several values?

What happens to a code when the order is refunded?

Do I need a public app?

Previous

Testing, cutover and go-live

Next

Overview
