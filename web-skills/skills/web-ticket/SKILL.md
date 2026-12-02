---
name: web-ticket
argument-hint: "[summary | #123 | KEY-123 | update <issue> [instructions]]"
description: Create or update tickets (GitHub Issues by default, Jira when the repo's config says so) for a web project. Use when the user asks to file/create/open an issue, story, bug, task or epic; report a bug; capture work; or update an existing issue. Drafts from the repo + conversation using per-type templates, records the companion-doc impact (API contract, data model, config, i18n, docs, version bumps) in the ticket itself, shows a preview, and only writes after explicit approval.
---

# web-ticket

Creates and updates tickets for web work. **Always preview-then-confirm**: never call `gh issue create` / `gh issue edit` / a Jira write tool until the user has seen the rendered ticket and said yes.

Tracker, repo, areas, labels and estimate field come from the consuming repo's `## Skills config` — see `${CLAUDE_PLUGIN_ROOT}/skills/web-ticket/reference/project-config.md` (read it at start; it also defines the tracker field mapping and the estimation convention). Nothing project-specific is hardcoded here.

## Invocation patterns

| User typed | Mode |
|---|---|
| `/web-ticket` | **Create** — draft from conversation + repo context |
| `/web-ticket <free text>` | **Create** — text is the seed summary |
| `/web-ticket #123` / `KEY-123` | **Show** + offer view / update / cancel |
| `/web-ticket update #123 [instructions]` | **Update** — fetch, propose edits, confirm, apply |

## Workflow

### 1. Load config and mode

Read the repo's `CLAUDE.md` → `## Skills config` (or `AGENTS.md` if `CLAUDE.md` is absent; first-run handling is in project-config.md). Check the tracker tool is usable: `gh auth status` for GitHub; the Atlassian MCP for Jira. If not, say exactly what's missing and stop — don't fall back to writing the ticket somewhere else silently (offering a `reports/` draft is fine).

### 2. Gather context (create mode)

In parallel — don't ask what you can derive:

```bash
git rev-parse --show-toplevel
git branch --show-current
git log -n 20 --oneline
git diff --stat HEAD~5..HEAD 2>/dev/null
ls CLAUDE.md AGENTS.md README.md package.json pnpm-workspace.yaml turbo.json 2>/dev/null
gh label list --limit 100            # GitHub: existing area/priority labels
gh api graphql -f query='query{repository(owner:"<o>",name:"<r>"){issueTypes(first:25){nodes{name}}}}' --jq '.data.repository.issueTypes.nodes[].name'   # GitHub: native issue types (skip if `issue-types` is set)
gh api repos/{owner}/{repo}/milestones --jq '.[].title'   # GitHub: open milestones
```

If the conversation already contains the problem or task, that **is** the seed. Don't ask the user to re-explain.

### 3. Decide the type

| Signal | Type |
|---|---|
| "epic", "track this initiative", multi-story feature | **Epic** |
| Broken / regression / unexpected behavior / user-visible defect | **Bug** |
| Concrete deliverable: feature, screen, endpoint, refactor with shippable outcome | **Story** |
| No deliverable: research, spike, POC, "is X feasible", vendor evaluation | **Task** |

State the choice in the preview. If genuinely ambiguous, ask once with the two best candidates.

On GitHub the type is written as the native issue type from the config's `issue-types` (default Story → `Feature`; see *Issue types* in project-config.md), not as a `type:*` label. Labels only when the repo has no native issue types.

### 4. Pick the area

From the files / package the work touches (`apps/app` → app, `apps/admin` → admin, `services/api` → api, `infra/` → infra, `docs/` → docs), matched against the config's `areas`. Conversation scope beats cwd. If two areas are equally plausible, ask — or use both prefixes when the work genuinely spans them (`[api][admin]`).

### 5. Build the ticket and preview

**Summary** — short, prefixed by area: `[admin] Show overdue participants on the cohort dashboard`.

**Description** — fill the template from `templates/<type>.md`:

- `story.md` — what needs to be done / design / how is it tested / automation / documentation
- `bug.md` — what happened / Environment / investigation notes / how is it tested / automation / documentation
- `task.md` — goal / approach / deliverable
- `epic.md` — overview / scope (no child-ticket list: children are linked as sub-issues, and the tracker shows them)

**Section discipline** — only the template's sections. Never add `Background`, `Acceptance criteria`, `Notes`, `References`, `Context`. Content that doesn't fit belongs in `design` or nowhere.

**Placeholders** — leave `< … >` prompts intact for anything you don't know. For bugs, fill only Environment lines you actually know; keep the rest as the literal template lines. Never invent versions, URLs or browsers.

**`what needs to be done`** — requirements with RFC-2119 modals, one per bullet: "The dashboard **shall** list participants with no submission 3 days after a stage opens."

**`design`** — engineering-terse, contract-first:

- Every input/output explicit: name, type, units, range, who may call it.
- Models in the idiom of the stack: TypeScript `type`/`interface` or a zod schema for shapes; an endpoint table (method, path, auth, request, response, errors) for APIs; key/index layout table for NoSQL entities; a state table for UI states (loading / empty / error / success).
- Name the **authorization rule** for any new data access ("participant reads only own items; admin reads cohort").
- Call out user-facing copy that needs translation keys, and RTL/accessibility expectations when UI is involved.

**`how is it tested`** — manual / dev-validation steps: environment, role, data, steps.

**`automation`** — follow the repo's existing test layers (detect from `package.json` scripts and config files: Vitest/Jest for unit, the API's integration harness, Playwright/Cypress for e2e):

