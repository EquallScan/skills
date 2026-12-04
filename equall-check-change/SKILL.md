---
name: equall-check-change
description: 'Check a finished change for the accessibility findings it introduces, before pushing or opening a pull request. Runs the Equall engine on the branch''s commits and uncommitted edits against its merge target, fixes deterministic findings, asks about the rest, and reports what static analysis could not verify. Use when an agent finishes or validates a change: "check my change", "validate before merge", "accessibility check on this branch", "is this PR ready", a spec validation step.'
license: MIT
compatibility: 'Requires git and Node 20+ with access to the npm registry (npx equall-cli). The GitHub CLI is optional.'
metadata:
  author: Equall
---

# equall-check-change: Check a change before it leaves your machine

Equall's engine can compare a branch with its merge target and report only what the change
**introduced**, separate from the debt that was already there. This skill runs that check,
fixes what it can, and reports honestly: it never blocks and never declares the change
"accessible".

**Scope: a change is everything since the branch forked from its base.** With a clean
working tree, that is the commits on the branch. With uncommitted changes, the check runs in
working-tree mode: it compares the base with the files on disk, so it covers the commits and
the uncommitted edits together. Staged and unstaged edits are read as they are on disk,
untracked files count as added (files `.gitignore` excludes are skipped) and deleted files are
ignored.

## Step 0: Does this apply?

1. Is the directory a git repository, and is `git` available? Run
   `git rev-parse --show-toplevel`. If it fails, say "This check compares commits, and this
   directory isn't a git repository" and stop. Don't fall back to a full scan.
2. Pick the mode with `git status --porcelain`:
   - **It prints something** → **working-tree mode**. Don't ask the user to commit first.
     The check reads the files on disk; if the user later commits only part of them
     (`git add -p`), what was checked is not exactly what is committed. Say so in the report.
   - **It prints nothing** → **commit-range mode**: the commits since the base.

Whether the change touches markup is checked at the end of Step 1, once the base is known.

Run every command from the repository root.

## Step 1: Choose the base

The base is the branch this change will merge into. Pick it in this order, and stop at the
first that applies. If `git remote` prints nothing, skip straight to rung 4: with no remote
there is no pull request or upstream to look up.

1. **The pull request target, when known**: the user or the spec named it, or an existing
   PR says so (e.g. `gh pr view --json baseRefName`, if the GitHub CLI is installed and
   authenticated).
2. **The branch's upstream, when it is a different branch**:
   `git rev-parse --abbrev-ref --symbolic-full-name @{upstream}`. A branch created with
   `git switch -c feat origin/main` tracks `origin/main`: that is a merge target. If the
   upstream is the same branch on the remote (`origin/feat` for `feat`), it is **not** a
   merge target: comparing with it only shows the unpushed commits. Skip it.
3. **Only when no upstream is set** (or it was skipped above), the remote's default
   branch: `git symbolic-ref --short refs/remotes/origin/HEAD` (e.g. `origin/main`). If that
   fails, `git ls-remote --symref origin HEAD` prints `ref: refs/heads/<name>`; use
   `origin/<name>`.
4. **Only when no remote is set** (`git remote` prints nothing), the local default branch,
   if one exists: `main`, then `master` (`git rev-parse --verify --quiet <name>`). A local
   branch may be stale; say so in the report.

