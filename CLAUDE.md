# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in
this repository.

## What this repo is

A Core Keeper mod that disables item durability loss by Harmony-patching
`PlayerEquipment.ChangeDurabilitySystem.OnUpdate` to skip the original. The skip is
gated by a live in-game **Enabled** toggle exposed through the Mod Settings Menu
framework (which pulls in CoreLib); both are required runtime dependencies. Built
against Pugstorm's official `CoreKeeperModSDK`. Single-target, personal-use,
non-commercial (Pugstorm EULA).

## Build and deploy

```bash
source .envrc           # exports UNITY_BIN, SDK_PATH, MOD_INSTALL_PATH, MOD_NAME, …
../utils/build.sh      # Unity batchmode build; on Darwin auto-runs install-macos.sh
```

Unity Editor must be closed (it locks the project). The build takes ~90 s on a warm
machine. `utils/install-macos.sh` is the macOS-specific deploy step; opt out with
`SKIP_MACOS_INSTALL=1`.

`utils/link.sh` symlinks the repo's `unity/` mirror into `$SDK_PATH/Assets/`: one
**directory** symlink for `unity/DisableDurability/`, plus three file symlinks for the
Assets-level files beside it (`DisableDurability.asset`, `.asset.meta`, `.meta`).
`build.sh` invokes it idempotently on every run, so worktree switches and repo moves
self-heal without manual intervention. Run `link.sh` standalone only when iterating on
the SDK side outside of `build.sh` (e.g. opening the SDK in Unity Editor and wanting
fresh symlinks first).

There are no automated tests. Verification is manual; the gameplay smoke test is "load a
world, mine 30 blocks with a pickaxe, durability bar stays put."

## Publishing to mod.io

`../utils/upload.sh` publishes this mod. It runs the shared Editor class
`CoreKeeperModUtils.CLIPublishHelper.PublishVerified` (symlinked in from `../utils/`, alongside
`CLIBuildHelper`) via Unity batchmode. The publish reads `MOD_REPO_ROOT` (set in
`.envrc`) to locate `CHANGELOG.md`.

- `Editor/DisableDurability.Editor.asmdef` references the mod.io plugin DLL
  via `overrideReferences: true` + `precompiledReferences:
  ["modio.UnityPlugin.dll"]`.
- The published version comes from the topmost `## [x.y.z]` entry of `CHANGELOG.md`;
  bump it before publishing.
- The profile logo is `unity/DisableDurability/Editor/logo.png` (readable,
  uncompressed; min 512×288).
- The real mod ID lives in
  `unity/DisableDurability/Editor/DisableDurability_modio.asset`.
- One-time: log in via the SDK window's "Log in" tab before the first publish.

## Required external setup

