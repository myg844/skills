# CLAUDE.md

Guidance for Claude Code when working in this repo.

## What this repo is

A single-plugin Claude Code marketplace (`web-skills`) with skills for web projects: `web-plan`, `web-ticket`, `web-develop`, `web-review`, `web-release-notes`. Install: `/plugin marketplace add myg844/web-skills` then `/plugin install web-skills@web-skills`.

## Layout

```
.claude-plugin/marketplace.json                   # marketplace; lists one plugin: ./web-skills
web-skills/.claude-plugin/plugin.json             # plugin manifest
web-skills/skills/<name>/SKILL.md                 # one directory per skill
web-skills/skills/web-ticket/templates/           # story / bug / task / epic templates (shared with web-plan)
web-skills/skills/web-ticket/reference/project-config.md   # shared config, tracker mapping, estimation, reports/ convention
```

Skills reference each other's files via `${CLAUDE_PLUGIN_ROOT}/skills/<name>/…` — never `~/.claude/...` or absolute paths.

## Single sources of truth

- **Project constants** live in each consuming repo's `CLAUDE.md` → `## Skills config`, never in this repo. The schema is `project-config.md`.
- **Templates** live only in `web-ticket/templates/`. `web-plan` reads them at runtime.
- **Companion-doc catalog** is web-ticket §8. `web-plan`, `web-develop`, `web-review` point at it.
- **Comment rules** are defined in `web-develop` and checked by `web-review`. Change both together.

## Versioning

Bump `version` in `marketplace.json` and `plugin.json` together on any user-visible change. Patch: wording/behavior change within an existing skill. Minor: new skill or template. Major: renamed/removed skill or template, incompatible workflow change.

## Keep README in sync

When a skill is added, removed, renamed, or its prerequisites change, update the README skill list and Prerequisites table in the same change.

## Skill conventions

- Frontmatter `name` matches the directory; `description` is trigger-oriented.
- Every skill that writes outside the conversation previews first and writes only after an explicit yes.
- Deliverable files go to `reports/` in the consuming repo (`reports/<topic>/` with companions). `CLAUDE.md`, `REVIEW.md`, `AGENTS.md` stay at that repo's root.
- `web-develop` stops at uncommitted edits; `web-review` never acts on GitHub; `web-release-notes` only creates **draft** releases.

## Never put in this repo

Secrets, tokens, per-user absolute paths, client data, or project-specific constants.
