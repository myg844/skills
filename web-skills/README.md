# web-skills

Claude Code and Antigravity (`agy`) skills for planning and shipping web projects. Part of the [`myg844-skills`](../README.md) marketplace.

```text
/plugin install web-skills@myg844-skills
```

## Skills

- `/web-skills:web-plan` — Draft and iterate on local planning docs (analysis, implementation plan, tickets draft) in `reports/`; hands tickets to `web-ticket`.
- `/web-skills:web-ticket` — Create or update stories, bugs, tasks and epics (GitHub Issues by default, Jira optional) from per-type templates, with the companion-doc impact recorded on the ticket. Preview first, writes only after approval.
- `/web-skills:web-develop` — Implement a ticket end-to-end: read it and its epic/links, propose approaches, get a plan approved, edit, run typecheck/lint/unit tests, get a review from a fresh-context `web-review` subagent and apply the fixes it recommends (asks only about approach and plan), then ask whether to commit, push and open the PR, review again, or run the slower checks.
- `/web-skills:web-review` — Review a PR or a local branch (committed and uncommitted changes): ticket alignment, open comments or pre-PR checklist, and a web-focused code review (authz, privacy, data model, i18n/RTL, a11y, performance, IaC).
- `/web-skills:web-release-notes` — Release notes between two refs: plain-language product notes in the product's UI language, or technical notes into `CHANGELOG.md` / a draft GitHub Release.

Each skill works qualified (`/web-skills:web-ticket …`), short (`/web-ticket …`) when no other skill shares the name, or from natural language ("file a bug for…", "review my branch"). Arguments and modes are in each `SKILL.md`.

## Per-project setup

The skills hold no project constants. Each repo you use them in gets a `## Skills config` section in its `CLAUDE.md` (tracker, repo, GitHub Project, areas, environments, UI language). On first run a skill derives a proposal and asks before appending it. Format: [`skills/web-ticket/reference/project-config.md`](skills/web-ticket/reference/project-config.md).

For repos used with both Claude Code and Antigravity (`agy`), [`project-config.md`](skills/web-ticket/reference/project-config.md) also documents the dual-tool layout (root `AGENTS.md` bridge + per-area `CLAUDE.md` files paired with `.agents/rules/*.md` glob triggers).

Add `reports/` to each consuming repo's `.gitignore` — plans, drafts and saved reviews land there.

## Prerequisites

| Skill | Needs |
|---|---|
| `web-plan` | Nothing for drafting; tracker access when seeding from an issue |
| `web-ticket` | `gh` authenticated with issue write access (or the Atlassian MCP when `tracker: jira`) |
| `web-develop` | `gh` (or Atlassian MCP) for reading the ticket; the repo's toolchain (Node, pnpm) for local checks |
| `web-review` | `gh` authenticated; tracker access for ticket alignment |
| `web-release-notes` | `gh` authenticated; tags in the local clone; write access only for draft releases |

## Origin

Adapted from the Amp Firmware team's `afw-skills` (plan, ticket, develop, review, release-notes), with the firmware-specific parts (simulator-only testing, ERRORS.md/fw-docs, BLE/protocol debugging, SUP on-call) replaced by web equivalents.
