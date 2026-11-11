---
name: equall-categorize-pages
description: 'Set page categories on a connected repository''s site-directory nodes, in bulk, with the `categorize_pages` tool of the `equall` MCP: the factual axis (home, catalog, product, purchase, account, support, legal, editorial, archive), traced as agent-written. Use when the user wants the site''s pages categorized or a wrong category corrected: "categorize my site''s pages", "label the site sections", "that section is a catalog, not editorial", "fix the category on /fr/shop".'
license: MIT
metadata:
  author: Equall
---

# equall-categorize-pages: Write categories, traced and honest

Equall keeps a **site directory** per connected repository, and this skill writes the page
**categories** that live on its nodes.

Every category value is traced to who set it (`system`, `user` or `agent`). Writes are
**last-write-wins**: you may correct a value set automatically or by a workspace member, but
the overwrite is recorded and reported back, and you must surface it. The audit report uses
these categories, so keep them honest.

The skill calls the **`categorize_pages`** tool of the **`equall`** MCP. It writes the
**factual** axis only: what each node *is*. The legal scope (SPF Économie e-commerce
guidelines, §5.6) has **no MCP write path**; the audit report derives it later.

## Prerequisite

The `equall` MCP connected (see `equall-onboard`), the repository connected (see
`equall-add-project`), and a site directory built (see `equall-get-site-directory`). Read
the directory **first**: this tool's `path` values must come from it.

## When to use

- After reading the tree with `equall-get-site-directory`, to set categories on
  uncategorized nodes or correct wrong ones.
- **Not** to invent structure: if a page is missing from the registry, add it with
  `equall-add-page`. This tool only writes on existing directory nodes.
- The full loop (read, propose, write, report) is `equall-map-site`.

## Call it

`categorize_pages({ repository, pages: [{ path, category, rationale? }] })`

- `repository`: `"owner/name"` or `"name"`.
- `pages`: up to **50 nodes per call**. Batch; never one call per node.
  - `path`: pass the path as `get_site_directory` returned it (e.g. `"/fr/shop/*"`). A bare
    `"/fr/shop"` also resolves to its `"/fr/shop/*"` node. Anything else lands in
    `unknown_paths`.
  - `category`: one of `home`, `catalog`, `product`, `purchase`, `account`, `support`,
    `legal`, `editorial`, `archive`. **`other` is human-only** and the tool rejects it; if
    nothing fits, leave the node uncategorized and say so.
  - `rationale`: a short note (280 characters at most) shown to the people reviewing your
    work. Give one for every write; "evidence: sample URLs are product detail pages" beats
    silence.
- A decision on a canonical node covers its **subtree and mirror locales**: categorize the
  canonical node once, never the mirrors.
- **Rate-limited** (bulk tool, tight windows): a legitimate pass is one or two calls, not a
  stream. On `Rate limited`, wait a few seconds and retry once; never loop.

## Read the result

- `applied`: `{ path, category, replaced }` per write. **`replaced` is the overwrite
  trail.** `null` means the node was uncategorized. `"system"` means you corrected the scan's
  value, which is the point. `"user"` or `"agent"` means you overwrote a deliberate earlier
  decision: **report it explicitly** ("I replaced the user-set `editorial` on `/fr/blog/*`
  with `support` because …"). Never let an overwrite pass silently.
- `unknown_paths`: not directory nodes. Re-read `get_site_directory` and use its `path`
  values verbatim.

## Hard rules

- Never write `other`: it is human-only, and the tool rejects it anyway.
- Never touch or promise the legal scope: no MCP tool writes it.
- Never silently overwrite a `user`-set category: surface every `replaced` with your reason.
- When uncertain, leave the node uncategorized and report it; a guess in the directory
  misleads the audit.
