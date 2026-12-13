← [Game Update 20 (2011) and its hotfixes](Game-Update-20)

# GU20: Medic expertise revamp (20.0) and Drag Corpse (20.1)

Game Update 20 reworked the Medic expertise tree: a new area-effect heal-over-time, Bacta Burst; pistol support for Deuterium Rounds, Burst and the renamed Weapon Accuracy; Poison Knuckle changed to an acid damage-over-time; stat boxes up to 100; Energy and Kinetic Armor turned into innate armour; tier moves; buffs detached from the Field Survival tree; and many action-cost changes. Medic expertise was reset. Hotfix 20.1 then removed Drag Corpse from the expertise tree and granted it from the profession wheel at level 10.

**SWG-Source master still has the 2010 values for most of this.** It matches live on Doom (20%), Flurry snare duration (10 s) and the profession reset; Bacta Burst exists as command rows but nothing grants it. The Dec 2011 client datatables carry the post-GU20 values for most lines; where known they are given as "Dec 2011 client: ...".

Paths are under `sku.0/` in [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc) at master `3ed6a44e8`; `skills.tab`, `expertise.tab`, `command_table.tab`, `combat_data.tab` and `buff.tab` are in `sys.shared/compiled/game/datatables/`. The grade column is explained on [Appendix: Sources and Grading](Game-Update-20-Appendix-Sources-and-Grading).

