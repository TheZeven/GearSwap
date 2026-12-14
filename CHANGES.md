# Changes in this fork

This fork tracks [Selindrile/GearSwap](https://github.com/Selindrile/GearSwap) and adds a few fixes and opt-in features on top of it.

**Compatibility:** all new features are off by default. With them off, the fork behaves like upstream apart from the two bug fixes below. No function, state, set or command from upstream is renamed or removed, so existing character and sidecar files work unchanged. Every change in the code is marked with a `Taink fork` comment.

## Bug fixes

| File | Change |
|---|---|
| `data/COR.lua` | A ranged attack with an empty range slot no longer sets `state.CombatWeapon` to `"empty"`. `job_precast` now only copies the range item into `CombatWeapon` when one is equipped. |
| `data/RDM.lua` | The `MeleeBuff` auto-buff list now includes Aquaveil. The other melee lists already had it. |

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

## Keeping up to date with upstream

```
git fetch upstream
git merge upstream/master
```

The changes are small and marked, so merge conflicts should be rare.
