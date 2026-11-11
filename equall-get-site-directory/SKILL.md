---
name: equall-get-site-directory
description: 'Read a connected repository''s site directory with the `get_site_directory` tool of the `equall` MCP: the whole site as one compact tree of locales, sections and page groups, with counts, sample URLs and each node''s live category state. Use when the user asks how their site is structured, what pages or sections it has, or before categorizing pages: "show my site structure", "what pages does my site have", "read the site directory", "how is owner/repo''s site organized".'
license: MIT
metadata:
  author: Equall
---

# equall-get-site-directory: Read the site as one tree

Equall keeps a **site directory** per connected repository (the site seen from its sitemap,
as a compact tree of locales, navigation-level sections and high-fan-out content collapsed
into patterns), and this skill reads it.

Page **categories** live on this tree, and every category value is traced to who set it
(`system`, `user` or `agent`). The audit report uses these categories, so keep them honest.

The skill calls the **`get_site_directory`** tool of the **`equall`** MCP. **Read-only**: it
never changes anything.

## Prerequisite

The `equall` MCP connected (see `equall-onboard`) and the repository connected as a project
(see `equall-add-project`). The repository also needs a **site URL** (set with
`set_site_url`, see `equall-setup` Step 4, or in the Equall dashboard) and at least one scan
since, which ingests the sitemap and builds the directory.

## When to use

- **Always the first call to understand a site**: one call returns the whole picture; never
  discover a site page by page.
- The user wants to see the site's structure, sections or languages.
- **Before any categorization work**: read the tree first, then act at node level with
  `equall-categorize-pages`. Never categorize page by page what a node covers at once.
- For a flat, filterable page list (by source, by category, or what is uncategorized), use
  `equall-list-pages` instead.

## Call it

`get_site_directory({ repository })`

- `repository`: `"owner/name"` (exact) or just `"name"` (suffix match within the user's
  workspaces).
- It shares the read rate limit (a short per-user window) with the other read tools. One call
  returns the whole tree; there is no reason to call it in a loop.

## Read the result

- `locales` and `canonical_locale`: path-prefix locales. Analysis runs on **one canonical
  locale**; a decision on a canonical node applies to its `mirrors` (the same path in the
  other locales). Never categorize a mirror separately.
- `total_pages` and `built_at`: how many sitemap paths the tree summarizes, and when.
- `tree`: nested nodes, each with:
  - `path`: the node key. Pass it **exactly as returned** to `categorize_pages`.
  - `kind`, `page_count`, `sample_urls`: what the node is and the evidence for it.
  - `page_category` and `effective_category`: set on this node, or inherited from the
    nearest categorized ancestor. `effective_category: null` means uncategorized.
  - `categorized_by` (`system`, `user` or `agent`), `categorized_by_login` and
    `agent_note`: who set the value and the recorded rationale. A `user` value is a human
    decision: overwrite it only with a reason, and say so (see `equall-categorize-pages`).
  - `legal_scope` and `effective_scope`: the legal scope (SPF Économie e-commerce
    guidelines, §5.6) when one exists. **Read-only here and everywhere**: no MCP tool writes
    it; the audit report derives it later.

If the result is a `note` instead of a tree: with no site URL yet, offer `set_site_url`
(ask first) or point to the dashboard; with a site URL but no directory yet, run
`equall-trigger-rescan`, then read again.

## Next steps

- `equall-categorize-pages`: set or correct categories on the nodes you just read.
- `equall-map-site`: the full mapping loop (read, categorize, add what is missing, report).
