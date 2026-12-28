---
# Synced from https://docs.zid.sa/order-status-and-order-sync-2537235m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-order-status-and-order-sync
title: "Order status and order sync"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/order-status-and-order-sync-2537235m0
tags: [from-docs-site, partner-docs]
language: en
---

> Order status and order sync - Zid Docs
# Order status and order sync

How an ERP should read Zid order statuses, pull orders reliably, and create orders from the ERP: which status moves the API refuses, how to page through orders without missing any, which payload carries lines and money, and what create does and does not protect you from. The full status rules are in Order status lifecycle ; field by field detail is in Order fields reference .

**In short:** map your ERP document statuses onto Zid's set, not the reverse, because some transitions cannot be forced through the API. List orders leaves out line items unless you ask for them, so pass `payload_type=default` whenever you need lines or money. Validate before you create, and never resend a create after a timeout.

## Order status is the contract #

Change status with Change order status .

Status How an order gets there What can follow

`new` Order creation, or reopening a cancelled order `preparing`, `ready`, `indelivery`, `delivered`, `cancelled`

`preparing`, `ready`, `indelivery` Change order status, or the shipping company The other forward statuses, `cancelled`

`delivered` Change order status, the shipping company, or Zid's automatic move A return, or another forward status; never `cancelled`

`cancelled` Change order status `new` only

`reverse_in_progress` Create return only `reversed`, `partially_reversed`, back to `delivered`

`partially_reversed` Update return products Another return, or `reversed`

`reversed` Update return products Nothing: terminal

`reverse_in_progress` cannot be set directly; use the return operations in Returns, credit notes and refunds .

`reversed` is terminal. `cancelled` reopens only to `new` (a cancelled point-of-sale order cannot change at all).

A return starts only from `delivered` or `partially_reversed`. A `delivered` order cannot be cancelled; return it instead.

`indelivery` is refused for an order that needs no shipping; move it straight to `delivered`.

Status codes are lowercase everywhere, `indelivery` included, in the API and in webhook conditions. Still normalise case-insensitively when you match.

Moving an order from `reverse_in_progress` back to `delivered` deletes the open return and its credit note.

More refusals depend on the order and the caller (active Zid Ship shipments, marketplace orders, shipping and fulfillment apps). The full list is on Change order status .

**Custom sub-statuses.** Each store can define sub-statuses under the main statuses: read them with List custom order statuses and set the whole list with Replace custom order statuses . Never hard-code their codes. `reverse_in_progress` and `partially_reversed` are reported as not customizable. A change of sub-status alone sends no webhook; only a change of main status sends `order.status.update`. Poll if your ERP depends on sub-statuses.

**Shipping address changes.** An order's shipping address can change after `order.create`: the shopper completes their national address, a gift recipient completes their address, the merchant edits the order, or a marketplace updates it. Subscribe to `order.address.update` to receive the order again each time; it carries the same payload as `order.create`. See Create webhook .

Some transitions cannot be forced

Change order status answers 400 for a refused move, such as `delivered` to `cancelled`, anything out of `reversed`, or `reverse_in_progress` set by hand. Design your ERP status mapping so that it never needs these moves.

## Listing orders #

List orders is the pull side of order sync.

**Lines and money need the full payload.** The default `payload_type=simple` returns orders with no product lines and no money detail. Every sync that needs lines or money must pass `payload_type=default`. `payment.invoice[]` is only on the full payload.

**Two paging modes.**

**Page number** (default): `page` starts at 1; `per_page` defaults to 50, maximum 500. There are no page links; use `total_order_count`. The default sort is `id`, newest first. You cannot page past row 20,000; the request is then refused and tells you to continue with `cursor`. A page past the end returns 200 with an empty `orders` array, so a paging bug looks like "no more data". Page numbers shift as new orders arrive.

**Cursor**: add `cursor` to the query string (empty for the first page, then the `next_cursor` of the previous response; `next_cursor` is null on the last page). Cursor mode always walks by creation time, newest first, so new orders do not shift the pages you have not read yet. It cannot be combined with `search_term`. Prefer it for any walk of more than a page or two.

