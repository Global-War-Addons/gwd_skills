Русский: [README.md](README.md)

# gwd_skills — "Level and Skills"

A GlobalWar addon: a player level of its own and a tree of 16 skills and 5 masteries. Lua, a config and strings only; one extension-point
function of the base is changed (`artefact_degradation.degrade_factor`; nothing changes without the addon).

## Features

- **Experience.** Kills of enemies (by rank, enemy / neutral / own), of mutants (by kind), the first pick of an artefact, a found
  stash, a capture of a smart, a smart that became your faction's, a repair, a completed task (native and of addons), an
  interrogation of a prisoner (`gwd_prisoners`), turning in patches (`gwd_patches`). Antifarm: the reward for the same kind of
  target in a row falls within a game day (no antifarm in the waves mode: `[antifarm] off_in_modes`). A kill by a
  companion gives nothing.
- **Levels.** 1-50, points per level, a bonus every 10 levels. The level does **not** depend on the `character_rank` of the base.
- **Skills.** 5 branches, 16 skills of 5 ranks (perks on the 3rd and the 5th) and 5 masteries of one step. Ranks 3-5 need a player
  level (10 / 15 / 25); skills of tiers 2 and 3 need ranks of other skills.
  The skills window is the key of the Controls section (`K` by default).
- **Reset** only at the **leader of your own faction**, for money (the price grows with the level and the number of resets). No
  living leader of your faction (dead, leaders off, you are the leader yourself) - no reset.
- **Second queue (needs an engine build with `set_actor_factor`):** Marksman, Gunsmith, Stealth. On a new game version they are
  ordinary skills. On an old one they are shown in the window with the note "needs a new version of the game" and no points can
  be put in them (the option "Show skills of the new version" hides them completely).

## Skills of the second queue (engine multipliers)

The total of every multiplier is the product of the contributions of all ranks and perks (per-rank values - `gwd_skills.ltx`):

| Skill | Per rank | Perk 3 | Perk 5 |
|---|---|---|---|
| Marksman | dispersion -4%, recoil -3% | "Steady hand": -10% more dispersion crouching | "Sniper": +15% firearm damage to the head (bone from `head_bones`) |
| Gunsmith | reload +5%, weapon change +6% | weapon repair kits +10% to the repair gain | "Weapon mechanic": reload +20% more |
| Stealth | visibility -5%, noise of steps and items -6% | crouching: visibility -15% more | the witnesses of looting (`gwd_loot_claim`) see 50% nearer: `value("stealth_witness") = 0.5` |

Engine limit: the reload sound is not sped up. The multipliers are clamped to `0.1..3` in the engine and are not saved.
`gwd_loot_claim` already reads `value("stealth_witness")` (the witness radius x `1 - value`); without the new engine it is 0.

## Skills of the first queue

Melee, Demolitions, Strength, Endurance, Athletics, Toughness, Survival, Medic, Stalker sense, Mechanic, Trade, Leadership,
Diplomacy. Values - `configs\gwd_skills\gwd_skills.ltx`, changed by a DLTX patch `mod_gwd_skills_<name>.ltx`.
The leadership discount on hiring squads is not done yet (needs a change of `dialogs_buy_squads` in the base).
The Mechanic perks (ranks 3 and 5) strengthen the repair bonus: the upgrade discount was dropped - the base does not read it
(`inventory_upgrades.mech_discount` is never called), a change of the base is needed. The squad seats (Leadership) are added by
`gwd_companion_extended` when its squad size option is on, otherwise by `gwd_skills`. The partners read the effects through
`value()`: `gwd_patches` (`trade_patches`), `gwd_prisoners` (`diplomacy_recruit`), `gwd_loot_claim` (`diplomacy_lootfine`,
`stealth_witness`); they also send the events `gwd_patches_on_turnin` (`sI`) and `gwd_prisoners_on_interrogated` (`Is`).

## The tree and the window

