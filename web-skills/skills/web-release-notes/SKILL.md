---
name: web-release-notes
argument-hint: "[component] <from_ref> <to_ref> [product|technical]"
description: Generate release notes for a web app or package between two git refs (tags, commits, or "last release..HEAD"), in two modes — (A) product notes in plain user language, in the product's UI language, no issue numbers; or (B) technical notes from merged PRs and issues (verbatim titles, grouped, linked) written into CHANGELOG.md and/or a draft GitHub Release. Handles monorepos with per-app tag lines. Use when the user asks for release notes, a changelog, "what changed since v0.3.0", or to draft a GitHub release. Read-only on the tracker; writes files or a draft release only after approval.
---

# web-release-notes

Release notes for a web project between two refs. **Read-only on the tracker.** Writes only after the user approves the preview — and then only to `CHANGELOG.md`, a `reports/` file, or a **draft** GitHub Release. Never publishes a release, pushes tags, or deploys.

Config: `${CLAUDE_PLUGIN_ROOT}/skills/web-ticket/reference/project-config.md` (tracker, `ui-language`).

## Arguments

`[component] <from_ref> <to_ref> [product|technical]`

- **component** — required **only** when the repo has more than one release line. Detect lines from tag patterns (`git tag --sort=-creatordate | head -50`): e.g. `v1.2.0` (single line) vs. `app@1.2.0`, `admin@0.4.0`, `api-v2.1.0` (per-component). Several lines and no component given → list them and ask; never guess. A component also scopes commits to its path (`git log -- apps/admin packages/ui`) — read the workspace config to include its internal dependencies.
- **from_ref / to_ref** — tags or SHAs. `to_ref` defaults to `HEAD` only if the user says "unreleased"/"since last release"; then `from_ref` = latest tag on that line. Otherwise ask for missing refs.
- **mode** — `product` (default for "release notes" / "what's new") or `technical` (for "changelog", "GitHub release", "engineering notes"). Ambiguous → ask.

## 1. Gather (both modes)

```bash
git log --first-parent --format='%H%x09%s' <from>..<to> [-- <paths>]
gh pr list --state merged --base <default> --search "merged:<from-date>..<to-date>" --json number,title,labels,url,mergedAt,closingIssuesReferences,author --limit 200
```
- Map commits → PRs (squash subjects end in `(#123)`; merge commits name the PR); keep only PRs whose merge commit is in the range (and path scope).
- Collect linked issues (`closingIssuesReferences`, `#\d+` / `KEY-\d+` in titles and bodies) and fetch title, labels/type, state — GitHub via `gh issue view`, Jira via `getJiraIssue` with the config's site. Never call discovery tools for constants already in the config.
- Commits with no PR (direct pushes) are listed as commits.
- Note the deployed environment if the user knows it — don't infer it.

## Mode A — Product notes

### A1. Categorize
- **New** — features users can see or use.
- **Improved** — changes to existing flows, speed, clarity, accessibility.
- **Fixed** — user-visible bugs.
- Split by audience when the release touches more than one surface (e.g. *Participants* vs. *Admin*), using the area labels.

Exclude: tests, CI/CD, dependency bumps without user impact, refactors, infra, internal tooling, analytics-only changes, anything behind a flag that's still off. Security fixes: one generic line ("Security improvements") unless the user wants detail — never describe an exploitable weakness.

### A2. Draft, then ask
Show the draft and ask: *"Anything to add that isn't in the commits — known issues, manual fixes, announcements?"* Incorporate before finalizing.

### A3. Writing rules
1. **No issue/PR numbers** in the notes block.
2. **No jargon** — no API, endpoint, cache, service worker, schema, migration, Lambda, refactor, hydration, token, webhook. Rewrite into what the user experiences: "service worker cache bump" → "the app updates itself to the latest version more reliably"; "fixed timezone bug in scheduler" → "reminders now arrive at the right time"; "pagination" → "long lists load faster".
3. **One line per item** — **bold title** — one sentence.
4. Write in the config's **`ui-language`** (e.g. Hebrew for a Hebrew product), matching the product's tone; offer an English copy if useful. Keep the RTL-safe formatting (no mixed-direction punctuation tricks).
5. Not fully confirmed a fix resolved a symptom → "likely resolving".

### A4. Output — two blocks
**Inventory** (engineering only; the one place numbers appear):
```markdown
## Changes in <component> <to> (since <from>)
| PR / issue | Type | Area | Title | In notes? |
|---|---|---|---|---|
| #41 / #33 | Story | admin | … | ✅ New (Admin) |
| #44 | — | infra | … | — internal |
```
**Notes:**
```markdown
## What's new in <version>
### New
- **<title>** — <one sentence>.
### Fixed
- …
```
Final check: inventory complete; no numbers or jargon in the notes; one line per item; internal items excluded.

## Mode B — Technical notes

### B1. Shape
- Group by **Conventional Commit type / labels** when present (`feat`, `fix`, `perf`, `security`, `refactor`, `chore`, `deps`, `docs`), else by area. Small release (≲ 8 items) → flat list.
- One line per PR: the **verbatim** PR title (keep prefixes and casing), linked `#123`, author handle, and linked issues: `- [admin] Overdue participants on dashboard ([#41](url), closes #33) — @user`.
- A **⚠️ Breaking / Upgrade notes** section first whenever the range contains API-breaking changes, data migrations or backfills, new required env vars/parameters, IaC changes needing an apply, or a PWA/service-worker version bump — each with the action required and the deploy order. Derive these from PR bodies, labels (`breaking`), changed `.env.example`/IaC/migration files; mark anything inferred as "verify".
- **Contributors** line and a compare link: `https://github.com/<repo>/compare/<from>...<to>`.

### B2. Targets (ask which)
- **CHANGELOG.md** — [Keep a Changelog](https://keepachangelog.com) style if the file already uses it, otherwise match the existing file. New version block goes **on top**, under `## [Unreleased]` if present. Edit the file only after preview approval. In a monorepo, use the component's own changelog if one exists.
- **GitHub Release (draft)** — `gh release create <to_tag> --draft --title "<component> <version>" --notes-file <f> [--verify-tag]`. Only for an existing tag; never create tags, never publish (`--draft` always). Already exists → `gh release edit <tag> --notes-file <f>` after showing the diff.
- **File** — `reports/release-notes/<component>_<version>.md`.

### B3. Preview → confirm → write
Show the exact block, counts per section, excluded/skipped items, and the target. Write only on an explicit yes. Report the file path or the draft release URL.

### B4. Final check
Every PR in range listed or explicitly excluded (bots/deps can be collapsed into one line: "Dependency updates (#50, #52, #57)"); titles verbatim; links resolve to this repo; breaking/upgrade notes present when the range warrants; nothing published.

## Things to never do
- Never write to the tracker, publish a release, create or push tags, or deploy.
- Never guess the component or refs when several release lines exist.
- Never put issue numbers or jargon in product notes.
- Never describe security weaknesses in product notes.
- Never rewrite PR titles in technical mode.
