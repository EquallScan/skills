---
name: equall-get-conformance
description: 'Read a repository''s per-criterion WCAG conformance summary (the audit view) through the `equall` MCP: which success criteria the automated scan supports, which it does not, and which still need human and assistive-technology testing. Read-only. Use when the user asks "how accessible is owner/repo", "which WCAG criteria fail", "what''s blocking conformance", "give me the audit", or before working through a backlog, so the blocking criteria come first.'
license: MIT
metadata:
  author: Equall
---

# equall-get-conformance: Read the audit, not just the list

Equall keeps the **conformance summary** of the last scan for each connected repository, and
this skill reads it with the **`get_conformance`** tool of the **`equall`** MCP.

It is the same per-criterion audit a person sees in the dashboard's conformance view.
**Read-only**: it never changes anything and never rescans.

Start here before `equall-list-issues`: the audit tells you *which* criteria matter and in
what order, instead of a flat list of findings.

## Prerequisite

The `equall` MCP connected (browser OAuth, see `equall-onboard`) and the repository connected
as a project (see `equall-add-project`). A `401` means re-authorize the server (see
`equall-onboard`, Troubleshooting).

## When to use

- The user wants to know how a repository stands against WCAG, or what blocks conformance.
- As the **first step** of a remediation session: read the audit, pick the blocking
  criteria, then drill into findings with `list_issues({ repository, criterion })`. Fixing
  stays with the user and their agent.
- **Not** for uncommitted code: this reflects the last *server-side* scan of the
  repository's default branch. To refresh it, run `equall-trigger-rescan` first.

## Call it

`get_conformance({ repository, status_filter? })`

- `repository`: `"owner/name"` (exact) or just `"name"` (suffix match within the user's
  workspaces).
- `status_filter` *(optional)*: narrow the returned criteria to one bucket, `supports`,
  `does_not_support`, `not_verifiable`, `needs_human` or `all`. Default `all`.

Access is scoped to the user's workspaces. *"No accessible repository"* means the repository
is not connected yet (`equall-add-project`) or is outside the user's workspaces: expected, not
an error to retry. If it returns *"No conformance data yet"*, run `equall-trigger-rescan` and
read again once the scan completes.

## Read the result

- `standard` (e.g. "WCAG 2.2"), `score_model` and `health_score`: the scored snapshot.
  `scan_date` and `commit`: where this audit comes from.
- `summary`: counts per bucket, plus `machine_evaluated`, `total` and `pct_machine_evaluated`.
- `criteria[]`, per success criterion: `criterion`, `level`, `name`, `verdict`, `bucket`,
  `reason`, `evidence`. **`does_not_support` criteria lead**: those are the blockers.
- `not_verifiable_guidance`, for `not_verifiable` criteria: the scan cannot decide these from
  source; they need checking on the built, rendered output (keyboard, screen reader). The
  absence of a finding is **not** a pass.
- `needs_human_review`: **advisory** low-confidence signals the scan could not decide, each
  with a file, a value and a reason. These are **not failures** and do not count against the
  score. Surface them for a person to review, never as violations.

### The four buckets

- `supports`: the automated scan found no violation of this criterion.
- `does_not_support`: a real violation. **These come first.**
- `not_verifiable`: the scan cannot decide from source; verify on the built output.
- `needs_human`: out of automated scope; needs manual and assistive-technology testing.

## Hand off

- To verify fixes to the blockers: Equall scans the default branch only, so a fix shows up
  here once it is on the default branch and rescanned (`equall-trigger-rescan`, then read
  this audit again). Before that, check the change with `equall-check-change`.
- For the concrete findings behind one failing criterion:
  `list_issues({ repository, criterion })` (see `equall-list-issues`).

## Honest framing

Automated verdicts only, **never a full or final accessibility statement**. `supports` means
"no automated violation found", not "accessible". Rendered color contrast is not checked;
focus order, keyboard traps and screen-reader behavior need a person. Report the buckets and
their limits; never declare a repository "clean", "done" or "accessible".
