---
name: web-review
argument-hint: "[PR# | PR-URL | branch] [focus] [low|medium|high|max]"
description: "Review a GitHub PR — or a local branch before opening one — through three lenses: alignment with the linked ticket, review-comment status (PR) or pre-PR checklist (branch), and a web-focused code review (correctness, authz/security, privacy, data-model safety, i18n/RTL, accessibility, performance, infra). Auto-detects the PR for the current branch and falls through to branch mode; reads REVIEW.md and appends rule-shaped feedback to it. Use when the user asks to review a PR, check a PR before merge, or sanity-check a branch before pushing."
---

# web-review

Reviews pull requests and branches locally. Output is **always a written review for the human** — never a GitHub action: no approve, request-changes, merge, dismiss, or push.

Config and tracker mapping: `${CLAUDE_PLUGIN_ROOT}/skills/web-ticket/reference/project-config.md`. Companion-doc catalog: web-ticket §8.

## Invocation patterns

| User typed | Mode |
|---|---|
| `/web-review` | PR for the current branch; none → branch mode (with a note) |
| `/web-review <PR#>` / `<PR-URL>` | PR mode |
| `/web-review branch` | Branch mode — diff vs. the default branch |
| `… <focus>` | Only one lens: `ticket-alignment`, `comments`, `checklist`, `code` |
| `… <effort>` | Lens C depth: `low` / `medium` (default) / `high` / `max` |
| `… ticket=<key>` | Use this ticket for Lens A instead of deriving it |
| `… headless` | Running as a subagent (web-develop starts it this way) — see §Headless |

## Inputs (parallel; don't ask what you can derive)

**PR mode**
```bash
gh pr view <ref> --json number,title,body,baseRefName,headRefName,url,author,state,isDraft,mergeable,reviewDecision,labels,commits,files,statusCheckRollup,closingIssuesReferences
gh pr diff <ref>
gh api graphql -F owner=<o> -F repo=<r> -F number=<n> -f query='
  query($owner:String!,$repo:String!,$number:Int!){ repository(owner:$owner,name:$repo){ pullRequest(number:$number){
    reviewThreads(first:100){ nodes{ isResolved isOutdated path line comments(first:50){ nodes{ author{login} body createdAt url } } } }
    comments(first:100){ nodes{ author{login} body createdAt } } } } }'
```

**Branch mode**
```bash
gh repo view --json defaultBranchRef -q .defaultBranchRef.name 2>/dev/null || git symbolic-ref --short refs/remotes/origin/HEAD | sed 's|^origin/||'
git fetch origin <default> --quiet              # offline → use local ref, warn it may be stale
BASE=$(git merge-base HEAD origin/<default>)
git diff $BASE; git log $BASE..HEAD --format='%H %s'; git status --porcelain
git ls-files --others --exclude-standard
git rev-list --left-right --count origin/<default>...HEAD
```
The diff runs from the merge base to the **working tree**, so commits and uncommitted edits are reviewed together (web-develop stops before committing). Read untracked files from the list in full as new files, except build output, lockfiles and binaries.

**Both** — linked ticket: `ticket=<key>` argument → PR `closingIssuesReferences` → branch name → PR title/body → commits (`#\d+`, `KEY-\d+`); none → ask once (`none` skips Lens A). Fetch per the tracker mapping. Read `REVIEW.md` at the repo root if present and apply it silently, along with root `CLAUDE.md` (or `AGENTS.md` if absent) and any touched area's `<area>/CLAUDE.md` / `.agents/rules/*.md`.

## Lens A — Ticket alignment

Compare the diff with `what needs to be done`, `design`, `how is it tested`:
✅ covered · ⚠️ partial/unclear (say what) · ❌ missing · ➕ out of scope.

