---
# Synced from https://docs.zid.sa/invoicing-and-e-invoicing-2537246m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-invoicing-and-e-invoicing
title: "Invoicing and e-invoicing"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/invoicing-and-e-invoicing-2537246m0
tags: [from-docs-site, partner-docs]
language: en
---

> Invoicing and e-invoicing - Zid Docs
# Invoicing and e-invoicing

When Zid produces an invoice document for an order, when it issues a ZATCA e-invoice, how to tell from the API which one exists, and what your ERP must do so that no order is invoiced twice. Money, VAT settings and currency are on Money, VAT and currency ; credit notes and refunds on Returns, credit notes and refunds .

**In short:** payment status, never order status, gates a tax document. Detect per sales channel whether Zid or your ERP issues the e-invoice, and never issue twice.

Business buyers carry `type: business`, `business_name`, `tax_number` and `commercial_registration` in the order's `customer` block for compliant invoices; when they are absent the buyer is a consumer ( Customers ).

## Two documents, gated differently #

Zid can produce two things for an order, and they are easy to conflate. Settle both before you write invoicing logic.

PDF document (`invoice_link`) E-invoice (ZATCA), Saudi Arabia only

What it is A rendered PDF: an order confirmation or a tax invoice, see below The tax document cleared or reported to ZATCA

First gate Store setting `is_zid_invoice_generation_enabled` (default true); `invoice_link` is null when it is off `payment_status` is `paid`

Second gate The file must exist: null until it is rendered The order's sales channel has an enabled EGS unit

Payment status Chooses which PDF you get; does not hide the field Gates creation entirely

A populated invoice_link is not a tax invoice

While `payment_status` is `pending`, Zid renders an order confirmation and `invoice_link` points at it (the file name starts with `order_confirmation_`). Once the order is no longer pending the link points at the tax invoice instead. Check `payment_status` before filing that URL as a tax document: an ERP that attaches the confirmation to the ledger has booked the wrong document.

**Payment status gates the tax document, never order status.** An order at `delivered` with `payment_status` still `pending` has no tax invoice and no e-invoice; an order at `new` that is already paid has both. Do not trigger invoice logic off order status. Cash-on-delivery orders invoice late, when payment is confirmed: automatically only when an integrated shipping company reports the delivery, otherwise when someone marks the order paid, which is also why an unpaid return shows no credit note ( Returns ).

**It can arrive later than the order.** Zid attempts the e-invoice when the order is created and again each time its payment status changes, and goes ahead only once the order is paid. An order that was unpaid at creation gets its e-invoice when it is marked paid. Expect the invoice fields to be empty on first read and to fill in afterwards: read the order again, or react to `order.payment_status.update` ( Webhook receiver ). Each attempt runs under a per-order lock and the order ID is the document's unique reference, so Zid does not issue two e-invoices for one order; your side still must not assume the first read is final.

## Saudi e-invoicing (ZATCA) #

Saudi Arabia only

Everything in this section is ZATCA e-invoicing and applies to Saudi stores that have connected Zid e-invoicing. For a store in another market, skip to VAT settings, payments and finance fields .

**Which channels get an e-invoice.** The order's `source_code` must map to an EGS unit family, and that unit must be enabled:

`source_code` EGS unit family Notes

`catalog`, `md`, `mobile_app`, `api` store One unit for the whole family. `api` is included: orders your ERP creates are e-invoiced

`pos` pos One unit per inventory location: each point-of-sale location has its own

anything else none No Zid e-invoice. Marketplace and reseller channels are here ( Marketplace orders )

So one merchant can legitimately be e-invoicing from the storefront but not from the point of sale, or from one branch and not another. Decide per channel, never per merchant. Eligibility is decided when the order becomes paid: an order paid before the channel's unit was enabled gets no Zid e-invoice.

**What you can read on the order.**

`invoice_ready` is `false` from the moment a paid order enters the e-invoicing flow until ZATCA's number and QR code come back; while it is `false` Zid does not show the invoice. It is `true` for orders outside the flow.

`tags` carry the posting status as order tags: `Posting to zatca`, then `Posted to zatca` or `Zatca sending failed`. Zid replaces the previous one each time. Read them from the order or with List order tags ; no webhook is sent when Zid changes them.

Credit notes from List order credit notes carry `zatca.qr_code_data`, `zatca.invoice_number` and `zatca.original_invoice_number`, plus `zatca_credit_note_meta` with the document ID, number, sync sequence and QR code from Zid's e-invoicing. Outside the flow, `qr_code_data` is generated by Zid and is null when VAT is off, the invoice QR code is switched off, or the store has no VAT number.

The e-invoice is issued in the store currency.

**Who issues the e-invoice: Zid or your ERP.** Settle this before mapping a single money field. Issuing twice, once by Zid and once by the ERP, is the costliest mistake in this area, and both setups are real deployments.

