← [Witches of Dathomir (2010-2011): how it worked on live](Witches-of-Dathomir)

# Appendix: combat data

Client data for the 15 WoD combat actions and the boss-design claims built on them. The action rows come from the shutdown client's `combat_data` and `command_table`; the claims come from a survey of every resolved client entry. Grades: **A** verbatim client data, **B** decoding of client structure, **C** a link inferred from names or from baseline server source, **D** unknown. See [Creatures, bosses and the Spiderclan](Witches-of-Dathomir-Creatures-Bosses-and-Spiderclan) for the reading.

## The 15 actions (`combat_data`, grade B for values)

All are new rows relative to the older SWG-Source data, all in `defaultCooldownGroup`, all server-only.

| Action | Damage | Cost | Range | Client command row | Other |
|---|---|---|---|---|---|
| `wod_bleed` | addedDamage 2500, percentAddFromWeapon 1, dotIntensity 600, dotDuration 8 | - | - | group defaultCooldownGroup, cooldown 0 s, hook wod_bleed | hit ATTACK, attack SINGLE_TARGET, buff sp_healing_reduction |
| `wod_ambush` | percentAddFromWeapon 1 | - | - | group defaultCooldownGroup, cooldown 2 s, hook wod_ambush | hit ATTACK, attack SINGLE_TARGET |
| `wod_chain_cleave` | addedDamage 2000, percentAddFromWeapon 1 | - | coneLength 4 | group defaultCooldownGroup, cooldown 0 s, hook lelli_chain_cleave | hit ATTACK, attack AREA_PROGRESSIVE |
| `wod_summon_dead` | addedDamage 203 | actionCost 225 | - | group defaultCooldownGroup, cooldown 0 s, hook wod_summon_dead | hit NON_ATTACK, attack SINGLE_TARGET |
| `wod_avoid_damage` | percentAddFromWeapon 1 | actionCost 10 | - | group defaultCooldownGroup, cooldown 0 s, hook wod_avoid_damage | hit NON_ATTACK, attack SINGLE_TARGET, buff wod_avoid_damage |
| `wod_agony` | addedDamage 1000, dotIntensity 400, dotDuration 5 | actionCost 10 | maxRange 48 | group defaultCooldownGroup, cooldown 0 s, hook wod_agony | hit ATTACK, attack SINGLE_TARGET, buff wod_agony |
| `wod_force_drain` | addedDamage 1500, minDamage 1, maxDamage 1 | actionCost 10 | maxRange 48, maxRangeOverloaded 48 | group defaultCooldownGroup, cooldown 0 s, hook wod_force_drain | hit DELAY_ATTACK, attack SINGLE_TARGET |
| `wod_cripple` | addedDamage 1000, percentAddFromWeapon 1 | actionCost 10 | - | group defaultCooldownGroup, cooldown 0 s, hook wod_cripple | hit ATTACK, attack SINGLE_TARGET, buff wod_cripple |
| `wod_stun` | addedDamage 1000, percentAddFromWeapon 1 | actionCost 10 | - | group defaultCooldownGroup, cooldown 0 s, hook wod_stun | hit ATTACK, attack SINGLE_TARGET, buff wod_stun |
| `wod_force_run` | - | actionCost 150 | - | group defaultCooldownGroup, cooldown 0 s, hook wod_force_run | hit NON_ATTACK, attack SINGLE_TARGET, buff wod_force_run |
| `wod_poison_dart` | addedDamage 1695, percentAddFromWeapon 1 | actionCost 10 | maxRangeOverloaded 48 | group defaultCooldownGroup, cooldown 0 s, hook wod_poison_dart | hit ATTACK, attack SINGLE_TARGET, buff wod_poison_dot |
| `wod_poison_shock` | addedDamage 1695, percentAddFromWeapon 1 | actionCost 10 | maxRangeOverloaded 48 | group defaultCooldownGroup, cooldown 0 s, hook wod_poison_shock | hit ATTACK, attack SINGLE_TARGET, buff wod_poison_root |
| `wod_rancor_boss_mutation` | percentAddFromWeapon 1 | - | - | group defaultCooldownGroup, cooldown 0 s, hook wod_rancor_boss_mutation | hit NON_ATTACK, attack SINGLE_TARGET, buff wod_rancor_mutation |
| `wod_spider_queen_spawn` | percentAddFromWeapon 1 | - | - | group defaultCooldownGroup, cooldown 0 s, hook wod_spider_queen_spawn | hit NON_ATTACK, attack SINGLE_TARGET |
| `wod_undead_spawn` | percentAddFromWeapon 1 | - | - | group defaultCooldownGroup, cooldown 0 s, hook wod_undead_spawn | hit NON_ATTACK, attack SINGLE_TARGET |

## Boss-design claims (50 of 96)

The other 46 claims are row-hash checks of the client combat and buff rows and are omitted.

