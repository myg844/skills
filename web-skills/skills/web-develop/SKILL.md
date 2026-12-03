---
name: web-develop
argument-hint: "[#123 | KEY-123] [scope hint | plan-mode | inline]"
description: Implement a ticket end-to-end in a web codebase as a senior engineer — read the issue (plus its epic, siblings and linked issues), grill when scope is thin, propose 2–3 approaches, get a plan approved, then edit, run the fast local checks (typecheck, lint, unit tests), get a fresh-context review from a web-review subagent and act on it (asking only about approach and plan), then offer next steps — commit, push and open the PR, review again, or more checks. Sibling of web-ticket / web-plan / web-review. Use when the user says "do #123", "implement this ticket", "build this story", or starts a branch and wants the work done. Refuses epics. Commits, pushes and opens a PR only when the user picks that at the end; never merges, deploys, or changes ticket state.
---

# web-develop

Implements one ticket. Reads it, grills if thin, proposes approaches, drafts a plan, and — after approval — edits the working tree, runs the local checks and has a fresh-context subagent review the result, then asks what's next (§15). **Commits, pushes and opens a PR only when the user picks that option.** Never merges, deploys, migrates shared environments, or transitions tickets.

Config, tracker mapping and conventions: `${CLAUDE_PLUGIN_ROOT}/skills/web-ticket/reference/project-config.md`. Companion-doc catalog: web-ticket §8. Review rules: web-review §REVIEW.md. Read them at runtime.

## Invocation patterns

| User typed | Behavior |
|---|---|
| `/web-develop #123` | Implement that issue |
| `/web-develop` | Find a key in the branch name (`123-…`, `feature/123-…`, `KEY-123`); else ask |
| `/web-develop #123 <hint>` | Same, with an extra steer |
| `/web-develop #123 plan-mode` / `inline` | Force where the plan is shown |
| `/web-develop #123 review=<low\|medium\|high>` | Effort for the §13 review (default `medium`) |
| `/web-develop #123 no-review` | Skip the §13 review |

Follow-ups ("now also do X") are normal conversation in the same session.

## Hard refusals

- **Epics** → *"Epics aren't implementable end-to-end. Pick a child story/task/bug, or run `/web-plan` to break it down."*
- **Too thin after one grilling round** → *"Ticket is too thin to plan responsibly. Run `/web-ticket update <key> <notes>` to add design + test notes, then re-run."* Name what's missing; never fabricate it.
- **Git and tracker writes outside §15** — no `git add/commit/push` or `gh pr create` unless the user picked it in §15; never merge, deploy, `terraform apply`, migrate or seed staging/production, or change ticket state.

## Workflow

### 1. Resolve the key
Arg → branch name → recent commit messages. Several distinct keys → ask which is primary.

### 2. Fetch the ticket and its surroundings (parallel)
- GitHub: `gh issue view <n> --json number,title,body,issueType,labels,milestone,state,url,comments`; parent/sub-issues via `gh api repos/{o}/{r}/issues/<n>/parent` and `/sub_issues` (ignore if unsupported); issues referenced in the body → one line each (key, state, title).
- Jira: `getJiraIssue` (markdown, `*all`), parent epic, `parent = KEY` siblings, issue links — one line each.
Don't deep-read every link; surface them so the user can flag what matters.

### 3. Refuse early on epics.

### 4. Repo context (parallel; don't ask what you can derive)
```bash
git rev-parse --show-toplevel; git rev-parse --git-common-dir; git branch --show-current; git status --porcelain
git worktree list --porcelain; git rev-list --count @{u}..HEAD 2>/dev/null || echo "no-upstream"
git log -n 20 --oneline
ls CLAUDE.md REVIEW.md AGENTS.md README.md package.json pnpm-workspace.yaml turbo.json tsconfig*.json .nvmrc 2>/dev/null
ls .agents/rules 2>/dev/null
```
Read `CLAUDE.md` (or `AGENTS.md` if absent), `REVIEW.md` (its rules bind during implementation, not just review), any subdirectory `CLAUDE.md` covering the ticket's areas, and the relevant `package.json` scripts. Identify the stack **from the repo** — framework, router, UI library, data layer, test runners, lint/format, IaC. No built-in matrix.