- **Unit** for pure logic (date gating, scoring, formatting).
- **Integration** for API handlers against a local or emulated data store, including the auth rule.
- **E2E** for a user-visible flow, only when the flow is new or the bug was in the glue.
- Extend existing suites; never introduce a new test framework in a ticket without the user asking for it.
- If something genuinely can't be automated (email deliverability, push on a real iOS device), say so and leave it uncovered.

**`documentation`** (story / bug) — run the §8 trigger catalog against the ticket's scope. One bullet per affected item naming the **file or area** and **what changes**: `API contract: openapi.yaml — add GET /cohorts/{id}/overdue`. Say `file TBD` rather than inventing a path. **Never blank, never the template prompt** — write exactly `None.` when nothing applies. Task/Epic have no documentation section.

**Cross-references** — link another issue **only** when it defines a contract this one implements or consumes. No "see also".

**No plan-doc leakage** — never copy a plan doc's open questions, decision log or rejected alternatives into a ticket.

**Style** — bullets, not paragraphs (mandatory). Diagram when it beats words: tables and ASCII render everywhere; ` ```mermaid ` renders natively in GitHub issues, but in Jira only if the user confirms their site renders it. No TL;DR, no restating the summary.

**Other fields** — one combined question for whatever isn't obvious: milestone/release, parent epic (suggest one if the branch or recent commits reference it), priority (default Medium silently unless it's a regression/blocker or trivial), estimate (propose a number per the estimation convention; omit only if the user declines). Bugs: the build version is required — ask if unknown.

**Preview** — fenced block, exactly what will be filed:

```
Tracker:      GitHub — <owner>/<repo>
Type:         Story            → issue type Feature
Summary:      [admin] Show overdue participants on the cohort dashboard
Area:         admin            → label area:admin
Priority:     Medium
Milestone:    v0.3.0
Parent epic:  #12
Estimate:     2d               → Project field "Estimate"
Assignee:     (unassigned)
New labels:   (none)           ← created on approval if listed

— Description —
# what needs to be done
…
```

Then ask: **"Create this ticket? (yes / edit <field> / cancel)"**. Anything other than an explicit yes is not approval.

### 6. Update mode

1. Fetch: `gh issue view <n> --json number,title,body,issueType,labels,milestone,assignees,state,url` (Jira: `getJiraIssue`, markdown, `*all`).
2. Show the current ticket (trim huge bodies).
3. Draft the change as **before / after** per field; for the body prefer replacing one section over a rewrite.
4. If the scope changed, re-run §8 and update `# documentation` in the same edit — a stale `None.` is worse than no section.
5. Ask `yes / edit / cancel`, then apply only the changed fields.

