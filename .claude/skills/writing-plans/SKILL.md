---
name: writing-plans
description: Use when you have a spec or requirements for a multi-step task, before touching code. Can be used with or without a prior brainstorming session.
---

# Writing Plans

## Overview

Write comprehensive implementation plans assuming the engineer has zero context for our codebase and questionable taste. Document everything they need to know: which files to touch for each task, code, testing, docs they might need to check, how to test it. Give them the whole plan as bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

Assume they are a skilled developer, but know almost nothing about our toolset or problem domain. Assume they don't know good test design very well.

**Announce at start:** "I'm using the writing-plans skill to create the implementation plan."

## Before You Begin

**First action before anything else:** Pull and merge latest master into the current branch:
```bash
git fetch origin && git merge origin/master
```
Resolve any conflicts before proceeding.

**Second: run grill-me (if installed).** Invoke the `grill-me` skill before writing when it is present in the skills list — it surfaces requirements, acceptance criteria, scope, and constraints. When `grill-me` is absent (or the issue/PRD is already self-sufficient), derive requirements directly from the issue/PRD and proceed.

**Third: create a git worktree through Orca.** After grill-me and before writing the plan file, create a worktree on a feature branch:

- **With issue number:** branch = `feat/issue-<N>-<short-description>` — use the GitHub issue number from the arguments; derive the short description from the issue title or grill-me output.
- **Without issue number:** branch = `feat/<short-description>` — derive the slug from grill-me output.

Create the worktree through Orca: invoke the `orca-cli` skill (exact commands come from `ORCA skills get orca-cli` — never guess flags), using the branch name as the worktree name. Orca worktrees live under `~\orca\workspaces\<repo>\<name>`. Never use `git worktree add`, the `EnterWorktree` tool, or `.worktrees/`/`.claude/worktrees/` directories. All subsequent work — including saving the plan file — happens inside the worktree.

**Save plans to:** `docs/plans/YYYY-MM-DD-<feature-name>.md` (inside the worktree)

## Hard Gate Sequence

Every task that touches GDScript logic MUST follow this exact sequence — no exceptions:

| Step | Action |
|------|--------|
| 1 | Write failing GUT test (`./tools/godot.ps1 --headless -s addons/gut/gut_cmdln.gd` → FAIL) |
| 2 | Write minimal GDScript implementation |
| 3 | Run tests (`./tools/godot.ps1 --headless -s addons/gut/gut_cmdln.gd` → PASS) |
| 4 | Refactor checkpoint ("breaks when N > 1?") |
| 5 | Commit |

> **Test-count expectations in a plan are a hypothesis, not a contract.** When a
> plan states an expected GUT count — "holds 8 tests", "expected to fail on all
> four" — that is the author's snapshot of the *current* tree, not a requirement
> the executor must reproduce. The executor verifies against the actual
> `Scripts`/`Tests` output and treats a pre-existing green guard test as normal
> (see `executing-plans`). Don't over-specify counts in the plan; label them as
> expectations.

Non-logic tasks (scenes, UI, docs, assets): write → verify visually in editor → commit. No test gate.

**Scene/UI gate:** If the plan touches any game state (add/remove autoload state, change signal definitions, change story beat triggers), add a task to verify all existing GUT tests still pass. Always ask the user before modifying existing tests — do not auto-update them.

## Bite-Sized Task Granularity

**Each step is one action (2-5 minutes):**
- "Write the failing test" - step
- "Run it to make sure it fails" - step
- "Implement the minimal code to make the test pass" - step
- "Run the tests and make sure they pass" - step
- "Commit" - step

## Smoketestable Batches

**Tasks MUST be grouped into batches of 2-4.** Each batch ends with a **Smoketest Checkpoint** — a point where the game runs and the user confirms it looks correct.

A good batch boundary = any point where the game should visually work end-to-end (even partially). If a batch cannot be independently smoke-tested, the plan must explain why.

### Dependency Analysis (required before writing each smoketest checkpoint block)

After drafting all tasks in a batch, before inserting the Smoketest Checkpoint block:

