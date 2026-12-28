---
# Synced from https://docs.zid.sa/products-2535309m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-products-6cec57
title: "Products"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/products-2535309m0
tags: [from-docs-site, partner-docs]
language: en
---

> Products - Zid Docs
# Products

This folder covers the product itself: listing, reading, creating, updating and deleting products; import and export files; the store's product settings; and the manual sort order. Variants, options and custom fields are in Variants and options , stock records and the stock-by-location list in Stock , and images in Images and videos .

## What the resource is

- A **product** has a UUID `id`, a `name` and `description` per language, a `price`, an optional `sale_price`, a `sku`, stock, and a type in `product_class` (see Product types ).

- `structure` is `standalone` (no variants), `parent` (has variants) or `child` (a variant). A variant is a product with its own ID, SKU, price and stock.

- A **listing** is a product's price and visibility in one market on one sales channel. On a store with markets, the primary market's online-store listing is what the product's `price` reflects.

- A deleted product is kept for 60 days and can be listed with `deleted=true` during that time.

## Endpoints by sub-folder

### Products

**Read**

- List products : one page at a time; `q`, `name` and `sku` search.

- View product : one product in full, with variants, options, custom fields and stock.

**Create**

- Create product

**Change**

- Update product : only the fields sent.

- Update products in bulk : several products or variants, each with its own fields.

**Delete**

- Delete product : with its variants and stock records.

### Import and export

- Import products from a file and Start a products import : two routes to the same background import.

- Export products : a link in the response for selected products, by email for the whole catalogue.

### Sorting and settings

**Settings**

- View product settings

**Sorting**

- Set manual product order : for the store or one category.

- Reset manual product order

### Related in other folders

- List product stock by location : sellable items stocked at given locations, in Stock.

## Common jobs

**Create a product that is ready to sell**

- Create product with `Role: Manager`, `name`, `price`, `sku`, and either `quantity` (default location) or `stocks` (per location). `is_published` defaults to true.

- Add images and categories (see Images and videos and Categories ).

- View product to check the result.

**Change one field of a product**

Use Update product (PATCH) with only that field.

**Find a product by SKU**

List products with `sku=<value>`, or `q=<value>` to search name, SKU (including variant SKUs), barcode, description and keywords. The `search` parameter is ignored and returns the whole list.

**Change many products**

Update products in bulk with one item per product or variant. Read the 400 body for failed items; the others are saved.

## Rules that hold across the folder

- **`Role: Manager` on `/v1/products`.** Without it the storefront view answers: only published products, single-language text, tax-adjusted prices, a different list envelope and responses cached for up to one hour; writes ignore `price`, `sale_price`, `quantity`, `cost` and `is_published`. The `/v2/products` endpoints do not read `Role`; send `Store-Id` on every request there.

- **No app scope** is checked in this folder; the token must be able to manage the store. Some endpoints also need a plan feature (export, selected export, duplication, manual order, replacing products on import, some settings) or a merchant user permission (brands when `brand_id` is sent; editing market products for prices and listings).

- **Update rate limit.** PATCH and PUT on a product share one counter per store across every caller, by default 60 requests per 60 seconds (429). The `/v2` endpoints are not rate limited.

- **Two list engines.** List products answers from the database or from the search index depending on the parameters; filters marked "database only" are ignored on the search index, and the default page size differs (10 and 24). `sku` matches "contains" on the database and "equals" on the search index.

- **Imports change SKUs.** Every import first gives a newly generated SKU to existing products that share a SKU with another product of the store, whatever the file contains. Only one import runs per store at a time, and neither import route returns a job ID or row errors.

## FAQ

Use `q` on List products for a free-text search, or `name` / `sku` for one field. `search` is not a parameter of this endpoint: it is ignored and the full list comes back. To get variants as separate items, add `is_purchasable=true`.

List products with `deleted=true` and `Role: Manager` returns only products deleted in the last 60 days. Restoring a deleted product is not available through the API yet.

Check SKUs first. Before reading the file, every import gives new SKUs to existing products that share a SKU with another product, which changes those products even if they are not in the file. The import runs in the background and neither Import products from a file nor Start a products import returns a job ID or errors, so read the products afterwards to confirm the result. `import_mode` decides whether rows are added, replace the catalogue, or update existing products.

Export products with `products_ids` returns `file_link` in the response; without it the link is emailed to `email` or to the store's first user.

Each item is processed on its own. The 400 lists the items that failed; the rest were saved. Retry only the listed items. See Update products in bulk .

Set manual product order replaces the manual order of the whole store, or of the category you name: products not in your list lose their manual position. Send the complete order each time.

View product settings can return it as the string `"0"`; after the settings are saved it comes back as the number `0`. Treat both as off.

Previous

Product types

Next

Create product
