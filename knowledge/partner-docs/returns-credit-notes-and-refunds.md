---
# Synced from https://docs.zid.sa/returns-credit-notes-and-refunds-2537243m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-returns-credit-notes-and-refunds
title: "Returns, credit notes and refunds"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/returns-credit-notes-and-refunds-2537243m0
tags: [from-docs-site, partner-docs]
language: en
---

> Returns, credit notes and refunds - Zid Docs
# Returns, credit notes and refunds

How a return moves through Zid and what it means for the ERP's credit memos, stock and refunds: the seven calls in order, which document Zid creates on its own, which events you receive, and how to retry safely. The endpoint-level rules are in Return flow and the status rules in Order status lifecycle .

**In short:** creating a return creates the credit note in the same call: there is no draft and no approval step. There is no return webhook; trigger off the order moving to `reverse_in_progress` (`order.status.update`) and off `order.refund.create`.

This is the only Zid flow that creates a financial document automatically. If your ERP reviews credit memos before posting, raise this constraint early in the design.

## When a credit note exists #

Credit notes follow paid money, not merchandise movement. A return, a cancellation or an edit issues a note only when the order counts as paid:

point-of-sale orders, and orders paid online with an integrated gateway (ZidPay, Tabby, Tamara, Moyasar, Tap and others);

payment-link, cash-on-delivery and cash-on-pickup orders once they have been paid;

bank-transfer orders once the transfer is confirmed;

Mazeed orders once they are paid.

For example, on an unpaid cash-on-delivery order a full return with a refund, and a cancellation, both complete with no credit note. Notes are confirmed in the same call that creates them, except on stores whose notes go through Zid's e-invoicing integration: there the note becomes visible once its e-invoicing document has been synced.

## The seven steps, in order #

1 .

**See what can be returned:** Get order details for return . Lines and totals show the quantities still returnable (earlier returns subtracted). Refresh it before every further partial return. Empty `products` with zero totals is valid: nothing is left to return, not an error.

2 .

**Price the return:** Calculate return totals . Read-only and safe to retry, but it needs **Reverse Orders** (Read and Write). It returns exactly five lines in a fixed order: `sub_totals` (net price × quantity), `discounts` (unit discount × quantity), `sub_total_after_discounts`, `vat` (unit tax after discounts × quantity) and `total`. `order_id` is required; a partial selection needs `is_partial: true` and quantities keyed by `order_product_id`. Shipping is never included.

3 .

**Create the return:** Create return . The order must be `delivered` or `partially_reversed`. Required: the consignee name, mobile, city and both address lines, `order_id`, `reason` as an array of `{"id", "name"}` objects (a bare string fails), and one of `inventory_location_id` or `inventory_address_id`. The consignee name is stored cut to 32 characters. In full mode the server decides whether the return is partial: your flag is not authoritative. Return reasons combine Zid's global reasons with the store's own, and Add return reason returns the existing reason when the name already exists.

4 .

**Waybill (optional):** Create return waybill . One per return, ZidShip only, charged to the store's ZidShip balance. The courier booking can fail after validation; read the return again before retrying. If ZidShip rejects the waybill and the return has no shipping method stored, the return itself is deleted unless you send `is_standalone_zidship_waybill: true`.

5 .

**Classify what arrived:** Update return products . The order must be `reverse_in_progress`. The call covers every line at once, and for each line received + not received + damaged must equal `reversed_quantity` exactly. Received and damaged items both feed `refund_total`; only received items are restocked. Not received items are not restocked and lead to a debit note when the order qualifies. Posting every returned unit as restocked is the most likely modelling error. The order ends `reversed` (everything returned) or `partially_reversed`. It runs once per return.

6 .

**Refund:** Create refund for return , sent as `multipart/form-data` with `order_reverse_id` (UUID), `amount` (at least 0.01), `payment_method` and optional `notes` (up to 1000 characters). See the refund rules below.

7 .

**Read the credit notes:** List order credit notes . Only confirmed notes appear, and notes also come from cancellations and order edits. Money fields come as a number and a formatted string: compute on the number. Filter item lines on `type` (`product`, `shipping_method`, `payment_method`, `coupon`, `return_fee`), not on the `shipping` boolean, which is the product's "requires shipping" flag and does not mark the shipping line. A note's totals use the codes `sub_totals_before_vat`, `discounts`, `taxable_amount`, `vat` and `total`, and a total that is zero is left out. `original_invoice_number` links the note to the source invoice; store the e-invoicing (`zatca`) objects and pass them through.

Ten credit-note reads per order in five minutes

List order credit notes answers 429 after ten requests for the same order within five minutes. Read the notes when the order's status changes, never in a tight poll.

### Credit notes from a cancellation and from a return #

