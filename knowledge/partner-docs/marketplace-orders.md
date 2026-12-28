---
# Synced from https://docs.zid.sa/marketplace-orders-2537241m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-marketplace-orders
title: "Marketplace orders"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/marketplace-orders-2537241m0
tags: [from-docs-site, partner-docs]
language: en
---

> Marketplace orders - Zid Docs
# Marketplace orders

How to recognise orders that come from Mazeed and from connected marketplaces such as Trendyol, and how their invoicing, returns and customer data differ from storefront orders. Order fields in general are in Order fields reference ; the return flow is in Returns, credit notes and refunds .

**In short:** marketplace orders look like normal orders but follow different invoicing, return and identity rules. Tell the types apart by their markers, never by name similarity. Misclassifying a marketplace order as a storefront sale produces duplicate invoices, rejected partial returns, and campaigns sent to placeholder contacts.

## The three types #

Type Invoicing Returns

1. Mazeed Zid issues the consumer invoice Full return only

2. Revenue-share marketplace (Trendyol, Jahez) As type 1 As type 1

3. Processing-fee marketplace (classic Trendyol, Amazon, Noon, ...) On the marketplace side Normal return rules

Markers on the order:

**Type 1:** `payment.method.code` starts with `prepaid_mazeed`, or `source_code` is `mazeed_marketplace`.

**Type 2:** `is_marketplace_order: true`, `payment.method.code` `prepaid_trendyol` or `prepaid_jahez`, `reseller_meta` of the `mazeed` reseller, and paid.

**Type 3:** `is_marketplace_order: true` with no `reseller_meta`, and a `source_code` starting with `external.`.

### Type 1: Mazeed #

**Invoicing: do nothing.** Zid issues the business-to-consumer e-invoice itself, as the seller, numbered in the `MZ` series, and its credit notes in the `MZCN` series. Zid never issues a second document over an existing one, and neither should you: skip invoice creation for these orders entirely and post the sale against Zid's documents, not your own invoice series. The references of these documents are not returned in the order payload, so detect the type from its markers.

**Returns: full return only.** A partial return is refused with 403. A full return with a partial refund is accepted. Zid issues the `MZCN` credit note for each return itself; never issue your own credit note for it. A cancelled order cannot be returned and a returned order cannot be cancelled: treat both as final states, not as retry queues.

**Fees.** Commission and fee splits are not on the order lines. Mazeed orders are settled by Mazeed; keep any fee posting apart from the customer posting in the general ledger.

### Type 2: Trendyol and Jahez revenue-share #

Handle these exactly like Mazeed orders once they are paid: the same Zid-as-seller consumer invoice, the same rule to skip your own invoicing, the same full-return-only rule. Do not build separate invoicing logic for them; it is the same platform path.

### Type 3: Trendyol classic and other processing-fee marketplaces #

**Invoicing: do nothing on the e-invoicing side.** No Zid-side consumer invoice exists for these orders, and the merchant's own e-invoicing flow does not include them: expect no e-invoice for them and do not flag that as missing data. The compliant invoice lives on the marketplace side. Record the sale with a reference to the marketplace order ID. What Zid does generate is a bilingual PDF invoice for the marketplace, with the customer name filled in; it is a document handoff, not a tax posting.

**Fees.** Zid bills its commission on these orders to the merchant on a separate weekly invoice in the `AMINV` series. That is a fee posting, never a customer posting: keep the two series apart in the general ledger.

The marketplace order ID is not returned to apps

`marketplace_order_id` and `marketplace_package_id` sit in a `marketplace_meta` block that Zid returns only to its own dashboard, never to apps, on any payload. They are still accepted as List orders filters, so you can search by an ID you already hold. Identify these orders from `is_marketplace_order`, `source_code`, `payment.method.code` and `reseller_meta`, and keep your own reference to the marketplace ID from the system that supplied it.

## Customer data on marketplace orders #

Personal data is masked by design on orders from connected marketplaces:

Customer name, email and phone arrive as placeholder values (for example "Not provided by Marketplace" or a placeholder email address), and the order is often attached to a shared marketplace guest customer. Mazeed partner orders without a matching customer use the same guest.

The shipping address's `city.id` points at a city named "Other". The real city name is in `city.name` and in `shipping.address.meta.city_name`; the postcode, when known, is only in `shipping.address.meta.postcode`.

Never send campaigns to masked contacts, never treat them as deliverable, and never "complete" them by guessing.

Real details are released only through audited paths for a genuine fulfilment need: the customer name for invoices and printing, and the full details in order webhooks sent to the shipping app that ships the order. Store the minimum.

The merchant dashboard sees more than your app ever will; that difference is intentional.

Document type

All Mazeed-path documents are business-to-consumer. Whether a document is cleared or reported is decided inside the invoicing path, per document, outside the Merchant API: do not infer it from order fields.

## FAQ #

How do I tell a Trendyol revenue-share order from a classic Trendyol order?

Why was my partial return of a Mazeed order refused?

Can I read the marketplace's own order number?

Why is the customer email on a marketplace order unreachable?

Can I change the status of a marketplace order?

Previous

Wallets and cashback

Next

Interface design and mapping
