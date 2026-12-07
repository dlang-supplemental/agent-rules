# dlang-supplemental org overlay

Shared rules and Cursor skills live in **dev-centr/agent-rules**. This repo is the org overlay only - it does not vendor a snapshot.

When assembling context for this org's repos, resolve:

- `AGENT_RULES_PATH` = `$CODE_ROOT/github.com/dev-centr/agent-rules`
- Org overlay = this `AGENTS.md`

Shared changes: PR `dev-centr/agent-rules`. Org-only: commit here.

## Deprecation database

Org overlay for retired/deprecated CI labels: [`catalogs/deprecations/`](catalogs/deprecations/). Shared catalog + skill `deprecation-db` live in `dev-centr/agent-rules`. Consult both before writing or repairing workflows.

## D collector

Mark a function `@nogc` when every call it makes is `@nogc`. When the needed function has no `@nogc` implementation, call it on a thread that uses `tgc`. Skill `d-nogc-tgc` in `dev-centr/agent-rules`. Do not paste that skill here.

## Docs template

- `DOCS_TEMPLATE`: https://github.com/dev-centr/agent-rules/blob/main/templates/docs-default.md
- Clone path: `templates/docs-default.md` inside `dev-centr/agent-rules` (workspace-relative `dev-centr/agent-rules/templates/docs-default.md` when the hive root is the workspace).
- This org uses the suggested default. Replace the URL to choose a different template. Do not paste the template body here.
- When you apply this template, or when someone asks what this org's docs rules are, link the template file in chat (workspace-relative markdown link when the canonical clone is in the workspace; otherwise the URL above).
