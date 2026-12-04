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
- `equall-trigger-rescan` answered that the repository *"was connected before Equall's
  GitHub App"*: call `connect_repo` on it again, then retry the rescan.
- `equall-trigger-rescan` answered that the repository *"is paused because Equall's GitHub
  App no longer covers it"*: see [Paused projects](#paused-projects).

## Call it

`connect_repo({ repository, github_id?, workspace? })`

It connects only a repository that **Equall's GitHub App** covers for the workspace. The App
sees the private repositories it covers, so private and public repositories connect the same
way.

**Only repositories owned by a personal GitHub account can be connected today.**
Organizations are not supported yet: the App installed on an organization is not linked to
any Equall workspace, so an organization's repository gets the "isn't installed" or "doesn't
cover" answer below whatever the user installs.

- `repository`: `"owner/name"` (required).
- `github_id` *(optional)*: pass it only when you already know it (e.g. from
  `gh api "repos/owner/name" --jq .id`); `repository` alone is enough.
- `workspace` *(optional)*: slug or name, **only** needed if you belong to more than one
  workspace. Without it, the tool answers *"You belong to multiple workspaces. Pass
  "workspace". Options: …"*: ask the user which of those options to use, then retry once
  with it, at least a minute later.

**Idempotent**: connecting an already-connected repository succeeds with
`already_existed: true` (not an error). It never starts a scan. Rate-limited: one attempt
per minute per user, and a failed attempt counts. Do not loop.

## When the App doesn't cover the repository

If the App can't connect the repository yet, the tool connects nothing and answers with the
next step instead:

- *"Equall's GitHub App isn't installed for this workspace"* → the user installs it from
  **Add repository** in the Equall dashboard.
- *"Equall's GitHub App doesn't cover owner/name"* → the user adds the repository to the App
  from **Add repository** in the Equall dashboard.
- *"Equall's GitHub App is suspended for this workspace"* → the user unsuspends it on GitHub.

Before relaying "isn't installed" or "doesn't cover", check who owns the repository:
`gh api "users/<owner>" --jq .type` (or ask the user if `gh` isn't available). If it prints
`Organization`, don't send the user to install the App: say that Equall can't connect
repositories owned by an organization yet, only those of a personal GitHub account, and stop.

Otherwise relay the step to the user as returned and wait until they say it's done. Then
retry **once**, at least a minute after the previous attempt because of the rate limit. If
the same answer comes back, report it and stop.

## Paused projects

A connected project **pauses** when Equall's GitHub App stops covering it: the App was
uninstalled, or the repository was removed from it. `trigger_rescan` then answers *"{owner/name}
is paused because Equall's GitHub App no longer covers it. Reconnect it from Add repository
in the Equall dashboard, or call connect_repo for it, then trigger_rescan again."* No scan
runs on a paused project, so never report one as pending.

Tell the user what it means and what to do: give the App access to the repository again,
by reinstalling it or adding the repository back to it from **Add repository** in the Equall
dashboard. `connect_repo` reactivates the project once the App covers the repository again.
Once they say it's done, call `connect_repo` once to reconnect it, then
`equall-trigger-rescan`. The project keeps its history.

## Other answers

- *"You have no workspace yet. Create one in the Equall dashboard first."* or *"This
  workspace doesn't have private-beta access yet. Request access in the Equall dashboard."*
  → relay it to the user and stop.
- *"Invalid repository "…". Use "owner/name"."* → fix the name to `owner/name` and retry
  once, at least a minute later.
- *"No workspace matching "…". Yours: …"* → ask the user which of the listed workspaces to
  use, then retry once with it, at least a minute later.
- Anything else → report it as returned and stop.

## When the call needs a different `github_id` or name

Two answers ask you to fix the call yourself, not the user:

- *"More than one repository named {owner/name} is covered. Pass github_id (gh api
  repos/{owner/name} --jq .id), then call connect_repo again."* → look up `github_id` with
  `gh api "repos/{owner/name}" --jq .id` (if `gh` isn't available, ask the user for it), then
  retry once with it, at least a minute later: the failed attempt counts toward the rate
  limit.
- *"Equall lists github_id {id} as {stored name}. Run gh api repos/{owner/name} --jq .id:
  if it returns {id}, the repository was renamed, so call connect_repo with repository
  "{stored name}" and github_id {id}; otherwise call connect_repo again with the id it
  returns."* → follow the answer as written: run the `gh` command, with the name in double
  quotes (`gh api "repos/{owner/name}" --jq .id`), and branch on its output
  (same id → `repository: "{stored name}"` with that `github_id`; another id → the same
  `repository` with the id `gh` returned). If `gh` isn't available, ask the user for the
  repository's current `github_id`. Retry once, at least a minute later. After a rename,
  Equall keeps the project under the name it returns in `repository`: use that value in
  every later call, not the name of the local `origin`.

## Read the result

It returns `{ connected, already_existed, repository, repository_id, default_branch,
issue_prefix, note }`. `connected: true` means the project now exists in Equall, but it has **no scan yet**.
`repository` is the name Equall stores for the project: pass that value to every later
`equall` call.
`default_branch` is `null` for a repository not scanned yet (the first scan reads it from
GitHub); until then, read the branch from git (see `equall-setup` Step 1).

## After connecting

For the whole flow (first scan, pull request check, site URL), hand off to
**`equall-setup`**, which runs these steps and asks before each write. One step at a time:

1. Run **`equall-trigger-rescan`** to start the first scan.
2. Then **`equall-list-issues`** to read the findings.
3. To track the live site too, set the repository's **site URL** with the `set_site_url`
   tool (or through `equall-setup` Step 4), or have the user set it in the Equall dashboard.
   The next scan then ingests the sitemap and builds the **site directory**
   (`equall-map-site`).

## Related

- `equall-setup`: the full flow from connected to monitored.
- `equall-onboard`: connect the MCP first if `connect_repo` is not available.
- `equall-trigger-rescan`, `equall-list-issues`: the natural next steps after connecting.
- `equall-get-conformance`: the per-criterion audit once a scan has run.
- `equall-map-site`: map and categorize the site once its site URL is set.
