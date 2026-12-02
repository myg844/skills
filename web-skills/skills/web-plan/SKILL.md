---
name: web-plan
argument-hint: "[analyze|implement|tickets|push|continue] [topic or file.md]"
description: Draft and iterate on local planning markdown docs for web projects — analyses (options, risks, recommended path), implementation plans (architecture, phases, epics/stories, estimates) and tickets drafts shaped for web-ticket. Use when the user wants to plan something larger than one ticket, break requirements into epics and stories, compare technical options, or turn a finished plan into issues. Always file-first in reports/, iteration-friendly across sessions; never pushes to the tracker itself — hands off to web-ticket.
---

# web-plan

Produces the planning docs you'd otherwise write by hand: analyses, implementation plans, and tickets drafts. **File-first and iterative**: it writes or edits a local md in the current repo and stops. The user reviews, leaves inline comments, maybe shares it, and re-invokes to refine. Pushing tickets always goes through `/web-ticket`, which has its own approval gate.

Shared conventions (config, tracker mapping, estimation, `reports/`) live in `${CLAUDE_PLUGIN_ROOT}/skills/web-ticket/reference/project-config.md`. Read it; don't restate it.

## Invocation patterns

| User typed | Mode |
|---|---|
| `/web-plan` | **Triage** — ask which stage and what seed |
| `/web-plan analyze <topic>` | **Analysis** — options / constraints / risks → recommended path |
| `/web-plan implement <topic>` | **Implementation plan** — design + phases + epics/stories |
| `/web-plan tickets <plan.md or topic>` | **Tickets draft** — plan → ticket-shaped sections |
| `/web-plan push <tickets.md> [1,3-5]` | **Handoff** — `/web-ticket` per section |
| `/web-plan continue <file.md>` | **Iterate** — address inline comments / open questions |