## Requirements

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence on master | qa-testing |
|---|---|---|---|---|---|---|
| GU-20.0-062 | 20.0 | Drag Corpse is no longer linked to Bacta Concentration. (Superseded by 20.1-009 and -010.) | mechanic; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `skills.tab:1989`, `expertise.tab:412`: `expertise_me_drag` still under the HoT duration box. | [#721](https://github.com/SWG-Source/qa-testing/issues/721) |
| GU-20.0-063 | 20.0 | Doom chance rises to 20%. | balance; T; 2010: ABSENT, medium, i2, c2, R | PRESENT | `buff.tab:1370` `set_bonus_medic_utility_b_3`: 20. | [#721](https://github.com/SWG-Source/qa-testing/issues/721) |
| GU-20.0-064 | 20.0 | New Bacta Burst, a separate area-effect heal-over-time ability. | mechanic; T; 2010: ABSENT, high, i3, c3, R | PARTIAL | `command_table.tab:1934-1936` and `combat_data.tab:1305-1307` have `me_hot_ae_1..3` (`361f35325`, `88c2e39c5`, 2020-12-23), but nothing grants them (`skills.tab:194` grants `me_hot_1` only) and no `me_hot_ae` script handler was found. The ability is unreachable. | [#721](https://github.com/SWG-Source/qa-testing/issues/721) |
| GU-20.0-065 | 20.0 | Flurry's snare is stronger. | balance; T; 2010: ABSENT, medium, i2, c0 | ABSENT | `movement.tab:198` `me_cranial_smash_1` snare 25 (2010 value). `movement.tab` is server-only, so the client gives no target value. | [#721](https://github.com/SWG-Source/qa-testing/issues/721) |
| GU-20.0-066 | 20.0 | Flurry's snare lasts longer. Dec 2011 client: 10 s (was 7). | balance; T; 2010: ABSENT, high, i2, c3, R | PRESENT | `buff.tab:1193` `me_cranial_smash_1`: 10. | [#721](https://github.com/SWG-Source/qa-testing/issues/721) |
| GU-20.0-067 | 20.0 | Electrolyte Drain costs less action. Dec 2011 client: -15 (was -30). | balance; T; 2010: ABSENT, high, i1, c2, R | ABSENT | `combat_data.tab:318`: -30. | [#721](https://github.com/SWG-Source/qa-testing/issues/721) |
| GU-20.0-068 | 20.0 | Poison Knuckle becomes an acid damage-over-time. | mechanic; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `combat_data.tab:265` `expertise_poison_knuckle_proc` dot type `poison`. | [#721](https://github.com/SWG-Source/qa-testing/issues/721) |
| GU-20.0-069 | 20.0 | Carbine Accuracy becomes Weapon Accuracy and works with pistols. Dec 2011 client adds `expertise_damage_weapon_2`. | mechanic; T; 2010: ABSENT, high, i2, c3, R | ABSENT | `skills.tab:2036-2039`: `weapon_1` only. The rename is a client string. | [#721](https://github.com/SWG-Source/qa-testing/issues/721) |
| GU-20.0-070 | 20.0 | Deuterium Rounds work with pistols (CARBINE,PISTOL). | mechanic; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `command_table.tab:232`: CARBINE. | [#721](https://github.com/SWG-Source/qa-testing/issues/721) |
| GU-20.0-071 | 20.0 | Burst works with pistols (CARBINE,PISTOL). | mechanic; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `command_table.tab:261-265`: CARBINE. | [#720](https://github.com/SWG-Source/qa-testing/issues/720) |
| GU-20.0-072 | 20.0 | Enhance Precision, Agility and Strength move to tier 2. | mechanic; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `expertise.tab:458,472,490`: tier 1. | [#720](https://github.com/SWG-Source/qa-testing/issues/720) |
| GU-20.0-073 | 20.0 | Enhanced Armor moves to tier 3 and links to Increased Armor. Dec 2011 client: parent `energy_armor_4`. | mechanic; T; 2010: ABSENT, high, i2, c3, R | ABSENT | `expertise.tab:491-494`: tier 2; `skills.tab:2068`: no parent. | [#720](https://github.com/SWG-Source/qa-testing/issues/720) |
| GU-20.0-074 | 20.0 | All Medic buffs are detached from the Field Survival tree. | mechanic; T; 2010: ABSENT, medium, i2, c2, R | ABSENT | `skills.tab:2062,2072,2077` still chained. | [#720](https://github.com/SWG-Source/qa-testing/issues/720) |
| GU-20.0-075 | 20.0 | Rheumatic Calamity's hit/miss chance changes. Dec 2011 client: hit modifier 5000 (was 1000). | balance; T; 2010: ABSENT, high, i2, c3, R | ABSENT | `combat_data.tab:340`: 1000. | [#720](https://github.com/SWG-Source/qa-testing/issues/720) |
| GU-20.0-076 | 20.0 | Reckless Stimulation restores more action and drains less health. | balance; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `combat_data.tab:341-346`: 2010 values. | [#720](https://github.com/SWG-Source/qa-testing/issues/720) |
| GU-20.0-077 | 20.0 | Serotonin Purge costs less action. Dec 2011 client: -15 (was -38). | balance; T; 2010: ABSENT, high, i1, c2, R | ABSENT | `combat_data.tab:353`: -38. | [#720](https://github.com/SWG-Source/qa-testing/issues/720) |
| GU-20.0-078 | 20.0 | Serotonin Boost costs less action. Dec 2011 client: -15 (was -21). | balance; T; 2010: ABSENT, high, i1, c2, R | ABSENT | `combat_data.tab:352`: -21. | [#720](https://github.com/SWG-Source/qa-testing/issues/720) |
| GU-20.0-079 | 20.0 | Revive abilities cost less action. | balance; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `combat_data.tab:347-351` (`me_rv_*`): 2010 values. | [#720](https://github.com/SWG-Source/qa-testing/issues/720) |
| GU-20.0-080 | 20.0 | Stat modifiers can go up to 100. Dec 2011 client: 25 per box. | balance; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `skills.tab:2031-2066`: 10/10/10/20. | [#720](https://github.com/SWG-Source/qa-testing/issues/720) |
| GU-20.0-081 | 20.0 | Energy Armor and Kinetic Armor become innate armour. Dec 2011 client: `expertise_innate_protection_all=225`. | mechanic; T; 2010: PARTIAL, medium, i2, c2, R | PARTIAL | `skills.tab:2068-2076`: kinetic/energy 150 plus all 75 (2010 values). | [#720](https://github.com/SWG-Source/qa-testing/issues/720) |
| GU-20.0-082 | 20.0 | Medic expertise is reset by this update. | mechanic; T; 2010: ABSENT, medium, i2, c0 | PRESENT (indirectly) | `respec_version.tab` medic = 5 (blanket bump `d6d7d5c24`, 2021-01-09). | [#720](https://github.com/SWG-Source/qa-testing/issues/720) |
| GU-20.1-009 | 20.1 | Drag Corpse is removed from the Medic expertise tree. | mechanic; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `skills.tab:1989`, `expertise.tab:412`: still a box. | [#726](https://github.com/SWG-Source/qa-testing/issues/726) |
| GU-20.1-010 | 20.1 | The profession wheel grants Drag Corpse at level 10. Dec 2011 client: `class_medic_phase1_04` commands include `me_drag_1`. | mechanic; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `skills.tab:187`: no `me_drag_1`. | [#727](https://github.com/SWG-Source/qa-testing/issues/727) |

## Later changes

Model-assisted catalogue links (unreviewed): GU-20.0-062 is removed by GU-20.1-009 (high confidence) and replaced by GU-20.1-010 (high).

## Notes for implementers

- **Bacta Burst (GU-20.0-064)** needs a grant on the profession wheel or expertise tree plus a script handler before the existing rows do anything.
- **Innate armour (GU-20.0-081).** The note gives no number. The Dec 2011 client uses a single `expertise_innate_protection_all=225`; master keeps 150 typed plus 75 all.
- **Flurry snare strength (GU-20.0-065)** has no client target value (`movement.tab` is server-only).
- **Drag Corpse.** Apply 20.1-009 and 20.1-010 together; otherwise players get the command twice (wheel plus expertise box), or not at all.
