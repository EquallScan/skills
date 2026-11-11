---
name: equall-list-pages
description: 'List a connected repository''s site page registry with the `list_pages` tool of the `equall` MCP: code routes, sitemap page groups and manually added pages, with their category and legal-scope state. Use when the user wants the flat page list or a filtered slice: "list my site''s pages", "which pages are uncategorized", "show the manually added pages", "what routes were detected".'
license: MIT
metadata:
  author: Equall
---

# equall-list-pages: The page registry, flat and filterable

Equall keeps a **page registry** per connected repository (code routes detected in the
repository, such as `/products/[slug]`, page groups inferred from the sitemap, and pages
added by hand), and this skill lists it.

Each entry carries two independent axes: the **factual** page category (what the page
*is*), and the legal scope (SPF Économie e-commerce guidelines, §5.6), which is
human-confirmed and **never tool-written**. Every category value is traced to who set it.

The skill calls the **`list_pages`** tool of the **`equall`** MCP. **Read-only**: it never
changes anything.

## Prerequisite

The `equall` MCP connected (see `equall-onboard`) and the repository connected (see
`equall-add-project`).

## When to use

- The user wants a flat list of pages, or a slice: by how pages entered the registry, by
  category, or what is left to sort (`uncategorized`).
- **For categorization work, prefer `equall-get-site-directory`**: it returns the same
  registry as a tree, and categories are set at node level. This is the flat, filterable
  view.

## Call it

`list_pages({ repository, source?, category?, scope?, limit? })`

- `repository`: `"owner/name"` or `"name"`.
- `source` *(optional)*: `code_route`, `sitemap`, `manual` or `inferred_pattern`
  (`inferred_pattern` is a URL group inferred from the sitemap, categorized once for all
  its member pages).
- `category` *(optional)*: one of the page categories, or **`uncategorized`** (no resolved
  category yet), the "what remains to sort" filter.
- `scope` *(optional)*: a legal scope value, or `unclassified`. Filter only: this axis is
  read-only everywhere in the MCP.
- `limit` *(optional)*: default 50, max 200. `truncated: true` with a `note` tells you when
  to narrow or raise it. Never assume the slice is the whole registry.

Access is scoped to the user's workspaces. *"No accessible repository"* means the repository
is not connected (see `equall-add-project`) or is outside the user's workspaces: not an error
to retry.

## Read the result

Each page carries `path`, `source` and per-source evidence (`framework`, `dynamic` and
instance counts for code routes; `page_count`, `sample_paths` and `mirrors` for sitemap
groups; `matched_route` when an instance maps to a detected route), then the two axes:

- `page_category` and `effective_category` (with `categorization_level`): set on this page,
  or inherited from the pattern it belongs to. `categorized_by` is `system`, `user` or
  `agent`.
- `suggested_scope`, `legal_scope` and `effective_scope` (with `classification_level` and
  `classified_by_login`): the legal-scope record when one exists. Read it and report it;
  never write it, and never present your own in-scope or out-of-scope inference as fact.
  That conclusion belongs to a person.
- `monitored`: whether the page is in the monitoring scope.

## Next steps

- `equall-get-site-directory` with `equall-categorize-pages`: categorize at node level.
- `equall-add-page`: register a page the registry is missing.
- `equall-map-site`: the full mapping loop.
