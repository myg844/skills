# web-skills

Personal Claude Code skills for planning and shipping web projects. Distributed as a single-plugin marketplace.

- `/web-skills:web-plan` — Draft and iterate on local planning docs (analysis, implementation plan, tickets draft) in `reports/`; hands tickets to `web-ticket`.
- `/web-skills:web-ticket` — Create or update stories, bugs, tasks and epics (GitHub Issues by default, Jira optional) from per-type templates, with the companion-doc impact recorded on the ticket. Preview first, writes only after approval.
- `/web-skills:web-develop` — Implement a ticket end-to-end: read it and its epic/links, propose approaches, get a plan approved, edit, run typecheck/lint/unit tests, stop at uncommitted changes.
- `/web-skills:web-review` — Review a PR or a local branch: ticket alignment, open comments or pre-PR checklist, and a web-focused code review (authz, privacy, data model, i18n/RTL, a11y, performance, IaC).
- `/web-skills:web-release-notes` — Release notes between two refs: plain-language product notes in the product's UI language, or technical notes into `CHANGELOG.md` / a draft GitHub Release.

## Installation

```text
/plugin marketplace add myg844/web-skills
/plugin install web-skills@web-skills
```

SSH only:

```text
/plugin marketplace add git@github.com:myg844/web-skills.git
/plugin install web-skills@web-skills
```

## Updating

```text
/plugin marketplace update web-skills
/plugin update web-skills@web-skills
```

## Usage

Each skill works three ways: qualified (`/web-skills:web-ticket …`), short (`/web-ticket …`) when no other skill shares the name, or natural language ("file a bug for…", "review my branch"). Arguments and modes are documented in each `SKILL.md`.

## Per-project setup

The skills hold no project constants. Each repo you use them in gets a `## Skills config` section in its `CLAUDE.md` (tracker, repo, GitHub Project, areas, environments, UI language). On first run a skill derives a proposal and asks before appending it. Format: [`web-skills/skills/web-ticket/reference/project-config.md`](web-skills/skills/web-ticket/reference/project-config.md).

Add `reports/` to each consuming repo's `.gitignore` — plans, drafts and saved reviews land there.

## Prerequisites

| Skill | Needs |
|---|---|
| `web-plan` | Nothing for drafting; tracker access when seeding from an issue |
| `web-ticket` | `gh` authenticated with issue write access (or the Atlassian MCP when `tracker: jira`) |
| `web-develop` | `gh` (or Atlassian MCP) for reading the ticket; the repo's toolchain installed (Node, pnpm) for local checks |
| `web-review` | `gh` authenticated; tracker access for ticket alignment |
| `web-release-notes` | `gh` authenticated; tags in the local clone; write access only for draft releases |

Run `gh auth login` once per machine.

## Contributing

1. Edit a `SKILL.md` or template on a branch.
2. Bump `version` in `.claude-plugin/marketplace.json` **and** `web-skills/.claude-plugin/plugin.json`.
3. Merge; then `/plugin marketplace update web-skills && /plugin update web-skills@web-skills`.

## Origin

Adapted from the Amp Firmware team's `afw-skills` (plan, ticket, develop, review, release-notes), with the firmware-specific parts (simulator-only testing, ERRORS.md/fw-docs, BLE/protocol debugging, SUP on-call) replaced by web equivalents.
