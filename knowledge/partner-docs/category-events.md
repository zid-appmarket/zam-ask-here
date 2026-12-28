---
# Synced from https://docs.zid.sa/category-events-2566199m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-category-events
title: "Category events"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/category-events-2566199m0
tags: [from-docs-site, partner-docs]
language: en
---

> Category events - Zid Docs
# Category events

`category.create`, `category.update` and `category.delete` for the store's product categories. See Categories .

## When each event is sent #

Event Sent when

`category.create` A category is created.

`category.update` A category's name or description is edited, products are assigned to it, or products are removed from it.

`category.delete` A category is deleted.

Not sent:

when categories are nested or moved under another category;

when a category is published or unpublished;

when a category's image or cover image changes;

for categories that a product import creates;

for the sub-categories deleted together with a parent: only the parent sends `category.delete`.

## Payload #

The same shape for the three events. It is not the category object the Categories endpoints return.

Key Type Meaning

`category_id` integer The category ID.

`category_uuid` string (UUID) The category UUID.

`parent_id` integer or null The parent category, for a sub-category.

`name` object `{ar, en}` Its name in each language.

`description` object `{ar, en}` or null Its description in each language.

`products` array of strings The IDs of the products in the category. Not in `category.create`. On a removal of products, the list still holds the products being removed.

## FAQ #

How do I get the category's image, slug or sub-categories?

Previous

Abandoned cart events

Next

Customer events
