---
# Synced from https://docs.zid.sa/digital-products-2535306m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-digital-products
title: "Digital products"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/digital-products-2535306m0
tags: [from-docs-site, partner-docs]
language: en
---

> Digital products - Zid Docs
# Digital products

Two product types deliver something digital instead of a parcel. A **voucher** product sells codes (a key, optional PIN, serial number and expiry), one per unit. A **downloadable** product delivers files or external links. This folder covers the vouchers of a voucher product, the files of a downloadable product, the store-level file library, and the upload flow. Creating the product itself is in Create product ; see Product types for how the types differ.

## Endpoints by sub-folder #

### Vouchers #

For voucher products.

Job Endpoint

List a product's vouchers, newest first List vouchers

Read one voucher Get voucher

Add one voucher, or several as an array Create voucher

Add vouchers from a CSV or XLSX file Import vouchers

Change fields of one voucher Update voucher

Change one voucher with `key` required Update voucher (PUT)

Change several vouchers at once Update vouchers in bulk

Delete one voucher Delete voucher

Delete several vouchers Delete vouchers in bulk

Email an XLSX of all codes Export vouchers

### Downloadable files #

The files of a downloadable product.

Job Endpoint

Get a pre-signed upload form Generate upload URL

Attach an uploaded file or an external link Add product downloadable

List the product's files, each with a fresh download link List product downloadables

Read one file Get product downloadable

Change some fields Update product downloadable

Replace the fields Replace product downloadable

Remove a file from the product Delete product downloadable

### File library #

The store-level file library.

Job Endpoint

List the library List library files

Add an uploaded file to the library Add library file

Remove an entry Delete library file

## Order of calls #

**Upload a file to a downloadable product**

1 .

The product must have `product_class: downloadable` ( Create product ). Other products get 400 "Product is not of type downloadable".

2 .

Generate upload URL with `?extension=<ext>` (no body). It returns `url`, `fields` and `size_limit`.

3 .

Send a multipart `POST` to `url` with every entry of `fields` unchanged, plus a `Content-Type` form field (for example `text/plain` for `.txt`), with the file part last. The storage service answers 204.

4 .

Add product downloadable with `file` = `fields.key`. Add `save_to_library: true` to also keep the file in the library.

**Add an external link instead**

1 .

Add product downloadable with the URL as `file`. No upload is needed. Do not combine it with `save_to_library`.

**Stock a voucher product**

1 .

The product must have `product_class: voucher`. Other products get 400 "Product is not a voucher".

2 .

Create voucher (one object or an array) or Import vouchers (CSV or XLSX).

3 .

The product's stock quantity is set to the number of vouchers with status `AVAILABLE` after every create, import, update and delete.

## Rules across the folder #

**Headers:** `X-Manager-Token` and `Store-Id`. Live: without `X-Manager-Token` 403 "Authentication credentials were not provided."; without `Store-Id` 401 "No such user". `Authorization` and `Role` are not needed.

**No app scope** is checked on any endpoint here; the token must be able to manage the store.

**Codes are secret data.** Every voucher response, and the export file, carries `key` and `pin_code` in clear text, for every status including sold.

**Stock follows the vouchers.** Do not set a voucher product's quantity directly; it is the count of `AVAILABLE` vouchers.

**All-or-nothing:** an array on Create voucher , Import vouchers and Update vouchers in bulk save nothing if one item fails. Delete vouchers in bulk deletes nothing if one listed voucher is `SOLD`, but silently skips IDs that are not vouchers of the product.

**Sold vouchers** cannot be deleted. Any status can otherwise be set at any time.

**Plan limits on product files:** 5 files per product and 0.5 GB of uploaded files per product, unless the store's plan sets other numbers. External links count towards the number but not the size. The library has no such limit.

**`file` on every file update:** Update product downloadable needs `file` even when it does not change. Updates are checked against the limits like a new file.

**Download links:** product file reads return a fresh link valid for 7 days. Library reads return the storage key, not a link.

**Trailing slash:** paths end with `/`.

## Behaviour to expect #

Add Content-Type to the upload form

The upload form's `fields` do not include `Content-Type`. Add it as a form field before the file, or the upload is not accepted.

Update without file returns 500

Update product downloadable with only `display_name` returns 500; with `file` included it returns 200.

`size_limit` can be above the 0.5 GB default (for example 2 GB): the plan sets the real limit, so read it from the response.

An uploaded key is accepted both by Add product downloadable and by Add library file .

Import vouchers is synchronous: the imported voucher is listed straight after the call.

A duplicated voucher product starts with no vouchers.

## FAQ #

How do I upload a file for a downloadable product?

How do I add a file to the library without a product?

Can I rename a library file?

Why does Generate upload URL refuse my product?

I duplicated a voucher product. Where are its codes?

How do I get all codes of a product?

My voucher import failed on one row. Was anything saved?

I changed a PIN. Do I need to send the code too?

Previous

List badges

Next

Create voucher
