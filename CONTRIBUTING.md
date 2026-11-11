# Contributing

## What this repository is

`EquallScan/skills` is the public release mirror of Equall Skills; the source is
maintained privately. Every version lands here as one commit, `chore(release): vX.Y.Z`, with
a matching annotated tag: `main` holds one commit per release and nothing else.

## Reporting a problem or requesting a skill

Open an issue with one of the templates:

- **Bug report**: a skill behaves wrongly, a step is unclear, the install fails.
- **Skill request**: a workflow you want an `equall-*` skill for.

Security problems go through private vulnerability reporting, not issues: see
[SECURITY.md](SECURITY.md).

## Pull requests

Pull requests from contributors are not merged here: releases are built from the private
source, so the next release would overwrite the change. Suggestions and patches are welcome as
issues: paste the diff or describe the change, and the maintainer carries it to the source,
with credit in the CHANGELOG.

The only pull requests merged here are release pull requests opened by the maintainer from a
`release/vX.Y.Z` branch.

## How a release works

1. The maintainer opens a pull request `chore(release): vX.Y.Z` from a `release/vX.Y.Z`
   branch. Its body is the version's CHANGELOG section.
2. The `validate` workflow checks every `equall-*/SKILL.md` against the
   [Agent Skills specification](https://agentskills.io/specification), checks the published
   text for private context, checks the relative Markdown links and runs a dry install with
   the `skills` CLI.
3. The maintainer squash-merges; the tag `vX.Y.Z` is created on the merged commit.

Install a pinned version with `npx -y skills add EquallScan/skills@vX.Y.Z -y`.

## Validating a skill locally

```sh
node --version   # 22 or later
npx -y skills@1 add . --list
```

This lists every skill the `skills` CLI can read from the checkout. The full set of checks is
in `.github/workflows/validate.yml`.
