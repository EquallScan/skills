# Changelog

All notable changes to Equall Skills are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Versions up to and including [0.3.0] shipped under the package's former name,
**Equall-Agent**; [0.4.0] is the rename and rebuild as **Equall Skills**. Versions before
0.8.0 were not published on this mirror; their headings are not linked.

## [0.9.0] - 2026-12-03

### Changed

- `equall-add-project`, `equall-setup`: connecting a repository goes through Equall's GitHub
  App, private repositories included; no `github_id` lookup is needed. When the App doesn't
  cover the repository yet, the skills relay the step to the user and retry once it's done.
- `equall-trigger-rescan`, `equall-setup`: the "authorize via dashboard" step is gone. A
  repository connected before the App is connected again first.
- `equall-setup`, `equall-add-project`: a repository not scanned yet comes back without a
  default branch; the skills read it from git before branching.
- `equall-trigger-rescan`: no `branch` option any more. A rescan always scans the
  repository's default branch, so a fix shows as `fixed` once it is on the default branch
  and rescanned. `equall-check-change`, `equall-list-issues` and `equall-get-conformance`
  say so, and point to `equall-check-change` for a change still on another branch.
- `equall-add-project`, `equall-setup`: when more than one covered repository has the same
  name, the skills look up its `github_id` and retry. When Equall knows the repository under
  an earlier name, they check the id with `gh` and, for a renamed repository, keep using the
  name Equall returns in every later call.
- `equall-add-project`, `equall-setup`: only repositories owned by a personal GitHub account
  can be connected; organization repositories are not supported yet. For an organization's
  repository the skills say so and stop, instead of sending the user to install the App.
- `equall-trigger-rescan`, `equall-add-project`, `equall-setup`: a project paused because
  Equall's GitHub App no longer covers it (the App was uninstalled or the repository removed
  from it) is recognized. The skills tell the user to give the App access again, reconnect
  the repository, then rescan, and never report that scan as pending.
- `equall-setup`: asks which workspace to use when the account belongs to more than one.
  Counts open issues without the advisory ones, as `total` does.
- `equall-list-issues`: documents the `review` filter, the `removed` status and the
  failures-then-advisory ordering.
- `equall-check-change`: runs `equall-cli@^0.4.0` (was `^0.3.7`); the flags and JSON fields
  it reads are unchanged. The README's CI command uses the same range.

## [0.8.0] - 2026-11-11

### Added

- `equall-setup`: takes a repository from nothing to monitored, asking before each step:
  connect, first scan, pull request check (workflow, `EQUALL_PROJECT_KEY` variable, first
  pull request, confirmed with `get_ci_status`) and site URL. Ignores the files the skills
  install left before the branch check. Never echoes the project key, never fixes findings,
  reports only what Equall confirms.
- `equall-check-change`: checks a change before it's pushed. Runs `equall-cli scan --diff`
  against the branch's merge target, on the working tree when there are uncommitted changes
  (`--working-tree`, `equall-cli` 0.3.7) and on the commits otherwise, fixes the
  deterministic findings it introduced, asks about the rest, and reports three groups:
  fixed, needs human review, not verifiable statically. Never blocks, never commits without
  the user's yes, never calls the change "accessible"; no MCP required.

### Changed

- `equall-onboard` covers Claude Code, Cursor, Codex, GitHub Copilot in VS Code, Windsurf,
  Gemini CLI, OpenCode, the Cline CLI and any other remote MCP client, each with its own setup and
  sign-in step. The other skills point to it for a `401` instead of a Claude Code command.
- `equall-add-project` points to `set_site_url` and hands the rest of the setup to
  `equall-setup`; `equall-get-site-directory` and `equall-map-site` also offer
  `set_site_url`.
- `equall-onboard`, `equall-list-issues`, `equall-get-conformance`, `equall-map-site`,
  `equall-trigger-rescan`: references to the removed fixing skills replaced by the read,
  rescan and verify path.
- Every skill's frontmatter now carries `license`, `metadata` and, where a skill has
  requirements, `compatibility`; the wording is plainer throughout.
- README: install first, links to the dashboard and the documentation, the two layers, and
  the spec-workflow gate.

### Removed

- `equall-fix-issues`, `equall-a11y-write`, `wcag-fix-react`, `wcag-fix-astro` and
  `wcag-fix-generic`. Equall detects and judges; fixing stays with the user and their agent.

## [0.7.0] - 2026-07-24

### Added

- **The site directory surface**: four tool wrappers for the pages tools the MCP shipped
  on 2026-07-23:
  - `equall-get-site-directory`: read the whole site as one compact tree
    (`get_site_directory`): path-prefix locales with a canonical locale and mirrors,
    navigation-level nodes with counts and sample URLs, and each node's live category
    state traced to its writer (`system` / `user` / `agent`).
  - `equall-categorize-pages`: set page categories on directory nodes in bulk
    (`categorize_pages`, ≤ 50 per call): factual axis only (`home` … `archive`), a
    rationale on every write, last-write-wins with the overwrite trail (`replaced`)
    reported to the user; never `other` (human-only), never the legal scope (SPF Économie e-commerce guidelines, §5.6)
    (no MCP write path).
  - `equall-list-pages`: the flat page registry (`list_pages`): filter by source,
    category (incl. `uncategorized`), or read-only legal scope.
  - `equall-add-page`: register pages the code routes and sitemap can't see
    (`add_page`): idempotent, optional category traced as agent-written.