**Zid issues (the channel has an enabled EGS unit).** Zid generates the tax invoice, sends it to ZATCA and tracks the result in the order tags above. ERP duties: ingest `invoice_number`, `invoice_link`, the credit-note QR data, `invoice_type`, `translated_invoice_type`, `issue_reason` and `original_invoice_number` on notes; reconcile your sales journal against Zid's numbers; create no local tax documents for these orders.

**Your ERP issues (no enabled EGS unit for the channel).** The ERP, or the merchant's own ZATCA connector, builds the e-invoice from the order payload (lines with net, gross, additions and tax exactly as invoiced; see Order fields reference ), clears or reports it through your own ZATCA path, and keeps the document ID, number, QR code and sequence on your side. There is no API to write them back onto the Zid order. Carry `original_invoice_number` onto every credit note you raise.

**How to detect the setup per order.** An order that entered Zid's flow carries one of the ZATCA tags and had `invoice_ready: false` until it synced. A paid order from a channel with no tag after a short wait has no Zid e-invoice. Confirm the channel setup with the merchant at onboarding, since eligibility is per sales channel and per point-of-sale location.

**Sequence and retry discipline on your own ZATCA path.** Every posted document consumes a ZATCA sequence number, including retries of failed submissions. A blind retry loop burns sequences. Treat e-invoice submission like a payment: submit idempotently where the protocol allows, reconcile before retrying everywhere else, and alert on `Zatca sending failed` the same day for orders Zid issues.

Still confirm per deployment, with the merchant before go-live: which channels and branches run Zid e-invoicing, which ZATCA phase each document type follows (clearance or reporting), and who provisions EGS units per channel. Do not assume these from the order payload.

## Reading the invoice settings #

`invoice_settings`, `{is_order_notifications_enabled, is_zid_invoice_generation_enabled}`, is returned by View order only; it is not on List orders or in webhooks. The same `is_zid_invoice_generation_enabled` is in Get full user and store profile (scope **Account** (Read)), which is the cheaper place to read it once at startup.

`is_zid_invoice_generation_enabled` switches Zid's PDF rendering. When it is `false`, `invoice_link` is always null and your integration is the only thing producing a printable document. It does not decide whether Zid e-invoices the order: that is the EGS unit of the channel, above.

invoice_number is not proof of an invoice

`invoice_number` falls back to the order `id` when no invoice number is set, so a populated `invoice_number` is not evidence that an invoice was issued. Test `payment_status`, and `invoice_link` for the document itself.

The e-invoice (ZATCA) number of an online order is not returned by View order, List orders or the webhooks. Point-of-sale orders carry it in `pos_transaction_data.zatca_invoice_number`, and credit notes carry their own. Keep the order ID as your reference to the Zid invoice.

Credit notes mirror the same split, with `original_invoice_number` linking each note to its source document (the order ID when the order has no invoice number). In both setups, business sales need the buyer block (`type: business` with name, VAT number and commercial registration): that is what makes the buyer's input-VAT claim possible.

## VAT settings, payments and finance fields #

Retrieve VAT settings (scope **Vats** (Read)) exposes the whole mapping: whether catalog prices include VAT (`is_vat_self_paid`), whether prices are shown with VAT, whether shipping is taxed, per-country rates, numbers and certificates with the other-countries fallback, and whether the plan includes VAT. There is no webhook for changes: read it again before tax-sensitive processing. See Money, VAT and currency .

Payment methods carry fees: a cash-on-delivery fee is a real cost line (`zid_cod`). Which methods a buyer sees depends on delivery and provider configuration, so read them again instead of caching them for good: List payment methods , List payment options . Order-to-payment is not one-to-one: see Payments and refunds on an order .

There is no API for gateway settlements: payouts, provider fees and net amounts are not available to apps. Reconcile against the provider's or ZidPay's settlement report from the merchant, using `transaction_reference` as the key.

Capture for finance per order: `id`, `code`, `invoice_number`, `issue_date` / `created_at` / `delivered_at` (different periods), `source_code`, the marketplace and reseller flags, `edits_count` (a reason totals changed), the fraud flag, weight details and `return_policy`. Never log `digital_products_access_token`.

Nightly per order: line arithmetic, line sum to header, invoice total match, after-discount line-level VAT match, currency check, credit-note totals with their links, wallet movements against their transaction IDs, and gateway settlement net of fees within a tolerance. Trust the source total; add a rounding line instead of correcting it.

## FAQ #

Can I use invoice_link as the tax invoice?

My ERP must issue the ZATCA invoice. How do I avoid a duplicate?

Why is the invoice empty when the order arrives?

Can my ERP send its e-invoice number back to Zid?

Previous

Errors, limits and silent gaps

Next

Testing, cutover and go-live
