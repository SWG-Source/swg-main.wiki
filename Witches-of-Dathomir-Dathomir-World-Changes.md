← [Witches of Dathomir (2010-2011): how it worked on live](Witches-of-Dathomir)

# Changes to Dathomir: caves, buildouts and structures

WoD added caves, altars, herbs and decorative statics to Dathomir's world. SOE's notes say nothing about them; what is known comes from the 2011 client's buildout files (64 chunks for Dathomir) and the world snapshot.

## Places

| Place | Position | Source |
|---|---|---|
| Dathomir Trade Outpost (Omogg's Representative) | 552,6,3074 | quest waypoint |
| Rubina's camp | -3177,21,3184 | quest waypoint |
| Nightsister Stronghold (Saik) | -4067,123,-113 | quest waypoint |
| Singing Mountain Clan stronghold (Vurlene) | 158,432,4518 | quest waypoint |
| Rancor Cave | -4227,26,-2089 | quest waypoint |
| Cave of Mutations | 1823,42,1993 | quest waypoint |
| Spider cave (Lost / ...And Found) | -1217,120,6261 | quest waypoint |
| Spiderclan breeding cave entrance | -190,114,308 | quest waypoint (cave itself not placed in client data) |
| Howling Crag Clan village | -3572,88,-6017 | quest waypoint |
| Voidsister Spellweaver's lair | -3255,30,-3703 | quest waypoint |
| Hunting Hut / Huntress altar | -5039,8,-2768 / -4841,135,-2938 | quest waypoint |
| The Disturbance / Ghost Witch | -6850,440,-4897 / -6895,462,-4854 | quest waypoint |
| Temple of the Stars | 5269,121,165 | quest waypoint |

## Caves

### Cave of Mutations (rancor boss cave)

Placed by client buildout chunk 5_5: the cave building plus 11 cells. Kyrisa's spawn point and the rancor cage are in cell r11. This is client data (grade A); the exact spawner positions are a decoding (B).

### Spiderclan breeding cave

The template exists (patch_56, layout `thm_all_cave_s03_damprock.pob`, cells r1-r29), but **none of the 64 client buildout chunks, nor the planet world snapshot, places it**. Where it stood on live is unknown. Consequences for a server: the Spiderclan Matron, the spider eggs (cell r27) and the Queen Mother have no evidence-backed position inside the cave.

### Rancor cave entrance boulders

A 2020 community investigation (SWG Source Discord) found two boulders blocking a WoD cave entrance on a test client, removed three nearby client buildout entries with a custom TRE, and still saw a visual sheet over the entrance. Participants later said they did not have the final-day client, and the custom TRE also carried a new terrain. The research's verdict: **an unresolved client edit with a credible playability benefit, neither a proven SOE bug fix nor proven lost behaviour.** The three removed rows were never identified.

Separately, the server-side cave row 4115630 (`rancor_cave_2.iff` in `dathomir_5_5_ws.tab`) has moved between community imports: y = 70.4932 (2020 Legends import `26743850`), 62.4932 (2021 `3.1` import `49e6b3a4b`, eight units lower), back to 70.4932 (2026 integration `a3cac738b`). Which height matches live is unknown, and it is not certain this is the same cave as the boulder report. That cave's spawn table has bull and mutant rancors with 900 s timers.

## Client buildout statics

Across the WoD client trees, Dathomir buildout chunks 1_2, 1_6, 2_3, 2_5, 3_2, 3_3, 3_6, 4_5, 4_8, 5_5, 6_8 and 7_5 contain **379 rows** that a server built from older data lacks: statics, two theme-park herb spawners, the four repair altars and the first-sister altar. Chunk 7_5 alone was missing 100 rows. The Temple of the Stars is in chunk 7_5 (building plus 2 cells, data cache in "hall1"); a trampled plant is in chunk 4_8.

## Herbs

The theme-park herbs spawn from client buildout rows. SOE never describes herb respawn. 2020 community QA (dsrc#88) reported herbs not respawning on a test server. The community herb object grants a quest signal or a 25-credit extra-herb reward, and has no per-herb claim, so two players finishing the same herb at once is a possible double-credit case (not shown in practice).

## Nightsister and Singing Mountain structures

- The Nightsister tent `nsister_tent_house_style_01` (object -35370574 in `dathomir_1_2`, at 1991.82, 484.769, 31.2627) is present in the shutdown client, matching object ID and template CRC.
- In SWG-Source's server templates, it and four sibling Dathomir templates (`mtn_clan_tent_house_s01`, `mtn_clan_hut_s01`, `nsister_guard_tower_style_01`, `nsister_hut_style_01`) name the base `object/static/structure/base/shared_base_filler_building.iff`, which has no template anywhere. The fix that compiles is to base them on `static_structure_base.iff`, the base 47 of 52 baseline Dathomir static-structure templates use. A community dsrc commit (`9dd999b8`) had already fixed the guard tower this way. This is a source-compatibility repair, not a claim about live.
- The 2011 client has two `mtn_clan_tent_house_s01` world rows in chunk 1_6 (object IDs -1696113127 and -888053616) that SWG-Source's server data did not have. They are candidate GU-era additions.

## Pre-WoD Dathomir context

Not WoD, but often confused with it: the Axkva Min heroic and Aurilia hub (Chapter 7, 2007), the Nightspider Cult cave and its heralds, the Singing Mountain Clan vs Nightsister battle content, the Forced Labor Camp, and Kirby's pirates (returned in HF19.7, with the Dathomir Pirate Outpost NPCs tracked in qa-testing#616).

## How SWG-Source master compares

PR #430 ports the WoD world data (spawns and buildouts) to master and says it repairs Spiderclan cave population and respawn blockers. This page has not checked master's buildout rows against the client chunks above, the breeding-cave placement master uses, or the rancor cave height; those are the obvious checks for a reviewer. The breeding-cave position on any server is necessarily an invention, because the client does not place it.