- **Unity Editor `6000.0.59f2`** (exact patch version — pinned in the SDK's
  `ProjectVersion.txt`, not the SDK's `README.md` which is one patch behind). Add the
  **Linux Build Support (Mono)** and, on macOS, **Windows Build Support (Mono)** modules
  via Unity Hub.
- **`Pugstorm/CoreKeeperModSDK`** cloned as a sibling at `$SDK_PATH`. The wizard's
  "Create New Mod" + "Update Game Files" + manifest settings
  (`requiredOn=ClientAndServer`) must have been done once.
- **`jq`** and standard macOS userland for `utils/install-macos.sh`.
- **Runtime mod dependencies** — **CoreLib** and **Mod Settings Menu**, both declared
  `required` in the ModBuilderSettings `.asset` (`dependencies:` block) and needed at
  runtime for the in-game Enabled toggle. mod.io pulls both in for subscribers; a local
  dev install must have them present too.

## Architecture

Three runtime classes in the `DisableDurability` namespace, plus the shared editor
helpers symlinked in from `../utils/`:

- **`DisableDurabilityMod` (`IMod`)** — bootstrap. `Init()` does three things:
  `BurstDisabler.DisableBurstForSystem<ChangeDurabilitySystem>()` (Burst-compiled
  `OnUpdate` methods are not patchable by Harmony; this moves the system out of Burst so
  the Prefix can intercept), a **manual `BurstDisabler.AddWorld` pass over
  `World.All`**, and it declares the Mod Settings Menu section —
  `ModSettings.Section(this).Toggle(out var en, "enabled", true).Build()` — then hands
  the resulting handle to `ModConfig.Instance.Bind(en)`.

  The `AddWorld` pass is what made the mod work on a **dedicated server** through CK 1.2. Registering the system only arms the Burst bypass for worlds `BurstDisabler.AddWorld` has already seen, and its sole caller is `ECSManager.StartEcs`, which snapshots the systems registered up to that moment. A 1.2 dedicated server ran `IMod.Init()` *after* `StartEcs`, so that snapshot was taken while the registration was still missing: `OnUpdate` kept running through the Burst path, the Prefix was never reached, and the server reduced durability authoritatively — its ghost snapshot then overwrote the client's correctly patched prediction, which is why the bar dropped in multiplayer while singleplayer was fine (there `Init()` runs before `StartEcs`). Re-running `AddWorld` over the existing worlds closed that gap. A freshly started 1.3.0.5 dedicated server no longer shows the defect — its `StartEcs` runs the loader's `Update` (and with it `Init()`) itself, before the snapshot — and since 1.3 `StartEcs` calls `BurstDisabler.ResetWorlds()` right before its own `AddWorld` loop, so a pass that ran earlier is wiped and re-armed by the game. The pass stays anyway: the SDK promises no ordering, and the mod is still tagged for 1.2. It is harmless where it is not needed, but not because the registry is a set: `AddWorld` only inserts a handle for a world that actually contains the system, and on a client `World.All` at `Init()` time holds leftover conversion worlds, not the ones `StartEcs` later arms. Evidence: `../docs/ck/harmony-and-ecs.md`, § The dedicated-server trap. Moving the call to `EarlyInit()` does **not** work — `TypeManager` is not initialised that early and `DisableBurstForSystem` throws `NullReferenceException`.
- **`NoDurabilityLossPatch` (`[HarmonyPatch]`)** — `Prefix` returning `false` skips
  `ChangeDurabilitySystem.OnUpdate`, which also prevents its two scheduled jobs
  (`ChangeDurabilityOfHeldEquipmentJob`, `ReduceDurabilityOfAllEquipmentJob`) from
  running. `[HarmonyPriority(Priority.Last)]` is a defensive default for coexistence
  with other durability mods.
- **`ModConfig`** — thin adapter over the Mod Settings Menu handle. `enabled` reads the
  live `SettingHandle<bool>.Value` bound in `Init()`, falling back to the default `true`
  only in the brief pre-`Bind` window at load. The singleton getter is source-compatible
  (field → property), so `NoDurabilityLossPatch` still reads
  `ModConfig.Instance.enabled` unchanged. The framework persists the value via CoreLib,
  so the mod's own code touches no `System.IO` — which Pugstorm's RoslynCSharp sandbox
  blocks at runtime. The sandbox's rules are in `../docs/ck/sandbox.md`.
- **Shared editor helpers** (`../utils/CLIBuildHelper.cs`, `CLIPublishHelper.cs`,
  `LocalizationGenerator.cs`, namespace `CoreKeeperModUtils`) — `CLIBuildHelper` wraps
  `PugMod.ModBuilder.BuildMod(...)` and `CLIPublishHelper` drives the mod.io publish,
  both for `unity -batchmode -executeMethod`. They are **not** vendored: `utils/link.sh`
  symlinks them into `unity/DisableDurability/Editor/`, so they compile into the
  editor-only `DisableDurability.Editor` asmdef (a combined runtime+editor asmdef cannot
  reference editor-only types like `ModBuilder`/`ModBuilderSettings`). Mod identity
  comes from `MOD_NAME` in `.envrc`, so one source serves every mod.
  `LocalizationGenerator` compiles the mod's `localization.yaml` (the Mod Settings Menu
  section hint plus the `enabled` toggle label, EN/DE) into the generated localization
  assets under `Localization/Generated/`. The `.cs` symlinks and their Unity-generated
  `.meta` are gitignored (nothing references them by GUID).

`unity/` is the canonical source — a 1:1 mirror of the SDK's `Assets/` tree holding
**every** file the Unity Editor generates for the mod: the `.cs` sources, both `.asmdef`
files, the ModBuilderSettings `.asset`, and all `.meta` files (GUID carriers — versioned
per Unity convention). The SDK clone's `Assets/DisableDurability` is a **directory
symlink** into `unity/DisableDurability/` (created by `utils/link.sh`); because it is a
directory symlink, any file the Editor adds later is captured automatically — nothing
needs wiring up in `link.sh` by hand. Edit in `unity/`; the SDK picks up the change on
the next refresh.