**Delta sync.** Use `date_from` / `date_to` windows with a watermark. They apply to the field named in `date_attribute` (`created_at` by default, or `updated_at`). Filter on `updated_at`: an order that changes status days later keeps its creation date. Dates are read as Asia/Riyadh time unless the value carries its own UTC offset, and a date without a time covers the whole Riyadh day.

**Filters that matter:** `source`, `search_term`, `sku`, `order_id`, `status` / `order_status` / `status_ids`, `inventory_location_id`, `payment_status`, `payment_method`, `transaction_reference`, `shipping_method` / `shipping_method_code`, `shipping_city`, `shipping_country`, `tags`, `customer_id`, `customer_group`, `customer_phone` with `country_code`, `integrated_loyalty`, `marketplace_order_id`, `is_gift_order` and `is_preorder`. A multi-value filter matches any of its values; different filters combine. `marketplace_order_id` is accepted as a filter but the marketplace order ID is not returned to apps; see Marketplace orders .

**Source.** On each order, `source` is the display name of the sales channel in the request language and `source_code` is the stored code. Filter and branch on `source_code`. Orders created through the API have the code `api`.

**Payloads, compared on the same order.**

Shape Adds

`simple` (List orders default) Identity, status, customer, `payment.method` only, `gift_card_details`, `point_type`. No lines, no coupon, no invoice.

`default` (List orders) `products`, `coupon` and `coupons[]`, `cashback`, the full `payment` block including `invoice[]`

View order The full order plus `histories`, `refunds`, `payments`, `payment_summary`, `can_request_order_due_payment`

`payload_type` also accepts `tiny`, `pos`, `print` and `print_summary`. They serve Zid's own dashboard, point-of-sale and printing screens; an ERP integration should not build on them. See Order fields reference for the fields.

**Stock locations.** `inventory_allocations` is `[]` on every list payload. To see which location fulfils which line, read List order fulfillment inventories (**Orders** (Read)): the endpoint a WMS mapping needs.

**Currency.** `order_total` is in the order currency and `transaction_amount` in the store currency. `has_different_transaction_currency` is true only for an order paid with ZidPay in a currency other than the store's. Decide once which figure posts to the general ledger in which currency; see Money, VAT and currency .

**Summaries.** For dashboards and reconciliation summaries, Get orders highlights returns aggregates in one request instead of paging.

## Creating orders from the ERP #

Two operations share one body: Validate order request creates nothing, and Create order creates the order. Always validate first. Validation covers only part of what create checks, so create can still refuse.

Products are selected by SKU, not by product ID. Keep SKUs current or resolve ID to SKU before you post.

`shipping_method` is used only when the cart needs a delivery address. `payment_method` is `{id}` or `{type: prepaid, code}`. Payment-link options need an expiry in the future.

`full_name` is at most 32 characters.

Saudi Arabia only: the national short address follows `^[A-Za-z]{4}[0-9]{4}$`.

Create checks stock again, reuses the customer with the same mobile number (or creates one), applies the coupon and records the order's source as `api`.

An order and its payments are not one to one: partial and later settlement exist. See Payments and refunds on an order .

A refund made through a return does not change the order's payment status. To know whether money went back, read the return's refund and the credit notes; see Returns, credit notes and refunds .

Create is not idempotent

Create order takes no idempotency key, and a repeated request creates a second order. On a timeout or a 5xx, do not resend: search for the order with List orders by `source`, customer and creation window first.

## Point-of-sale orders #

A sale in Zid POS is an ordinary order: the same order endpoints and the same `order.create` webhook as an online order, with no separate POS interface. It shares the store's catalog, so its lines carry the same product IDs and SKUs as online orders.

**How to recognise one.**

Field Value on a POS order

`source_code` `pos`

