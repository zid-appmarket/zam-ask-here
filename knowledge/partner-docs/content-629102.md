---
# Synced from https://docs.zid.sa/content-2535271m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-content-629102
title: "Content"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/content-2535271m0
tags: [from-docs-site, partner-docs]
language: en
---

> Content - Zid Docs
# Content

The Content section covers the store's blog: posts, categories, tags, post media, the blog switch, and post import and export. It does not cover store pages, the theme or product descriptions.

## Choose where to start #

Task Start here The one boundary to know

Switch the blog on, write and publish posts, organise them with categories and tags, upload covers, import or export posts Blogs Posts created without a status are drafts, and drafts never appear in the posts list: keep the ID from the create response. See Post states .

## Usual order of calls #

1 .

Read the switch with Get blog settings ; switch it on with Enable or disable the blog if needed.

2 .

Create the categories and tags the posts will use.

3 .

Create the post, add its cover and other media, then publish it.

The Blogs overview explains each step.

## Identity and relationships #

Every blog object belongs to one store. Posts, categories, tags and media are identified by UUIDs. An ID from another store returns 404 on the single-object routes and is skipped by most bulk routes; Add blog tag to posts is the exception and links whatever post IDs it is sent.

A post has at most one category and any number of tags. Media belongs to one post.

Posts can point to store products (attached and recommended products). Those product IDs are stored as sent and are not checked against the catalogue, so take them from the Products section yourself.

## Credentials and scopes #

Which header each service checks, and what each failure looks like, is explained in Credentials and headers .

Every call in this section needs `X-Manager-Token` and `Store-Id`. Without either of them the API returns 403; `Authorization` and `Role` are not needed.

App tokens need **Blog** (Read) for GET routes and **Blog** (Read and Write) for every other route.

The management routes do not check whether the blog is switched on or whether the store's plan includes the blog. Only switching the blog on checks the plan.

## Work that finishes later #

Work What the call returns How to confirm it

Import blog posts 202, no job ID Search the posts list for the imported titles or slugs.

Export blog posts 204, no body A download link is emailed to the store's first user. The API cannot return the file or its status.

Scheduled posts The post with status `scheduled` Read the post after `scheduled_at`; it is published automatically.

SEO title and description of new categories Empty in the create response Read the category again a moment later.

## FAQ #

Which headers and scopes does my app need for the blog?

Do I have to switch the blog on before creating posts?

What happens if the store's plan does not include the blog?

Can I tell when an import or export has finished?

Are product IDs on a post checked?

Next

Overview
