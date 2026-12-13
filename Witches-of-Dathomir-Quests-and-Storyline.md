← [Witches of Dathomir (2010-2011): how it worked on live](Witches-of-Dathomir)

# Theme park quests and storyline (GU19)

GU19 (14 December 2010) opened the theme park: storyline quests and tasks for each clan, crafting quests, group boss events and Rubina's follow-on chain. SOE's notes name only a handful of quests (those that later needed fixes). The full list comes from the 2011 client: **59 WoD quest tables**, of which 14 belong to the prologue and 45 to the theme park. All 59 are listed with waypoints and rewards in [Appendix: quest roster](Witches-of-Dathomir-Appendix-Quest-Roster).

SOE's December 2010 producer note says the theme park was repeatable and had routes for combat, traders and entertainers, plus optional fishing. Quests were mostly level 85-90 and solo; the three boss events were group quests.

## Story outline

As told by SOE's GU19 teaser, gallery captions and the quest text:

- Clan scouts sent to investigate a disturbance in Dathomir's aura have not returned (**Recon**). The source is the ghost of Clan Mother Amaya Kymeri of the ruined Howling Crag Clan, whose last three members have become the undead **Sisters of the Void**.
- The player lays the three sisters to rest (**Confirmed Dead**, **This Place is Death**, **Dead is Dead**) and reports to their own Clan Mother (**The Last Recruit**).
- The Clan Mother gives the player an old data cylinder; Rubina wants to see it (**The Package**), which leads to **Left Behind** at the Temple of the Stars.
- In parallel: what is mutating the rancors (**The Whole Truth**, ending at Kyrisa's Corrupted Rancor Mutation in the Cave of Mutations), who the Spiderclan are (**Lost**, **...And Found**, **Everybody Hates the Spiderclan**, ending at the Spiderclan Queen Mother), and how to charm a rancor (**Soothe the Savage Beast**).

SOE's April 2011 producer letter frames the whole update as a follow-on to the 2009 Death Troopers outbreak.

## Quest chains by type

Quest names are the client journal titles. Each clan has its own copy of most chains (NS / SM), with a different quest giver.

### Daily-life and profession quests

| Chain | NS quest / giver | SM quest / giver | Notes |
|---|---|---|---|
| Fishing: catch five fish | Nightsister Fishing / Kais | Fishing for the Singing Mountain / Vhaunda | No item reward in the table. |
| Hunting bolma meat | Hunting Bolma for the Nightsisters / Kais | Hunting Bolma for the Singing Mountain Clan / Vhaunda | Token reward. |
| Herbs | Nightsisters' Toil and Trouble (stronghold herbalist, -4103,131,-138) | Singing Mountain Clan's Toil and Trouble (herbalist, 139,432,4476) | Herb jar reward. A "Return to the Herbalist" quest fires if you take too long. HF19.2 moved the NS version to the right journal section. The NS row is level 5 in the client table, the SM row level 90. |
| Rancor taming (entertainer) | Soothe the Savage Beast / Diax | Soothe the Savage Beast / Zideera | Tame a wild rancor and lead it to the clan corral. Only Gnarled Rancors, Rancors, Pygmy Rancors and Rancor Youths qualify. Social quest (entertainer route). |
| Repair the altars (trader) | Repair the Altar of Inner Calm / Dominance / Wisdom / Power (Nightsister Sage) | Repair the Altar (x4) (Singing Mountain Clan Sage) | Crafting quests at four damaged altars. See [Collections, badges and crafting](Witches-of-Dathomir-Collections-Badges-and-Crafting). |

HF19.2 stopped the trader and entertainer quests from giving combat XP. How the right XP type was routed is not documented.

### Combat chains

| Chain | NS | SM | Notes |
|---|---|---|---|
| A Tale of Two Clans | kill SM members, for Gethzerion | kill NS members, for Aujante K'lee | |
| Outlaws | kill Spiderclan, for Gethzerion | kill Spiderclan, for K'lee | |
| Recon | for Gethzerion | for K'lee | Leads to the disturbance (-6850,440,-4897) and the Ghost Witch. |
| The Whole Truth (two parts) | Mistress of the Rancor Fath H'ray | Rancor Handler Izaryx | Part 1: blood samples from mutated rancors in the Rancor Cave (-4227,26,-2089). Part 2: the Cave of Mutations (1823,42,1993). |
| Lost / ...And Found | Spell Weaver Leandra | Arch Witch Azzenaj | Missing initiates; a Nightcloak spell in the spider cave (-1217,120,6261) blocks seeking spells. HF19.2 added a waypoint back to the cave entrance during "Cause a Distraction". |
| Everybody Hates the Spiderclan | Spell Weaver Leandra | Arch Witch Azzenaj | Find the obscured location (-190,114,308), stop the obfuscation. HF19.2 added cave-return waypoints. |

### The Sisters of the Void

| Quest | Target | Place | Notes |
|---|---|---|---|
| Confirmed Dead (`wod_sister1`) | Voidsister Huntress, Naija Kymeri | Hunting Hut (-5039,8,-2768), altar (-4841,135,-2938) | Distract her with an offering of her favoured prey. HF19.1 made Malkloc Plainswalkers count as offerings; HF19.2 fixed the waypoints. |
| This Place is Death (`wod_sister2`) | Voidsister Warrior, Denkra Kymeri | Howling Crag Clan village (-3572,88,-6017) | Stage a mock invasion of her village. |
| Dead is Dead (`wod_sister3`) | Voidsister Spellweaver, Thestriel Kymeri | her lair (-3255,30,-3703) | Rewards the Singing Mountain mask schematic. |
| The Last Recruit (`wod_ns_ghost_reward` / `wod_sm_ghost_reward`) | report to Gethzerion / K'lee | | Follows the three sisters. |

SOE's gallery captions add: the Huntress is the youngest sister and has her own hunting grounds; the Warrior ("Second Sister of the Void") reanimates witch corpses; the Spellweaver fights alongside a reanimated witch; the Howling Crag village is being reanimated.

### Group boss events

| Quest | Boss | Place | Reward |
|---|---|---|---|
| Group Event - The Greater Good (`wod_kyrisa_boss_fight`, `_ns`) | Kyrisa, then the Corrupted Rancor Mutation | Cave of Mutations (entrance 1823,42,1993; Kyrisa at 1726,-36,2141, cell r11) | 4,000 credits, token 3 |
| Group Event - The Hunting Party (`wod_queen_mother_boss_fight`, `_ns`) | Spiderclan Matron, then the Spiderclan Queen Mother | Breeding cave (entrance -190,114,308; Matron -137,55,227; Queen -114,54,209) | 4,000 credits, token 2 |
| Group Event - First Sister (`wod_themepark_first_sister_boss_fight`) | "the Huntress Dai-Jara" in the quest text | altar (waypoint 0,0,0 in the table) | 4,000 credits, `item_outbreak_undead_blackwing_crystal` |

These are level 90 group quests. Bosses arrive through `wave_event_player` tasks. HF19.2 and HF19.3 fixed group members not getting updates, boss quests not updating, and players being unable to retake boss quests. Details are on [Creatures, bosses and the Spiderclan](Witches-of-Dathomir-Creatures-Bosses-and-Spiderclan).

The First Sister quest text calls the boss "Huntress Dai-Jara" while the Confirmed Dead quest names the Huntress "Naija Kymeri". Both strings are SOE's; the research did not resolve the difference.

## Patch-note requirements for the theme park

Each hotfix line became a requirement. Paraphrased; requirement IDs refer to [Appendix: requirements](Witches-of-Dathomir-Appendix-Requirements).

| ID | Patch | Requirement |
|---|---|---|
| WOD-R030 | GU19 | Storyline quests and tasks for each clan. |
| WOD-R031 | GU19, HF19.5 | Clan vendors with specialty items; more stock in HF19.5. |
| WOD-R032 | GU19 | New collections and badges. |
| WOD-R033 | GU19 | New crafting quests (repair-altar quests). |
| WOD-R034 | GU19 | Several clothing and weapon schematics (no names given by SOE). |
| WOD-R035 | HF18.3, GU19 | Two different potted-tree appearance fixes (NS tree in HF18.3, SM tree in GU19). |
| WOD-R036 | HF19.1 | Malkloc Plainswalkers count for the Huntress offering. |
| WOD-R037 | HF19.2 | Mutant Rancor boss drops loot. Drop tables and rates: no evidence. |
| WOD-R038 | HF19.2 | Boss quests can be retaken; deleted quests can be retaken. |
| WOD-R039 | HF19.2, HF19.3 | Whole group gets boss-fight updates; boss quests update correctly. |
| WOD-R040 | HF19.2 | Items can be moved up inside both WoD huts. |
| WOD-R041 | HF19.2 | Some witch special abilities tweaked (values unknown). |
| WOD-R042 | HF19.2 | SM headgear wearable by both genders, all species but Wookiees and Ithorians. |
| WOD-R043 | HF19.2 | WoD huts not restricted as merchant tents. |
| WOD-R044 | HF19.2 | Voidsister Huntress waypoints. |
| WOD-R045 | HF19.2 | Nightsisters' Toil and Trouble journal section. |
| WOD-R046 | HF19.2 | "...And Found" cave-entrance waypoint during Cause a Distraction. |
| WOD-R047 | HF19.2 | No combat XP from trader/entertainer quests. |
| WOD-R048 | HF19.2 | Everybody Hates the Spiderclan cave-return waypoints. |
| WOD-R049 | HF19.4 | WoD house sign positions on several structures. |
| WOD-R050 | HF19.4 | The Package available for the new clan after a clan change. |
| WOD-R051 | HF19.5 | War Fan rebuildable with a Vibro Blade Unit, not acid-only. |
| WOD-R052 | HF19.7 | Kirby's pirates back on Dathomir (WoD-adjacent). |
| WOD-R054 | patch_57 | Rubina's follow-on quests. |
| WOD-R056 | none | No WoD change after HF19.12. |

HF19.2 also promised "new surprises" with no detail. SOE's December 2010 producer note had promised a surprise for the next year. GU19 itself made quest acceptance and completion windows show reward item counts; SWG-Source client-tools commit `d06a6dd972c3c601df878723c7db5f9a66f0e54d` ("Add reward loot item count to quest cui windows") implements that display.

## What the primary sources do not say

No SOE source found by the research gives: a full quest list, rancor-taming mechanics (only the "charm a rancor" tease), cooldown or lockout durations, heroic mechanics, a Spider Clan entry NPC, or any named schematic except the War Fan.

## How SWG-Source master compares

PR #430 (merged 2026-11-30) ports the complete WoD quest set to master, including all theme-park quest tables, and the `quest_completion_collections.tab` rows for the clan chains (lines 29-51). Its description asks the community to verify profession-gated entertainer and trader quests and both NS-to-SM and SM-to-NS ghost progression, which are exactly the areas HF19.2 and HF19.4 touched. No in-game result is recorded here. See [SWG-Source comparison](Witches-of-Dathomir-SWG-Source-Comparison).