A topic is a short slug (`cohort_dashboard`, `auth`, `reminders`) and becomes the filename stem. (Named `web-plan` because bare `/plan` is Claude Code's plan-mode toggle.)

## File location and naming

- `reports/<topic>_<stage>.md` at the repo root — `_analysis`, `_plan`, `_tickets`. Create `reports/` if missing.
- A doc with companions (diagrams, exported images, CSVs, a script that regenerates them) gets its own `reports/<topic>/`, and the md names its companions.
- Match an existing naming convention if the user already has one.
- If the file exists, default to **continue mode** and confirm before touching it.

## Seeds

A seed can be: a requirements/PRD doc (local path, a URL, a project doc, a PDF), an issue key, a prior-stage doc, the conversation, or free text. Read the whole seed. For a long requirements doc, list its requirement IDs/sections first so every one lands somewhere — a requirement with no home in the plan is a gap to flag, not something to drop.

## Reuse from web-ticket

- **Templates** — the tickets draft reads `${CLAUDE_PLUGIN_ROOT}/skills/web-ticket/templates/{story,task,bug,epic}.md` at runtime and uses their headings verbatim. Never copy them here.
- **Type and area rules** — web-ticket §3 and §4.
- **Companion-doc impact** — implementation plans carry a `## Docs Update Summary` built from web-ticket §8. In a tickets draft, that roll-up is **distributed into each ticket's `### documentation`** (`None.` when nothing applies). Every summary item must land on at least one ticket; one with no home means a missing ticket — flag it.
- **Test layers** — web-ticket §5 *automation*: unit for logic, integration for API + auth rules, e2e for user flows, extending the repo's existing frameworks.
- **Estimates** — the estimation convention in project-config.md. `??` when too vague, flagged in *Risks / open questions*.

## Writing style

- **Diagram when it's clearer than text.** Architecture, request flows, sequence diagrams, state machines (stage gating, auth), data shapes, phase timelines. ` ```mermaid ` renders on GitHub and most viewers; tables and ASCII anywhere.
- **Bullets over paragraphs.** Mandatory in every per-ticket `### design`.
- **Fewer words.** No TL;DR, don't restate the analysis inside the plan.

## Stage shapes

Copy the shape; don't invent new section schemes.

### Analysis (`<topic>_analysis.md`)

```markdown
# <Topic> — <Analysis title>

## Context / Background
< problem, who asked, what exists today >

## Constraints
< budget, timeline, compliance / privacy, hosting region, team capacity, browser/device support >

## Options considered
### Option A — <name>
< description, pros, cons, cost (build + run), risk, lock-in >
### Option B — <name>
…

## Comparison
< table of options × constraints >

## Selected path: <option> — <one-line reasoning>
< rationale, rejected alternatives, what would change the decision >

## Risks and open questions
< unresolved items, what to validate first, fallback >
```

For a review-style analysis (auditing existing scope or a requirements doc rather than choosing a path), use *Requirements coverage / Gaps* and *Estimation by milestone* instead of *Options considered / Comparison*.

### Implementation plan (`<topic>_plan.md`)

```markdown
# <Topic> — Implementation Plan

## Context
< short; link the analysis or requirements doc >

## Goal
< one paragraph: what success looks like >

## Design
< enough to review without context. Sub-sections as needed:
  Architecture (diagram) · Data model / access patterns · API surface ·
  Auth & roles · UI screens & states · Jobs / notifications · i18n / RTL / a11y ·
  Observability · Security & privacy >

## Rollout / Phases
< Phase 1 / 2 / … — what each delivers and why phased that way; feature flags; environments >

## Delivery Plan
### EPIC 1 — <name>
#### Story 1.1 — <name>
< short description + key design points; full content comes in the tickets draft >
### EPIC 2 — …

## Estimation Summary
< per epic, per milestone, grand total (days) >

## Docs Update Summary
< API contract, data model, config, infra, i18n, analytics, privacy, docs, version bumps — web-ticket §8 >

## Verification
< how the rollout is proven end-to-end: test layers, staging checks, launch checklist >
```

### Tickets draft (`<topic>_tickets.md`) — the bridge to `/web-ticket`

```markdown
# <Topic> — Tickets Draft (Epic <key or TBD>)

## Reference
< link to the plan doc >

## Header table
| # | Title | Type | Area | Milestone | Parent epic | Est. |
|---|---|---|---|---|---|---|
| 1 | … | Story | api | v0.1.0 | #12 | 2 |

## Ticket 1 — <title>
### what needs to be done
### design
### how is it tested
### automation
### documentation
```

Per-ticket headings **must match** the web-ticket templates verbatim (read them from disk). Epics in the draft use the epic template. Bugs keep the template's literal Environment lines for anything not supplied.

**Ticket-section content rules** (same as web-ticket §5): template sections only; requirements as *shall / should / may*; design contract-first in TypeScript/zod/endpoint tables with the auth rule named; automation per the test layers; documentation = this ticket's slice of the summary or `None.`; cross-reference only for contracts; **strip plan-internal material** (open questions, decisions, rejected options stay in the plan).

## Workflow

1. **Mode.** Bare `/web-plan` → ask stage + seed. Existing file → continue mode, confirm.
2. **Context**, in parallel:
   ```bash
   git rev-parse --show-toplevel; git branch --show-current; git log -n 20 --oneline
   ls CLAUDE.md AGENTS.md README.md package.json pnpm-workspace.yaml turbo.json docs/ 2>/dev/null; ls .agents/rules/ reports/ 2>/dev/null
   ```
   Read `CLAUDE.md` (or `AGENTS.md` if absent, incl. `## Skills config`), any area `CLAUDE.md` relevant to the topic, and the prior-stage doc if one exists. An issue-key seed → fetch read-only via the web-ticket show flow.
3. **Draft.** Under ~300 lines: one pass. Longer: skeleton first (headings + 1–2 lines each), confirm the shape, then fill. Leave `< … >` where the user hasn't given content — **never invent** details, numbers, versions or vendors. Always surface the Docs Update Summary and security/privacy points, even unasked.
4. **Report** in under 10 lines: path, headings written, placeholders left to fill, requirements with no home.
5. **Iterate** with surgical edits; re-read the file every time (the user edits between turns). "I left comments" → address `<!-- … -->`, `TODO:`, `??` and unfilled `< … >` in order.
6. **Push** (only on `/web-plan push`): parse the header table → per `## Ticket N` build the seed (title, the template sections, table fields) → hand to `/web-ticket` create, **one at a time**, each with its own preview/approval → write the returned key next to the ticket title → skip tickets already carrying a key. Create epics first so children can reference them.

## Things to never do

- Never write to the tracker from this skill — always `/web-ticket`.
- Never overwrite an existing plan doc without confirmation.
- Never invent versions, estimates, epics, vendors or design details — `< … >` or `??`.
- Never duplicate web-ticket's templates or catalogs.
- Never create a planning doc unasked, or put one in `.claude/`, a hidden dir or the repo root.
- Never collapse the user's own section wording when iterating.

## Failure handling

- Prior-stage doc missing → ask where it is or offer to draft it first.
- A tickets-draft section doesn't match the template shape on push → stop, show it, ask the user to fix the doc.
- Ambiguous type / area → `??` in the header table; web-ticket's preview will catch it.
