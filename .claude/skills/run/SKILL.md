---
name: run
description: Launch the current build of the Outpost Nova game in the Godot editor
---

# Run — Outpost Nova

Read `.claude/skills/godot-dev/SKILL.md` first: it owns binary resolution, stale-instance cleanup, worktree
detection, cache invalidation, launch verification, and the test gates. This file supplies the
project parameters and the worktree sync steps.

## Project parameters

| | |
|---|---|
| Resolver | `tools/godot.ps1` (override with `$env:GODOT_BIN`; add `-Console` to attach stdout/stderr) |
| Project root | `C:\Code\outpost-nova` |
| C# project | `dotnet build "Outpost Nova.csproj"` |
| Yarn project | `.godot/imported/outpost-nova.yarnproject-*.tres` |
| Test dir | `res://tests/` |

## In a worktree

1. Kill any running Godot instance.
2. Rebuild C# assemblies from the worktree directory:

   ```sh
   dotnet build "Outpost Nova.csproj"
   ```

3. Sync `.import` sidecars and the imported cache from the main repo:

   ```powershell
   Copy-Item "C:\Code\outpost-nova\data\dialogue\*.import" -Destination ".\data\dialogue\" -Force
   Copy-Item -Recurse "C:\Code\outpost-nova\.godot\imported\*" -Destination ".\.godot\imported\" -Force
   ```

4. Delete **only** the compiled YarnProject `.tres`, then reimport — this works whether or not
   `.yarn` files changed in the worktree:

   ```sh
   rm -f .godot/imported/outpost-nova.yarnproject-*.tres
   C:\Code\outpost-nova\tools\godot.ps1 -Console --headless --editor --quit --path <worktree_path>
   ```

5. Launch from the worktree:

   ```powershell
   Start-Process pwsh -ArgumentList "-NoProfile","-File","C:\Code\outpost-nova\tools\godot.ps1","--path","<worktree_path>"
   ```

## In the main repo

1. Headless import so the class cache is current — required after any `git pull` that adds new
   `class_name` scripts, since skipping it causes parse errors at runtime:

   ```sh
   ./tools/godot.ps1 -Console --headless --editor --quit --path C:\Code\outpost-nova
   ```

2. Launch:

   ```powershell
   Start-Process pwsh -ArgumentList "-NoProfile","-File","C:\Code\outpost-nova\tools\godot.ps1","--path","C:\Code\outpost-nova"
   ```

Then verify the process exists per `.claude/skills/godot-dev/SKILL.md` and report that the game is launching.
