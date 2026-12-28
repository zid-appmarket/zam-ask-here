---
# Synced from https://docs.zid.sa/categories-2535305m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-categories-3f77f9
title: "Categories"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/categories-2535305m0
tags: [from-docs-site, partner-docs]
language: en
---

> Categories - Zid Docs
# Categories

Categories group the store's products for browsing, up to three levels deep. This folder covers the categories themselves (create, read, update, delete, publish, arrange, images) and the assignment of products to categories. The manual order of products inside a category is set with Set manual product order .

## Two route families #

The folder has two route families. They differ in headers, errors and response shapes, but use the same category ID. The store category routes are under `/v1/managers/store/categories` (the trailing slash is optional). The product category routes are under `/v1/products/{product_pk}/categories`, plus `/v1/products/bulk-move-categories`.

Store category routes Product category routes

Used for The categories themselves, images, publishing, nesting, removing products from a category Putting products into categories, reading, moving and removing a product's assignments

Headers needed `X-Manager-Token` and `Store-Id` (the store the token belongs to). `Authorization`, `Access-Token` and `Role` are not read. `X-Manager-Token`, `Store-Id`, `Role: Manager`, as for other product endpoints

App scope **Categories** (Read) for reads (**Categories** (Read and Write) also accepted), **Categories** (Read and Write) for writes; writes also need the merchant user's dashboard permission to manage categories none checked

Product ID form UUID, with or without hyphens UUID with hyphens, as returned by the product endpoints

Category `id` in responses integer string

Missing or invalid token 403: an HTML error page rather than JSON; `{"error": "Insufficient role privileges"}` when only `Store-Id` is sent 401

Category of another store 404, as for an unknown category not applicable

Validation errors 400, keyed by field 400

Default language of texts Arabic, unless `Accept-Language` is exactly `en` (a regional tag such as `en-US` gives Arabic) Request language; objects per language with `Role: Manager`

## Endpoints by sub-folder #

### Categories #

The categories themselves, on the store category routes.

**Read categories**

List categories : top-level categories with their sub-categories nested, one page at a time.

View category : one category with every language, images, SEO fields, metafields and sub-categories.

**Create and change categories**

Create category

Update category : replaces names, descriptions, alternative text, SEO and slug.

Publish or unpublish category : applies to all sub-categories too.

Set categories nesting : order and parents of the categories you send.

Delete category : with all its sub-categories; products are kept.

**Category images**

Upload category image and Delete category image

Upload category cover image and Delete category cover image

### Products in categories #

Which products sit in which categories. All of these are product category routes except Remove products from category and Replace category products , which are store category routes.

**Put products in categories**

Add product to category : one category.

Add product to several categories : several categories, existing assignments kept.

Move products between categories : many products from one category to others, in one transaction.

**Read and change a product's assignments**

List product categories

Get product category : 404 when the product is not in that category.

Update product category and Replace product category : position among the product's categories.

Remove product from category

**Set or clear the products of a category**

Replace category products : sets the full list of products in a category in one call.

Remove products from category : all of them, or the listed ones.

## Common jobs #

**Create a sub-category and fill it**

1 .

Create category with `name` and `parent_id`. It is published and placed first in the list. Keep the integer `id`.

2 .

For each product, Add product to several categories or Add product to category with that `id`.

3 .

Optionally upload images with Upload category image .

**Move a category under another parent**

Set categories nesting with the category and its new `parent_id`. Update category ignores `parent_id`. Nesting changes only the categories you send.

**Move products from one category to another**

Move products between categories . Every listed product must be in the old category, otherwise nothing changes (400).

## Rules that hold across the folder #

**Three levels.** A third-level category cannot have children. On a plan without sub-categories, `parent_id` is ignored.

**Slugs are unique in the store.** The slug is generated from the name when `categoryURL` is not sent, so a second category with the same name needs its own `categoryURL`.

**Publishing cascades.** Unpublishing a category unpublishes all its sub-categories; publishing it publishes them again. A sub-category cannot be published while its parent is unpublished (404).

**Deleting cascades** to every sub-category, at every level. Products are only removed from the deleted categories.

**`products_count`** in List categories at the top level is the number of products in the whole store, and each listed category counts its own products plus those of its sub-categories. In View category the category and each sub-category count only the products directly in them.

Update clears texts you leave out

Update category replaces the texts: it clears `description` and `imgAltText` for languages you leave out (for example `description.ar` becomes null). Images and publication state are not changed by it.

Category changes can be followed with the `category.create`, `category.update` and `category.delete` webhook events ( Create webhook ).

## FAQ #

How do I put a product into a category?

Can I set the full list of products in a category in one call?

Remove products from category returned 200 but the products are still there. Why?

Why can't I publish a sub-category?

Why is the category ID a string in one response and a number in another?

Which scope does my app need?

What happens to categories I leave out of Set categories nesting?

Where does a new category appear in the list?

Previous

Save selection groups in bulk

Next

Create category
