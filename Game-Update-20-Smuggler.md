← [Game Update 20 (2011) and its hotfixes](Game-Update-20)

# GU20: Smuggler expertise revamp (20.0) and spice crafting (20.1)

Game Update 20 reworked the Smuggler expertise tree: several boxes were unlinked from their prerequisites, Meager Fortune and Wretched Fate shrank to one 50-point box, stat boxes could reach 100, Enhanced Precision and Enhanced Luck became Enhanced Agility and Enhanced Strength, Illegal Pistol Modules became Illegal Weapon Modules (working with melee), and several costs, cooldowns and durations changed. Smuggler expertise was reset. Hotfix 20.1 then let Smugglers craft "unstable" buffs (spices) with a Food Crafting Tool; they cannot be experimented on or made multi-use, they stack in inventory, and each needs one Domestics Trader component.

**SWG-Source master still has the 2010 values for almost all of this.** Only the Spot a S\*cker debuff (no player removal, 12 s), the Scoundrel set bonus and the profession reset (via a blanket respec bump) match live. The Dec 2011 client datatables carry the post-GU20 values for most lines, so most of the revamp is a datatable import. Where the client value is known it is given as "Dec 2011 client: ...".

Paths are under `sku.0/` in [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc) at master `3ed6a44e8`; `skills.tab`, `expertise.tab`, `command_table.tab`, `combat_data.tab` and `buff.tab` are in `sys.shared/compiled/game/datatables/`. The grade column is explained on [Appendix: Sources and Grading](Game-Update-20-Appendix-Sources-and-Grading); "R" means the client data is concrete enough to rebuild from.