### 5. Branch & worktree hygiene
Resolve `<main-root>` (first worktree in `git worktree list --porcelain`), `<default>` (`gh repo view --json defaultBranchRef -q .defaultBranchRef.name`, fallback `git symbolic-ref --short refs/remotes/origin/HEAD | sed 's|^origin/||'`), and `<branch>` (`<n>-<slug>`, slug ≤ 40 chars kebab-case from the title; follow `CLAUDE.md`'s branch convention if stated).

- **Existing worktree for `<key>`** — inspect `git worktree list --porcelain`:
  1. Current worktree's branch references `<key>` → stay here (`<work-root>` = current root).
  2. Another existing worktree's branch references `<key>` → switch `<work-root>` to that worktree and announce it (*"Using existing worktree `<path>` on branch `<b>` for `<key>`."*). Never create a duplicate branch or worktree for the same ticket.
- **No worktree references `<key>` yet:**
  - Check `git branch -a` for an existing local/remote branch matching `<key>`; if found, target that branch instead of creating a new one from `<default>`. Otherwise target `<branch>` from `origin/<default>` (`git fetch origin <default> --quiet`, fallback local `<default>`).
  - **Default worktree is clean and pushed** (currently in `<main-root>`, on a named branch, `git status --porcelain` empty, and `git rev-list --count @{u}..HEAD` is `0`) → prefer reusing the default worktree: *"Branch `<b>` is clean and pushed. Create (or check out) `<branch>` from `<default>` in the default worktree, or in a new worktree `.claude/worktrees/<dir>`?"*
  - **Otherwise** (uncommitted/untracked changes, unpushed commits, no upstream, detached `HEAD`, or currently in a linked worktree for another ticket) → **never switch branches in the current worktree**; offer a new worktree at `<main-root>/.claude/worktrees/<dir>` (`<dir>` = `<branch>` with `/` → `-`, matching Claude Code's native `.claude/worktrees/` layout): *"Current branch `<b>` has uncommitted changes / unpushed commits. Create `<branch>` from `<default>` in a new worktree at `.claude/worktrees/<dir>`?"*
  - **Creating the worktree:** if `git check-ignore -q .claude/worktrees` fails, append `.claude/worktrees/` to `<git-common-dir>/info/exclude` (never dirty tracked `.gitignore`). Run `git worktree add -b <branch> <main-root>/.claude/worktrees/<dir> origin/<default>` (or `git worktree add <main-root>/.claude/worktrees/<dir> <existing-branch>` if the branch already exists) and set `<work-root>` to it.
  - Declined → continue in the current worktree with a one-line note (never switch branches on a dirty tree).

All subsequent reads of branch-sensitive files, edits (§10), checks (§11), companion docs (§12), review (§13), and git/PR commands (§15) run against `<work-root>`.

### 6. Grill only when something concrete is missing
No clear "done"; an unreachable linked design; one-sentence ticket the links don't fill; no test approach derivable; **no authorization rule for new data access**; UI work with no states/copy. 1–4 batched questions. Well-shaped ticket → skip.

### 7. Propose 2–3 approaches, gate on a pick
```
Approach A — <name>  (recommended: <half-sentence why>)
  • What it does: 1–2 sentences
  • Tradeoff:     concrete (new table index, touches shared auth middleware, client-only so no API change, adds a dependency…)
  • Rough size:   small/medium/large, <N> files
Approach B — …
```
Options must be substantively different; if there's only one real approach, say so and continue. Don't list approaches CLAUDE.md / REVIEW.md rule out — name the constraint instead. Ask with `AskUserQuestion` (inline: *"Which approach? (A / B / C / other)"*). No explicit pick = not approved.

### 8. Ask once where the plan goes
Built-in plan mode or inline preview (skipped with `plan-mode` / `inline`).

### 9. Plan — mandatory, gate on approval
```
Ticket:        #123 — <title>           [type, state, milestone]
Epic:          #12 — <title>            (if any)
Linked:        …                        (if any)

Goal           — one paragraph
Approach       — 3–8 bullets; cite REVIEW.md rules where they bind
Files          — paths created/modified, one line of intent each
Contract       — API / types / data-model changes (or "none")
Security       — authz rule, input validation, secrets, PII handling (or "no new surface")
UX             — states, copy keys, RTL/a11y notes (UI work only)
Tests          — which unit / integration / e2e tests are added or extended, where
Checks         — local commands that will be run after edits
Out of scope   — explicit non-goals
Open questions — what ticket + repo couldn't resolve
Companion docs — web-ticket §8 impact
```
Plan mode → `EnterPlanMode`; inline → fenced block + *"Approve? (yes / edit <section> / cancel)"*. No edits before an explicit yes. "Skip the plan, just go" still gets a one-paragraph plan and needs a yes.

### 10. Implement
- Surgical `Edit`s in `<work-root>` (the active worktree); match the surrounding code's conventions and the repo's formatter.
- **Web defaults unless the repo says otherwise:** strict TypeScript, no `any` without a reason; validate input at the API boundary (schema lib the repo already uses); enforce authorization server-side on every read and write, never only in the UI; no secrets or server-only config in client bundles; no PII in logs or analytics; user-facing strings through the i18n layer, never inline; logical CSS properties (`margin-inline-start`, `start/end`) so RTL works; accessible markup (labels, roles, focus, keyboard); handle loading / empty / error states; dates via the repo's timezone-aware helpers.
- New dependency → only if the plan named it; otherwise stop and ask.
- Data-model changes must be backward-compatible with the currently deployed code (expand → migrate → contract); state the deploy order in the summary.
- Apply REVIEW.md while editing; conflict with the plan → surface it, don't pick silently.
- Comments: §Comment hygiene and §Comment length.
- Plan turns out wrong mid-way (file doesn't exist, contract conflicts) → **stop and re-plan**: "Plan needs revision because <X>; here's the delta."
- Note pre-existing rule violations in the files you touch for §Cleanup pass; handle them there, not mid-feature.

### 11. Run the fast local checks
After edits, run in `<work-root>` what the repo defines for the touched packages — typically `typecheck`, `lint`, and **unit** tests (e.g. `pnpm --filter <pkg> typecheck && pnpm --filter <pkg> lint && pnpm --filter <pkg> test`). If `<work-root>` is a newly created worktree missing `node_modules` / installed deps, run the repo's frozen install (e.g. `pnpm install --frozen-lockfile`) first; if dependencies can't be installed or the network is off, say so and give the commands. Fix failures your change caused; report pre-existing ones without fixing them. **Don't** run e2e suites, anything needing cloud credentials, or anything touching a shared environment unless the user asks — give the command instead.

### 12. Companion docs
Start from the ticket's `# documentation` section — every bullet is in scope; account for each (edited or reminded). Re-run web-ticket §8 against the actual diff; if the ticket's list is incomplete or wrong, say so. **Same repo → edit** (e.g. `.env.example`, OpenAPI spec, translation file, README, ADR). When the change adds an area/package or alters area commands or guardrails, update the relevant `<area>/CLAUDE.md` and keep its `.agents/rules/<area>.md` glob wrapper (and root `AGENTS.md` bridge, if present) in sync per project-config.md. **Other repo → remind.** Version fields → remind only; never bump.

### 13. Fresh-context review
Skipped with `no-review`. After §12 (and the cleanup pass, if any), have the diff reviewed by an agent that didn't write it. Start a fresh read-only subagent via Claude Code's `Agent` tool (`subagent_type: "general-purpose"`) or Antigravity's `define_subagent`/`invoke_subagent` — **not** a fork, so it starts without this conversation and judges the code only against the ticket, `CLAUDE.md`, `REVIEW.md`, and any touched area's `CLAUDE.md`. Resolve `${CLAUDE_PLUGIN_ROOT}` (or the installed plugin directory) to an absolute path first; prompt:
```
Review a branch you did not write. Repo: <active worktree root>.
Invoke the skill web-skills:web-review with args: branch ticket=<key> <effort> headless
If that skill isn't available, read <absolute path to web-review/SKILL.md> and follow it with those args.
Read-only: don't edit, stage or commit anything. Return the full review as your final message.
```
`<effort>` is `review=` or `medium`; never `max` (a subagent can't start the reviewers `max` needs).

**Wait for the result** — make no edits while the reviewer reads the tree. Then, without asking:
1. **Print the review verbatim.**
2. **Print your recommendation per finding** — `fix`, or `skip` with the reason (false positive — say why; pre-existing; outside the approved plan → suggest a follow-up ticket). Default: fix every correct 🔴/🟠 inside the plan; fix 🟡/🔵 when small and in scope, else skip with a reason.
3. **Follow it**: apply the fixes, rerun §11, and note each outcome for the §14 `Review:` line.

The one exception — a finding that changes *how the ticket is solved* (different approach, contract or data-model change, new dependency, scope growth): don't fix it unasked. Present it like §7, gate on a pick, then re-plan (§10). Don't start a second review automatically — offer `/web-review branch`.

Agent fails or returns nothing → say so, and recommend `/web-review branch` in a fresh session (`/clear` first). Never substitute a review in this context: the point is eyes that didn't write the code.

### 14. Summarize
```
#123  — <title>                         [type, milestone]
Branch:    <branch>                      [created / existing]
Worktree:  <path>                        [created / existing / default]
Plan:      approved via <plan-mode | inline>
Edits:     <N> changed, <M> created
   • path — intent
Checks:    typecheck ✅  lint ✅  unit ✅ (<n> tests)   — or what failed and why
Not run:   e2e: <command>                (omit if none)
Deploy:    <order / migration notes>     (omit if none)
Cleanup:   … (separate concern; omit if none/declined)
Companion: … edited / reminders …
Reminders: version bump likely — … (omit if none)
Review:    <🔴 n · 🟠 n · 🟡 n · 🔵 n> at <effort> — fixed: <…> / skipped / failed: <why>

Proposed:  commit  <type>(<area>): <subject>
           PR      <title>   (Closes #123)
```
Then each review finding with its outcome (fixed / skipped: why). End with the biggest residual risk, or *"Reviewed; ready to commit."* Then §15.

**Questions after the plan is approved:** only when a decision changes how the ticket is solved (§10 re-plan, §13 exception). Everything else after approval — review fixes, cleanup pass, where long comment prose goes — decide, say what you chose and why, and carry on.

### 15. Ask what's next
One `AskUserQuestion`, recommended option first (label it *(Recommended)*), based on where things stand:
- **Commit, push and open a PR** — recommended when checks pass and no 🔴/🟠 is left. Existing PR for the branch (`gh pr view --json url`) → *commit and push to <PR>*. Not on a ticket branch → offer the §5 branch/worktree first.
- **Review again** — a new fresh-context subagent (§13); recommended when the fixes were large or touched authz/data access.
- **Run the slower checks** — integration / e2e the repo defines (`docker compose up` first if they need it); recommended when the change touches the API, data access or screens.
- **Stop here** — leave the changes uncommitted.

On *commit/PR*: run git/gh commands in `<active worktree root>`, staging only the files in the §14 list (never `.env*`, keys, build output); one commit — `git add -A` is never used. Follow the repo's conventions (Conventional Commits, branch naming, PR template, `Closes #N` in the PR body, attribution lines the session requires). Push with `-u`, `gh pr create` with a body of: what changed, why, how it was tested, review outcome, companion-doc reminders. Never `--force`, never merge, never `--admin`. Print the PR URL, mention `/steward` to watch CI, and when working in a linked worktree, print a post-merge cleanup reminder (`git worktree remove <path>`) without removing it automatically.

On *review again* or *checks*: run it, act on the results like §13, then ask §15 again. *Other* → do what the user says within these rules.

## Comment hygiene — no symbol names in comments

Comments describe behavior, never name functions, variables, fields, props, hooks or parameters — so `grep` lands on definitions and call sites only, and comments don't rot on rename. Applies to every comment form (`//`, `/* */`, JSDoc/TSDoc prose, `{/* */}` in JSX, `#`, `TODO`s).

```ts
// bad:  calls fetchOverdue() and stores it in overdueList
// good: Load participants who missed the current stage and cache them for the dashboard.
```

Not violations: structured tags whose job is the name (`@param cohortId`, `@returns`) — judge only the description; names from outside the codebase (HTTP headers, DOM/Web APIs, SDK methods, env var names, CSS properties, CLI flags); cross-file pointers where naming the file or concept is the point. If a comment can only be written by naming the symbol, the name is the problem — fix the name.

## No ticket numbers in the repo's files

Never write issue or ticket references (`#123`, `KEY-123`, "Ticket 13", "the story from #12") into code, comments, config, IaC, tests, docs, README, `CLAUDE.md`, `AGENTS.md`, `.agents/rules/*.md`, or `REVIEW.md`. They go stale when tickets close, split or get renumbered, and a draft's ticket number is not the tracker's. Describe the behavior or the pending work instead (`// Rate limiting arrives with the auth API.`, not `// TODO #42`). Ticket keys belong only in the branch name, commit messages, PR titles/bodies and the tracker. This also applies to `CLAUDE.md` edits suggested in a plan or ticket's documentation section. Exception: the repo's own convention text may show a generic placeholder (`Closes #N`).

## Comment length — one line, or ask where the prose belongs

One line by default, two at most at a call site. A paragraph-worthy mechanism (auth flow, caching contract, scheduling semantics) → draft it and place it yourself: (1) one block comment at the top of the module/function, at the narrowest scope (default), or (2) `docs/` or an ADR when it spans modules. If it should steer future work, (3) `CLAUDE.md` — list it as a suggestion in the summary rather than editing. Say where it went in the summary. Never repeat the explanation across call sites.

## Cleanup pass — recommend and follow, comments only

Keep a tally of pre-existing violations (comment rules, REVIEW.md) in files you touched — don't hunt. After the feature edits, print it with your call and follow it without asking:
```
Pre-existing violations in files I touched:
  apps/admin/src/cohort/Dashboard.tsx   9 comments naming symbols; 1 over-long
Cleanup: just the edited functions — small and next to the change; rest → reminder
```
Default **no** (list as a reminder); clean up when it's a handful of comments in code the ticket already edits. Comment-only, behavior-preserving — no renames, no refactors (list those as reminders). Apply after feature edits and list separately; the commit split is the user's. Over ~10 files or dwarfing the ticket diff → recommend a separate ticket instead. Once per session.

## Things to never do

- Never stage, commit, push or open a PR unless the user picked it in §15; never merge, force-push, deploy, apply IaC, or migrate/seed a shared environment.
- Never switch branches in a dirty or unpushed worktree, stash/discard uncommitted changes in another worktree, or remove/prune a worktree without explicit approval.
- Never change ticket state, assignees or labels.
- Never accept an epic; never invent missing requirements.
- Never draft the full plan before an approach is picked, or edit before the plan is approved.
- Never add a dependency, test framework or new top-level tool the plan didn't name.
- Never put secrets, tokens or real personal data in code, fixtures, tests or `.env.example`.
- Never enforce authorization only on the client.
- Never edit companion docs in another repo, and never bump a version field.
- Never write symbol names into comments or let a call-site comment exceed two lines.
- Never write ticket or issue numbers into code, comments, config, docs, `CLAUDE.md`, `AGENTS.md`, `.agents/rules/*.md`, or `REVIEW.md`; they belong in commits, PRs and the tracker.
- Never blanket-rewrite a file when a surgical edit will do.
- Never review your own diff in place of the §13 subagent, or edit while it runs.

## Failure handling

- No key found → ask once. Tracker fetch fails → show the error, abort.
- Partial link fetch failure → continue, note which links failed.
- Dirty or unpushed current worktree → don't switch branches there; offer a new worktree at `.claude/worktrees/<dir>` instead (if declined, stay put with a note).
- Worktree creation fails (branch already checked out elsewhere, path exists, or permission error) → show the error and `git worktree list`; ask before proceeding.
- Checks can't run (deps missing, no network) → say so, give the commands, don't mark them passed.
- Plan mode unavailable → inline, with a one-line note.
