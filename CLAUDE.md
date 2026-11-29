# CLAUDE.md

Guidance for Claude Code when working in this repo.

## What this repo is

A Claude Code plugin **marketplace** (`myg844-skills`, repo `myg844/skills`) holding several plugins. Add with `/plugin marketplace add myg844/skills`; install a plugin with `/plugin install <plugin>@myg844-skills`.

## Layout

```
.claude-plugin/marketplace.json        # marketplace; one entry per plugin
<plugin>/.claude-plugin/plugin.json    # plugin manifest
<plugin>/README.md                     # plugin-facing docs: skills, setup, prerequisites
<plugin>/skills/<skill>/SKILL.md       # one directory per skill (+ templates/, reference/, scripts/)
```

Current plugins: `web-skills`.

Skills reference files inside their own plugin via `${CLAUDE_PLUGIN_ROOT}/skills/<name>/…` — never `~/.claude/...`, absolute paths, or another plugin's directory (plugins install independently).

## Versioning

Each plugin is versioned on its own: bump `version` in that plugin's `plugin.json` **and** its entry in `marketplace.json` together. Patch: wording/behavior change within an existing skill. Minor: new skill or template. Major: renamed/removed skill or template, incompatible workflow change.

## Keep READMEs in sync

- Adding, removing or renaming a plugin → update `marketplace.json` and the plugin table in the root `README.md`.
- Adding, removing or renaming a skill, or changing its prerequisites → update that plugin's `README.md`.

## web-skills — single sources of truth

- **Project constants** live in each consuming repo's `CLAUDE.md` → `## Skills config`, never here. Schema: `web-skills/skills/web-ticket/reference/project-config.md`.
- **Templates** live only in `web-ticket/templates/`; `web-plan` reads them at runtime.
- **Companion-doc catalog** is web-ticket §8; `web-plan`, `web-develop`, `web-review` point at it.
- **Comment rules** are defined in `web-develop` and checked by `web-review` — change both together.

## Skill conventions

- Frontmatter `name` matches the directory; `description` is trigger-oriented.
- Anything that writes outside the conversation previews first and writes only after an explicit yes.
- Deliverables go to `reports/` in the consuming repo (`reports/<topic>/` with companions); `CLAUDE.md`, `REVIEW.md`, `AGENTS.md` stay at that repo's root.

## Never put in this repo

Secrets, tokens, per-user absolute paths, client data, or project-specific constants.
