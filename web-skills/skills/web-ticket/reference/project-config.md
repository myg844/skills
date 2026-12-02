# Project config — shared by every web-* skill

The web-* skills carry **no per-project constants**. Each consuming repo declares its tracker and conventions in a `## Skills config` section of its own `CLAUDE.md` (or `AGENTS.md` when `CLAUDE.md` is absent; `CLAUDE.md` wins if both exist). Every skill reads that section at start; nothing here is hardcoded.

## Shape

```markdown
## Skills config
- tracker: github                 # github | jira
- repo: <owner>/<name>            # default: the `origin` remote of the current checkout
- project: <owner>/<number>       # optional GitHub Project (v2) for status / estimate / iteration
- estimate-field: Estimate        # optional Project number field for estimates (days)
- areas: app, admin, api, infra, docs   # summary prefixes and `area:*` labels
- issue-types: story=Feature, bug=Bug, task=Task, epic=Epic   # GitHub native issue type for each skill type
- environments: staging, production
- companions: <owner>/<repo>, …   # optional sibling repos for cross-repo checks
- ui-language: he                 # language of user-facing copy (release notes, UI strings)
- jira: cloudId=<id>, projectKey=<KEY>, webUrlBase=https://<site>.atlassian.net/browse/   # only when tracker: jira
```

All keys are optional. Defaults:

| Key | Default when absent |
|---|---|
| `tracker` | `github` |
| `repo` | `git remote get-url origin` → `owner/name` |
| `project` / `estimate-field` | none — estimate goes to an `est:<N>d` label |
| `areas` | derived from the monorepo's top-level `apps/*` / `packages/*` dirs |
| `issue-types` | GitHub: if the repo has native issue types (see *Issue types* below), map each skill type to the type of the same name, and **story → `Feature`** when there is no `Story` type. No native types → `type:*` labels |
| `environments` | `staging, production` |
| `ui-language` | language of the repo's existing UI strings; ask if mixed |

## First run in a repo without the section

Derive what you can (remote, monorepo dirs, existing labels via `gh label list`, native issue types), show the derived block, and ask **once**: *"No `## Skills config` in CLAUDE.md. Use this and append it? (yes / edit / just this once)"*. Append only on yes. Never put tokens or secrets in it.

## Dual-tool instructions (Claude Code + Antigravity)

Repos used with both Claude Code and Antigravity (`agy`) can share one instruction set without duplicating prose:

- **Root:** Keep `CLAUDE.md` as the source of truth (including `## Skills config`), and add a 1-line root `AGENTS.md` containing `@[CLAUDE.md](CLAUDE.md)` so Antigravity inlines it while Claude Code reads `CLAUDE.md`.
- **Per-area instructions (monorepos):** Keep local conventions and gotchas in `<area>/CLAUDE.md` (auto-loaded lazily by Claude Code per directory), and pair each with a flat `.agents/rules/<area>.md` glob wrapper for Antigravity:
  ```markdown
  ---
  trigger: glob
  globs: "<area>/**"
  description: "<one-line scope>"
  ---
  @[<Area> rules](../../<area>/CLAUDE.md)
  ```
- **Antigravity rules:** `@[label](path)` resolves relative to `.agents/rules/` (hence `../../`); `.agents/rules/` is scanned flat (no nested subdirectories); quote YAML glob values starting with `*`. Keep area files concise (local gotchas/commands only; never duplicate root `CLAUDE.md`/`REVIEW.md`, and never include ticket numbers).

## Tracker mapping

The skills speak one vocabulary — **issue, type, area, priority, milestone, parent, estimate** — mapped per tracker:

| Concept | GitHub Issues (`gh`) | Jira (Atlassian MCP) |
|---|---|---|
| Issue key | `#123` (or `owner/repo#123` cross-repo) | `KEY-123` |
| Type | native issue type per `issue-types` (`--type <name>`; default Story → Feature, Bug, Task, Epic), **no type label**. Only when the repo has no native issue types: label `type:story` / `type:bug` / `type:task` / `type:epic` | `issueTypeName` Story / Bug / Task / Epic |
| Area | label `area:<area>` + summary prefix `[<area>]` | summary prefix `[<area>]`, label `<area>` |
| Priority | label `priority:high` / `priority:low` (Medium = no label) | `priority` field |
| Release | milestone `vX.Y.Z` | `fixVersions` |
| Parent (epic) | sub-issue of the epic issue (`gh api repos/<o>/<r>/issues/<epic>/sub_issues -F sub_issue_id=<id>`); never a list of children in the epic's body | `parent: { key }` |
| Estimate | Project number field `estimate-field`; else label `est:<N>d` | story-point field the project uses (ask once, then add it to the config line) |
| Description | markdown body (`--body-file`) | `contentFormat: "markdown"` |

Create a missing label only after the user approves it in the same preview (`gh label create`).

## Issue types (GitHub)

The skills' type vocabulary stays **Story / Bug / Task / Epic**; on GitHub each maps to a native issue type, never to both a type and a `type:*` label.

- Discover: `gh api graphql -f query='query{repository(owner:"<o>",name:"<r>"){issueTypes(first:25){nodes{name}}}}' --jq '.data.repository.issueTypes.nodes[].name'` (empty or an error → the repo has no native types; use labels).
- Set: `gh issue create --type <name>` / `gh issue edit <n> --type <name>`; read: `gh issue view <n> --json issueType`.
- An issue that has sub-issues is an **Epic**; its children are Feature / Bug / Task.
- A mapped type missing from the repo → say so and drop the field; never fall back to a label silently or create the type.

## Estimation convention

Every estimate: **full days, ceiling** (0.3d → 1, 1.2d → 2). Scope: development + dev validation + the automated tests for the change + any CI/config work the tests need. Excluded: QA passes and release coordination. Assumes Claude Code–assisted development. Propose numbers from scope; if a ticket is too vague, use `??` and flag it — never invent.

## Deliverable files

Anything a skill saves into the consuming repo goes to `reports/` at the repo root (create it if missing; it should be gitignored). A deliverable with companions (images, CSVs, a regeneration script) gets its own `reports/<topic>/`. Instruction files — `CLAUDE.md`, `REVIEW.md`, `AGENTS.md` — stay at the root.