## Expertise changes (20.0)

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence on master | qa-testing |
|---|---|---|---|---|---|---|
| GU-20.0-008 | 20.0 | Announces expertise updates for Smugglers and Medics. | announcement; not testable | N/A | Header line. | - |
| GU-20.0-041 | 20.0 | Feeling Lucky is no longer linked to Easy Money. Dec 2011 client: parent is the tree root. | mechanic; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `skills.tab:1826` still requires `easy_money_2`. | [#723](https://github.com/SWG-Source/qa-testing/issues/723) |
| GU-20.0-042 | 20.0 | Scandal no longer requires Ploy. | mechanic; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `skills.tab:1830` still requires `ploy_2`. | [#723](https://github.com/SWG-Source/qa-testing/issues/723) |
| GU-20.0-043 | 20.0 | False Hope is no longer linked to Smooth Move. | mechanic; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `skills.tab:1853` still requires `smooth_move_4`. | [#723](https://github.com/SWG-Source/qa-testing/issues/723) |
| GU-20.0-044 | 20.0 | Meager Fortune becomes a single box costing 50 points. | balance; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `expertise.tab:238-239`: two boxes. | [#723](https://github.com/SWG-Source/qa-testing/issues/723) |
| GU-20.0-045 | 20.0 | Wretched Fate becomes a single box costing 50 points. | balance; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `expertise.tab:248-249`: two boxes. | [#723](https://github.com/SWG-Source/qa-testing/issues/723) |
| GU-20.0-046 | 20.0 | Poor Prospect gives a 25/50 damage decrease. Dec 2011 client: rank 2 value 25. | balance; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `skills.tab:1794-1795`: 20/20. | [#723](https://github.com/SWG-Source/qa-testing/issues/723) |
| GU-20.0-047 | 20.0 | Idiot Proof Plan is no longer linked to Lined Pockets. | mechanic; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `skills.tab:1796` still has parent `lined_pockets_2`. | [#723](https://github.com/SWG-Source/qa-testing/issues/723) |
| GU-20.0-048 | 20.0 | Illegal Pistol Modules are renamed Illegal Weapon Modules and work with melee weapons. Dec 2011 client: `sm_modify_pistol_1..3` valid weapons PISTOL,MELEE. | mechanic; T; 2010: ABSENT, high, i2, c3, R | PARTIAL | The buff rows `buff.tab:782-784` carry the melee mods (final-day buff import `c63996b5f`), but `command_table.tab:463` still has `validWeapon=PISTOL`, so the melee part cannot be used. The rename is a client string. | [#723](https://github.com/SWG-Source/qa-testing/issues/723) |
| GU-20.0-049 | 20.0 | Pistol Whip and Blaster at your Side are unlinked. | mechanic; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `skills.tab:1856` still linked. | [#723](https://github.com/SWG-Source/qa-testing/issues/723) |
| GU-20.0-050 | 20.0 | Narrow Escape is slightly faster. | balance; T; 2010: ABSENT, medium, i2, c0 | ABSENT | `movement.tab:176-179` `sm_narrow_escape_1..4` boosts 10/15/20/25 (2010 values). `movement.tab` is server-only, so the client gives no target value. | [#723](https://github.com/SWG-Source/qa-testing/issues/723) |
| GU-20.0-051 | 20.0 | The Spot a S\*cker debuff cannot be removed. | mechanic; T; 2010: ABSENT, high, i2, c2, R | PRESENT | `buff.tab:728-755` `DISPELL_PLAYER=0`. | [#722](https://github.com/SWG-Source/qa-testing/issues/722) |
| GU-20.0-052 | 20.0 | Idiot Proof Plan gives 3/6% damage reduction. Dec 2011 client: rank 2 value 3. | balance; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `skills.tab:1796-1797`: 2/2. | [#722](https://github.com/SWG-Source/qa-testing/issues/722) |
| GU-20.0-053 | 20.0 | Switcheroo adds Critical Hit Reduction. Dec 2011 client: `expertise_critical_hit_reduction=1` per box. | balance; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `skills.tab:1768`: `glancing_blow_melee_defense` only. | [#722](https://github.com/SWG-Source/qa-testing/issues/722) |
| GU-20.0-054 | 20.0 | Break the Deal costs less action. Dec 2011 client: 1500 (was 2000). | balance; T; 2010: ABSENT, high, i1, c2, R | ABSENT | `combat_data.tab:489`: 2000. | [#722](https://github.com/SWG-Source/qa-testing/issues/722) |
| GU-20.0-055 | 20.0 | Shoot First has a shorter cooldown. Dec 2011 client: 30 s (was 60). | balance; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `command_table.tab:433-437`: 60. | [#722](https://github.com/SWG-Source/qa-testing/issues/722) |
| GU-20.0-056 | 20.0 | Spot a S\*cker lasts 4 seconds longer (8 to 12 s). | balance; T; 2010: ABSENT, high, i2, c2, R | PRESENT | `buff.tab:728-755`: 12. | [#722](https://github.com/SWG-Source/qa-testing/issues/722) |
| GU-20.0-057 | 20.0 | Stat modifiers can go up to 100. | balance; T; 2010: ABSENT, high, i2, c2, R | ABSENT | Rank 3 and 4 rows (`enhanced_precision/luck_3-4`, `easy_money/ploy_3-4`) do not exist. | [#722](https://github.com/SWG-Source/qa-testing/issues/722) |
| GU-20.0-058 | 20.0 | Enhanced Precision becomes Enhanced Agility. | mechanic; T; 2010: ABSENT, high, i2, c3, R | ABSENT | `skills.tab:1755-1756`: `precision_modified`. | [#722](https://github.com/SWG-Source/qa-testing/issues/722) |
| GU-20.0-059 | 20.0 | Enhanced Luck becomes Enhanced Strength. | mechanic; T; 2010: ABSENT, high, i2, c3, R | ABSENT | `skills.tab:1761`: `luck_modified`. | [#722](https://github.com/SWG-Source/qa-testing/issues/722) |
| GU-20.0-060 | 20.0 | The Scoundrel armour set reduces action cost, scaling with the number of pieces worn. | balance; T; 2010: ABSENT, low, i2, c2, R | PRESENT | `buff.tab:1389-1391` `set_bonus_smuggler_dps_1..3` `expertise_action_all` 2/4/6. | [#722](https://github.com/SWG-Source/qa-testing/issues/722) |
| GU-20.0-061 | 20.0 | Smuggler expertise is reset by this update. | mechanic; T; 2010: ABSENT, medium, i2, c0 | PRESENT (indirectly) | `datatables/expertise/respec_version.tab` sets every profession to 5 (blanket bump `d6d7d5c24`, 2021-01-09, not tied to GU20). | [#722](https://github.com/SWG-Source/qa-testing/issues/722) |

## Spice crafting (20.1)

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence on master | qa-testing |
|---|---|---|---|---|---|---|
| GU-20.1-003 | 20.1 | Smugglers can craft buffs, described as unstable. | mechanic; T; 2010: ABSENT, high, i3, c3, R | ABSENT | No `draft_schematic/spices/*_s01` schematics; `skills.tab:81-98` grant no spice schematics. | [#729](https://github.com/SWG-Source/qa-testing/issues/729) |
| GU-20.1-004 | 20.1 | Smuggler buffs are made with a Food Crafting Tool. | mechanic; T; 2010: ABSENT, medium, i2, c1 | ABSENT | As GU-20.1-003. | [#729](https://github.com/SWG-Source/qa-testing/issues/729) |
| GU-20.1-005 | 20.1 | These buffs cannot be experimented on or made multi-use, but they stack in inventory. | mechanic; T; 2010: ABSENT, medium, i2, c1 | ABSENT | As GU-20.1-003. | [#729](https://github.com/SWG-Source/qa-testing/issues/729) |
| GU-20.1-006 | 20.1 | Every Smuggler buff needs one component made by a Domestics Trader. | mechanic; T; 2010: ABSENT, medium, i2, c1 | ABSENT | As GU-20.1-003. | [#729](https://github.com/SWG-Source/qa-testing/issues/729) |

## Notes for implementers

- **Most lines are datatable edits** against the Dec 2011 client's `skills`, `expertise`, `command_table`, `combat_data` and `buff` tables, plus the matching profession-wheel rows. Import them together: changing a parent link without the reset leaves players with boxes they could not now buy.
- **Illegal Weapon Modules (GU-20.0-048)** is a half-import on master: the buff carries melee mods that the command cannot reach until `validWeapon` includes MELEE.
- **Stat modifiers to 100 (GU-20.0-057)** need new rank 3 and 4 rows. Converting Enhanced Precision/Luck (058, 059) without them caps smugglers at 50.
- **Narrow Escape (GU-20.0-050)** has no client target value; any new speed is a guess unless another source gives one.
- **Spice crafting (20.1)** needs new schematics, schematic groups and skill grants. The client data is detailed enough to rebuild from, but the ingredients, complexity and the "unstable" side effect values are not in the notes.
