---
# Synced from https://docs.zid.sa/customers-2537238m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customers-f4c1de
title: "Customers"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customers-2537238m0
tags: [from-docs-site, partner-docs]
language: en
---

> Customers - Zid Docs
# Customers

How to match, create and keep Zid customers in step with ERP business partners: the identity key, business (B2B) fields, update and tag rules, bulk loads and paging. How a Zid customer account relates to a store is explained in Customer accounts .

**In short:** duplicate detection is by mobile number, not email. Match customers on the mobile number, and look the number up before retrying any create.

## Phone is the identity key #

**Duplicates are detected by the normalised mobile number, not by email.** Adding a number already linked to the store returns 409 on Add customer . Email is optional throughout, and payloads may contain placeholder addresses that cannot receive mail.

**Match customers on the mobile number, never on email.** Use Find customer by phone number with the full international number, and look the number up before retrying any create: creates take no idempotency key.

**Validate to the stricter length.** Add customer accepts a `mobile` of 8 to 14 characters; Add bulk customers requires 9 to 14, in full international format.

A mobile number may already belong to a Zid account used in other stores; Add customer then links that account and may show its email. See Customer accounts .

## Business (B2B) customers #

Business customers add `type: business` with `business_name`, `tax_number` and `commercial_registration`: the fields a compliant tax invoice needs. The same fields appear on the order's customer. Business customers depend on the store's plan: on other stores `type: business` is refused with 403 on Add customer, and the business fields are not saved. `business_name` and `commercial_registration` are required for a business customer.

## Updating a customer #

Update customer is a `PUT` that replaces the details the store holds:

`name` and `mobile` are required every time.

`email`, `gender` and `birth_date` are cleared when omitted or null. On stores with business customers, `business_name`, `tax_number` and `commercial_registration` are cleared when omitted too.

`city` and `type` change only when sent; a null or zero `city` leaves the stored city unchanged.

Tags are not part of the update; they have their own endpoints.

Read the customer first and send the whole record each time.

Update clears what you leave out

An update that sends only `name` and `mobile` erases the customer's email, gender, birth date and, on B2B stores, the business fields. Merge your change into the record you just read.

## Tags #

A customer can have at most ten tags in a store.

Add customer tag (`POST`) adds one tag by name. It reuses the store's tag of that name or creates one, and repeating it is safe.

Replace customer tags (`PUT`) replaces the complete set: an empty list clears every tag. Send at most ten names: a longer list fails with 400 after the previous tags have already been replaced.

If another system also tags customers, read, merge and write, or you will silently delete its tags. Remove customer tag detaches a single tag.

## Bulk loads #

Add bulk customers takes 1 to 100 customers (name and mobile only, always individual). It skips numbers already in the store and returns only the customers it added, so a short response is normal; when every row was a duplicate it returns 409.

Import customers returns a `job_id` that proves the file was accepted, not that it was processed. Rows are processed later in groups of 100, one group can fail while others succeed, and row errors are not reported through the API: reconcile afterwards, for example with Find customer by phone number.

## Deleting a customer #

Delete customer removes the store's link to the customer only; the Zid account remains. Historical orders keep their customer data, and erasure requests follow a separate approved process.

## Paging through customers #

List customers has two modes:

**`page`:** numbered pages of `per_page` customers (default 15, maximum 1000), with any sort.

**`after`:** cursor pagination in ID order. Send `after=0` first, then each `next_cursor`. It cannot be combined with `page`, `order_by` or `sort_by`. Use it for the initial load.

A page can hold fewer customers than `per_page` even when more follow: stop on an empty page or a null `next_cursor`, not on a short page. `date_from` and `date_to` apply only when both are sent.

## FAQ #

How do I avoid creating the same customer twice?

Why did my customer lose their email after an update?

Bulk create returned fewer customers than I sent. Did it fail?

How do I know a customer import has finished?

Previous

Products, variants and stock

Next

Discounts, coupons and bundle offers
