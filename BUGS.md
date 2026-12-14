# Bug report: Selindrile GearSwap

**Audited:** upstream `Selindrile/GearSwap` at `919ed7d` (2026-12-06), plus this fork's changes. That's all of `libs/`, the 22 job files in `data/`, and `data/User/User-Globals.lua`, about 21,700 lines. Taink's and Aishteru's active character files got the same checks.

**How:**
- Every file was compiled with Lua 5.1 (Windower's version) and checked for syntax errors.
- The compiled bytecode was used to list every global name each file reads. Any name that nothing defines is `nil` at runtime: GearSwap runs these files in a closed sandbox, so they can't see GearSwap's own internals.
- A search for `not x == y`. Lua reads it as `(not x) == y`, which is always false.
- A search for functions defined twice and for job functions nothing calls.
- Each hit was then read in context to confirm it and to work out what it breaks.

None of these bugs come from the fork's changes; all of them are in upstream. Line numbers refer to the repo as audited, before the fixes.

**Status (2026-12-14):** items 1–12 are fixed in this fork, plus `rune_count` and the SCH argument from item 13. `check_flash()` and `unbridled_ready()` are kept because a gear file might call them. Each fix is marked with a `Taink fork` comment and listed in [CHANGES.md](CHANGES.md).

## Summary

| # | Severity | Where | What happens | Status |
|---|---|---|---|---|
| 1 | Error | `data/GEO.lua:403` | `gs c geo indi` with Entrust up throws a Lua error | Fixed |
| 2 | Error | `data/SCH.lua:595-599` | `gs c elemental endskillchain` always throws a Lua error | Fixed |
| 3 | Error | `libs/Sel-Include.lua:532-533` | `user_target_change` is never called; defining it alone throws a Lua error | Fixed |
| 4 | Error | `libs/Sel-Utility.lua:779, 833` | A blocked job-point spell throws a Lua error instead of the "Abort" message | Fixed |
| 5 | Broken | `libs/Snaps-RngHelper.lua:210` | RngHelper never checks ability recasts | Fixed |
| 6 | Broken | `data/NIN.lua:84, 151` | Mijin Gakure never swaps to Nagi | Fixed |
| 7 | Broken | `data/DRK.lua:198` | Nether Void gear is never equipped for Dark Magic | Fixed |
| 8 | Broken | `libs/Sel-SelfCommands.lua:219` | Auto-stun uses Violent Flourish even when not engaged | Fixed |
| 9 | Broken | `data/DNC.lua:345` | `autostep_engaged_only` is ignored | Fixed |
| 10 | Minor | `data/BST.lua:457` | `PetJob` is never set, so the Warrior TP threshold never applies | Fixed |
| 11 | Minor | `data/NIN.lua:199` | The Dusk kiting set drops the rest of the kiting set | Fixed |
| 12 | Fragile | `data/THF.lua:130, 206`, `data/BST.lua:451, 579` | These job files assume your gear file defines `AmbushMode` / `CorrelationMode` | Fixed |
| 13 | Cleanup | `data/SCH.lua:196`, `data/RUN.lua:256`, `data/PLD.lua:322`, `data/BLU.lua:427` | Unused argument and dead functions | Partly fixed |

Severity:
- **Error** stops the action with a Lua error in the console.
- **Broken** means a feature silently never works.
- **Minor** means the behaviour is slightly wrong.
- **Fragile** means it only breaks for some setups.
- **Cleanup** has no effect on play.

## Details

### 1. GEO: `gs c geo indi` errors when Entrust is up (`data/GEO.lua:403`)

```lua
elseif player.target and not spell.target.type == 'SELF' and player.target.in_party then
```

`spell` doesn't exist inside `job_self_command`, so with Entrust active, a target selected, and no target argument, this errors with *attempt to index global 'spell'*. The `not ... ==` would also always be false even if `spell` existed. The intent is "the target isn't me".

**Fix:** `elseif player.target and player.target.type ~= 'SELF' and player.target.in_party then`

### 2. SCH: `gs c elemental endskillchain` always errors (`data/SCH.lua:595-599`)

The `endskillchain` branch uses `second_spell_id` and `skillchain`, but those are locals of the `wsskillchain` branch above it. In this branch they're `nil`, so the command errors before it does anything.

**Fix:** work out the closing spell for this branch. The helix for the current element is already computed as `helix_id` on line 593. Use that recast, and build the party message from `state.ElementalMode.value`.

### 3. `user_target_change` is never called (`libs/Sel-Include.lua:532-533`)

```lua
if user_target_change then
    if user_job_target_change(target) then return end   -- wrong function
end
```

If a gear file defines only `user_target_change`, this throws *attempt to call a nil value*. If it defines both hooks, `user_job_target_change` runs twice and `user_target_change` never runs.

**Fix:** call `user_target_change(target)` on line 533.

### 4. Blocked job-point spells error instead of aborting (`libs/Sel-Utility.lua:779, 833`)

`can_use()` uses `__raw.lower(...)`. `__raw` is internal to GearSwap and isn't part of the sandbox job files run in, so it's `nil`. This only runs when the game rejects a spell that needs job points (level 100 or higher in `res.spells`, e.g. Aspir III at 550 JP), and you get a Lua error instead of "Abort: You don't have access to ...".

**Fix:** use `res.jobs[...].ens:lower()`.

### 5. RngHelper ignores ability recasts (`libs/Snaps-RngHelper.lua:210`)

```lua
if pending.action_type == 'Ability' and not pending.english == 'Quick Draw' then
```

This is always false, so abilities skip the recast check, the function returns `true`, and RngHelper fires abilities that are still on cooldown. Its "Aborting ... Ability not ready" path never triggers.

**Fix:** `pending.english ~= 'Quick Draw'`.

### 6. NIN: Mijin Gakure never swaps to Nagi (`data/NIN.lua:84, 151`)

`not state.Weapons.value == 'None'` is always false, so the Nagi swap in `job_precast` never runs. The matching unlock in `job_aftercast` (line 151) never runs either.

**Fix:** `state.Weapons.value ~= 'None'` on both lines.

### 7. DRK: Nether Void gear never equipped (`data/DRK.lua:198`)

`(not spell.english == 'Dread Spikes' and ...)` is always false, so `sets.buff['Nether Void']` is never equipped for Dark Magic.

**Fix:** `spell.english ~= 'Dread Spikes'`.

### 8. Auto-stun uses Violent Flourish when not engaged (`libs/Sel-SelfCommands.lua:219`)

`elseif not player.status == 'Engaged' then` is meant to stop the chain before Violent Flourish when you aren't engaged. It's always false, so the chain reaches Violent Flourish, which needs you to be engaged.

**Fix:** `elseif player.status ~= 'Engaged' then`

### 9. DNC: `autostep_engaged_only` ignored (`data/DNC.lua:345`)

`(not player.status == 'Engaged' and autostep_engaged_only)` is always false, so the setting has no effect.

**Fix:** `player.status ~= 'Engaged'`.

### 10. BST: `PetJob` is never set (`data/BST.lua:457`)

`PetJob ~= 'Warrior'` is always true, because nothing assigns `PetJob`. Warrior-type pets get the TP Bonus gear below 2400 TP instead of the intended 1900.

**Fix:** set `PetJob` from the jug pet data when the pet changes, or remove the Warrior case.

### 11. NIN: Dusk kiting set loses the rest of the kiting set (`data/NIN.lua:199`)

`kitingSet = set_combine(idleSet, sets.DuskKiting)`. `idleSet` doesn't exist in this function. `set_combine` skips the `nil`, so the result is only `sets.DuskKiting`.

**Fix:** `set_combine(kitingSet, sets.DuskKiting)`.

### 12. THF and BST rely on states only your gear file defines

`data/THF.lua` reads `state.AmbushMode.value`, and `data/BST.lua` reads `state.CorrelationMode.value`, without checking that they exist. Neither job file creates them; Selindrile's example gear files do. A gear file without them errors on the first melee swing (THF) or ready move (BST).

Taink's and Aishteru's THF and BST files do define them, so this doesn't affect you.

**Fix (compatible):** create defaults in `job_setup`, such as `state.AmbushMode = M(false, 'Ambush Mode')`. The default is only created if the state doesn't exist yet, so a gear file's own definition always wins.

### 13. Cleanup (no effect in game)

- `data/SCH.lua:196` passes an undefined `action` to `apply_grimoire_bonuses`. The function never uses it.
- `data/RUN.lua:256` `rune_count()` reads an undefined `rune_timers` but is never called.
- `data/PLD.lua:322` `check_flash()` and `data/BLU.lua:427` `unbridled_ready()` are never called.

## Checked and fine

- **SMN** looked like it defined `job_pet_aftercast` and `job_self_command` twice. The second copies are inside a `--[[ ... ]]` comment, which the bytecode confirms.
- **Undefined names the libs check for first:** `NonCombatIdleMode`, `ExtraMeleeMode`, `bayld_items` and every optional hook (`user_*`, `job_*`, `extra_*`) are only used after a `nil` check.
- **`gear.*` values** (bullets, obi/cape choices) are meant to come from your gear file.
- **Two functions that look removed upstream:** `get_item_id_by_name` and `wielding` were only moved into a `do ... end` block and are still global.
- **Taink's and Aishteru's active files:** no syntax errors, no `not x == y`, and no undefined names apart from `Skillup`, which `Skillup.lua` defines.

## Fix plan

Every fix above is a few lines, changes no names, and keeps the fork compatible. Items 1–9 are clear-cut. Items 2 and 10 need a small design choice (noted in each), and 12 adds defaults that your gear file can still override.

## Security review (2026-12-14)

**Scope:** every `libs/` and `data/` file in this fork, checked for:
- file, process and code-loading calls (`io`, `os.execute`, `loadstring`, `dofile`);
- every Windower event hook (33);
- every place text could reach `send_command` or `windower.chat.input`;
- packet reads, writes and injections.

**Result:** no vulnerability found. Nothing reads, writes or runs outside files. No chat from other players reaches a command: the only text listener (`libs/Sel-Stahp.lua`, `incoming text`) acts only on Abyssea "The fiend…" system messages. Commands are built from your gear files, game resources and game-assigned names, and other players can't put `;` or `"` into those.

Notes, all opt-in or harmless:

| # | Where | Note |
|---|---|---|
| S1 | `libs/Sel-Utility.lua` (`state.Uninterruptible` = `Full`) | Rewrites your outgoing position packets while casting. Off by default (`Delay`). Not exploitable, but packet editing is the kind of thing that carries terms-of-service risk. |
| S2 | `libs/Sel-Stahp.lua` (`AutoAcceptRaiseMode`, `AutoEngageMode`) | Injects packets to accept any raise offered to you, or to engage a monster that hits you. Both are off by default. A raise is accepted whoever cast it. |
| S3 | `libs/Sel-Include.lua:399` | On Asura, blocks your own tells to Selindrile's character that mention third-party tools. It only reads your outgoing tells to that one name and sends nothing anywhere. |
| S4 | `libs/organizer-lib.lua:117` | Writes a Lua file that the Organizer addon then loads. The writer (`table.tovstring` in Windower's `libs/logger.lua`) escapes `"` but not `\` or newlines. The data is your own item names and augments from game resources, so it isn't exploitable, and the code is Windower's, not this fork's. |
