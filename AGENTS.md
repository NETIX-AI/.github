# AGENTS.md

Guidance for coding agents and people working in this repository.

## What this is
Organization-wide defaults for NETIX-AI on GitHub: the pull request template, the issue forms and the
organization's profile page. GitHub uses the templates in every repository of the organization that
has none of its own, so a broken file here is broken everywhere at once.

## Before you change anything
Read `REVIEWER.md`: it holds the rules a reviewer applies here. Treat every `INV-n` as a
constraint.

## Commands
There are no runnable checks. Validate a change by reading it: open the form files and confirm the
YAML parses, each field `id` is used once in its file, and the preview on GitHub shows the form.

## Delivery workflow

- Read `REVIEWER.md` before changing anything: it holds the rules a reviewer applies here.
- Every pull request body has three sections: Summary (what changed and why), Evidence (output
  from running something, not reasoning) and Merge danger (can it be undone by reverting, and
  who is affected if it is wrong).
- This repository is public. Put no customer name, host name, internal repository name or
  internal reasoning in code, commits, issues or pull requests.
- Automated agents never merge, enable auto-merge, push to the default branch or create
  release tags.

## Traps
- `profile/README.md` is the organization's public page, not documentation for this repository.
- Templates fill the web form only. A pull request or issue created from the command line or the API
  skips them.
- A repository with its own pull request template or its own `ISSUE_TEMPLATE` folder does not use these.
- A label named in a form is applied only if the target repository already has that label.
