---
name: equall-add-project
description: 'Connect a GitHub repository as an Equall project, so it can be scanned and tracked, with the `connect_repo` tool of the `equall` MCP. Use when the user wants to add, connect or start tracking a repository on Equall, or when an equall-* call returns "No accessible repository" because the repository is not connected yet: "add owner/repo to Equall", "connect this repo", "track my project on Equall", "start scanning this repo".'
license: MIT
metadata:
  author: Equall
---

# equall-add-project: Connect a repository as an Equall project

Equall tracks WCAG findings per connected repository, and this skill registers a GitHub
repository as a project in the user's workspace so that tracking can start.

It calls the **`connect_repo`** tool of the **`equall`** MCP. It **only connects**; it does
not scan. After connecting, run `equall-trigger-rescan`, then `equall-list-issues`.

## Prerequisite

The `equall` MCP connected (browser OAuth, see `equall-onboard`). The repository is added to
**your own** workspace: access is scoped to the user's workspaces, and you can only connect
into a workspace you belong to.

## When to use

- The user wants to add, connect or start tracking a repository on Equall.
- An `equall-list-issues` or `equall-trigger-rescan` call returned **"No accessible
  repository"**: the repository may not be connected yet. Connect it, then retry.

## Call it

`connect_repo({ repository, github_id?, default_branch?, workspace? })`

- `repository`: `"owner/name"` (required).
- `github_id` *(optional)*: the tool resolves it from the **public** GitHub API when omitted.
  For a **private** repository the public lookup fails, so pass it yourself:
  `gh api repos/owner/name --jq .id`. The MCP never uses a GitHub token by design, so it
  cannot read private repositories itself.
- `default_branch` *(optional)*: defaults to the repository's default branch, else `main`.
- `workspace` *(optional)*: slug or name, **only** needed if you belong to more than one
  workspace (the tool otherwise asks which one).

**Idempotent**: connecting an already-connected repository succeeds with
`already_existed: true` (not an error). Rate-limited per user: do not loop.

## Read the result

It returns `{ connected, already_existed, repository, repository_id, default_branch, note }`.
`connected: true` means the project now exists in Equall, but it has **no scan yet**.

## After connecting

For the whole flow (first scan, pull request check, site URL), hand off to
**`equall-setup`**, which runs these steps and asks before each write. One step at a time:

1. Run **`equall-trigger-rescan`** to start the first scan.
2. Then **`equall-list-issues`** to read the findings.
3. To track the live site too, set the repository's **site URL** with the `set_site_url`
   tool (or through `equall-setup` Step 4), or have the user set it in the Equall dashboard.
   The next scan then ingests the sitemap and builds the **site directory**
   (`equall-map-site`).

Note: scans run on Equall's servers with the workspace's GitHub authorization. If a scan
reports an *"authorize via dashboard"* error, see `equall-trigger-rescan`.

## Related

- `equall-setup`: the full flow from connected to monitored.
- `equall-onboard`: connect the MCP first if `connect_repo` is not available.
- `equall-trigger-rescan`, `equall-list-issues`: the natural next steps after connecting.
- `equall-get-conformance`: the per-criterion audit once a scan has run.
- `equall-map-site`: map and categorize the site once its site URL is set.
