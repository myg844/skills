# Project config — shared by every web-* skill

The web-* skills carry **no per-project constants**. Each consuming repo declares its tracker and conventions in a `## Skills config` section of its own `CLAUDE.md`. Every skill reads that section at start; nothing here is hardcoded.

## Shape

```markdown
## Skills config
- tracker: github                 # github | jira
- repo: <owner>/<name>            # default: the `origin` remote of the current checkout
- project: <owner>/<number>       # optional GitHub Project (v2) for status / estimate / iteration
- estimate-field: Estimate        # optional Project number field for estimates (days)
- areas: app, admin, api, infra, docs   # summary prefixes and `area:*` labels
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
| `environments` | `staging, production` |
| `ui-language` | language of the repo's existing UI strings; ask if mixed |

## First run in a repo without the section

Derive what you can (remote, monorepo dirs, existing labels via `gh label list`), show the derived block, and ask **once**: *"No `## Skills config` in CLAUDE.md. Use this and append it? (yes / edit / just this once)"*. Append only on yes. Never put tokens or secrets in it.

## Tracker mapping

The skills speak one vocabulary — **issue, type, area, priority, milestone, parent, estimate** — mapped per tracker:

| Concept | GitHub Issues (`gh`) | Jira (Atlassian MCP) |
|---|---|---|
| Issue key | `#123` (or `owner/repo#123` cross-repo) | `KEY-123` |
| Type | label `type:story` / `type:bug` / `type:task` / `type:epic` (or the org's native issue type if `gh issue create --type` is supported) | `issueTypeName` Story / Bug / Task / Epic |
| Area | label `area:<area>` + summary prefix `[<area>]` | summary prefix `[<area>]`, label `<area>` |
| Priority | label `priority:high` / `priority:low` (Medium = no label) | `priority` field |
| Release | milestone `vX.Y.Z` | `fixVersions` |
| Parent (epic) | sub-issue of the epic issue (`gh api repos/<o>/<r>/issues/<epic>/sub_issues -F sub_issue_id=<id>`); fallback: add `- [ ] #<child>` to the epic's *child tickets* list | `parent: { key }` |
| Estimate | Project number field `estimate-field`; else label `est:<N>d` | story-point field the project uses (ask once, then add it to the config line) |
| Description | markdown body (`--body-file`) | `contentFormat: "markdown"` |

Create a missing label only after the user approves it in the same preview (`gh label create`).

## Estimation convention

Every estimate: **full days, ceiling** (0.3d → 1, 1.2d → 2). Scope: development + dev validation + the automated tests for the change + any CI/config work the tests need. Excluded: QA passes and release coordination. Assumes Claude Code–assisted development. Propose numbers from scope; if a ticket is too vague, use `??` and flag it — never invent.

## Deliverable files

Anything a skill saves into the consuming repo goes to `reports/` at the repo root (create it if missing; it should be gitignored). A deliverable with companions (images, CSVs, a regeneration script) gets its own `reports/<topic>/`. Instruction files — `CLAUDE.md`, `REVIEW.md`, `AGENTS.md` — stay at the root.
