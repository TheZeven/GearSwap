# Changes in this fork

This fork tracks [Selindrile/GearSwap](https://github.com/Selindrile/GearSwap) and adds a few fixes and opt-in features on top of it.

**Compatibility:** all new features are off by default. With them off, the fork behaves like upstream apart from the bug fixes below. No function, state, set or command from upstream is renamed or removed, so existing character and sidecar files work unchanged. Every change in the code is marked with a `Taink fork` comment.

## Bug fixes

| File | Change |
|---|---|
| `data/COR.lua` | A ranged attack with an empty range slot no longer sets `state.CombatWeapon` to `"empty"`. `job_precast` now only copies the range item into `CombatWeapon` when one is equipped. |
| `data/RDM.lua` | The `MeleeBuff` auto-buff list now includes Aquaveil. The other melee lists already had it. |
| `data/GEO.lua` | `gs c geo indi` with Entrust up no longer errors. It now targets your current target when that's a party member other than you. |
| `data/SCH.lua` | `gs c elemental endskillchain` no longer errors. It checks the helix's own recast and closes with it. An unused undefined argument to `apply_grimoire_bonuses` is gone. |
| `libs/Sel-Include.lua` | A gear file's `user_target_change` hook is now called. Before, the code called `user_job_target_change` a second time instead. |
| `libs/Sel-Utility.lua` | A job-point spell you can't use yet now gives the "Abort: You don't have access to" message instead of a Lua error. |
| `libs/Snaps-RngHelper.lua` | RngHelper checks ability recasts again, so it doesn't fire abilities that are on cooldown. |
| `data/NIN.lua` | Mijin Gakure swaps to Nagi as intended. The Dusk kiting set adds to the kiting set instead of replacing it. |
| `data/DRK.lua` | Nether Void gear is equipped for Dark Magic as intended. |
| `libs/Sel-SelfCommands.lua` | Auto-stun no longer tries Violent Flourish when you aren't engaged. |
| `data/DNC.lua` | `autostep_engaged_only` works. |
| `data/BST.lua` | The Warrior-pet TP threshold for ready moves works: the pet's job comes from `pet_info`. A global `PetJob` still overrides it. `job_setup` creates a default `state.CorrelationMode`. |
| `data/THF.lua` | `job_setup` creates a default `state.AmbushMode`. |
| `data/RUN.lua` | `rune_count(rune)` works; it reads `buffactive`. |

Most of these come from the audit in [BUGS.md](BUGS.md). The default states in BST and THF are only placeholders: a gear file's own definition wins, whether it's made before `job_setup` (`user_setup`) or after it (`user_job_setup`).

## Opt-in features

### Strip weapons on a weapon-mode change: `state.StripWeaponsOnSwap`

*Files: `libs/Sel-Include.lua`, `libs/Sel-Utility.lua`, `libs/Sel-SelfCommands.lua`*

When on, changing `state.Weapons` first takes off main and sub, then equips the new weapon set `weapon_swap_delay` seconds later (default 1.5).

This matters when a set moves an item between hands, such as a weapon that is your main hand in one set and your off-hand in another. That kind of swap can fail if it's done in one step. Weapons are only stripped when main or sub actually changes, so a ranged-only change (one gun to another) keeps your TP. If you change modes several times quickly, only the last one is equipped.

```lua
state.StripWeaponsOnSwap:set(true)   -- or: //gs c toggle StripWeaponsOnSwap
weapon_swap_delay = 2                -- optional
```

New: `strip_then_equip_weapons()`, `check_strip_weapons(oldValue)` and the self-command `gs c reequipweapons <token>`, which is used internally.

### Let roll actions bypass RngHelper: `state.RngHelperSkipRolls`

*File: `libs/Snaps-RngHelper.lua`, state in `libs/Sel-Include.lua`*

With RngHelper on, every action goes through its queue. Phantom Roll, Double-Up, Snake Eye, Fold, Crooked Cards, Random Deal, Wild Card and Cutting Cards were cancelled and fired on your next `/ra`, by which time they're out of date or on recast. When this option is on, those actions skip the queue and everything else still goes through RngHelper. The list is `rnghelper_roll_actions`.

```lua
state.RngHelperSkipRolls:set(true)   -- or: //gs c toggle RngHelperSkipRolls
```

### COR Rostam Roll: `state.RostamRoll`

*File: `data/COR.lua`*

Rostam Path C gives Phantom Roll +8, but only in the main hand. When this option is on:

- Phantom Roll and Double-Up put `gear.RostamRollMain` (default `"Rostam"`) in your main hand.
- Your weapon set goes back on `rostam_roll_return_delay` seconds (default 4) after the last roll action. It uses the strip helper above, whether or not `StripWeaponsOnSwap` is on.
- A Double-Up inside that window keeps Rostam on, so a roll plus its double-ups only swap once each way.
- If your current set already has Rostam in the main hand, nothing changes.
- If Rostam is your off-hand, the off-hand becomes `gear.RostamRollOffhand` for the roll (default `empty`).

Changing the main hand costs TP.

```lua
state.RostamRoll:set(true)           -- or: //gs c toggle RostamRoll
gear.RostamRollOffhand = "Blurred Knife"
rostam_roll_return_delay = 4
```

### Unbind keys on unload: `unbind_on_unload`

*Files: `libs/Sel-Include.lua`, `data/User/User-Globals.lua` (commented-out example)*

Windower's Lua API can't read the bind table, so before this a job's binds stayed active after a job change unless the next job bound the same key. The fork now records every `bind` sent through `send_command` (and forgets keys sent to `unbind`). With `unbind_on_unload = true` in a Globals file, `file_unload` unbinds all of them, so each job starts with only its own binds plus the Globals ones, which are bound again on load.

```lua
unbind_on_unload = true   -- in <Name>-Globals.lua or User-Globals.lua
```

`gs c binds` lists the keys the current file has bound and what each one runs. It works whether the option is on or off.

Limits: only binds made through the gear environment's `send_command` are recorded; `windower.send_command('bind ...')` is not. A key bound outside GearSwap (for example in init.txt) and then bound again by a gear file ends up unbound rather than restored, because there's no way to read its old command.

New: `unbind_tracked_keys()`, `handle_binds()` and the `tracked_binds` table.

## Keeping up to date with upstream

```
git fetch upstream
git merge upstream/master
```

The changes are small and marked, so merge conflicts should be rare.