If none of these resolves, ask the user which branch the change targets. Never guess
silently: always say which base you used and why ("Base: `origin/main`, the remote's
default branch"; "Base: `main` (local; no remote is set)").

When a remote exists, prefer the remote ref (`origin/main`) over a local branch of the
same name, which may be stale.

**Then check the change touches markup.** List the changed files: in commit-range mode,
`git diff --name-only "<base>"...HEAD`; in working-tree mode,
`git diff --name-only "$(git merge-base "<base>" HEAD)"` plus the untracked files from
`git ls-files --others --exclude-standard`. The engine scans `.html`, `.htm`, `.jsx`, `.tsx`,
`.vue`, `.svelte`, `.astro`. If none of the changed files has one of those extensions, say
"No markup in this change, nothing to check" and stop.

## Step 2: Run the check

Working-tree mode:

```sh
npx equall-cli@^0.4.0 scan . --diff "<base>" --working-tree --json
```

Commit-range mode:

```sh
npx equall-cli@^0.4.0 scan . --diff "<base>" --json
```

`<base>` comes from git output or the user: keep it in double quotes. Keep the command of
your mode exactly in this shape and reuse it unchanged on every re-run, except the mode switch in Step 4. No
`--fail-on`: that flag turns the check into a CI gate, and this skill never blocks. Exit
code 0 with JSON on stdout is a completed check; a non-zero exit is a failed run (bad ref,
shallow clone with no common ancestor): report the error message and stop.

If `npx` cannot download `equall-cli` (no network in the sandbox, a blocked registry, Node
older than 20), do not improvise another scanner: say exactly that, give the user the
command to run themselves, and stop. If the project already depends on `equall-cli`
(`node_modules/.bin/equall`), use that binary with the same flags.

## Step 3: Read the result

The JSON compares `merge_base` (where the branch forked) with `head` (your last commit). In
working-tree mode the JSON carries `"working_tree": true`: `head` is still the commit the
tree is on, but the files were read from disk.
Each finding carries `file_path`, `line`, `column`, `scanner_rule_id`, `wcag_criteria`,
`wcag_level`, `severity`, `message`, `html_snippet`, `help_url` and `suggestion`.

| Field | What it holds | What you do |
|---|---|---|
| `new_issues` | Violations this change introduced | Fix them (Step 4) |
| `new_review_only` | Introduced findings static analysis can't confirm; each has a `review_reason` | Show them to the user with the reason. Never "fix" them blindly |
| `new_advisory` | Introduced findings outside the WCAG target (best practice, or above the level) | Mention them; don't fix by default |
| `legacy_issues` | Findings in the changed files that already existed at the base | List them as pre-existing; don't touch them in this change |
| `not_testable` | Changed files the engine can't analyze (stylesheets, plain `.ts`/`.js`, …) | Feed the closing line |
| `excluded` | Changed files skipped like a full scan skips them (tests, stories, builds) | Feed the closing line |
| `unchecked` | Changed files a scanner failed on (`scanner`, `reason`, e.g. `parse_error`): their findings are unknown | Feed the closing line; a `parse_error` usually means the file doesn't compile |
| `summary` | Counts: `files_changed`, `files_scanned`, `new_count`, `new_review_only_count`, `new_advisory_count`, `legacy_count`, `not_testable_count`, `excluded_count`, `unchecked_count` | Quote the counts in the report |

A file that appears in `unchecked` may show **zero** findings: that means "not analyzed",
never "nothing wrong".

## Step 4: Fix, then re-run

Fix from the finding itself: its `message`, `suggestion` and `help_url`, and what you know
of the framework. For each finding in `new_issues`:

- **The fix is deterministic** (there is one correct shape: a missing
  `<label>` association, a `<div onClick>` that should be a `<button>`, an invalid ARIA
  attribute) → fix it.
- **The fix needs content or intent you don't have** (the text of an `alt`, the name of an
  icon button, whether an image is decorative) → propose a fix and ask. Never invent a
  label to make a finding disappear. The user's answer wins: if the finding's guidance argues
  against it (a redundant word like "image" in an `alt`, say), say so once and suggest the
  alternative, then apply what the user chooses. Never override the user silently.

**Issues the scan missed.** The scan doesn't catch everything. If, while fixing, you notice
an issue in the changed code that the scan did not report (an icon-only button with no
accessible name, say), report it as "noticed, not reported by the scan". Fix it only when
the fix is deterministic and the user agrees.

Then, in commit-range mode, ask before committing ("Commit the fixes as a new commit on this
branch?"). On yes, commit and run the same command again. On no, leave them uncommitted and
re-run in working-tree mode (the same command plus `--working-tree`), and say in the report
that the re-run read the files on disk. In working-tree mode, leave them uncommitted with the
rest of the change and run the same command again. Stop after the re-run; report what's left
rather than looping.

## Step 5: Report

Lead with the base, the mode ("working tree" or "commits") and the counts, then three groups. When the base is a local branch,
say so: "Base: `main` (local; no remote is set), which may be stale."

1. **Fixed**: each finding fixed in this pass, with its file and the fix applied
   ("`src/Card.tsx:5` button named with `aria-label`"). An issue you noticed and fixed
   with the user's agreement goes here too, tagged "(noticed, not reported by the scan)".
2. **Needs human review**: `new_issues` you proposed but didn't apply, every
   `new_review_only` finding with its `review_reason`, the `new_advisory` findings, and
   anything you noticed that the scan did not report and that wasn't fixed ("noticed, not
   reported by the scan").
3. **Not verifiable statically**, always: keyboard traps and full keyboard flows, focus
   management, rendered color contrast, and missing accessible names the analysis can't
   see (e.g. icon-only buttons). Then the files from `not_testable` and `unchecked` (and
   `excluded` if the user asks), by name when there are few, by count when there are many.

Then, on one line: the pre-existing findings in the touched files (`legacy_count`), left
as they were.

Close with a sentence that names the limit, for example: "No new findings remain in what
the scan could analyze; keyboard flows, focus management and rendered color contrast still need a
manual check, and static analysis does not see every missing accessible name." The closing
line describes what the scan analyzed. Never use it, or any other line, to call the change
accessible or clean.

## If the Equall MCP is connected

This skill doesn't need it. If the `equall` MCP tools are present and the repository is
connected, say that Equall scans the default branch only: the fixed findings show as
`fixed` in Equall once the change is on the default branch and rescanned
(`equall-trigger-rescan`, then `equall-list-issues`). Until then, this check is the one
that covers the change. If the tools aren't present, say nothing about it.

## Hard rules

- Never call the change "accessible", "compliant" or "clean". Report what the scan found
  and what it couldn't see.
- The closing line always lists what static analysis could not verify.
- Never commit, amend or push without the user's explicit yes in this run.
- Never block: no `--fail-on`, no refusing to push, no repeated warnings. Report once.
- Never fix `legacy_issues` as part of this change unless the user asks.
- Never "fix" a review-only finding without the user's confirmation.
- In commit-range mode, never claim uncommitted work was checked: that mode reads commits
  only.