- `equall-map-site`: the behavioral loop over those wrappers: read the tree, propose
  categories from evidence at node level (canonical node covers subtree + mirrors),
  write in batches with rationales, surface every overwrite, complete the registry by
  hand (the whole flow for sites with no sitemap), and report the uncategorized tail,
  never "fully mapped".

### Changed

- `equall-add-project`: documents the step that unlocks the site surface: the repo's
  site URL is set in the **dashboard** (no MCP path); the next scan ingests the sitemap
  and builds the directory.
- `equall-onboard`: the skill lists now include the pages wrappers and `equall-map-site`.

### Fixed

- Leftover **fingerprint** wording from before 0.6.0 removed everywhere
  (`equall-onboard`, `equall-add-project`, `equall-trigger-rescan`,
  `equall-a11y-write`): the agent-facing correlation id is the issue `tag`; no
  fingerprint is exposed by the MCP.

## [0.6.0] - 2026-07-13

### Added

- `equall-get-conformance`: read a repository's per-criterion WCAG conformance audit via the
  new `get_conformance` MCP tool: `get_conformance({ repository, status_filter? })`.
  Surfaces the four support buckets (`supports` / `does_not_support` / `not_verifiable` /
  `needs_human`), the `not_verifiable` guidance, and advisory `needs_human_review` flags:
  the audit view agents read before touching the backlog. Read-only, scoped to the user's workspaces.

### Changed

- `equall-fix-issues`: the loop now **starts with `get_conformance`**: read the audit,
  prioritize the criteria the scan marks `does_not_support`, then pull findings per criterion
  with `list_issues({ repository, criterion })`. Verification is now **by tag** (confirm each
  targeted `tag` shows `status: fixed` after a rescan), not by fingerprint.
- `equall-list-issues`: documents the enriched `list_issues`: new `criterion` /
  `severity` / `tag` / `limit` filters (composable, severity-ordered), and the new per-issue
  fields `snippet`, `github_permalink` (commit-pinned), `fix_hint`, `help_url`. The `tag`
  replaces `fingerprint` as the agent-facing correlation id (no fingerprint is exposed).

## [0.5.0] - 2026-07-04

### Added

- **Behavior layer**: skills that own what the agent _does_:
  - `equall-fix-issues`: work the backlog end to end: triage by severity, fix file by file
    via the `wcag-fix-*` pattern skills, commit, rescan, verify each fingerprint flipped to
    `fixed`. Reports honestly: never declares a repo "clean" or "done".
  - `equall-a11y-write`: apply accessibility patterns during normal feature work (components,
    pages, forms), so new UI ships without new findings; checks back with Equall's tracked issues after
    committing when the repo is connected.
- **Knowledge layer**: per-stack WCAG remediation pattern skills, routed by the behavioral
  skills per file touched, never invoked by the user:
  - `wcag-fix-react`: patterns for the rules emitted on React/JSX (eslint-jsx-a11y + axe-core).
  - `wcag-fix-astro`: same for Astro, including what static extraction sees and doesn't.
  - `wcag-fix-generic`: fallback for plain HTML, Vue, Svelte, and other stacks.

### Changed

- README restructured around the three layers (behavior / tools / knowledge): the four MCP
  wrappers (`equall-onboard`, `equall-add-project`, `equall-list-issues`,
  `equall-trigger-rescan`) are now the tools layer under the behavioral skills.

## [0.4.0] - 2026-06-30

### Changed

- **Package renamed and rebuilt as Equall Skills**: clean flat layout, one
  directory per skill, MIT license.
- `equall-setup` renamed **`equall-onboard`**; same browser-OAuth flow, no pasted token.
- `equall-add-project` / `equall-trigger-rescan`: removed stale caveats
  ("scan from the dashboard first"): with the per-workspace GitHub token, agent-triggered
  scans now complete on their own.

## [0.3.0] - 2026-06-28

### Added

- `equall-add-project`: connect a GitHub repo as an Equall project via the new `connect_repo`
  MCP tool: `connect_repo({ repository, github_id?, default_branch?, workspace? })`,
  idempotent, scoped to the user's workspaces, tokenless `github_id` resolution for public repos. Connect-only:
  scan with `equall-trigger-rescan` afterwards.

### Changed

- `equall-list-issues` / `equall-trigger-rescan`: "No accessible repository" now points at
  `equall-add-project` (the repo may not be connected yet).

## [0.2.0] - 2026-06-27

### Added

- `equall-setup`: connect the Equall MCP via **browser OAuth 2.1**: the agent runs
  `claude mcp add --scope user`, then the user runs `claude mcp login equall` (Claude Code
  v2.1.186+) which opens the sign-in browser directly, with no pasted token;
  token auto-refreshes.

### Changed

- README "Connect the MCP" now documents the OAuth flow (URL-only config) instead of a pasted
  `Authorization: Bearer` header (kept as a legacy fallback).
- `equall-list-issues` / `equall-trigger-rescan` prerequisites: a `401` now means
  re-authorize, not paste a token.

## [0.1.0] - 2026-06-25

### Added

- Initial skills package for the Equall remote MCP, one skill per MCP action:
  - `equall-list-issues`: read a repository's tracked accessibility issues via `list_issues`.
  - `equall-trigger-rescan`: enqueue a server-side re-scan via `trigger_rescan`.
- README documenting how to connect the MCP in an agent and the package layout.

[0.9.0]: https://github.com/EquallScan/skills/releases/tag/v0.9.0
[0.8.0]: https://github.com/EquallScan/skills/releases/tag/v0.8.0
