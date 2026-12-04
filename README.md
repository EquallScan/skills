# Equall Skills

Agent skills that let a coding agent check its changes for accessibility (WCAG) findings and
work with Equall, for any agent the `skills` CLI supports.

## Install

This repository is the public release mirror of Equall Skills: the source is maintained
privately, and each release lands here as a single commit.

With Node 22 or later (the `skills` CLI needs Node 22; the skills themselves and
`equall-cli` run on Node 20+), install every skill into the current project:

```sh
npx -y skills add EquallScan/skills -y
```

This works with Claude Code, Cursor, Codex, GitHub Copilot and the other agents the `skills`
CLI supports. The skills land in `.agents/skills/<name>/`, which Cursor, Codex and GitHub
Copilot read directly; agents that read their own folder get a link to them
(`.claude/skills/` for Claude Code), and `skills-lock.json` at the project root records where
each skill came from and its content hash. To get a later release, run
`npx -y skills update`.

Then connect the MCP (ask your agent to "connect Equall", which runs `equall-onboard`) and
ask, for example, **"what's blocking conformance on john/storefront?"**
`equall-check-change` works without the MCP. The tool skills point to `equall-onboard` by
name, so install the whole set rather than one skill.

Account and dashboard: https://www.equallscan.com/dashboard. Documentation:
https://www.equallscan.com/docs. Questions and bugs: open an issue on this repository; pull
requests are not merged here (see [CONTRIBUTING.md](CONTRIBUTING.md)).

The skills report honestly throughout: the agent never calls a repository or a change
"clean", "accessible" or "compliant". Equall detects and judges; fixing stays with you and
your agent.

## Two layers

- **Behavior**: what the agent *does*, end to end. Three skills that chain the tools below
  (or, for `equall-check-change`, run the engine on your machine).
- **Tools**: how the agent talks to Equall. Nine skills: one connects the `equall` MCP, the
  other eight each call one MCP tool.

## Skills

Behavior:

- `equall-check-change`: check a change before it's pushed. Runs the Equall engine
  (`equall-cli`) on the branch's changes against its merge target (the files on disk when
  there are uncommitted edits, the commits otherwise) and reports only what the change
  introduced. Your agent fixes the findings that have one correct shape, asks you about the
  rest, and reports three groups: fixed, needs human review, not verifiable statically.
  Never blocks, and never commits without your yes. Needs no MCP connection and no account.
- `equall-setup`: take a repository from nothing to monitored, asking before each step:
  connect it, run the first scan and report it, install the pull request check (workflow,
  project key variable, first pull request), and optionally set the site URL. Never echoes
  the project key and never touches the findings; reports each step as done, pending,
  skipped or not verified.
- `equall-map-site`: map and categorize the site: read the directory tree, categorize
  nodes in bulk with a rationale on each write (overwrites reported), add the pages the
  registry can't see, and report the uncategorized tail.

Tools:

- `equall-onboard`: connect the `equall` MCP to your agent (Claude Code, Cursor, Codex,
  GitHub Copilot in VS Code, Windsurf, Gemini CLI, OpenCode, the Cline CLI or another remote
  MCP client) through browser OAuth, with no token to paste.
- `equall-add-project`: connect a GitHub repository as an Equall project (`connect_repo`)
  through Equall's GitHub App. Only repositories owned by a personal GitHub account can be
  connected today; organization repositories are not supported yet.
- `equall-get-conformance`: read the per-criterion WCAG conformance audit
  (`get_conformance`): which criteria the scan supports, which it does not, and which need
  human testing. Read-only.
- `equall-list-issues`: read a repository's tracked issues (`list_issues`): severity, POUR,
  WCAG criteria, status, tag, snippet, permalink, guidance link; filter by status,
  criterion or severity.
- `equall-trigger-rescan`: queue a server-side rescan to refresh issue statuses
  (`trigger_rescan`).
- `equall-get-site-directory`: read the site as one compact tree (`get_site_directory`):
  locales and mirrors, sections, page groups with counts and samples, each node's category
  and who set it.
- `equall-categorize-pages`: set page categories on directory nodes in bulk
  (`categorize_pages`): factual categories only, a rationale on every write,
  last-write-wins traced and reported. Never `other`, and never the legal scope (SPF
  Économie e-commerce guidelines, §5.6), which stays a human decision.
- `equall-list-pages`: the flat page registry (`list_pages`): filter by source, category
  (including `uncategorized`) or legal scope (read-only).
- `equall-add-page`: register a page the code routes and sitemap can't see (`add_page`):
  idempotent, optional category traced as agent-written.

## Use as a validation gate in your spec workflow

`equall-check-change` fits the step where an agent validates its own work before handing it
over. Add one line to that step, in whatever spec workflow you use: "run
`equall-check-change` and report its three groups".

With OpenSpec, for example, in the change's `tasks.md`:

```md
## Validate
- [ ] Run `equall-check-change` against the target branch
- [ ] Resolve or record every introduced finding before `/opsx:archive`
```

Scope: with uncommitted changes, the check compares the target branch with the files on
disk (`--working-tree`; the JSON carries `"working_tree": true`); with a clean tree, it
compares the branch's commits. For a hard gate in a pull request CI job, run the engine
directly: `npx equall-cli@^0.4.0 scan . --diff --fail-on serious` (with no value, `--diff`
reads the pull request's target branch on GitHub Actions, GitLab CI and Azure Pipelines).

## Layout

One folder per skill, each with a `SKILL.md`: YAML frontmatter (`name`, `description`,
`license`, `metadata`, and `compatibility` where a skill has requirements), then the body.
The format follows the Agent Skills specification (https://agentskills.io/specification).

## Related

The tool skills, `equall-setup` and `equall-map-site` talk to the hosted Equall MCP, which
scans the repository's default branch server-side and needs an Equall account. `equall-check-change`
runs the open-source engine [`equall-cli`](https://www.npmjs.com/package/equall-cli)
through `npx` on your machine instead.

## Security

To report a vulnerability, follow this repository's [security policy](SECURITY.md); do not
open a public issue.