Patch target was identified by inspecting PermaBreak's source under
`mod.io/.../5289/mods/3407304_4384035/Scripts/` (a production mod that does the
inverse). PermaBreak's published source references a method
(`PlayerController.ReduceDurabilityOfEquipment`) that no longer exists in the current
game build; the working target is `PlayerEquipment.ChangeDurabilitySystem.OnUpdate` from
`Pug.Other.dll`. The full reasoning is in `docs/research/permabreak-patch-target.md`.

## macOS / CrossOver — critical operational rules

Pugstorm's loader writes every source-bearing mod — this one, CoreLib and every mod.io
download alike — to `…/AppData/Local/Temp/Pugstorm/Core Keeper/ModLoader/<ModName>/`
before compiling it, and first deletes what the previous launch left there. Under Wine
that delete throws on some launches, and the throw ends the whole load pass: the mod it
hits and every mod after it in load order do not load, with no `CompileFailed` and no
entry among the mods that failed to load. `corekeeper-patch` Patch 1 removes the delete;
re-apply it after every game update (`../CLAUDE.md`, Required setup). Mechanism:
`../docs/ck/platforms.md` § What Wine breaks, and how it looks.

A local build is installed under a fake mod.io id by `utils/install-macos.sh`, so the
client's mod.io loader picks it up. It populates three locations:

1. `mod.io/5289/mods/9999999_1/` — extracted files (mod ID `9999999` is a fake; mod.io's
   real catalog never has it)
2. `<bottle>/users/crossover/AppData/Local/Temp/Pugstorm/Core Keeper/5289/9999999_1.zip`
   — ZIP cache the loader expects
3. `mod.io/5289/state.json` — `subscribedMods += "9999999"` plus a minimal `mods["9999999"]` stub

**Do not open the in-game Mods screen while a fake-ID mod is installed.** Since CK 1.3,
merely opening it syncs the subscription list with mod.io, and `9999999` — which no real
subscription contains — drops out of `subscribedMods`: the mod is no longer loaded,
although its files are still on disk. Pressing **Mod.io** in that screen also deletes
the installed files. Either way, re-run `../utils/build.sh` (which re-populates the three
locations idempotently). Game start and world load do not trigger the sync. Mechanism
and measurement: `../docs/ck/mod-anatomy.md` § The in-game mod menu, and when mod.io is
contacted.

As of 1.1.0 CoreLib and Mod Settings Menu are hard runtime dependencies (they back the
in-game Enabled toggle), so they cannot be parked in `disabledMods` while iterating. As
dependencies they load first, so on an unpatched game a pass that stops at CoreLib
loads none of the three.

The investigation as it stood in 2026-05 is
`docs/research/macos-crossover-wine-workaround.md`; several of its conclusions did not
hold up, and a note at its top says which. The other research notes
(`macos-sdk-steamworks-fix.md`, `permabreak-patch-target.md`) cover one-time fixes
already applied; they are mostly relevant if a fresh SDK clone is set up.

## Conventions

- Commit messages: short subject, imperative, no emoji. Wrap body at ~75 chars.
- Documentation files under `docs/` are English (per the user's global instructions);
  chat answers are German.
- The user prefers `git commit --amend` and `git reset --soft` over fix-up commits while
  a change is in progress on a personal branch. For shared/pushed branches, ask first.
- The user prefers `git rebase` over `git merge` for integrating branches when there are
  real divergent commits. The worktree branch produced by
  `superpowers:using-git-worktrees` is normally fast-forwardable into `main`.
- macOS-specific: GNU `sed`/`find`/`xargs` are on `PATH` (Homebrew). `pgrep -P` and
  `pgrep -x` are unreliable under proctools — prefer `pgrep -f`. `eza` may shadow `ls`;
  use `/bin/ls` if column flags misbehave.

## When picking up work later

1. `source .envrc` — confirm UNITY_BIN, SDK_PATH, MOD_INSTALL_PATH still resolve.
2. Check `git log --oneline | head -5` and `git status` — the project is on `main` with
   the worktree removed; new work should create a new worktree via
   `superpowers:using-git-worktrees`.
3. If the in-game Mods screen has been opened since the last build, run
   `../utils/build.sh` to restore all three locations — even when every file is still
   there, because the visit removes `9999999` from `subscribedMods` in `state.json`.
