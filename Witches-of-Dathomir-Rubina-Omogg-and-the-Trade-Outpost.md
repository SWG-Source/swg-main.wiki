← [Witches of Dathomir (2010-2011): how it worked on live](Witches-of-Dathomir)

# The prologue: Omogg, the Trade Outpost and Rubina

The prologue went live in GU18.2 (4 November 2010). It is the entry to all of WoD: Omogg's Representative at the Dathomir Trade Outpost sends the player on two sightseeing trips, the second ends at the witch Rubina, and Rubina's repeatable tasks build the player's standing until a clan accepts them.

Most of this page comes from the 2011 client's quest tables and conversation string tables (grade **client-data**). SOE's patch notes confirm the outline but give no numbers. Where the order of conversation branches had to be inferred, that is marked.

## Path through the prologue

1. Talk to **Omogg's Representative** in the Trade Outpost (waypoint 552,6,3074). No prerequisite (`WOD-R001`, primary/high).
2. **Walkabout** 1 (`wod_prologue_walkabout_01`): take holograms of Dathomir at scenic spots, return to the representative.
3. **Walkabout** 2 (`wod_prologue_walkabout_02`): more scenic holograms, return to the representative, then "Meet the Mysterious Witch" at Rubina's camp.
4. Talk to **Rubina** (-3177,21,3184). This completes walkabout 2 and opens her task menu.
5. Repeat Rubina's three task types (herbs, enemies, wisdom). Each turn-in helps one clan.
6. At full standing, ask Rubina about it; she refers you to Saik (NS) or Vurlene (SM). See [Clans and trust](Witches-of-Dathomir-Clans-and-Trust).

Omogg is a Drackmarian warlord (SOE news, Oct-Nov 2010); his representative is "hiring explorers".

## Omogg's Representative

The representative's conversation uses the SOE string table `conversation/wod_omogg_rep.stf` (27 keys). The branch order below is reconstructed from the SOE keys and the quest tasks (grade client-data/medium, `WOD-R002`):

| When | Representative says | Result |
|---|---|---|
| Never started | offer of "easy credits" (`s_19`) | accept → `wod_prologue_walkabout_01` |
| Walkabout 1 return task active | `s_6` → player `s_12` | signal `returnToRep01`, then offer of a second trip (`s_36`) → `wod_prologue_walkabout_02` |
| Walkabout 2 return task active | `s_23` → player `s_24` | signal `returnToRep02` |
| Walkabout 2 return done | `s_4` | end |
| Either walkabout in progress | `s_17` | end |
| Walkabout 1 done, 2 not taken | `s_42` | offer of the second trip |

