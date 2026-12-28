---
# Synced from https://docs.zid.sa/sales-documents-tax-free-forms-receipts-warranties-2560240m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-sales-documents-tax-free-forms-receipts-warranties
title: "Sales documents (tax-free forms, receipts, warranties)"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/sales-documents-tax-free-forms-receipts-warranties-2560240m0
tags: [from-docs-site, partner-docs]
language: en
---

> Sales documents (tax-free forms, receipts, warranties) - Zid Docs
# Sales documents (tax-free forms, receipts, warranties)

Issue a document for a sale made in a Zid store: a tax-free form for a tourist's VAT refund, a paperless receipt, a warranty or product-protection certificate, or export paperwork. This guide covers when a sale is final enough to document, what Zid gives you to fill the document, sales at the till and online, and what to do when the sale is returned. It does not cover your own document system or the rules of a tax scheme: those come from you and from the authority that runs it.

## Six facts that shape every design #

Fact What it means for you

Only a paid order has a tax invoice While `payment_status` is `pending`, the order's `invoice_link` is an order confirmation. Issue documents from paid orders

The e-invoice can come later In Saudi Arabia, the ZATCA invoice number and QR data arrive once `invoice_ready` is `true`, which can be after the order is paid

E-invoicing is per channel and per branch Each point-of-sale branch has its own e-invoicing unit. One branch can e-invoice while another does not

A till sale is an ordinary order Point-of-sale sales use the same order endpoints and webhooks, with `source_code` `pos` and the branch on the order

VAT is already split per line Each product line carries its net and gross price, `tax_percentage` and `tax_amount`. Use Zid's figures rather than recomputing them

Returns and edits change a paid sale A return, a cancellation or an edit on a paid order issues a credit note. Your document must follow

The details are in Invoicing and e-invoicing , Money, VAT and currency and Point-of-sale orders .

## Choose your flow #

Flow How it works Use it for

**Staff issue it after the sale** Staff open your app in the merchant dashboard, pick the paid order, add what Zid does not hold (such as the shopper's passport details) and issue Tax-free forms at the till, where the staff must check the shopper's identity

**Issue it automatically** Your app hears `order.create` or `order.payment_status.update`, waits for the order to be paid and invoiced, and issues Paperless receipts, warranty certificates, export paperwork

**Online, then pickup or delivery** The shopper buys online with pickup at a branch or delivery to an address such as a hotel; you issue when the order is paid and hand the document over with the goods Tax-free forms for tourists who shop online

You can offer more than one: for example, automatic receipts for every sale and tax-free forms on request.

There is no way for an app to add a button to the Zid point-of-sale app. Staff reach your app from the merchant dashboard, where it opens as an embedded app (see the Embedded Apps page in the Apps tab).

## Set up, step by step #

1 .

**Create the app** and request these scopes: **Orders** (Read) to read orders, credit notes and tags, and **Orders** (Read and Write) to tag orders; **Vats** (Read) for the store's VAT settings; **Inventory** (Read) for branches; **Products** (Read) and **Categories** (Read) if your document depends on product categories. See Credentials, scopes and the install journey .

2 .

**Read the store once at install:** its profile with Get full user and store profile , its VAT numbers and whether prices include VAT with Retrieve VAT settings , and its branches with List locations .

3 .

**Subscribe to webhooks** with Create webhook : `order.create`, `order.payment_status.update`, `order.status.update` and `order.refund.create`. Build the receiver as described in Webhook receiver .

4 .

**Read the order** with View order when a webhook arrives or staff pick it. Check that `payment_status` is `paid`; in Saudi Arabia, when the channel e-invoices, wait until `invoice_ready` is `true`.

5 .

**Issue the document** from the fields in the next section.

6 .

**Record it on the order** with Add a tag to an order , for example the document number, so you can find the documented orders later.

7 .

**Follow returns** as described in Returns and cancellations .

## What goes on the document #

Document needs Where it is in Zid

Seller's VAT number VAT settings

Store name and address Store profile

Branch of a till sale `inventory_address` on the order, and `pos_transaction_data.location_id`

Sale date and reference `created_at`, the order `id`, and `pos_transaction_data.invoice_number` for the branch's own receipt number

Tax invoice `invoice_link`; in Saudi Arabia, `zatca.invoice_number` and `zatca.qr_code_data`

Items Each product line: name, SKU, quantity, net and gross price, `tax_percentage`, `tax_amount`

Totals The order's totals lines (`total`, `vat`, `shipping` and others)

Payment `payment.method.code` (`POS-CASH`, `POS-CC`, `POS-SPLIT` and others); each tender of a till sale in `pos_transaction_data.payments`

Shopper contact Customer name, email and mobile on the order

Business buyer `customer.type` `business`, with `business_name`, `tax_number` and `commercial_registration`

Shopper identity (passport, national ID) Not held by Zid: collect it in your app

Card issuing country Not available through the API

All codes are listed in Order fields reference . Amounts are in the store currency for the e-invoice; see Money, VAT and currency for orders in another currency.

## Sales at the till #

`order.create` fires when the till completes the sale. Cash, card, split and terminal sales arrive paid; Tamara, Tabby and payment-link sales arrive pending and become paid later.

The payment method of a till sale can be changed within 24 hours, with no webhook. Read the order again before issuing when the method matters to your document.

Each branch e-invoices on its own, so check `invoice_ready` per order, not per store.

The full behaviour is in Point-of-sale orders .

## Returns and cancellations #

A returned sale keeps its document unless you act

Zid does not know about your document. When a sale you documented is returned, cancelled or edited, void or correct the document yourself, before the shopper uses it.

Listen to `order.status.update` for `reverse_in_progress`, `partially_reversed` and `reversed`, and to `order.refund.create` for refunds. There is no event for the credit note itself.

Read the notes with List order credit notes ; a partial return lists the returned lines and amounts.

A paid order that is edited also gets a credit note: compare it with what you documented.

How returns, credit notes and refunds fit together is in Returns, credit notes and refunds .

## Use cases #

**Tax-free form for a tourist at the till.** The shopper shows their passport, pays at the till, and staff open your app from the merchant dashboard, pick the paid order, enter the passport details and issue the form. You tag the order with the form number. If the goods are returned, `order.status.update` tells you to void the form.

**Several sales for one shopper.** Some schemes let a shopper combine sales from the same store to reach a minimum amount. Let staff pick several paid orders for the same shopper and read each one; each order keeps its own invoice number and VAT lines.

**Paperless receipt for every sale.** On `order.create` for a paid till sale, send the receipt to the customer's email or mobile, with the e-invoice QR data once `invoice_ready` is `true`.

**Warranty certificate.** When an order with products from a warranty category is paid, issue the certificate per line, and cancel it when that line is returned.

**Goods that a scheme excludes.** Zid has no flag for goods such as food or tobacco. Use the store's product categories, or let staff deselect lines before issuing.

## FAQ #

Can I get the shopper's passport or national ID from Zid?

Can my app add a button to the Zid point-of-sale app?

Why is the ZATCA invoice number empty on a paid order?

How do I know which branch a sale was made in?

Can I write my document number back to the order?

Do online orders get a document too?

Where do I build and try this before going live?

Previous

Overview

Next

Overview