`payment.method.code` Starts with `POS-`: `POS-CASH`, `POS-CC`, `POS-SPLIT`, `POS-NEARPAY`, `POS-TERMINAL-SUREPAY`, `POS-TAMARA`, `POS-TABBY`, `POS-PAYMENT-LINK`

`inventory_address` The branch the sale was made in: its inventory location, with `id`, `name`, `city` and address

Each branch is its own inventory location, and a POS sale takes its stock from that branch. Send stock from your system per location; see Products, variants and stock .

**What arrives, and when.** Most POS sales skip the steps an online order goes through. For a sale the customer takes away in the branch, the store setting for POS pickup orders decides the starting status: `delivered` (the default) or `new`.

Payment In `order.create` What follows

Cash, card, split, NearPay, SurePay `delivered` and `paid` (or `new` and `paid` when the store's setting is `new`) Nothing at creation: no `order.status.update`

Tamara, Tabby `new`, payment `pending` The payment becomes `paid` with **no** `order.payment_status.update`. When the cashier completes the order, `order.status.update` to `delivered` follows (only when the store's setting is `delivered`). A cancelled or expired one becomes `voided`, also with no payment event

Payment link `new`, payment `pending` `order.payment_status.update` when the customer pays

A POS sale sent for delivery starts as `new` and then moves through the statuses like an online order.

Post POS sales from `order.create`

If your system posts a sale only after a status change, most POS sales never post: they arrive already delivered and paid, and no status event follows. Post an order from `order.create` when it arrives paid. For Tamara and Tabby, which become paid without a payment event, re-read open POS orders on a schedule (List orders with `source` `pos` and `payment_status` `pending`), and post them once they are paid.

A webhook filtered on `status` `new` misses POS sales that arrive delivered. Leave the status condition off, or add `delivered`.

**Receipt, cashier and tenders.** View order adds `pos_transaction_data` to a POS order: the branch (`location_id`), the till and the person (`cashier.name`, `cashier.user_name`), the shift (`pos_cashier_session_id`), and the receipt numbers. `pos_invoice_number` is the branch's own receipt number, not the order ID; `zatca_invoice_number` is the e-invoice number. A split payment lists each tender, with its code and amount, in `payment.split_payments`.

**Online orders paid at the till.** When a shopper pays an online order at the cashier ("pay in store"), the order becomes `delivered` and `paid` and its `payment.method.code` changes to the tender used, with no status or payment event. Re-read open unpaid orders on a schedule.

**Payment method changed after the sale.** For 24 hours after a POS sale the merchant can change its payment method, for example from cash to card. The order then carries the new code, and no webhook is sent. If you post the payment method, re-read POS orders by `updated_at` for a day after the sale (`pos_payment_method_editable` on View order says whether a change is still possible).

**Returns at the till.** A POS return uses the normal return flow: the order moves to `reversed` or `partially_reversed` with `order.status.update`, and the return shows in the returns endpoints .

**Not available to apps.** Cashier shifts and their cash totals, the cash drawer, POS daily reports, the list of tills and cashiers, and POS settings have no app endpoint. Build branch totals from the POS orders themselves.

## Tags and comments #

Add a tag to an order works by tag name (3 to 128 characters). A tag that does not exist is created; a tag the order already has is returned unchanged, so re-asserting a tag is safe. An order holds at most ten tags, and order tags must be in the store's plan (403 otherwise).

Add order comment (1 to 255 characters) appends a new history entry on every call and has no idempotency, so a retry duplicates the comment. Comments cannot be edited or removed.

Neither sends a webhook you can rely on: `order.tagged` is sent only from point-of-sale edits, never from the order tag endpoints.

## FAQ #

Why do my synced orders have no lines or totals?

How do I pick up orders that changed status after I first synced them?

Will I get a webhook when the merchant sets a custom sub-status?

Can my ERP mark an order as returned by setting reversed?

My Create order call timed out. Should I send it again?

Can I reopen a cancelled order?

Previous

Money, VAT and currency

Next

Order fields reference
