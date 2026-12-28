---
# Synced from https://docs.zid.sa/images-and-videos-2535307m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-images-and-videos
title: "Images and videos"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/images-and-videos-2535307m0
tags: [from-docs-site, partner-docs]
language: en
---

> Images and videos - Zid Docs
# Images and videos

A product's gallery holds images (uploaded files) and videos (YouTube links) in one ordered sequence. This folder covers uploading, reordering, describing and deleting them, uploading images for use inside a product description, and reading the first image of many products at once. Category images are in Categories ; brand logos in Brands and badges .

## What the resource is #

An **image** has its own ID, URLs, `alt_text` per language and a `display_order`.

A **video** has its own ID, a YouTube `link`, `alt_text` and a `display_order`. No file is uploaded.

Images and videos of a product share one position sequence, counted from 1.

A **description image** is stored against the product but is not part of the gallery; use its URL inside the description HTML.

A variant without images of its own shows its parent's images.

## Endpoints by sub-folder #

### Images #

**Gallery images**

List product images : the gallery images, by position (videos not included).

Upload product image : one file.

Update product image : position or alternative text, only the fields sent.

Delete product image

**Other images**

Upload product description image

Get primary images of products : the first image of each product in a list of IDs.

### Videos #

Add product video : by YouTube link.

Get product video

Update product video and Replace product video details : position or alternative text.

Delete product video

## Common jobs #

**Add a gallery to a new product**

1 .

Upload product image with `multipart/form-data`, once per file, with its `alt_text`.

2 .

List product images with `Role: Manager` to read the IDs and positions.

**Make an image the main image**

Update product image with `display_order: 1`. The other images and videos move down by one.

**Replace an image file**

The file of an existing image cannot be changed. Delete product image , then Upload product image with the `display_order` the old image had.

## Rules that hold across the folder #

**Send `Role: Manager`.** Without it a product that is not published is not found (404), even on uploads. Without `X-Manager-Token` an unpublished product also returns 404; without `Store-Id` the API returns 401. `Authorization` is not needed.

**No app scope** is checked; the token must be able to manage the store.

**Limits.** Each image file at most 5 MB (5,242,880 bytes); at most 500 images per product. No limit is coded for videos or description images.

**Uploads are `multipart/form-data`.** Upload product image answers 200.

**Positions.** A new image or video goes after the existing items unless `display_order` is sent. Moving an item renumbers the others. Deleting an item does not: the remaining items keep their numbers, so gaps can appear.

**Alternative text.** Send `alt_text` as an object per language (`{"ar": ..., "en": ...}`). A plain string is stored for one language only and replaces the text in the other languages.

**Caching.** Requests without `Role: Manager` can be served from a cache for up to one hour, so a new or deleted image can take that long to show in the storefront view. Management requests are not cached.

## FAQ #

Why does uploading an image return 404 for a product that exists?

How do I list a product's videos?

Can I upload a video file?

What is a description image for?

Why did the storefront still show a deleted image?

Previous

Replace category products

Next

Delete product image
