← [Witches of Dathomir (2010-2011): how it worked on live](Witches-of-Dathomir)

# Creatures, rancors, bosses and the Spiderclan

This page covers WoD's NPCs and creatures, the three group bosses, the 15 WoD combat abilities and 14 buffs in the client, and what is (and is not) known about boss stats and loot.

The short version: **the client establishes names, buff values, stack limits and how bosses are brought in, but not which mob uses which ability, nor any boss stats or loot rates.** Every boss number in circulation comes from community code with no recorded source.

## Story NPCs

The 2011 client has 27 WoD conversation tables (`wod_*`). Four belong to the prologue (Omogg's representative, Rubina, the two door keepers). The other 23 are:

- the seven outcasts `wod_outcast_01` .. `wod_outcast_07`;
- per clan: sage, vendor, witch_food (culinarian) and rancor tamer (Diax for NS, Zideera for SM);
- `wod_gethzerion` and `wod_klee` (the Clan Mothers);
- `wod_first_sister`, `wod_second_sister`, `wod_third_sister`;
- `wod_queen_mother`, `wod_kyrisa`, `wod_ghost_witch`.

The client has 20 outcast templates (10 gray-outcast forms for 7 quests; which form goes with which outcast is not in the data). Rubina's template is the "gray witch". **The client has no template for Saik**, so any server must choose an appearance for her. The spider-cave heralds (Azzenaj, Leandra) are pre-WoD templates; the two clan herbalists are in the WoD trees under names without "wod".

One known mix-up: the 2011 dialogue of the rancor "herald" is spoken by a Nightsister, but the SWG-Source baseline spawned a Singing Mountain tamer there.

## Creatures named by the quests

| Creature | Where | Used by |
|---|---|---|
| Mutant rancors | near -5536,3968 (prologue), Rancor Cave (-4227,26,-2089) | prologue enemies task (5 teeth, 75% drop), The Whole Truth |
| Spider Clan members | Spider Clan territory near -1887,5723 | prologue enemies task (5 emblems, 50% drop), Outlaws |
| Bolma | wild | hunting quests |
| Malkloc Plainswalkers | wild | offerings for the Voidsister Huntress (HF19.1) |
| Wild rancors (Gnarled, Rancor, Pygmy, Youth) | wild | Soothe the Savage Beast |
| Spiderclan Acolytes (`spider_nightsister_initiate`) | spider cave (-1217,120,6261) | ...And Found |
| Obfuscatrixes | breeding cave entrance | Everybody Hates the Spiderclan |
| Reanimated slaves and witches (`reanimated_slave_lvl_80`, `reanimated_witch_lvl_80`; 13 forms each) | Howling Crag village, sister encounters | Sisters of the Void |

Eyewitness QA reports from 2020 (dsrc#102, #106, #126) describe spawns that were *not* on live: rancors, Nightsisters and gaping spiders around Rubina's lake, a Silver Claw elite on top of an outcast, and doubled pirates and Nightsisters at the NS stronghold.

A community report (SWG Source Discord, 2020) says Nightsister NPCs did not get the abilities they gained in WoD on community servers, and that end-of-live client files show those abilities existed.

## The three bosses

| Boss | Client name | Encounter | Brought in by |
|---|---|---|---|
| `wod_mutant_rancor_boss` | "a Corrupted Rancor Mutation" | Kyrisa's experiment, trapped in the Cave of Mutations (SOE caption: being trapped in a cave makes it very angry) | `wave_event_player` task in "The Greater Good", from `wod_rancor_cage` |
| `wod_spider_queen_boss` | "Spiderclan Queen Mother" | Spiderclan breeding cave; also the Matron, `wod_spider_queen_consort` and `wod_spider_queen_guard` | "The Hunting Party", wave 1: the queen plus 3 guards, from `wod_spider_eggs`. Wave 3 sets 3 guards but names no guard template. |
| `wod_first_sister` | (Huntress) | altar encounter | "Group Event - First Sister", wave 1 |

All of the above is client data (grade A). The other two sisters are fought through altar scripts in community code; how they were triggered on live is not in the client.

### Patch history

- **HF19.2:** the Mutant Rancor boss now drops loot correctly; boss quests can be retaken; all group members get updates when a boss fight starts; some witch special abilities tweaked (no values).
- **HF19.3:** boss quests update correctly.

### What is not known

- Boss HP, armour, damage, level and difficulty.
- Loot tables and drop rates. SOE only says the rancor boss "will now correctly drop loot".
- Which abilities each mob uses, how often, and how summons behave.
- Altar cooldowns and respawn times.

Community code supplies values for some of these. The SWG-Source boss script `wod_mutant_rancor_combat.java` gives the rancor 618,125 HP and a 5% / 15% / 15% chance of three armour-schematic drops. The research found **no provenance** for either: no SOE note, client file or recorded live observation backs them. Any server that uses them is choosing, not restoring.

## Combat abilities (15) and buffs (14)

The shutdown client's `command_table` has **15 WoD commands**, all server-only (`fromServerOnly 1`), failing through `failSpecialAttack`:

`wod_agony`, `wod_ambush`, `wod_avoid_damage`, `wod_bleed`, `wod_chain_cleave`, `wod_cripple`, `wod_force_drain`, `wod_force_run`, `wod_poison_dart`, `wod_poison_shock`, `wod_rancor_boss_mutation`, `wod_spider_queen_spawn`, `wod_stun`, `wod_summon_dead`, `wod_undead_spawn`.

Their `combat_data` rows (damage, cost, range, applied buff) are in [Appendix: combat data](Witches-of-Dathomir-Appendix-Combat-Data). These are the **first actual numbers for WoD abilities**; HF19.2 says abilities were tweaked but gives no values. Graded B (client data with no dated patch note).

Points to watch:

- `wod_chain_cleave` uses the script hook `lelli_chain_cleave`, whose handler reads the Lelli row, so the `wod_chain_cleave` row's own values are present but unread unless a server changes that.
- `wod_summon_dead` carries `characterAbility sm_summon_smuggler`. That looks like a copied row; it does not mean the ability summons smugglers.
- Display names cross over: `wod_bleed` shows as "Ambush" and `wod_ambush` as "Stealth". Do not assign abilities by display name.

### Boss buffs and stack limits

From the client buff table (grade B). Duration -1 means until removed.

| Buff | Max stacks | Duration (s) | Effect |
|---|---|---|---|
| `wod_rancor_mutation` ("Mutated Skin") | 10 | -1 | `combat_divide_damage_taken` 5 |
| `wod_rancor_razor_claws` | 5 | -1 | strikethrough chance 15 |
| `wod_rancor_super_strength` | 5 | -1 | damage 15 |
| `wod_adaptive_biology` | 5 | -1 | `dot_reduction_all` 25 |
| `wod_lethal_reflexes` | 5 | -1 | critical 15 |
| `wod_unstoppable_attack` | 5 | -1 | glancing-blow reduction 100 |
| `wod_poison_dot` ("Spiderclan Poison") | 5 | 20 | `dot_poison` 300 |
| `wod_decompose` | 1 | 3600 | `dot_acid` 800 |
| `wod_agony` | 1 | 30 | `action_burn` 25 |
| `wod_avoid_damage` | 1 | 10 | dodge 75 |
| `wod_cripple` | 1 | 8 | movement 0 |
| `wod_stun` | 1 | 3 | movement 0 |
| `wod_poison_root` | 1 | 4 | movement 0 |
| `wod_force_run` | 1 | 3 | slope move 5 |

Display names confirmed for a specific buff: "Mutated Skin" (`wod_rancor_mutation`) and "Spiderclan Poison" (`wod_poison_dot`). The client's UI buff strings also include Adaptive Biology, Mental Agony, Precognition, Crippled, Force run, Lethal Reflexes, Paralyzing Poison, Razor Claws, Unnatural Strength, Shattered Mind and Unstoppable Attack; most map to a buff by obvious name, but the research did not tie each one.

All 14 buffs have `AI_REMOVE_ON_COMBAT_END = 1`, so a boss loses its stacks when combat ends. Under the baseline server's buff code, stacks add up to the cap and skill effects multiply by stack count, so 10 stacks of `wod_rancor_mutation` would give 50 (grade C: baseline engine behaviour, not proof of live).

No client data says when a boss gains stacks or how often the mutation fires (D). Six of the boss buffs (`razor_claws`, `super_strength`, `adaptive_biology`, `lethal_reflexes`, `unstoppable_attack`, `decompose`) have no applying action anywhere in the client.

### Which mob uses what

| Ability or buff | Linked to | Grade |
|---|---|---|
| `wod_rancor_boss_mutation`, `wod_rancor_mutation` | the Corrupted Rancor Mutation | C (name) |
| `wod_rancor_razor_claws`, `wod_rancor_super_strength` | the rancor boss; nothing applies them | C (name) |
| `wod_spider_queen_spawn` | the Queen Mother; likely spawns the consort, since quest waves already bring the guards | C (inference) |
| `wod_poison_dart` (and probably `wod_poison_shock`) | Spiderclan; which mobs is unknown | C (string) |
| `wod_undead_spawn`, `wod_summon_dead` | the Voidsister who "reanimates their corpses" (the ghost witch's dialogue) | C |
| the other ten actions and four buffs | nothing in the client | D |

The client ships no table that assigns abilities to mobs. A byte search of every text-bearing client entry (208,467 entries) found the 15 names only as actions. On the server side, abilities are assigned through `creatures.tab` `primary_weapon_specials` naming an `ai_combat_profiles.tab` row (the Axkva Min/Lelli heroic is the precedent).

## The Spiderclan

- Antagonists of both clans; SOE's TC notes asked "Who are the Spiderclan?".
- Prologue: Spider Clan Emblems (50% drop) in Spider Clan territory near -1887,5723.
- Theme park: Outlaws (kill Spiderclan), Lost and ...And Found in the spider cave (-1217,120,6261), Everybody Hates the Spiderclan, and the Queen Mother boss in the breeding cave.
- The **breeding cave** (`thm_all_cave_s03_damprock.pob`, cells r1-r29, patch_56) exists as a template, but **no client buildout places it**. Its real position on live is unknown, which leaves the Matron and the spider eggs (cell r27) without a known home.
- "...And Found" respawns: a 2021 community report (SWG Source Discord) said only named mobs respawned in the cave and lower rooms desynchronised. A community dsrc commit (`6d29a28cd`) added seven `spider_nightsister_initiate` spawns (600 s, cells r2-r6) to `ep3_spider_nightsister_cave.tab`. That is a server repair, not live data.
- Community reports (SWG Source Discord, 2018 and 2020) say the Spiderclan cave spawns dropped three DNA types (Razor Angler, Spiderclan Consort, Queen) on community servers.

## How SWG-Source master compares

On master after PR #430 (`sku.0/sys.server/compiled/game/script/theme_park/wod/wod_mutant_rancor_combat.java`):

- `HP_WOD_RANCOR = 618125` (line 34) and the schematic drop rolls at lines 202-227 (1-5 NS bracer, 6-20 SMC bicep, 21-35 SMC bracer, i.e. 5/15/15%). PR #430 adds logging but keeps the original probabilities. These values have no live provenance.
- `buffStartTime` is a `static` field (line 35), shared by every instance of the script in one class loader, so two concurrent rancor bosses can disturb each other's buff timing.
- On entering combat the boss pulls every player within 250 m (line 45), while later target recovery uses a 104 m radius (`MAX_DISTANCE`, line 31). The live aggro radius is unknown.
- Buff timing uses `REPEAT_TIME = 45` and `OFFSET_TIME = 15` (lines 32-33). These are community choices.

PR #430 also says it repairs Spiderclan cave population and respawn blockers and adds an administrator-only WoD test terminal with quest-neutral boss encounters. Not checked in game here.
