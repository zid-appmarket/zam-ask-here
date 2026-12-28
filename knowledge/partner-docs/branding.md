---
# Synced from https://docs.zid.sa/branding-2535318m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-branding
title: "Branding"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/branding-2535318m0
tags: [from-docs-site, partner-docs]
language: en
---

> Branding - Zid Docs
# Branding

Upload and delete the store's cover image and icon, and delete its logos. Reading the current images, colours and theme is done with Get store branding . Uploading a logo is not available through the API yet.

## What the resource is #

The store has three image slots: a **cover**, an **icon** and **logos** (a default logo and an English logo). Each slot holds one image; uploading replaces the previous image and deletes its file.

## Endpoints by job #

**Cover image**

Upload store cover image

Delete store cover image

**Icon**

Upload store icon

Delete store icon

**Logo**

Delete store logo : without a suffix it deletes the default logo; with `/en` it deletes the English logo. One call deletes one of the two.

**Read the result**

Get store branding

## Order of calls: replace the cover #

1 .

Upload store cover image as `multipart/form-data`. The old cover is deleted and replaced; there is no need to delete it first.

2 .

Get store branding to get the public URL of the new cover.

## Rules across the folder #

**Scope and permission.** Every route needs **Store Core Details** (Read and Write). The merchant user behind the token also needs the dashboard permission to manage the store identity.

**Upload response.** The upload response carries the stored image record under `cover.path` or `icon.path`. Its `path` field is the generated file name, not a URL. The public URL has the form `https://media.zid.store/<store uuid>/<path>`, and Get store branding returns it ready to use.

**File limits.** See the upload pages for the accepted image types and the size and dimension limits.

**Deletes are idempotent.** A delete on an empty slot returns 200 with the same body as a real delete. Check the slot with Get store branding if you need to know whether there was an image.

**Delete response.** A delete returns 200 with the usual envelope and a message, and no data.

## Behaviour to expect #

Uploading a cover returns 200 with the image record; Get store branding then shows the cover URL built from the store UUID and the file name.

Deleting the cover sets it back to null in the branding read and leaves the logo and icon unchanged. A second delete returns the same 200.

## FAQ #

How do I get the URL of the image I just uploaded?

How do I change the store logo?

How do I delete both logos?

Do I have to delete the old cover or icon before uploading a new one?

Why is my upload refused although my app can read the branding?

Previous

Get store social links

Next

Delete store cover image