| ID | Topic | Grade | Source | Statement |
|---|---|---|---|---|
| STACK-wod_agony | stack | B | client:buff | wod_agony: MAX_STACKS 1, DURATION 30, EFFECT1 action_burn 25.0. |
| STACK-wod_avoid_damage | stack | B | client:buff | wod_avoid_damage: MAX_STACKS 1, DURATION 10, EFFECT1 expertise_dodge 75.0. |
| STACK-wod_cripple | stack | B | client:buff | wod_cripple: MAX_STACKS 1, DURATION 8, EFFECT1 movement 0. |
| STACK-wod_force_run | stack | B | client:buff | wod_force_run: MAX_STACKS 1, DURATION 3, EFFECT1 slope_move 5.0. |
| STACK-wod_poison_dot | stack | B | client:buff | wod_poison_dot: MAX_STACKS 5, DURATION 20, EFFECT1 dot_poison 300.0. |
| STACK-wod_poison_root | stack | B | client:buff | wod_poison_root: MAX_STACKS 1, DURATION 4, EFFECT1 movement 0. |
| STACK-wod_rancor_mutation | stack | B | client:buff | wod_rancor_mutation: MAX_STACKS 10, DURATION -1, EFFECT1 combat_divide_damage_taken 5.0. |
| STACK-wod_stun | stack | B | client:buff | wod_stun: MAX_STACKS 1, DURATION 3, EFFECT1 movement 0. |
| STACK-wod_decompose | stack | B | client:buff | wod_decompose: MAX_STACKS 1, DURATION 3600, EFFECT1 dot_acid 800.0. |
| STACK-wod_rancor_razor_claws | stack | B | client:buff | wod_rancor_razor_claws: MAX_STACKS 5, DURATION -1, EFFECT1 expertise_strikethrough_chance 15.0. |
| STACK-wod_rancor_super_strength | stack | B | client:buff | wod_rancor_super_strength: MAX_STACKS 5, DURATION -1, EFFECT1 expertise_damage_all 15.0. |
| STACK-wod_adaptive_biology | stack | B | client:buff | wod_adaptive_biology: MAX_STACKS 5, DURATION -1, EFFECT1 dot_reduction_all 25.0. |
| STACK-wod_lethal_reflexes | stack | B | client:buff | wod_lethal_reflexes: MAX_STACKS 5, DURATION -1, EFFECT1 expertise_critical_niche_all 15.0. |
| STACK-wod_unstoppable_attack | stack | B | client:buff | wod_unstoppable_attack: MAX_STACKS 5, DURATION -1, EFFECT1 combat_glancing_blow_reduction 100.0. |
| MOB-RANCOR-NAME | mob | A | client:creature_names | The client names creature wod_mutant_rancor_boss "a Corrupted Rancor Mutation". |
| MOB-QUEEN-NAME | mob | A | client:creature_names | The client names wod_spider_queen_boss "Spiderclan Queen Mother", wod_spider_queen_consort and wod_spider_queen_guard. |
| WAVE-RANCOR | wave | A | client quest tables | wod_kyrisa_boss_fight T2 is a wave_event_player whose wave 1 primary target is wod_mutant_rancor_boss. |
| WAVE-QUEEN | wave | A | client quest tables | wod_queen_mother_boss_fight T2 spawns wod_spider_queen_boss with 3 wod_spider_queen_guard in wave 1. Wave 3 sets NUM_GUARDS 3 but names no guard template. |
| WAVE-SISTER | wave | A | client quest tables | wod_themepark_first_sister_boss_fight T1 is a wave_event_player whose wave 1 primary target is wod_first_sister. |
| STORY-REANIMATE | summon | A | client conversation tables | The wod_ghost_witch conversation says a Voidsister "hunts other witches and then reanimates their corpses". |
| TPL-REANIMATED | summon | A | client templates | The client holds object/mobile/shared_wod_reanimated_slave_01..13 and shared_wod_reanimated_witch_01..13. |
| NAME-REANIMATED | summon | A | client:creature_names | Creature-name keys reanimated_slave_lvl_80 and reanimated_witch_lvl_80 exist. |
| CMD-DONOR-SUMMON | summon | B | client:command | wod_summon_dead carries characterAbility sm_summon_smuggler. Reading that as a row copied from the smuggler summon is an inference; it is not evidence that the action summons smugglers. |
| STRING-POISON | mob | A | client:ui_buff | wod_poison_dot displays as "Spiderclan Poison". |
| ASSIGN-RANCOR-MUTATION | mob | C | client:combat | wod_rancor_boss_mutation (self buff wod_rancor_mutation, icon buffs.wod_mutant_rancor) belongs to wod_mutant_rancor_boss. Name link only. |
| ASSIGN-RANCOR-BUFFS | mob | C | client:buff | wod_rancor_razor_claws and wod_rancor_super_strength belong to the rancor boss. Name link only; no action row applies them. |
| ASSIGN-QUEEN-SPAWN | mob | C | client:combat | wod_spider_queen_spawn belongs to wod_spider_queen_boss. Name link only. |
| ASSIGN-POISON | mob | C | client:ui_buff | wod_poison_dart (applies wod_poison_dot, "Spiderclan Poison") and probably wod_poison_shock are Spiderclan abilities. String link; the specific mobs are D. |
| ASSIGN-UNDEAD | summon | C | client conversation tables | wod_undead_spawn and wod_summon_dead raise the reanimated_slave/witch creatures and are used by the Voidsister who reanimates witches (Huntress, by conversation order). Inferred; the two actions are not distinguished by any client data. |
| SPAWN-QUEEN-TARGET | summon | C | client:creature_names | wod_spider_queen_spawn spawns wod_spider_queen_consort or wod_spider_queen_guard. Candidates by name; quest waves already spawn the guards, which leaves the consort as the likelier target. |
| ASSIGN-wod_bleed | mob | D | client:combat | Which mobs use wod_bleed is unknown: no client link to a mob. |
| ASSIGN-wod_ambush | mob | D | client:combat | Which mobs use wod_ambush is unknown: no client link to a mob. |
| ASSIGN-wod_chain_cleave | mob | D | client:combat | Which mobs use wod_chain_cleave is unknown: no client link to a mob ("Brutal Cleave" names no creature). |
| ASSIGN-wod_avoid_damage | mob | D | client:combat | Which mobs use wod_avoid_damage is unknown: no client link to a mob. |
| ASSIGN-wod_agony | mob | D | client:combat | Which mobs use wod_agony is unknown: no client link to a mob. |
| ASSIGN-wod_force_drain | mob | D | client:combat | Which mobs use wod_force_drain is unknown: no client link to a mob. |
| ASSIGN-wod_cripple | mob | D | client:combat | Which mobs use wod_cripple is unknown: no client link to a mob. |
| ASSIGN-wod_stun | mob | D | client:combat | Which mobs use wod_stun is unknown: no client link to a mob. |
| ASSIGN-wod_force_run | mob | D | client:combat | Which mobs use wod_force_run is unknown: no client link to a mob. |
| ASSIGN-wod_poison_shock | mob | D | client:combat | Which specific mobs use wod_poison_shock is unknown; only its applied buff is Spiderclan-adjacent by name. |
| ASSIGN-THREE-BUFFS | mob | D | client:buff | Which boss uses wod_adaptive_biology, wod_lethal_reflexes and wod_unstoppable_attack is unknown. No action row applies them and their names name no creature. |
| ASSIGN-DECOMPOSE | mob | D | client:buff | wod_decompose (DURATION 3600, dot_acid 800, state 38) has no client link to a mob or action. |
| SPAWN-PARAMS | summon | D | client:combat | The client gives no summon count, template, lifetime or leash for the three spawn actions; the rows carry only standard action fields. |
| STACK-TRIGGERS | stack | D | client:buff | When a boss gains a stack of the 5-stack buffs, and how often wod_rancor_boss_mutation fires, is not client data. Server script and AI profile data decide this. |
| ENGINE-STACK-ADD | stack | C | server source:addBuff | Baseline CreatureObject::addBuff adds stacks to an existing buff and clamps at the table MAX_STACKS. |
| ENGINE-STACK-MULT | stack | C | server source:buff_handler | Baseline buff_handler multiplies effect value by stack count in attribPercentAdd, skillAdd and armorBreakAdd handlers. combat_divide_damage_taken maps to the skill handler (effect_mapping.tab), so 10 stacks of wod_rancor_mutation would give 50 if this baseline holds. movementAddBuffHandler has no such multiply. |
| ENGINE-AI-CLEAR | stack | C | server source:buff_lib | Baseline removes AI buffs at combat end unless AI_REMOVE_ON_COMBAT_END is 0; all 14 WoD buffs have the flag at 1, so a boss loses its stacks when combat ends. |
| ENGINE-PROFILE | mob | C | server source:ai_profiles | The server mechanism for assigning abilities is creatures.tab primary_weapon_specials naming an ai_combat_profiles.tab row with action, use-time, chance and once/infinite columns (precedent heroic_axkva_lelli_hi, which uses lelli_chain_cleave). |
| ENGINE-WAVE | wave | C | server source:wave | The wave controller script reads PRIMARY_TARGET_WAVE_, GUARDS_SPAWNED_WAVE_ and NUM_GUARDS_WAVE_ columns. |
| ENGINE-HANDLER | summon | B | server source:actions | wod_summon_dead, wod_spider_queen_spawn and wod_undead_spawn run only combatStandardAction in the baseline server source. |

## Parameters no client source gives

An implementation has to choose all of these and should label each choice as invented: the ability list per mob; use time, chance and once/infinite per ability; boss and add creature rows (level, difficulty, HP, armour, damage, loot); which template `wod_spider_queen_spawn` creates; summon count per use; summon lifetime, despawn on boss death, leash and spawn radius; mutation cadence (timer or HP trigger); which triggers grant the 5-stack boss buffs and how many stacks; which boss holds the three unassigned buffs; what applies `wod_decompose`; and the Queen Mother's wave-3 guard template.
