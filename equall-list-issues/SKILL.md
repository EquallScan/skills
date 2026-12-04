---
name: equall-list-issues
description: 'List a repository''s tracked accessibility (a11y, WCAG) issues through the `equall` MCP. Use when the user asks what accessibility issues a connected repository has, wants to review or prioritize findings, or wants to check an issue''s status (open, fixed, ignored, reopened): "what a11y issues does owner/repo have", "list accessibility problems", "show open WCAG findings for my repo", "is that issue still open".'
license: MIT
metadata:
  author: Equall
---

# equall-list-issues: Read a repository's tracked issues

Equall tracks WCAG findings per connected repository, and this skill reads them with the
**`list_issues`** tool of the **`equall`** MCP.

The findings come from the server-side scan by `equall-cli`: `axe-core` rules run on a
rendered DOM (JSDOM, not a live browser) and `eslint-jsx-a11y` static rules. Equall is the
source of truth for each issue's state; never guess it. **Read-only**: this skill never
changes anything.

For the audit view (*which WCAG criteria* pass, fail or need a person, rather than a flat
list of findings), read `equall-get-conformance` first, then come here filtered by a failing
criterion.

## Prerequisite

The `equall` MCP must be connected (browser OAuth, see `equall-onboard`). If there are no
`equall` tools, run `equall-onboard` first. A `401` means re-authorize the server (see
`equall-onboard`, Troubleshooting): **not** a token to paste.

## When to use

- The user wants to see, review or prioritize a repository's accessibility issues.
- Before remediation (get the list first), or to check an issue's `status`. Fixing stays
  with the user and their agent.
- **Not** for new or uncommitted code: this reflects the last *server-side* scan of the
  repository's default branch. To refresh it after a change reached that branch, run
  `equall-trigger-rescan` first; for a change still on another branch, use
  `equall-check-change`.

## Call it

`list_issues({ repository, status?, review?, criterion?, severity?, tag?, limit? })`

- `repository`: `"owner/name"` (exact) or just `"name"` (suffix match within the user's
  workspaces).
- `status` *(optional)*: `open`, `reopened`, `ignored`, `fixed`, `removed` or `all`.
  Default: `open` and `reopened` (the actionable set). `removed` means the issue disappeared
  without a fix: its file was deleted, or the engine stopped reporting it.
- `review` *(optional)*: review-only findings (static analysis could not confirm them):
  `exclude` (default), `include` or `only`. A `tag` lookup includes them unless set.
- `criterion` *(optional)*: one WCAG success criterion, e.g. `"1.1.1"` (the finding-level
  drill-down from `get_conformance`).
- `severity` *(optional)*: `critical`, `serious`, `moderate` or `minor`.
- `tag` *(optional)*: look up a single issue by its tag, e.g. `"EQS-42"`.
- `limit` *(optional)*: the maximum number of issues to return (default 50, max 200).
  Filters compose. Failures come first, ordered by severity, then advisory issues (beyond
  the AA target, e.g. an AAA criterion), ordered by severity; the `ordering` field says
  which order applies.

Access is scoped to the user's workspaces. A repository returns *"No accessible repository"*
when it is **not connected yet** (connect it with `equall-add-project`) or is outside the
user's workspaces. That is expected (the repository name is not a key), **not** an error to
retry.

## Read the result

The response carries `total` (failing issues matching the filters), `advisory_count`
(advisory issues, never inside `total`), `needs_review_count` (the repository's open
review-only issues), `returned`, `truncated` and, when truncated, a `note`. Each issue
carries:

- `tag`: a stable, readable identity (e.g. `EQS-42`). Cite it in commits and messages, and
  use it to track the **same** issue across rescans.
- `equall_severity`: `critical`, then `serious`, `moderate`, `minor`.
- `pour`: Perceivable, Operable, Understandable or Robust.
- `wcag_criteria` and `wcag_level`: the WCAG success criteria (may be empty for some rules).
- `scanner`: `axe-core` or `eslint-jsx-a11y` (static, carries a `line_number`).
- `file_path` (plus `line_number` for eslint findings), `status`, `message`.
- `advisory`: `true` for an issue beyond the AA target; it is not a failure and is not in
  `total`. `review_only` marks a finding that needs a human check before any code change.
- `snippet`: the offending markup. `github_permalink`: a link to the exact file and line,
  pinned to the scan commit. `fix_hint` and `help_url`: a suggested fix and a guidance link.

To **act** on the list, read `get_conformance` first so the blocking criteria come first,
group findings by `file_path`, and track each one by `tag` until a rescan of the default
branch shows it `fixed`.

**Never declare a repository "clean" from an empty list alone.** Coverage is static analysis
plus the rendered-DOM rules, not exhaustive, and rendered color contrast is not checked.
Report honestly what was and was not checked.

## After fixing

Equall scans the default branch only: a fix shows as `fixed` once it is on the default
branch and rescanned. Before that, check the change with `equall-check-change`. Once the fix
is on the default branch, run `equall-trigger-rescan`, then
`list_issues({ repository, status: "all" })` again and confirm each targeted `tag` shows
`status: fixed` (or `removed`, if its file was deleted).
