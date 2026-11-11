---
name: equall-trigger-rescan
description: 'Queue a server-side rescan of a connected repository through the `equall` MCP, to refresh its accessibility issue statuses after a fix or a commit. Use when the user wants to rescan, re-check or update the findings of a connected repository: "rescan owner/repo", "re-check accessibility after my fix", "trigger a new Equall scan", "update the issue statuses".'
license: MIT
metadata:
  author: Equall
---

# equall-trigger-rescan: Refresh a repository's findings

Equall tracks WCAG findings per connected repository, and this skill queues the server-side
scan that updates them, with the **`trigger_rescan`** tool of the **`equall`** MCP.

Equall's servers scan the committed code with `equall-cli` and update issue statuses (issues
no longer found become `fixed`, issues that come back become `reopened`). Equall is the
source of truth for issue state; never guess it. The tool **only queues** the scan; it does
not return results. Read them afterwards with `equall-list-issues`.

## Prerequisite

The `equall` MCP connected (browser OAuth, see `equall-onboard`). A `401` means re-authorize
the server (see `equall-onboard`, Troubleshooting): not a token to paste.

## When to use

- After the user and their agent fixed issues and committed, to bring the findings up to
  date.
- To scan the latest commit of a connected repository's default branch.
- **Not** for uncommitted or local code: use `equall-check-change` (runs `equall-cli`
  locally, no account). This tool scans the **committed** branch on Equall's servers.

## Call it

`trigger_rescan({ repository, branch? })`

- `repository`: `"owner/name"` or `"name"`.
- `branch` *(optional)*: defaults to the repository's default branch.
- **Rate-limited**: at most **one rescan per repository per minute**. Do not call it in a
  loop; a `Rate limited` message means wait.
- `"No accessible repository"`: the repository is not connected yet. Connect it with
  `equall-add-project`, then retry.

## Read the result

It returns `{ enqueued, scan_job_id, repository, note }`. `enqueued: true` means the job is
**queued**, not that it has completed.

## Completion needs the workspace authorized once

A rescan runs on Equall's servers with the **workspace's** GitHub authorization; the agent
passes **no** token, by design. That authorization is granted **once**, when the user signs
in to the Equall dashboard (or authorizes the `equall` MCP through OAuth). A job that cannot
find it fails fast with an *"authorize via dashboard"* message: have the user sign in once,
then trigger the rescan again.

## Follow up

After triggering, wait briefly, then call `equall-list-issues({ repository })` to read the
updated statuses. **Do not assume completion**: confirm by reading again.