### 7. Push and report

- **GitHub create:** write the body to a temp file, then `gh issue create --repo <repo> --title … --body-file <f> --type <issue type> --label <area/priority labels> [--milestone …]`. Then, if applicable: attach to the parent epic as a sub-issue (never list the child in the epic's body), and `gh project item-add` + set the estimate field. If the parent epic isn't typed `Epic` yet, set it (`gh issue edit <epic> --type Epic`) — include that in the preview.
- **GitHub update:** `gh issue edit <n> [--title] [--body-file] [--type] [--add-label/--remove-label] [--milestone]`.
- **Jira:** `createJiraIssue` / `editJiraIssue` with `contentFormat: "markdown"`, custom fields under `additional_fields` / `fields`.

Report one line: key + URL. Don't repeat the description. Then the §8 reminders, if any.

### 8. Companion-doc triggers — the canonical catalog

Used twice: at draft time to fill `# documentation`, and after pushing as one-line reminders. The two must agree. **Don't edit these files from this skill.**

| Item | Trigger |
|---|---|
| **API contract** (OpenAPI spec, shared request/response types, API client) | new/changed endpoint, field, status code, error shape, auth requirement; anything a client must change for |
| **Data model** (entities, key/index design, migrations, backfills) | new entity or attribute, changed key or index, new access pattern, data that must be backfilled or migrated |
| **Config & secrets** (`.env.example`, parameter store, CI secrets, IaC variables) | new env var, parameter, feature flag, third-party key |
| **Infrastructure** (IaC modules, IAM, schedules, queues, CDN, DNS) | new resource, permission, scheduled job, domain or CORS change |
| **i18n** (translation files) | new or changed user-facing string, email/push copy, date/number formats |
| **Analytics / tracking plan** | new, renamed or removed product event or property |
| **Privacy / data inventory** | new personal-data field, new processor (vendor), changed retention, data leaving the region |
| **User / admin docs, README, ADRs** | changed setup steps, new admin workflow, an architectural decision worth recording |
| **Agent instructions** (`CLAUDE.md`, `AGENTS.md`, `.agents/rules/*.md`) | new top-level app/package/area, changed build/test command, or new area-specific invariant/gotcha — update the area's `CLAUDE.md` and add/update its `.agents/rules/<area>.md` glob wrapper when the repo uses them (per project-config.md) |
| **CHANGELOG** | any user-visible change, if the repo keeps one |

Version bumps — name which one likely moves, never bump it yourself:

- **Package / app version** — user-visible release.
- **API version** — breaking API change (removed field, changed semantics) when old clients may still be live (cached PWA, open tabs).
- **Service worker / PWA cache version** — changed precached assets or caching strategy.
- **Schema / data version** — stored-data shape change readers must handle.

Reminder format: `<item> may need updating: <one-line reason>` / `Version bump likely: <which> — <reason>`. If none apply, say nothing after pushing, but still write `None.` in the ticket.

## Things to never do

- Never write to the tracker without explicit approval in this turn.
- Never set an assignee unless asked.
- Never invent versions, milestones, parent epics, URLs or environment details.
- Never paste long logs into the body — tell the user to attach files after creation (neither `gh` nor the Atlassian MCP uploads attachments to issues).
- Never add sections the template doesn't define, and never file a story/bug with an empty or placeholder `# documentation`.
- Never create labels, milestones, issue types or project fields that weren't in the approved preview.
- Never add a `type:*` label on a repo that has native issue types.
- Never edit companion docs from this skill — record and remind only.
- Never write a deliverable to the repo root; if the user wants the draft on disk it goes to `reports/`.

## Failure handling

- `gh` not authenticated → tell the user to run `gh auth login`; offer to save the draft to `reports/<slug>_ticket.md`.
- Unknown milestone / parent → drop the field, warn, proceed only after the user re-approves.
- Sub-issue API not available on the repo → say so and leave the child unlinked; never add it to the epic's body instead.
- Permission or validation error → show it verbatim; don't retry silently.
