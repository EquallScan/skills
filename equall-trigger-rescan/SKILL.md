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

Equall's servers scan the default branch's committed code with `equall-cli` and update issue
statuses (issues no longer found become `fixed`, or `removed` when their file was deleted;
issues that come back become `reopened`). Equall is the
source of truth for issue state; never guess it. The tool **only queues** the scan; it does
not return results. Read them afterwards with `equall-list-issues`.

## Prerequisite

The `equall` MCP connected (browser OAuth, see `equall-onboard`). A `401` means re-authorize
the server (see `equall-onboard`, Troubleshooting): not a token to paste.

## When to use

- After a fix reached the repository's **default branch** (merged or pushed there), to
  bring the findings up to date. It scans the default branch only: a fix on another branch
  shows as `fixed` only once it is on the default branch and rescanned. Before that, check
  the change with `equall-check-change`.
- To scan the latest commit of a connected repository's default branch.
- **Not** for uncommitted or local code: use `equall-check-change` (runs `equall-cli`
  locally, no account). This tool scans the committed **default branch** on Equall's servers.

## Call it

`trigger_rescan({ repository })`

- `repository`: `"owner/name"` or `"name"`. There are no other options: it always scans the
  repository's default branch.
- **Rate-limited**: at most **one rescan per repository per minute**. Do not call it in a
  loop; a `Rate limited` message means wait.
- `"No accessible repository"`: the repository is not connected yet. Connect it with
  `equall-add-project`, then retry.
- *"was connected before Equall's GitHub App"*: call `connect_repo` on it again (see
  `equall-add-project`), then retry.
- *"{owner/name} is paused because Equall's GitHub App no longer covers it…"*: the App was
  uninstalled or lost access to the repository, so no scan can run and none is queued; never
  report it as pending. Tell the user to give the App access to the repository again
  (reinstall it, or add the repository back to it from **Add repository** in the Equall
  dashboard). Once they have, call `connect_repo` for it, then retry once (see
  `equall-add-project`, Paused projects).
- If you connected the repository after a rename, pass the `repository` value `connect_repo`
  returned, not the local `origin` name.

## Read the result

It returns `{ enqueued, scan_job_id, repository, note }`. `enqueued: true` means the job is
**queued**, not that it has completed.

## Where scans run

Scans run on Equall's servers through Equall's GitHub App, which reads the committed code
directly; the agent passes no token. A repository connected before the App, or paused
because the App no longer covers it, needs `connect_repo` called on it again before it can
be rescanned.

## Follow up

After triggering, wait briefly, then call `equall-list-issues({ repository })` to read the
updated statuses. **Do not assume completion**: confirm by reading again.
