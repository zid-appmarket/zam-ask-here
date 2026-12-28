---
# Synced from https://docs.zid.sa/interface-design-and-mapping-2537242m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-interface-design-and-mapping
title: "Interface design and mapping"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/interface-design-and-mapping-2537242m0
tags: [from-docs-site, partner-docs]
language: en
---

> Interface design and mapping - Zid Docs
# Interface design and mapping

The decisions to settle for each data object before you write code, and a starting map from Zid concepts to the documents and records of any ERP. The rules behind each row are on the pages linked from it.

## Decisions to settle per data object #

**In short:** answer these per data object, not for the integration as a whole. One-way sync is far simpler, and correct more often than teams expect.

1 .

**Direction:** inbound, outbound, both, or out of scope for the first version? Each two-way object roughly triples the design work.

2 .

**Source of truth, per field:** a product's price is usually owned by the ERP while its marketing description is owned by Zid. Exactly one owner per field; where both sides must edit, write the conflict rule down now.

3 .

**The nine questions that remove most later ambiguity:**

1 .

Where is stock edited after go-live? (If "both", settle the process first.)

2 .

Volumes: SKUs, peak orders per day, customers?

3 .

More than one legal entity: which one receives Zid orders?

4 .

Acceptable lag: seconds, minutes, hourly, overnight?

5 .

Where does the Zid order number live in the ERP?

6 .

Guest checkout: one shared web customer, or a record per order?

7 .

How do warehouses map to inventory locations?

8 .

Are prices VAT-inclusive, and does the ERP match?

9 .

Who owns this integration in twelve months, by name?

4 .

**Cross-reference table** (in your own store, backed up), with the columns `object_type`, `zid_id`, `erp_id`, `last_synced_at`, `content_hash` and `status`.

Never match on SKU, email or phone instead: all three change.

Store a content hash to skip writes that change nothing: product updates share a limit of 60 requests per 60 seconds per store, which punishes blind rewrites.

Key the table by store ID even for a private app, and keep both the numeric store ID and the store UUID.

Losing this table duplicates everything on the next sync.

5 .

**Reconciliation job** (scheduled, reporting even on clean days). Check:

line arithmetic per order, and the lines summing to the header;

the invoice total, and VAT after discount;

the currency the order was meant to be in;

credit note totals, with their `original_invoice_number` link;

gateway settlement net of fees, to a tolerance.

This catches what never raises an error: webhook events missed while your receiver is down are not re-sent, so reconciliation is the only backstop. See Webhook receiver .

## Mapping Zid concepts onto any ERP #

**In short:** names differ per system; the shapes do not. Use this as the starting point for a field-mapping document, and resolve every "watch out" before the first load.

Keep values the ERP has no field for

If your ERP has no equivalent for a concept, record the Zid value in a custom field anyway. Every field dropped at integration time becomes an unanswerable support question later.

Zid concept Typical ERP counterpart Watch out

Order Sales order or sales invoice One Zid order can become two ERP documents (order and invoice). Decide which carries the Zid ID and which carries `invoice_number`

Order status Document status or workflow state Map ERP onto Zid, not the reverse ( Order status and order sync )

`payment.invoice[]` Invoice totals block Authoritative. Never recompute it from the discount mechanisms ( Discounts, coupons and bundle offers )

Reverse order Return order or RMA Creating one issues a confirmed credit note when the order qualifies: there is no draft stage ( Returns, credit notes and refunds )

Credit note Credit memo Arrives already confirmed; link it through `original_invoice_number`

Refund Payment out or bank entry Gateway-handled and merchant-managed refunds post differently

Product (parent) Nothing Never map a parent to an item; map its variants

Product variant Item, SKU or article Carries its own price, cost, weight and stock

Custom option or input field Line-level configuration or surcharge Adds `additions` to the line value: ignoring it understates every configured line

Product stock Stock on hand per warehouse Decide available or on-hand once ( Products, variants and stock )

Inventory location Warehouse or storage location One stock record per product per location

Customer Business partner, debtor or receivables account The identity key is the mobile number, not email ( Customers )

Business customer fields Tax registration on the partner record `tax_number` and `commercial_registration` are what make a B2B invoice claimable

Coupon or bundle offer Discount or promotion Reporting inputs only; post the invoice lines

Customer wallet Store credit or customer deposit liability Zid is the system of record; post movements, never mirror the balance ( Wallets and cashback )

Loyalty points Loyalty liability Read only, for reconciliation; never synchronize balances

COD fee, shipping, VAT lines Separate general ledger accounts Each has its own invoice code; do not fold them into the goods line

## FAQ #

Should my integration sync products in both directions?

What should I use as the key between Zid and the ERP?

If webhooks are reliable, why do I need a reconciliation job?

Previous

Marketplace orders

Next

Returns, credit notes and refunds
