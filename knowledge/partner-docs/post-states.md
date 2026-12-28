---
# Synced from https://docs.zid.sa/post-states-2535273m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-post-states
title: "Post states"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/post-states-2535273m0
tags: [from-docs-site, partner-docs]
language: en
---

> Post states - Zid Docs
# Post states

How a blog post moves between `draft`, `scheduled`, `published`, `unpublished` and `frozen`, what each route does to the status and to `published_at`, and what a partial update does to the rest of the post. Category, tag and media routes do not change a post's status.

## States #

Status Meaning Live on the storefront How a post gets here

`draft` Work in progress No Create without `status`

`scheduled` Waits for `scheduled_at` No, until published Create with a future `published_at`

`published` Live Yes, while the blog is switched on Publish routes, create or update with `status: published`, the scheduler

`unpublished` Saved, not live No Unpublish routes, any update of a draft, import

`frozen` Was live when the store's plan stopped including the blog No Set by Zid only

List blog posts returns every status except `draft`; read a draft with Get a blog post .

`published_at` is set only while a post is `published`, with one exception noted below. A scheduled post carries its time in `scheduled_at` and has no `published_at` until it is published.

## What each route does #

Route Allowed from Result `published_at`

Create a blog post , no `status` – `draft` empty

Create a blog post , `status: published` – `published` now; a past value sent is ignored

Create a blog post , future `published_at` – `scheduled` empty; the time goes to `scheduled_at`

Update a blog post on a draft, no `status` or `status: draft` `draft` `unpublished` empty

Update a blog post with `status` any the status sent, no transition check if the result is `published`: the value sent, else the post's current value if it was published, else now. Otherwise cleared.

Update a blog post without `status` any other than `draft` unchanged kept if `published`, cleared otherwise

Publish a blog post `draft`, `scheduled`, `unpublished` `published` now. `published` or `frozen` returns 400.

Publish blog posts in bulk `draft`, `scheduled`, `unpublished` `published` now, the same time for every post; others skipped

Unpublish a blog post `published` `unpublished` **kept**. Any other status returns 400.

Unpublish blog posts in bulk `published` `unpublished` **cleared**; others skipped

Import blog posts , status empty or `draft` – `unpublished` empty

Scheduler (every minute) `scheduled`, time reached `published` the time it ran

Store's plan loses the blog `published` `frozen`, and the blog switch turns off unchanged

Store's plan includes the blog again `frozen` `published` unchanged

Daily clean-up `draft` not updated for two weeks deleted –

The unpublish routes are named `archive` in their paths, but there is no archived status: the post becomes `unpublished`.

## Partial updates #

Update a blog post is PATCH only. Fields you leave out, or send as `null`, keep their value, except for the following.

Field What a PATCH does

`category_id` Always applied. Left out, the post loses its category. Send the current value every time.

`title`, `snippet`, `content` Replaced as a whole object. `{"en": "..."}` removes the Arabic text. Send both languages to keep both.

`tag_ids` Replaces the post's tags; `[]` removes them all.

`products` Replaces every attached product.

`recommended_posts_ids`, `recommended_products_ids` Replace the related posts and the recommended products.

`slug` Left out keeps the slug. An empty string makes a new one.

`status` Stored as sent. Use the publish and unpublish routes instead, which check the current status.

A safe update reads the post first with Get a blog post , changes what is needed and sends back `category_id`, every language of each text field it touches, and the full `tag_ids` list when it touches tags.

## Worked sequence #

1 .

Create a blog post with `title`, `content`, `category_id` and `tag_ids`, no `status`. The response is a `draft`; keep `id`.

2 .

Add media to a blog post for the cover. The status stays `draft`.

3 .

Update a blog post to fix the snippet. Send `category_id` again. The post is now `unpublished` and appears in the list.

4 .

Publish a blog post . Status `published`, `published_at` is now.

5 .

Later, Unpublish a blog post . Status `unpublished`, `published_at` still holds the publication time until the next update clears it.

6 .

Publish a blog post again. `published_at` is the new current time.

## What cannot be undone or done later #

A draft cannot stay a draft through an update; the first PATCH makes it `unpublished`.

Scheduling is supported on create only: a future `published_at` on update does not schedule the post.

Publishing again through the publish routes always sets `published_at` to now; the earlier date is not restored.

A `frozen` post cannot be published by the publish routes; it returns to `published` only when the store's plan includes the blog again.

A deleted post cannot be restored, and drafts left untouched for two weeks are deleted.

## FAQ #

How do I keep editing a post without it showing in the list?

How do I schedule a post?

Why did my post lose its category after an update?

I updated the English title and the Arabic title disappeared. Why?

Why do some unpublished posts keep published_at and others do not?

Can I republish a post and keep its original publication date?

What does frozen mean, and can I publish a frozen post?

Do drafts expire?

Previous

Overview

Next

Add media to a blog post