The window covers the whole screen with a dark veil. The branches (Combat, Body, Survival, Craft, Social) are columns, the tiers
are rows. Under every icon are the pips of the rank and the buttons "-" / "+". "+" puts a step into a **plan**: nothing is spent
until **Apply**; "-" takes back a planned step (not one another planned step needs); **Clear plan** drops it. A line joins a
skill to the skill of its branch it requires (lit when the requirement is met); a requirement of another branch is in the
description, and the icons a skill requires glow blue when it is chosen or under the cursor.

| Branch | Tier 1 | Tier 2 | Tier 3 (mastery) |
|---|---|---|---|
| Combat | Marksman, Melee | Demolitions (Marksman 2), Gunsmith (Marksman 2 + Mechanic 1) | Veteran (Marksman 3 + Toughness 3 + Survival 3) |
| Body | Strength, Endurance | Toughness (Strength 2 + Endurance 2), Athletics (Endurance 2) | Ghost (Stealth 3 + Athletics 3 + Melee 3) |
| Survival | Survival | Medic (Survival 2), Sense (Survival 2) | Field surgeon (Medic 3 + Survival 3) |
| Craft | Mechanic, Trade | - | Jack of all trades (Mechanic 3 + Gunsmith 3 + Trade 2) |
| Social | Diplomacy, Stealth | Leadership (Diplomacy 2) | Commander (Leadership 3 + Diplomacy 3 + Marksman 2) |

A mastery is one step: 3 points, from level 20. Veteran: below 30% health -25% incoming damage, +10% firearm damage. Ghost: a
knife hit on a target that does not see you x2, sprint +5%. Field surgeon: medical items heal +25% more and stop the bleeding.
Jack of all trades: repair +5%, buying -3%, selling +3%. Commander: companions take another -10% damage, +1 seat in the squad.
Keys of the tree in `gwd_skills.ltx`: `tier`, `slot`, `requires`, and for a mastery `capstone`, `max_rank`, `cost`, `min_level`.
The masteries that need a skill of the second queue are closed on an old engine.

## Options (the "Skills" tab)

Turn the addon on (off by default), the experience multiplier, the level news, "+N experience", antifarm, show the skills of the
new version (works on an old engine only: it hides the skills of the second queue).

## For other addons

`local sk = addons.import("gwd_skills")` (`load_after = gwd_skills` in `addon.ltx`; `sk == nil` without the addon).
`sk.add_xp(amount, source_id, opts)`, `sk.register_source(id, def)`, `sk.award(source_id, key, ctx)`,
`sk.register_modifier(id, fn)`, `sk.unregister(id)`, `sk.level()`, `sk.xp()`, `sk.rank(skill)`, `sk.has_perk(skill, 3|5)`,
`sk.value(effect_id)`. Bus events: `gwd_skills_on_xp` (`sNs`), `gwd_skills_on_level_up` (`I`), `gwd_skills_on_skill_up`
(`sI`), `gwd_skills_on_reset` (empty). A switched-off addon returns `0` / `false`.

## Install and compatibility

The addon folder is `gwd_skills` (id = name). The state is in `addons.state` (block `gwd_skills`, version 1). The modifiers of the
player (weight, run, regeneration) are added **as deltas only** and are taken back on switch-off and in `on_unload`: compatible
with other addons that change the same parameters. The engine multipliers (the second queue) are set as **absolute** values: the
addon is their only owner (the engine resets them to 1 on every load, the addon sets them again); on switch-off and in
`on_unload` all six go back to 1.

## Icons

The skill icons are from [game-icons.net](https://game-icons.net) (license [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)),
recolored to white and converted to DDS: Delapouite (crosshair, biceps, lungs, first-aid-kit, shaking-hands, swiss-army-knife),
Lorc (grenade, sprint, campfire, radar-sweep, spanner, trade, rally-the-troops, medal-skull, scalpel), Skoll (trench-knife,
kevlar-vest, rank-3), John Colburn (pistol-gun), DarkZaitzev (hooded-figure, hooded-assassin).