1. List all output files for each task in the batch
2. Mark as **sequential** any two tasks that write the same file, or where Task B depends on a symbol Task A defines
3. Group remaining tasks into independent layers — tasks with the same `Depends on` set are parallelizable with each other
4. Go back and fill in `**Depends on:**` and `**Parallelizable with:**` on each task
5. Insert a `#### Parallel Execution Groups` table immediately before the Smoketest Checkpoint block (use the template below)

Use this template for the parallel group table that precedes every checkpoint:

```markdown
#### Parallel Execution Groups — Smoketest Checkpoint N

| Group | Tasks | Notes |
|-------|-------|-------|
| A (parallel) | Task 1, Task 2 | Different output files, no shared state |
| B (sequential) | Task 3 | Depends on Group A — must run after both complete |
```

````markdown
### Smoketest Checkpoint N — [what to verify]

**Step 1: Fetch and merge latest master**
```bash
git fetch origin && git merge origin/master
```

**Step 2: Run all GUT tests**
```bash
./tools/godot.ps1 --headless -s addons/gut/gut_cmdln.gd
```
Expected: All tests pass, zero failures.

**Step 3: Launch game and verify visually**
```bash
godot
```

**Step 4: Confirm with user**
Tell the user what to verify in the running game. Wait for confirmation before proceeding to the next batch.
````

## Plan Document Header

**Every plan MUST start with this header:**

```markdown
# [Feature Name] Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

## Open questions (must resolve before starting)

- [Question 1 — or delete this line if none]

---
```

## GDScript Task Template

Use this template for any task that creates or modifies GDScript logic:

````markdown
### Task N: [Component Name]

**Files:**
- Create/Modify: `scripts/foo.gd`
- Test: `tests/test_foo.gd`

**Depends on:** none   ← or "Task N, Task M"
**Parallelizable with:** none   ← or "Task N, Task M"

**Step 1: Write the failing GUT test**

```gdscript
extends GutTest

func before_each():
    GameState.reset()

func test_foo_initial_state():
    assert_eq(GameState.get_resource("rations"), 0)
```

**Step 2: Run test to verify it fails**

Run: `./tools/godot.ps1 --headless -s addons/gut/gut_cmdln.gd -gtest=res://tests/test_foo.gd`
Expected: FAIL (undefined method or assertion error)

**Step 3: Write minimal implementation**

```gdscript
# scripts/foo.gd
```

**Step 4: Run tests to verify they pass**

Run: `./tools/godot.ps1 --headless -s addons/gut/gut_cmdln.gd -gtest=res://tests/test_foo.gd`
Expected: PASS

**Step 5: Refactor checkpoint**

Ask: "Does this implementation generalize, or did I hard-code something that breaks when N > 1?"
- If generalized: proceed.
- If hard-coded and not fixing now: open a follow-up GitHub issue immediately before closing this task.

**Step 6: Commit**

```bash
git add scripts/foo.gd tests/test_foo.gd
git commit -m "feat: add foo"
```
````

## Non-Logic Task Template

Use this template for tasks that do NOT involve GDScript logic (scenes, docs, assets):

````markdown
### Task N: [Component Name]

**Files:**
- Create/Modify: `scenes/foo.tscn`

**Depends on:** none   ← or "Task N, Task M"
**Parallelizable with:** none   ← or "Task N, Task M"

**Step 1: Write the content**

[exact content or description of changes]

**Step 2: Verify**

[manual check or command, e.g. "open in Godot editor and confirm X is visible"]

**Step 3: Commit**

```bash
git add scenes/foo.tscn
git commit -m "feat: add foo scene"
```
````

## Remember
- Exact file paths always
- Complete code in plan (not "add validation")
- Exact commands with expected output
- DRY, YAGNI, TDD, frequent commits
- GDScript logic tasks ALWAYS get the 6-step template
- Group tasks into batches of 2-4; each batch MUST end with a Smoketest Checkpoint
- Annotate every task with `**Depends on:**` and `**Parallelizable with:**` — executor reads these; vague hints are not enough
- Insert a `#### Parallel Execution Groups` table before every Smoketest Checkpoint block — this is the executor's source of truth for parallel dispatch

