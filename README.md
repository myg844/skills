# myg844 skills

A Claude Code plugin marketplace. Each top-level directory with a `.claude-plugin/plugin.json` is one plugin.

| Plugin | What it does |
|---|---|
| [`web-skills`](web-skills/README.md) | Plan, ticket, implement, review and write release notes for web projects |

## Add the marketplace

```text
/plugin marketplace add myg844/skills
```

SSH only:

```text
/plugin marketplace add git@github.com:myg844/skills.git
```

## Install a plugin

```text
/plugin install web-skills@myg844-skills
```

## Update

```text
/plugin marketplace update myg844-skills
/plugin update web-skills@myg844-skills
```

## Adding a plugin

1. Create `<plugin>/.claude-plugin/plugin.json` and `<plugin>/skills/<skill>/SKILL.md` (plus a `<plugin>/README.md`).
2. Add an entry to `.claude-plugin/marketplace.json` → `plugins` and a row to the table above.
3. Commit and push; then `/plugin marketplace update myg844-skills`.
