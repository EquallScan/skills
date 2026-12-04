---
name: equall-map-site
description: 'Map and categorize a connected repository''s site: read the site directory, categorize its nodes with rationales, add the pages the registry cannot see, and report honestly what remains uncategorized. Use when the user wants the site mapped or its pages sorted ("categorize my site", "organize my site''s pages", "map my site structure", "build the site directory", "sort my pages"), and as the next step after a first scan of a repository whose site URL is set.'
license: MIT
metadata:
  author: Equall
---

# equall-map-site: The read, categorize, complete, report loop

Equall keeps a **site directory** per connected repository (the site as one compact tree of
locales, sections and page groups, built from the sitemap at scan time), and this skill makes
it *accurate*: categorized where the evidence is clear, honest about what is not.

Page **categories** live on the directory's nodes and feed the audit report; every value is
traced to who set it (`system`, `user` or `agent`).

## When to activate

- The user wants their site mapped, its pages categorized or the directory completed.
- After `equall-add-project` and a first scan, when the next step is organizing the site the
  scan just ingested.
- **Not** for accessibility findings: that is `equall-list-issues` and
  `equall-get-conformance`.
- **Not** for the legal scope (SPF Économie e-commerce guidelines, §5.6). Confirming a legal
  scope is a human act in the dashboard; **no MCP tool writes it**, and neither do you.

## Prerequisites

The `equall` MCP connected (see `equall-onboard`), the repository connected (see
`equall-add-project`), and a **site URL** (set with `set_site_url`, see `equall-setup`
Step 4, or in the Equall dashboard) with at least one scan since, which ingests the sitemap
and builds the directory.

## If a call fails

| Response | Meaning | Do |
|---|---|---|
| No `equall` tools available | The MCP is not connected, or the sign-in was not completed | Run `equall-onboard`. |
| `401`, unauthorized | The credential expired or was revoked | Re-authorize the server (see `equall-onboard`, Troubleshooting). |
| "No accessible repository" | The repository is not connected, or is outside the user's workspaces | Connect it with `equall-add-project`, retry once. |
| "No site directory — the repository has no site URL yet" | No site URL is set | Set it with `set_site_url` (ask first); then `equall-trigger-rescan`, wait, read again. |
| "No site directory yet — it is built from the sitemap on the next scan" | A site URL is set, but no scan has ingested its sitemap since | `equall-trigger-rescan`, wait, read again. |
| Rate limited | `categorize_pages` and `add_page` have tight two-tier windows (per user, and per repository per minute); reads share a short per-user window | Batch; wait a few seconds, retry once. Never loop. |

## The working loop

1. **Read the tree**: `get_site_directory({ repository })` (see
   `equall-get-site-directory`). Work at **node level**: a decision on a canonical node
   covers its subtree and its mirror locales. Never categorize page by page what one node
   covers, and never categorize a mirror separately.
2. **Propose from evidence**: for each uncategorized node (`effective_category: null`),
   derive a category from its `path`, `sample_urls` and `page_count`. Only nine categories
   exist for you: `home`, `catalog`, `product`, `purchase`, `account`, `support`, `legal`,
   `editorial`, `archive`. **`other` is human-only.** If the evidence is ambiguous, leave the
   node uncategorized and say so; a guess misleads the audit. If the set is large, show the
   user your proposed mapping before writing.
3. **Respect existing decisions**: a node whose category was set by `user` is a human
   decision. Correct it only with a concrete reason, and announce the overwrite (step 5).
   `system` values are scan heuristics, and correcting them is normal work.
4. **Write in batches**: `categorize_pages({ repository, pages })` (see
   `equall-categorize-pages`), up to 50 nodes per call, with a short `rationale` on every
   write (people review them in the dashboard). One or two calls per pass, never a stream.
5. **Report every overwrite**: each `applied[].replaced` that is not `null` is a value you
   replaced, and `"user"` or `"agent"` overwrites must be surfaced explicitly with your
   reason. `unknown_paths` means your `path` matched no node: read the tree again, do not
   guess.
6. **Complete the registry**: for pages the user cares about that the sitemap and code
   routes cannot see (behind sign-in, unlinked, or the whole site when there is **no
   sitemap**), use `equall-add-page`, one entry per page, with the category when it is
   clear. On a site with no sitemap, this manual pass *is* the directory: build it from the
   user's knowledge of their own site, not from crawling.
7. **Report**: see Output discipline. If people then review in the dashboard, read the tree
   (`get_site_directory`) again before any further writes. Their overrides are the new
   baseline, not values to correct again.

## Output discipline

- **Lead with the result**: "23 of 31 sections categorized (2 corrected from the scan, 1
  user value replaced and flagged), 8 left uncategorized."
- **Quote real evidence**: node paths, the categories written, every `replaced` value, and
  the remaining uncategorized nodes.
- **Never declare the site "fully mapped" or the directory "done"**: the directory covers
  what the sitemap and manual entries expose, nothing more. If the sitemap ingest failed or
  the site has none, say exactly that.
- **The legal scope is out of scope here**: when categories exist, the audit report derives
  it from them later. Never promise or imply a legal classification, and never state as fact
  that a page is in or out of the legal scope; that conclusion belongs to a person.
- **A categorized directory is not conformance.** Mapping organizes what the audit covers;
  it fixes nothing and certifies nothing. Conformance stays with `equall-get-conformance`,
  findings with `equall-list-issues`, and fixing with the user and their agent.

## Hard rules

- Never write `other`: it is human-only.
- Never touch the legal scope: no MCP write path exists, by design.
- Never silently overwrite a human-set category: surface every `replaced` with a reason.
- Never loop on rate limits: batch (50 per call at most), wait, retry once.
- When uncertain, leave the node uncategorized and say so; never guess.