## Lessons Learned Gate

**Note for plan authors:** The `executing-plans` skill includes a final "Lessons Learned" step that runs after the smoketest passes. The implementer will ask the user whether any lessons should be captured as documentation updates (CLAUDE.md, memory, skills, or agents). No action is needed in the plan itself — this gate runs automatically at execution time.

## Plan Self-Review Checklist (HARD STOP before presenting to user)

Before offering the execution handoff, run this checklist. Fix any failures before proceeding.

| # | Check | Pass criteria |
|---|-------|---------------|
| 1 | **No hardcoded values** | Every numeric constant, node path, or resource ID is sourced from a named constant or explicit reference — never a magic value |
| 2 | **All tasks have explicit test criteria** | Every task states exactly how to verify it passes (command + expected output, or visual check description) |
| 3 | **Parallel annotations justified** | Every task has `**Depends on:**` and `**Parallelizable with:**` filled in. Any `**Parallelizable with:** none` MUST be followed by a one-sentence justification. An unjustified `none` is a plan defect. |
| 4 | **Parallel Execution Groups tables present** | Every batch that precedes a Smoketest Checkpoint has a `#### Parallel Execution Groups` table |
| 5 | **No implementation details leaked from brainstorming** | Plan contains file paths and task steps, not design narrative or requirement rationale (those belong in the GitHub issue) |
| 6 | **Removal tasks grepped first** | If any task deletes an autoload, global, or system, run `grep -rn OldName scripts/ tests/ data/` before writing the task list. Every file referencing the old name must appear as an explicit task in the plan. |
| 7 | **UI design intent confirmed** | If any task adds a UI control (button, panel, label), confirm with the user whether the interaction is UI-driven (button) or world-driven (NPC/object interaction) — they are not equivalent in feel. |

**Failure handling:**
- Checks #1, #2, #4, #5 fail → fix the plan now and re-run the checklist from the top.
- Check #3 fails (unjustified `none`) → do NOT silently fix. Present the plan WITH the Incomplete Warning block below, immediately after the plan header. The user decides whether to proceed or fix first.

### Incomplete Warning Block (use when check #3 fails)

```markdown
> ⚠️ **Plan incomplete — unjustified parallelism annotations**
>
> The following tasks have `**Parallelizable with:** none` with no justification sentence:
> - Task N: [task name]
>
> For each: either (a) identify tasks it can parallelize with and update the annotation,
> or (b) add a one-sentence justification explaining why it cannot parallelize
> (e.g., "writes same file as Task M", "requires Task M's output").
>
> Proceed with the plan as-is, or fix these annotations first?
```

## Execution Handoff

After saving the plan, **present the full plan to the user**.

<HARD-GATE>
Do NOT offer execution options until the user gives an explicit affirmative approval (e.g., "yes", "looks good", "let's go", "proceed", or equivalent). Do not interpret silence or continued conversation as approval.
</HARD-GATE>

Only after explicit affirmative, offer execution choice:

**"Plan complete and saved to `docs/plans/<filename>.md`. Two execution options:**

**1. Subagent-Driven (this session)** - I dispatch fresh subagent per task, review between tasks, fast iteration

**2. Parallel Session (separate)** - Open new session with executing-plans, batch execution with checkpoints

**Which approach?"**

**If Subagent-Driven chosen:**
- **REQUIRED SUB-SKILL:** Use superpowers:subagent-driven-development
- Stay in this session
- Fresh subagent per task + code review

**If Parallel Session chosen:**
- Guide them to open new session
- **REQUIRED SUB-SKILL:** New session uses superpowers:executing-plans

**Both execution paths work inside a git worktree.** The worktree is created by `writing-plans` (through Orca via the `orca-cli` skill, after grill-me) so the plan file lives on the feature branch from day one. Cleanup is handled by `finishing-a-development-branch` after the PR is merged.
