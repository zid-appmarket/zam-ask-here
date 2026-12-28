---
# Synced from https://docs.zid.sa/blogs-2535272m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-blogs-e9bf8f
title: "Blogs"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/blogs-2535272m0
tags: [from-docs-site, partner-docs]
language: en
---

> Blogs - Zid Docs
# Blogs

The store blog: posts with their media, categories and tags, the switch that shows the blog on the storefront, and post import and export through Excel files. Comments and the storefront blog pages are not part of this folder.

## What the resource is #

A **post** has a multi-language title, snippet and content, a slug, SEO data, a status, at most one category, any number of tags, media, and optional attached and recommended products and related posts. Its status decides whether it is live; see Post states .

A **category** groups posts. Each post is in at most one category. Every store that uses the blog has a default category, "All Posts", which cannot be deleted. Categories can be enabled or disabled for the storefront.

A **tag** is a free label; a post can carry many tags.

**Media** belongs to one post: one cover at most, plus gallery and inline items.

The **blog setting** is one switch, `is_enabled`, that shows or hides the blog on the storefront.

Multi-language fields are always returned as objects with `ar` and `en` keys. On input they take an object or a plain string; a plain string is stored for both languages.

## Endpoints by sub-folder #

### Settings #

The blog switch.

Get blog settings

Enable or disable the blog

### Posts #

**Write and read**

Create a blog post

Get a blog post

List blog posts

Update a blog post

Delete a blog post

Delete blog posts in bulk

**Publishing**

Publish a blog post

Publish blog posts in bulk

Unpublish a blog post

Unpublish blog posts in bulk

**Post media**

Add media to a blog post

List blog post media

Delete blog post media

**Import and export**

Download the blog post import template

Import blog posts

Export blog posts

### Categories #

Create a blog category

List blog categories

Get a blog category

Update a blog category

Delete a blog category

Delete blog categories in bulk

Enable blog categories in bulk

Disable blog categories in bulk

Add posts to a blog category

Remove posts from a blog category

### Tags #

Create blog tag

List blog tags

Get blog tag

Update blog tag

Delete blog tag

Delete blog tags in bulk

Add blog tag to posts

Remove blog tag from posts

## Order of calls: publish a first post #

1 .

**Blog on.** Read Get blog settings . If `is_enabled` is false, call Enable or disable the blog with `is_enabled: true`. This returns 403 when the store's plan does not include the blog. The first time it is switched on, the "All Posts" category is created.

2 .

**Categories and tags.** Create them with Create a blog category and Create blog tag , or find existing ones with List blog categories and List blog tags . Keep their IDs.

3 .

**Draft post.** Call Create a blog post without `status`, with the title, content, `category_id` and `tag_ids`. Keep the post ID from the response: drafts are not returned by the list.

4 .

**Media.** Upload the cover with Add media to a blog post (multipart, `type: cover`), then any gallery images.

5 .

**Publish.** Call Publish a blog post . The post is live at once and `published_at` is the current time.

Steps 3 and 5 can be one call: create with `status: published`, or with a future `published_at` to schedule the post. Upload media afterwards, because media needs a post ID.

## Post states in short #

Status Listed by List blog posts On the storefront

`draft` No No

`scheduled` Yes Not until `scheduled_at`

`published` Yes Yes

`unpublished` Yes No

`frozen` Yes No

Any update of a draft turns it into `unpublished`. Which route moves a post where, and what happens to `published_at`, is on Post states .

## Rules across the folder #

**IDs.** Posts, categories, tags and media use UUIDs. Media routes nest under the post ID. Single-object routes return 404 for an ID of another store.

**Partial updates.** Update routes change only the fields sent, and `null` does not clear a value. Two exceptions catch people:

Partial updates that overwrite data

A multi-language field is replaced as a whole object. Sending `{"en": "..."}` drops the Arabic text; send every language you want to keep.

Update a blog post always applies `category_id`: leave it out and the post loses its category. List fields (`tag_ids`, `products`, related posts) replace what is stored.

**Bulk routes.** Every bulk route takes `{"ids": [...]}` and answers 200 with a count under a route-specific key (`deleted`, `published`, `archived`, `activated`, `deactivated`, `added`, `removed`). IDs that do not belong to the store are skipped without an error, so compare the count with what you sent. Points to know:

Publish blog posts in bulk and Unpublish blog posts in bulk skip posts in the wrong status instead of failing; the single-post routes return 400 for them.

Enable blog categories in bulk and Disable blog categories in bulk count categories that already had that state.

Delete blog tags in bulk counts deleted tags and removed post links together, so `deleted` is not a tag count.

Add blog tag to posts does not check the post IDs and does not skip posts that already carry the tag: a repeat creates a second link. `added` is the number of IDs sent.

Delete blog categories in bulk skips "All Posts" without an error.

**Delete responses.** Single deletes answer 200 with a `message`, not 204. Deleting a category or tag keeps its posts.

**Pagination.** The three lists page differently:

List Envelope How to get the next page

List blog posts `counts`, `count`, `page`, `page_size`, `results` Increase `page`; `page_size` up to 200, default 10.

List blog categories `counts`, `count`, `page`, `page_size`, `results` Increase `page`; `page_size` up to 200, default 10.

List blog tags `count`, `next`, `previous`, `results` Follow `next`.

List blog post media `results` Not paginated.

In the posts and categories lists, `counts` always covers the whole store and ignores filters; `count` is the number that matches the filters.

**Blog switch.** Only Enable or disable the blog checks the plan. Every other route works while the blog is off.

## Import and export #

Both run in the background and neither returns a job ID.

**Import.** Fill the file from Download the blog post import template and delete its two example rows, then send it to Import blog posts (XLSX or CSV). The call returns 202; rows are created a moment later. Rows with errors are skipped and the others are created. Only one import can run per store at a time; a second one returns 400 while the first is running. Imported rows with an empty status, or `draft`, become `unpublished`. Categories and tags named in the file are created when missing.

**Export.** Export blog posts returns 204 and emails a download link to the store's first user. Every call starts a new export and sends a new email, although it is a GET. Drafts are not exported.

## Behaviour to expect #

Drafts are readable with Get a blog post but missing from List blog posts and from `counts.all`.

A PATCH that sets only `display_order` on a draft moves it to `unpublished` and removes its category.

Add blog tag to posts sent twice for the same post links the tag twice and raises `posts_count`.

A second cover upload returns 400 "A post may have at most one cover asset".

Importing the same file twice creates two posts; the second slug gets a random suffix.

A new category's SEO title is empty in the create response and filled from its name a moment later.

The 404 text differs between routes: GET says "No BlogPost matches the given query.", while publish and delete say "Blog post not found". Match on the status code, not the text.

## FAQ #

I created a post but it is not in the posts list. Where is it?

How do I replace a post's cover image?

Can I give media alternative text in Arabic and English?

How do I move posts to another category?

Why is a tag's posts_count higher than the number of posts that carry it?

Can I delete or hide the "All Posts" category?

Does importing a file update posts that already exist?

How do I page through tags compared with posts?

Previous

Overview

Next

Post states
