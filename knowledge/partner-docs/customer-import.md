---
# Synced from https://docs.zid.sa/customer-import-2535276m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customer-import
title: "Customer import"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customer-import-2535276m0
tags: [from-docs-site, partner-docs]
language: en
---

> Customer import - Zid Docs
# Customer import

Import the store's customers from a spreadsheet. The import runs in the background: the upload returns a job ID straight away and the rows are processed afterwards. Adding customers one at a time or up to 100 per request is in Customers .

## Endpoints by job #

Import customers : upload the spreadsheet; returns a job ID.

## Order of calls #

1 .

Import customers with a file whose first row has the headings `Name`, `Phone` and, on stores with business customers, `Type`.

2 .

Look the new customers up with Find customer by phone number to confirm the import and get their IDs. The import does not return them, and the API does not report the import's progress or per-row results.

## Rules across the folder #

**Scope:** **Customers** (Read and Write).

**Headers:** `Authorization` with the app token, as for the rest of the Customers section.

**File:** `xlsx`, `csv` or `xls`, at most 8192 KB. Headings are matched without regard to case, and spaces and underscores are interchangeable. Besides the required columns, the recognised columns are listed on Import customers .

**Only the file's structure is checked by the upload.** Row errors, such as a missing name or an invalid email, do not fail the request; those rows are skipped.

**Existing customers:** a row whose phone number already belongs to a customer of the store fails unless you send `override: true`, which updates the existing customer from the row.

## FAQ #

Why does Import customers return 400 "Uploaded file doesn't match file import sample"?

How do I know which rows were imported?

Can an import update customers the store already has?

Previous

List customers (primary data)

Next

Import customers
