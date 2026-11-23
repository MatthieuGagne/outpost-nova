---
name: prd
description: Use when creating a new PRD for a feature — creates a GitHub issue with the PRD content. No local file is created. Can be used with or without a prior brainstorming session.
---

# PRD — Outpost Nova

Read `~/.claude/skills/base-prd/SKILL.md` first: it owns the PRD structure, the filing and update commands, and
the rules about local files and `writing-plans`. Apply the project rules below on top of it.

## Pre-draft gate

Always invoke the `grill-me` skill — it surfaces requirements, acceptance criteria, scope, and
Godot constraints. Once grill-me is satisfied, proceed to drafting.

## Filing

Every `gh` command targets the repo explicitly:

```sh
gh issue create --repo MatthieuGagne/outpost-nova --title "feat: <feature name>" --body-file <file>
gh issue edit <N> --repo MatthieuGagne/outpost-nova --body-file <file>
```

No labels or board wiring.

## Project content

`Files Impacted` lists scenes and scripts:

```
- `scenes/foo.tscn` — ...
- `scripts/foo.gd` — ...
```

`Notes` must cover, when relevant: autoload signals added or changed, the GUT test coverage plan,
and Mobile renderer concerns.