- **`automation`** — the tests the ticket commits to should be in the diff (or a follow-up named). New logic with no tests → flag.
- **`documentation`** — verify both ways: every listed item delivered (in this diff, or in a companion repo); and the list is complete — if the diff changes an API contract, data model, env var, user-facing string, analytics event or personal-data handling the section doesn't mention, or it says `None.` and the diff proves otherwise, flag the **ticket** gap too. Older tickets without the section: just run the check from the diff.
- **Companion repos** — for items referencing another repo (by name, or the config's `companions`): `gh pr list --repo <r> --state all --search "<key>"`, fallback `gh search commits "<key>" --repo <r>`; an existing local sibling clone may be grepped (a `git fetch` there is the only allowed mutation; never clone). Mark ✅ merged `<repo>#<n>` · 🔃 open · ❌ no trace.
- Thin ticket → say so and recommend `/web-ticket update <key>`; don't infer acceptance criteria.

## Lens B

**PR mode → open comments.** Resolved: count only. Unresolved & relevant: summary, author, and whether the latest commits address it (*addressed in `<sha>`* / *not addressed* / *partially — why*). Likely stale (`isOutdated` or line gone): one-liners, recommend resolving. Top-level comments with unanswered questions: short list. Also show failing/pending checks from `statusCheckRollup`.

**Branch mode → pre-PR checklist** — report only what fires:
- **WIP / fixup commits** — subjects matching `(?i)^(wip|fixup!|squash!|tmp|temp|debug)\b`.
- **Uncommitted / untracked files that shouldn't be committed** — especially `.env*` (other than `.env.example`), keys, `*.pem`, large binaries, build output (`dist/`, `.next/`, `out/`, `coverage/`), `node_modules`.
- **Behind base** → rebase/merge first.
- **TODO / FIXME / XXX** added by this branch (`path:line`).
- **Leftover debugging** added — `console.log`/`debugger`, `.only(` / `.skip(` in tests, `test.fixme`.
- **Lockfile drift** — `package.json` deps changed without the lockfile, or the lockfile changed with no dep change.
- **Missing tests** — new source modules with no test touched.
- **Commit hygiene** — subjects missing the ticket key when the branch carries one (only if the repo's history shows that convention).
- **Local checks** — name the repo's `typecheck` / `lint` / `test` scripts for the touched packages and offer to run them (they're read-only); never run e2e or anything needing cloud credentials unasked.
- **Likely CI failures** — read `.github/workflows/*` and predict from the diff (format, lint, typecheck, test, build, IaC plan/validate, bundle-size or Lighthouse gates). Predict; don't run CI.

## Lens C — Code review

Correctness first, then the web-specific checks below. Apply REVIEW.md. Only mention what warrants a change; clean diff → say so.

**Web checklist** (apply what's relevant to the diff):
- **Authorization** — every new or changed endpoint/query enforces who may read/write *server-side*; no IDOR (IDs from the client trusted without an ownership check); admin-only paths actually check the role.
- **Input & output** — schema validation at the boundary; no raw HTML injection (`dangerouslySetInnerHTML`, `innerHTML`) of user content; safe redirects; correct status codes and error shapes; no stack traces leaked.
- **Auth & sessions** — cookie flags, token expiry/rotation, rate limits on auth routes, CSRF where cookies authenticate, CORS not widened to `*` with credentials.
- **Secrets & privacy** — no secrets or server config in client code or `NEXT_PUBLIC_`/`EXPO_PUBLIC_` vars; no PII in logs, error reports or analytics; data stays in the configured region.
- **Data model** — backward-compatible with the deployed version (old readers, cached PWA clients); new access pattern has an index/key that serves it (no full scans on hot paths); writes that must be atomic are (transactions/conditional writes); pagination on unbounded lists; idempotency for retried jobs and webhooks.
- **Async & jobs** — unhandled promise rejections, missing `await`, retries without idempotency, timezone/DST bugs in schedules, duplicate sends.
- **i18n / RTL** — no hardcoded user-facing strings; logical CSS (`start/end`, `margin-inline-*`) not `left/right`; icons that imply direction are mirrored; dates/numbers via `Intl` or the repo's helpers.
- **Accessibility** — labels for inputs, button vs. link semantics, focus management in dialogs, keyboard reachability, alt text, contrast for new colors.
- **Performance** — N+1 calls, waterfalls, unnecessary re-renders on large lists, heavy dependencies added to the client bundle, unoptimized images, missing caching headers on static assets.
- **Infra / IaC** — IAM wildcards, public buckets, missing encryption, resources that bill while idle when the project forbids it, destructive changes (replace instead of update) in a plan.
- **Tests** — assert behavior not implementation; no real network or real personal data; e2e selectors by role/label rather than CSS.

**Effort scales the search, not the bar:** `low` — one pass, confident findings only; `medium` — full pass + the three cross-cutting checks, verified findings only; `high` — also read callers/callees of touched functions, widen the invariant sweep, show `PLAUSIBLE —` findings; `max` — as high, plus adversarial inputs for every new branch/state transition, and **parallel mode**.

**Parallel mode — `max` only, Lens C only**, and only when the diff exceeds ~150 changed lines or 3 files (otherwise note *"(diff small; ran Lens C inline)"*). Use Claude Code's Agent tool (`general-purpose`) or Antigravity's fresh subagent: (1) finders in one message — correctness/bugs, cross-file invariants, git history & prior PRs (`git blame`/log on touched ranges, earlier review comments that apply again), conventions (REVIEW.md, CLAUDE.md, comment scans), security & privacy — each returns `path:line — issue — rationale`; dedupe by `path:line`; (2) one verifier agent per candidate running the verify step below, returning CONFIRMED / PLAUSIBLE / REFUTED. Synthesize into one ordinary Lens C with one Recommendation. A dead agent → cover that strand inline and say so.

**Adversarially verify every finding:** (1) construct a concrete failure scenario (inputs, state, call order, user role); (2) try to refute it — upstream guard, middleware, schema, type, existing test; (3) verdict CONFIRMED / PLAUSIBLE / REFUTED; drop REFUTED; (4) `low`/`medium` list CONFIRMED only; `high`/`max` also PLAUSIBLE, prefixed `PLAUSIBLE —` with the one unverified thing. Every 🔴 states its trigger inline ("a participant passing another user's id gets their answers").

**Look past the diff boundary:**
1. **New field / state / rule → every sibling path.** Open the other handlers, queries, UI views and jobs that touch the same entity, even with no `+` lines, and confirm they honor it (e.g. a new "archived" flag respected by the list endpoint *and* the export *and* the reminder job).
2. **Accumulators** — a later unconditional write clobbering an earlier, more specific status/error.
3. **Doc / example drift** — prose or spec edits that leave request/response examples, README snippets, `.env.example`, or area `CLAUDE.md` files stale; when a diff adds a new area or alters commands/invariants in a repo using `.agents/rules/` or root `AGENTS.md`, verify matching `.agents/rules/<area>.md` glob wrappers (flat directory, quoted globs, valid relative `@[label](path)` targets).

**Mechanical scans** (every effort level, no verify step, `+` lines only, cap 10 per file):
- **Ticket keys in the repo's files** (`#\d+` issue refs, `KEY-\d+` or "Ticket \d+" in code, comments, config, IaC, tests, docs, README, `CLAUDE.md`, `AGENTS.md`, `.agents/rules/*.md`, `REVIEW.md`) → 🟡, belongs in the commit/PR/tracker. Skip hex colors (`#181818`) and a generic `Closes #N` placeholder in convention text.
- **Symbol names in comments** → 🟡 (🟠 if already wrong). Exceptions: `@param`-style tags, external names (Web APIs, headers, env vars, SDK methods, CSS properties), cross-file pointers.
- **Over-long call-site comments** (> 2 lines) or the same explanation repeated across sites → 🟡; recommend module block comment, `docs/`/ADR, or CLAUDE.md. Deliberate module-header blocks are fine.
- Heavy pre-existing violations in a touched file → one 🔵 with a count; mention `/web-develop`'s cleanup pass.

**Every finding starts with `path:line`** (or a range; extra sites as "(also: …)"). Group: 🔴 Critical (bugs, security/authz, data loss, crashes) · 🟠 Major (likely bugs, missing boundary handling, unsafe migration, missing tests, a11y blockers, perf regressions) · 🟡 Minor · 🔵 Nit/Note. Skip empty groups.

## Output

```
PR #<n> — <title>        [<state>, draft: <y/n>, mergeable: <…>, checks: <pass/fail/pending>]
   — or —
Branch <branch> → base <default>   [ahead <a>, behind <b>, uncommitted: <n> files]
Ticket: #123 — <title>   [<state>, milestone <m>]

## Ticket alignment
## Open comments            (PR)   |   ## Pre-PR checklist   (branch; or "All checks clear.")
## Code review  [effort: <x> if not medium]
🔴 … 🟠 … 🟡 … 🔵 …   (or "No further concerns.")
## Recommendation
<any 🔴 → block · 🟠 → address before merge / before opening PR · only 🟡/🔵 → ready, optional polish · or: rebase / clean WIP / add tests / blocked on ticket clarity>
```
End with one sentence: the single biggest thing between this work and the next step.

## Headless

With `headless`, the review runs in a subagent with no user to talk to and returns its output to the agent that started it:
- **Never ask.** No ticket found → skip Lens A and say so in its section. No `origin/<default>` → use the local default branch and say so.
- **Read-only.** No REVIEW.md appends, no saved report, no file edits of any kind.
- **Don't offer to run the local checks** — the caller already ran them; just predict CI failures.
- **Parallel mode** — subagents can't start agents; at `max`, run Lens C inline and say so.
- Return the full review in the §Output format as the final message, nothing after it.

## REVIEW.md

Read `<repo-root>/REVIEW.md` and apply it to Lens C (and cross-cutting preferences to A/B). When the user gives rule-shaped feedback in conversation ("we never…", "always check…", "from now on flag…"), **append it** under a topical heading (`## Security`, `## Testing`, `## i18n`, …) with an optional `_Why:_`, and say so in one line. Create the file on the first capture. Skip near-duplicates; on a contradiction, ask instead of editing. One-off feedback about this PR is not a rule.

## Things to never do

- Never approve, request changes, dismiss, merge, close or push.
- Never post the review to GitHub unless asked — then `gh pr review --comment`, after confirming the body.
- Never invent acceptance criteria; never guess the ticket key.
- Never silently skip Lens B; never run the checklist when a PR exists or the comment walk without one.
- Never run CI, e2e, or anything with cloud credentials to "check"; predict from workflow files.
- Never clone or write to companion repos.
- Never edit `CLAUDE.md`, `AGENTS.md`, `.agents/rules/*`, or the ticket — `REVIEW.md` appends are the one exception.
- Never dump long diffs; reference `path:line`.
- Never let mechanical scans outweigh a real finding; never enter parallel mode below `max`.
- Saving the review on request → `reports/<PR-or-ticket>_review.md`, never the repo root.

## Failure handling

- No PR for the branch → branch mode with a note (error only if a PR ref was given and can't be resolved).
- Offline → local refs, warn that base/ahead-behind may be stale. No `origin/<default>` → ask for the base (headless: §Headless).
- GraphQL fails → `gh pr view --comments` + REST review comments; warn resolution status is approximate.
- Ticket fetch fails → show the error; run B and C; mark A skipped.
- Companion query fails → "unverifiable (no access)"; state which repos were checked.
- Hundreds of comments → bucket counts; enumerate only unresolved & relevant.
