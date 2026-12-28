---
# Synced from https://docs.zid.sa/catalog-2537156m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-catalog
title: "Catalog"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/catalog-2537156m0
tags: [from-docs-site, partner-docs]
language: en
---

> Catalog - Zid Docs
# Catalog

The Catalog section returns what a shopper browses: products and their variants, options, bundles and stock alerts, the store's brands and categories, and the gift add-ons the store offers. It does not change the cart; adding items is in Cart , and product reviews and questions are in Reviews and questions .

## Choose where to start #

Task Start here The one thing to know

Category, brand or search results page List products `filters.attributes` lists the filters to offer; send a choice back as `attributes[<slug>][]=<value>`.

Suggestions while the shopper types Search products Always up to 10 results by relevance, in a short form.

Product page Get product Add `includes=reviews`, `questions` or `bundle_offer` to get them in the same call.

Price and stock of the shopper's choice Calculate product option prices It only calculates; no match on a product with variants returns `quantity` `0`.

Category menu List categories A tree two levels deep, not paginated; `products_count` is always `0`.

Brands screen List brands Returns `403` when brands are not on the store's plan.

Gift add-ons Get gifting settings Read `is_enabled` first; the other gifting calls do not check it.

## Endpoints #

### Products #

List products : a page of products with filters and sorting.

Search products : up to 10 short results for a search box.

Get product : one product by slug or id, with variants, options, stock per location and rating.

Calculate product option prices : the variant, price and stock for the attributes and extra options the shopper picked.

List product selection groups : the groups of a build-your-own bundle (`product_class` `dynamic_bundle`).

List bundle offers for a product : the first bundle offer a product is part of, with its products, or `null`.

List bundle offers for products : short offers for several products, to badge a list or the cart.

Request a back-in-stock alert : subscribe an email to a product or variant that is out of stock.

### Gifting #

Get gifting settings : whether the store offers gifting, message templates, attachments and the gift card layout.

List gifting categories : the gift categories, in the merchant's order.

List gifting products : all gift add-ons.

List gifting products of a category : the gift add-ons of one category.

### Brands and categories #

List categories : the published category tree.

Get category : one category with a page of its products.

List brands : a page of active brands, in name order.

Get brand : one brand with a page of its products.

## Usual order of calls #

1 .

On the home or menu screen, List categories once and cache the tree for the app session.

2 .

For a category page, call Get category with the category's numeric `id`; for a brand page, Get brand . Both return the first page of products and take the same filters and paging as List products , which you call for the next pages and for search results.

3 .

Badge products that are part of an offer with List bundle offers for products .

4 .

On the product page, Get product (with `includes` as needed). When the shopper changes a size, colour or option, call Calculate product option prices to update the price and the add-to-cart button. For a build-your-own bundle, load the picker with List product selection groups .

5 .

When the product or variant has `in_stock` `false`, offer Request a back-in-stock alert ; otherwise add it with Add cart item .

6 .

Before any gifting screen, Get gifting settings ; when `is_enabled` is `true`, list the gifts with List gifting categories and List gifting products of a category .

## Rules across the section #

**No login needed.** Every call works the same for a guest and a logged-in shopper, and none of them creates a cart. A back-in-stock alert does not need a login either.

**Language and market.** Names and texts follow the language of `Accept-Language`, and prices are in the currency of its market. See Requests and sessions .

**Delivery location.** Stock and availability follow the delivery location stored in the session by Set delivery location .

**IDs.** Product calls take the product's id; Get product and Calculate product option prices also take its slug, the bundle offer and selection group calls do not. A variant has no page of its own: fetch its parent and read `variants`. Categories are addressed by their numeric `id`, brands by slug or id.

**Pagination.** List products , Get category , Get brand and List brands are paged with `page` and `page_size` as in Responses and errors . Search returns at most 10; the category tree, selection groups and gifting lists are not paged.

Store feature switches

Some calls depend on the store's plan or settings. Bundle offers off: `null` or `payload: null`. Build-your-own bundles or brands off: `403`. Product filtering off: `filters` is empty. Gifting off: `is_enabled` is `false`, while the gifting lists still answer.

## FAQ #

How do I build a category page with filters?

How do I show the right price when the shopper picks a size or colour?

Why does a product page show no bundle offer when the merchant set one up?

Should I use Search products or List products with q?

Can my app show gift wrapping and cards?

Previous

Get WhatsApp widget

Next

Calculate product option prices
