---
# Synced from https://docs.zid.sa/customer-tags-2535280m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customer-tags
title: "Customer tags"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customer-tags-2535280m0
tags: [from-docs-site, partner-docs]
language: en
---

> Customer tags - Zid Docs
# Customer tags

Customer tags are labels the store puts on its customers, for example to filter the customer list or build customer groups. Each tag belongs to one store and has a UUID and a unique name. This folder covers attaching tags to a customer and listing the store's tags. The customers themselves are in Customers .

## Endpoints by job #

**Read the store's tags**

List customer tags : every tag of the store, newest first, optional name filter.

**Tag a customer**

Add customer tag : attach a tag by name; creates the tag if the store has none with that name.

Replace customer tags : set the customer's full tag list.

Remove customer tag : detach a tag; the tag stays in the store.

There is no endpoint that creates, renames or deletes a store tag on its own: a tag is created the first time it is attached to a customer by name, and it stays in the store after it is detached.

## Common jobs #

**Tag customers by name.** Call Add customer tag for each customer. Reusing a name reuses the existing tag, so you do not need to look tag IDs up first.

**Find which customers have a tag.** Get the tag's ID from List customer tags and pass it in `tag_ids` to List customers .

## Rules across the folder #

**Headers and scopes:** `Authorization` with the app token. Reads accept **Customers** (Read) or **Customers** (Read and Write); attaching and detaching need **Customers** (Read and Write).

**At most 10 tags per customer.**

**Customer IDs:** a customer of another store gives 422 on `customerId` on Add customer tag and Replace customer tags . Remove customer tag does not check the customer at all.

**Names** are 3 to 128 characters of letters, digits, spaces, `-` and `_`, and unique within the store.

**Not paginated:** List customer tags returns every tag at once. Its `name` filter is a "contains" match.

**Not found:** an unknown tag ID gives 404 with `message.code` `NOT_FOUND`.

## FAQ #

How do I create a tag without attaching it to anyone?

Does removing a tag from a customer delete the tag?

Why does a search for a_b return more tags than expected?

Why did Replace customer tags fail with 400 and still change the tags?

Previous

Import customers

Next

Add customer tag