A 2020 community QA report (dsrc#100) saw the representative offer the "second trip" at first contact on a test server; that is a server bug, not live behaviour.

### The walkabouts

Both are level 80, solo, category "Witches of Dathomir Prologue", combat quest XP. The gray witch (client template `object/mobile/shared_dressed_gray_witch.iff`, whose name keys resolve to Rubina) speaks to the player during the trips through Mindspeech comms (`sound/pl_force_illusion.snd`).

| Quest | Stops (client waypoints) |
|---|---|
| Walkabout 1 | Great Falls (3055,19,1366); Great Plains (4747,115,2399); Crashed Spaceship (5702,122,1937), where the hologram line notes it is not the Chu'unthor; back to the representative (552,6,3074) |
| Walkabout 2 | Singing Mountain floating bridge (-800,124,4123); Lush Jungle in Spider Clan territory (-1800,36,5104); Red Rock Outcrop above the Nightsister stronghold (-4128,149,115); back to the representative (558,6,3073); Mysterious Witch (-3177,21,3184) |

## Rubina

Rubina stands at her camp at **-3177,21,3184** with two herb storage baskets, one for each clan. The research is inconsistent on what the baskets are: the reconstruction requirements cite templates `basket_rubina_ns` / `basket_rubina_sm`, but a later full client extraction found no client file named "basket" and links the basket signals only by name to the `wod_themepark` herb-storage furniture templates (grade C). The `basket_rubina_*` objects are among those the community integration branch added. Treat the basket object identity as open. Her conversation table, `conversation/wod_rubina.stf`, has 99 keys in the 2011 client. Its text is byte-identical to the copy SWG-Source added to `clientdata` in 2018 and to a 2020 client-assets commit labelled "final day WoD conversation scripts".

Community reports (SWG Source Discord, 2020) describe two live presentation details that no SOE text confirms: each basket had a red or blue glow with a thin low mist, and the baskets stood on a particular side of Rubina. Treat both as unverified.

A 2020 eyewitness report (dsrc#99) says Rubina had **no** Silver Claw elite guards on live; dsrc#102 says rancors, Nightsisters and gaping spiders did not spawn around her lake on live. Both are secondary.

### Conversation flow

The table below is how the research wired SOE's keys. Lines and signals are client data; the order of the first-match conditions is inferred.

**Start of conversation (first match wins):**

| Condition | Rubina | Next |
|---|---|---|
| Walkabout 2 "speak with Rubina" step active | `s_20` | player `s_22` sends `speakWithRubina` (completes walkabout 2) |
| Herb quest waiting at the NS basket step | `s_43` → `s_45` | turn-in for NS |
| Herb quest waiting at the SM basket step | `s_47` → `s_49` | turn-in for SM |
| Rancor or spider quest waiting for an NS turn-in | `s_35` → `s_37` | turn-in for NS |
| Rancor or spider quest waiting for an SM turn-in | `s_39` → `s_41` | turn-in for SM |
| Outcast quest waiting for an NS report | `s_27` → `s_29` | turn-in for NS (pairing inferred from the text) |
| Outcast quest waiting for an SM report | `s_31` → `s_33` | turn-in for SM |
| Any prologue task in progress, not at a turn-in | `s_147` ("busy") | end |
| Walkabout 2 complete | `s_66` with three options | tasks (`s_68`), information (`s_104`), standing (`s_154`) |
| Anyone else | `s_206` | end |

What Rubina says immediately after the first meeting is not in the data. The research used `s_66` plus the task menu (X12). An earlier draft used `s_8`, which in SOE's table is actually a polite rejection; `s_8`, `s_148` and `s_152` have no known place in the tree.

**Task menu** (`s_68` → `s_70`): explain the tasks (`s_72`), herbs (`s_88`), enemies (`s_92`), wisdom (`s_96`). The explanations (`s_175`-`s_188`) each lead back to the matching task offer.

**Information** (`s_104` → `s_106`): eight lore branches, each ending the conversation. One of them (`s_167`) says the tasks can be repeated many times.

**Standing** (`s_154`): the answers are listed on [Clans and trust](Witches-of-Dathomir-Clans-and-Trust).

### Turn-ins and signals

Each turn-in sends the quest's own wait signal. SOE's signal names are kept exactly, including the typo `selectBasketSiging`.

| Turn-in | Signal | Collection counter (max 5) |
|---|---|---|
| Herbs, NS basket | `selectBasketNightsister` | `wod_prologue_ns_herb_01` |
| Herbs, SM basket | `selectBasketSiging` | `wod_prologue_herb_01` |
| Rancor teeth / spider emblems for NS | `waitForRubinaNightsisterRancor` / `...Spider` | `kill_rancors_01` / `kill_spiders_01` |
| Rancor teeth / spider emblems for SM | `waitForRubinaSingingRancor` / `...Spider` | same |
| Outcast persuaded for NS | `wod_outcast_nightsister_win_2` | `nightsister_outcasts_01` |
| Outcast persuaded for SM | `wod_outcast_singing_win_2` | `singing_outcasts_01` |

The six counters (client collection rows, max 5, clear on complete) are covered on [Collections, badges and crafting](Witches-of-Dathomir-Collections-Badges-and-Crafting). Mapping them to turn-ins is inferred from the slot names.

## Rubina's three task types

| Task | Quest | Details (client tables) | Reward |
|---|---|---|---|
| **Herbs** "Toil and Trouble" | `wod_prologue_herb_gathering` (level 85, solo) | Gather 3 each of five herbs: Rinor, Redweed, Greybush, Ongmuel, Lesset. Store them in the NS or SM basket, then talk to Rubina. | 2,000 credits and `item_wod_pro_herb_reward_jar` (a seed jar) |
| **Enemies** | `wod_prologue_kill_rancor` "Eliminate the Mutant Rancors" or `wod_prologue_kill_spider_clan` "Eliminate members of the Spider Clan" (level 85) | 5 Rancor Teeth (75% drop) from mutant rancors near -5536,3968, or 5 Spider Clan Emblems (50% drop) near -1887,5723. Which of the two Rubina gives is not in the data; a 50/50 choice is assumed (X1). | one of three toys: `item_wod_malkloc_toy`, `item_wod_shear_mite_toy`, `item_wod_reptilian_flyer_toy` |
| **Wisdom** "Hearts and Minds" | `wod_outcast_1` .. `wod_outcast_7` (level 85) | Find an outcast witch and persuade her toward one clan, then report to Rubina. Which outcast is chosen is not in the data (uniform choice assumed, X2). | one of four WoD scene paintings |

The client names seven herbs (adding Remmy and Forest Mushroom), but the journal asks for five. Community QA in 2020 saw a counter advance 1/5 after one full round, which fits "rounds completed" rather than "herb types". The role of the extra two names is unknown.

Outcast locations: 866,132,1095; -1000,116,862; -2597,131,4952; 1482,131,3515; 1125,135,-1022; -856,147,2788; -7121,364,2933.

HF18.3 changed the kill-task journal text to say the waypoint marks a general region, not a spawn point.

### Repeating tasks

Every prologue questlist row has `ALLOW_REPEATS=0`, yet Rubina says the tasks can be repeated many times. A server therefore has to clear a completed prologue quest before granting it again (`WOD-R022`). HF19.2 also fixed cases where deleting a quest from the journal blocked retaking it.

### Rubina's follow-on quests

GU19's notes tease "new plans" from Rubina for people who worked for her before. In the client this is the Clan Mother's data-cylinder chain (patch_57, Rubina keys `s_159`-`s_195`, `WOD-R054` primary/medium):

| Quest | Title | Summary |
|---|---|---|
| `wod_rubina_chest` | The Package | Bring Rubina the old data cylinder the Clan Mother gave you. |
| `wod_left_behind` | Left Behind | Retrieve a data-cylinder cache from the Temple of the Stars (5269,121,165; cache 5227,87,223) for Rubina. Rewards an outcast painting and WoD tokens. |

Client items include `wod_rubina_chest`, "an unusual chest".

## How SWG-Source master compares

Master after PR #430 has the full prologue: Omogg, Rubina, both baskets, the outcasts and the two referral quests (`datatables/questlist/quest/wod_rubina_goto_ns.tab` and siblings).

- `script/conversation/wod_rubina.java` grants the herb quest (line 232), picks rancor or spider with `rand(0, 100) > 50` (lines 236-245), picks a random outcast with `rand(1, 7)` (line 248) and grants Left Behind (line 330). These match the research's assumed X1/X2.
- **String keys differ from SOE's table.** The master script reads 104 named keys such as `npc_status_full_nightsister` (around lines 894-903) and no numbered `s_NNN` key. SOE's 2011 `wod_rubina.stf` uses numbered keys. So master depends on the matching string table from its client-assets companion PR (client-assets#31), not the SOE table. Whether that table carries SOE's exact text was not checked here.
- 2020 QA (dsrc#108) reported the storage basket not updating correctly on that era's test server.

See [SWG-Source comparison](Witches-of-Dathomir-SWG-Source-Comparison) for the history of community Rubina scripts and their known defects.
