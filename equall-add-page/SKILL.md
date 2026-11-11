---
name: equall-add-page
description: 'Register a page in a connected repository''s site registry with the `add_page` tool of the `equall` MCP, for pages that code-route detection and the sitemap cannot see. Use when a page is missing from the registry, or the site has no sitemap and the directory must be built by hand: "add /pricing to the registry", "this page is missing from the directory", "register these pages by hand", "my site has no sitemap".'
license: MIT
metadata:
  author: Equall
---

# equall-add-page: Register what the registry cannot see

Equall keeps a **page registry** per connected repository, fed by code-route detection and
the sitemap, and this skill adds the pages both miss (behind sign-in, unlinked, or on a site
with no sitemap). It calls the **`add_page`** tool of the **`equall`** MCP, which registers
the page by hand (source `manual`), attributed to the calling user.

## Prerequisite

The `equall` MCP connected (see `equall-onboard`) and the repository connected (see
`equall-add-project`).

## When to use

- A page the user cares about is absent from `list_pages` or `get_site_directory`.
- The site has **no sitemap**: build the registry by hand from what the user knows
  (`equall-map-site` drives that flow).
- **Not** to change an existing entry. Adding an already-registered path returns it
  unchanged (idempotent, nothing overwritten). Categories on existing directory nodes are set
  with `equall-categorize-pages`.

## Call it

`add_page({ repository, path, category?, monitored? })`

- `repository`: `"owner/name"` or `"name"`.
- `path`: the page path (`"/pricing"`) or an absolute URL **on the repository's site host**
  (other hosts are rejected).
- `category` *(optional)*: one of `home`, `catalog`, `product`, `purchase`, `account`,
  `support`, `legal`, `editorial`, `archive`. It is set on creation and **traced as
  agent-written**: workspace members see who set it and can override it. `other` is
  human-only.
- `monitored` *(optional)*: whether the page is in the monitoring scope. Default `true`.
- The tool never sets the legal scope (SPF Économie e-commerce guidelines, §5.6). The audit
  report derives the legal scope later, and confirming it is a human act in the dashboard.
- **Rate-limited** on two tiers (per user, and per repository per minute): a burst of adds is
  fine, a stream is not. On `Rate limited`, wait a few seconds and retry once; never loop.

## Read the result

- `added: true` with a `page_id`: registered (and categorized, if you passed a category).
- `already_existed: true`: the path was already tracked (as a route, a sitemap group or a
  manual entry). **Nothing was changed**: an existing category or classification is never
  overwritten by this tool. Report it as already present, not as an error.

## Next steps

- `equall-list-pages`: confirm the entry and its state.
- `equall-map-site`: the full mapping loop when several pages are missing.
