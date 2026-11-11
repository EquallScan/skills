# Security policy

## Scope

This repository publishes Equall Skills: Markdown files (`equall-*/SKILL.md`) that
an AI coding agent reads as instructions. In scope:

- the content of the skills: an instruction that would make an agent leak data, call an
  unexpected endpoint, run a dangerous command or misreport a result;
- the install path: `npx -y skills add EquallScan/skills -y` and what it places in a project
  (the files in this repository, nothing else);
- the validation workflow in `.github/workflows/`.

Out of scope here: the Equall service, the `equall` MCP server and the `equall-cli` engine.
A report about them sent here is still welcome and is forwarded, so send it if you are
unsure.

## How to report

Use GitHub's private vulnerability reporting for this repository:
https://github.com/EquallScan/skills/security/advisories/new

Do not open a public issue for a security problem. Include the skill or file, the agent you
used, what you expected and what happened; a minimal transcript helps.

## What to expect

- Acknowledgement within 5 working days.
- A fix or a documented decision within 30 days for a confirmed problem, shipped as a new
  release (`vX.Y.Z`) with a CHANGELOG entry. Published versions are never rewritten.
- Credit in the CHANGELOG if you want it.

There is no bounty program.