Cancelling a paid order A return

When When the order moves to `cancelled` In the same call that creates the return

Covers The whole order: products, shipping, cash-on-delivery fee and every other total line Returned products only, after discount, with their VAT. Never shipping or fees

Refund None is made: record it yourself. A paid Tabby or Tamara order is not refunded at the provider Recorded separately with Create refund for return

A cancellation note is marked as a cancellation. A return note and a note from an order edit look the same in the response: tell them apart by the order's history.

## Refund rules #

**One refund per return.** A second refund for the same return is refused with 400; there is no top-up or correction, so decide the full amount first.

**The limit is what is left on the order:** the order total minus everything already refunded on that order, shipping included. `refund_total` on the return is a suggestion, not a limit. Classify first (step 5) so that `refund_total` reflects what was received.

**Automatic methods** (`zidpay`, `payment_link.zidpay`, `tabby`, `tamara`) send the refund to the payment provider and settle through the provider's payout. They are accepted only when they match how the order was paid.

**Manual methods** (`credit_card`, `zid_bank_transfer`, `bank_transfer`, `cash`, `zid_cod`) only record that the merchant paid the customer outside Zid. Post the two groups differently.

`available_refund_payment_methods` on the return lists the matching automatic method, if any, and `zid_bank_transfer`. Offer from that list; the other manual methods are accepted although they are not listed.

**The provider call comes before the refund is saved.** If the call times out, read the return and reconcile with the provider before you retry; never retry blindly.

**Receipts** apply to `zid_bank_transfer` refunds only: an image of up to 5 MB and 4096 × 4096 pixels, optional at creation, added later with Upload bank transfer receipt , which replaces any earlier receipt.

The refund `amount` reads back as a two-decimal string (`"138.00"`) although you write a number. Parse it to a decimal at the boundary.

A return refund does not change the order's payment status. Read the return's `refund` and the credit notes to know what went back.

**Classification is not enforced before a refund.** Zid accepts a refund on a return that is not classified yet; classify first anyway, so that `refund_total` and the stock are right. Items cannot be classified in batches as they arrive: the call covers every line once, so wait until the whole return is in.

Create return and refunds take no idempotency key

A repeated Create return creates a second return with its own credit note. On a timeout, read the order (Get order details for return, or the order's status) before you retry. Apply the same rule to refunds, after reconciling with the provider.

## What a refund record means #

A refund record has no status, no failure state and no separate completion date.

**Automatic methods:** Zid calls the provider first and writes the record only when the provider accepts the refund. A record means the provider accepted it; the money reaches the customer on the provider's timeline, and Zid does not report that step. If the provider refuses, the call fails and nothing is recorded.

**Manual methods:** the record states that the merchant paid the customer outside Zid.

**Refunds made at the provider** (`source` `direct`) are recorded when the provider reports them. They issue no credit note and do not change the order's status or payment status. Post them in the ERP from the refund record alone.

`created_at` is when Zid recorded the refund. Use it as the refund date in the ERP.

**Link to the original payment:** an automatic refund goes back to the payment the order was placed with. `payment_reference` holds the provider's reference of that payment: for ZidPay it is the order's `transaction_reference`, which is also on the `checkout` entry of `payments[]`. `order_reverse_id` links the refund to the return, and `gateway_refund_id` to the provider's refund.

The fields and an example are in Order fields reference .

## Events to listen to #

Event When

`order.status.update` The order moves to `reverse_in_progress`, `partially_reversed`, `reversed`, or back to `delivered`

`order.refund.create` A refund is recorded, from a return or directly by a payment provider. It is the only refund event: there is none for success or failure at the provider

There is no event for the return itself or for a credit note. See Webhook receiver .

## Worked example #

For example, a delivered order with one line, paid by bank transfer and returned in full:

1 .

Calculate return totals quotes the five lines; `total` is 138.

2 .

Create return with the reason as `[{"id": "...", "name": "..."}]`. The order is `reverse_in_progress`.

3 .

Update return products with the line received in full: `refund_total` is 138 and the order is `reversed`.

4 .

Create refund for return with `amount: 138` and `payment_method: zid_bank_transfer`. The return's `refund.amount` reads `"138.00"`.

5 .

A second refund attempt for the same return is refused.

6 .

If the order counted as paid (here, the bank transfer was confirmed), List order credit notes shows the return's credit note. On an unpaid cash-on-delivery order the same steps complete with no credit note.

## FAQ #

Can my ERP approve the credit note before Zid issues it?

Why is there no credit note for a return I just created?

How do I refund shipping as well?

Can I return a Mazeed order partly?

Can I undo a return that was created by mistake?

Previous

Interface design and mapping

Next

Webhook receiver
