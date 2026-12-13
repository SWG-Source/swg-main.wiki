← [Witches of Dathomir (2010-2011): how it worked on live](Witches-of-Dathomir)

# Appendix: the 55 reconstruction requirements

The research turned the WoD evidence into 55 numbered requirements, `WOD-R001` to `WOD-R056` (there is no R029), each describing live behaviour as of 15 December 2011. Each carries an evidence strength and a confidence (see [Ranking schemes](Witches-of-Dathomir-Ranking-Schemes)). R001-R028 cover the prologue (Omogg, Rubina, referral); R030-R056 cover the theme park and the hotfixes. Patch wording is paraphrased here. `s_NN` are keys in the SOE string table for the NPC's conversation (for example `conversation/wod_rubina.stf`). "Invented params" name the X-parameters below: values the research had to choose with no evidence; they are not SOE behaviour.

Tracker refs: `qa-testing#N` are SWG-Source qa-testing issues that transcribe the patch notes; `dsrc#N` are 2020 community QA reports; `WOD-P0NN` are older candidates derived from the SWG Legends wiki and superseded by these IDs.

## Requirements

| ID | Title | Strength | Conf. | Behaviour (as reconstructed) | Invented params | Sources | Tracker / legacy refs | Notes |
|---|---|---|---|---|---|---|---|---|
| WOD-R001 | Ordinary entry via Omogg's Representative | primary | high | Omogg's Representative stands in the Dathomir Trade Outpost and offers the prologue to any character with no prerequisite. |  | C, P1, P1b, P2, P7 | WOD-P001, qa-testing#182, qa-testing#697 |  |
| WOD-R002 | Omogg conversation tree | client-data | medium | The representative's conversation uses the 27-key SOE string table wod_omogg_rep.stf with the branch structure shown on the [prologue page](Witches-of-Dathomir-Rubina-Omogg-and-the-Trade-Outpost) (offer, decline, return 1, second trip, return 2, busy, finished, default). |  | C, K1 | S4 dsrc#100 | Branch wiring is inferred from the SOE key set and the 3.1 comparison script; the strings are SOE. |
| WOD-R003 | Walkabout 1 quest | client-data | high | wod_prologue_walkabout_01 runs exactly as the client tables: Misty Falls, Open Plains, Crashed Spaceship, Mindspeech comms from the gray witch, return to the representative (signal returnToRep01). |  | C |  |  |
| WOD-R004 | Walkabout 2 quest ending at Rubina | client-data | high | wod_prologue_walkabout_02 runs as the client tables and ends with task 'Meet the Mysterious Witch' waiting for signal speakWithRubina at dathomir -3177,21,3184. |  | C |  |  |
| WOD-R005 | Rubina's camp | client-data | high | Rubina stands at dathomir -3177,21,3184 (every Rubina waypoint in the client quest tables) with the herb baskets for each clan nearby. |  | C, S4 |  | Guard spawns around Rubina: secondary eyewitness only. |
| WOD-R006 | First meeting completes walkabout 2 | client-data | low | When walkabout_02 task speakWithRubina is active, Rubina greets with s_20; the player response s_22 sends speakWithRubina, which completes walkabout_02. Her reply is invented (X12): s_66 with the task menu. | X12 | C | S4 dsrc#87 | Corrected after review: an earlier draft used s_8, taken from a community-renumbered string table; in SOE's table s_8 is a rejection line. |
| WOD-R007 | Task menu | client-data | medium | After walkabout_02 is complete Rubina greets with s_66 and offers s_68 (tasks), s_104 (information) and s_154 (standing). s_68 leads to s_70 with s_72 (explain), s_88 (herbs), s_92 (enemies), s_96 (wisdom). |  | C, P1 |  |  |
| WOD-R008 | Herb task (Toil and Trouble) | client-data | high | s_88 -> s_90 grants quest/wod_prologue_herb_gathering: 3 each of five herbs, then store in the Nightsister or Singing Mountain basket, then talk to Rubina. Reward 2000 bank credits and item_wod_pro_herb_reward_jar. |  | C | S4 dsrc#88 |  |
| WOD-R009 | Enemies task | client-data | medium | s_92 -> s_94 grants exactly one of quest/wod_prologue_kill_rancor (5 Rancor Teeth from mutant_rancor near -5536,3968) or quest/wod_prologue_kill_spider_clan (Spider Clan Emblems near -1887,5723); the player then chooses a clan basket. | X1 | C, P1 | qa-testing#184 |  |
| WOD-R010 | Wisdom task (Hearts and Minds) | client-data | medium | s_96 -> s_98 grants one of quest/wod_outcast_1..7: find an Outcast witch, persuade her toward one clan (signal wod_outcast_nightsister_win or wod_outcast_singing_win), return to Rubina. | X2 | C |  | K1's wod_outcast1..7 scripts use c_stringFile conversation/wod_outcast1..7, which do not exist in the 2011 client (it has wod_outcast_01..07). |
| WOD-R011 | Turn-in dialogues per clan | client-data | medium | On return Rubina asks for confirmation by task and clan: NS herbs s_43/s_45, SM herbs s_47/s_49, NS trophies s_35/s_37, SM trophies s_39/s_41, NS wisdom s_27/s_29, SM wisdom s_31/s_33. The confirmation sends the quest's own wait signal (selectBasketNightsister, selectBasketSiging [sic, client spelling], waitForRubina{Nightsister,Singing}{Rancor,Spider}, wod_outcast_{nightsister,singing}_win_2). | X6 | C | S4 dsrc#108 | The pairing of s_27..s_33 with the wisdom task is inferred from the text. |
| WOD-R012 | One opposed standing scale | client-data | medium | Each turn-in moves the character's prologue standing toward the chosen clan and away from the other; helping one clan angers the other. | X3, X10 | C, P2 |  |  |
| WOD-R013 | Standing magnitudes and entry threshold | secondary | low | Entry to a clan requires a net standing of eight turn-ins toward it. Step, intermediate bands and clamp are invented. | X3, X4, X5 | K1, S2 |  | Primary sources give no count; 8 is secondary plus community. |
| WOD-R014 | Standing query answers | primary | medium | s_154 returns exactly one of: s_204 (no support yet), s_196 (balanced), s_164/s_198 (slight NS/SM), s_158/s_200 (most NS/SM), s_156/s_202 (complete support NS/SM), or the ready lines of R015. The full-support answer is explicit (HF18.3). | X4, X7 | C, P1 | qa-testing#183 |  |
| WOD-R015 | Ready to go: referral offer | client-data | medium | At full standing for a clan whose goto quest is not complete, s_154 yields s_58 (NS) or s_119 (SM). 'Very well, where do I go?' (s_118 NS / s_120 SM) grants quest/wod_rubina_goto_ns\|sm with s_125\|s_122; 'Not yet' (s_124 NS / s_121 SM) gives s_127\|s_123. |  | C |  | Duplicate-text keys are paired by key adjacency (inferred). |
| WOD-R016 | Referral quests | client-data | high | quest/wod_rubina_goto_ns: go to Door Keeper Saik (dathomir -4067,123,-113, cell r3), signal arrivedNs. quest/wod_rubina_goto_sm: go to Vurlene (158,432,4518, cell guard), signal arrivedSm. |  | C |  |  |
| WOD-R017 | Door keepers honour Rubina's referral | client-data | medium | wod_ns_guide/wod_sm_guide greet a referred character with s_10 and send arrivedNs/arrivedSm on the player's reply; others get the rejection lines s_4 (opposite clan) or s_6. | X16 | C |  |  |
| WOD-R018 | Clan trust badge from Rubina | primary | high | The first time a character talks to Rubina with standing high enough to enter a clan, Rubina grants that clan's trust badge once: bdg_wod_ns_trust 'Nightsister Respected Badge' (slot 21960) or bdg_wod_sm_trust 'Singing Mountain Trusted Badge' (slot 21961). Characters who already qualified receive it on their next conversation. | X9 | C, P18, P1b | WOD-P020, WOD-P021, qa-testing#517 | Neither the community 3.1 branch nor the 2026 integration branch granted these badges from Rubina. |
| WOD-R019 | Clan trust collections | client-data | medium | Completing quest/wod_rubina_goto_ns\|sm completes collection wod_ns_trust 'Friend of the Nightsisters' (slot 21954) or wod_sm_trust 'Friend of the Singing Mountain Clan' (slot 21953). |  | C, K1, S2 |  |  |
| WOD-R020 | Prologue counter collections | client-data | low | Six counters (max 5, clearOnComplete) advance on turn-ins: wod_prologue_herb_01 (SM herbs), wod_prologue_ns_herb_01, wod_prologue_kill_rancors_01, wod_prologue_kill_spiders_01, wod_prologue_singing_outcasts_01, wod_prologue_nightsister_outcasts_01. |  | C |  | Mapping of counters to turn-ins is inferred from slot names; any completion reward is unknown. |
| WOD-R021 | Side switching | primary | medium | A character can later raise standing toward the other clan and gain its referral; clan quests follow the current clan (HF19.4: The Package after The Last Recruit). | X5 | C, P1, P2 | qa-testing#672 |  |
| WOD-R022 | Repeatable prologue tasks | client-data | medium | The three task types can be repeated many times. Their questlist rows have ALLOW_REPEATS=0, so the server clears a completed prologue quest before granting it again. A prologue quest deleted from the journal can be taken again. |  | C, P1 | WOD-P007, qa-testing#694 |  |
| WOD-R023 | Busy reply | client-data | medium | While any prologue task quest is active and not at a turn-in step, Rubina says s_147 and ends. |  | C |  |  |
| WOD-R024 | Default replies | client-data | medium | Characters with no walkabout_02 progress get s_206. SOE s_8 (a polite rejection line) and s_148/s_152 have no known place in the tree and are left unplaced. |  | C |  |  |
| WOD-R025 | Information branches | client-data | medium | s_104 -> s_106 offers s_150 (-> s_151 -> s_163 -> s_165 -> s_166 -> s_167), s_169->s_170, s_191->s_192, s_130->s_132, s_134->s_137, s_139->s_141, s_143->s_145, s_100->s_102. s_72 -> s_74 offers s_175->s_176->s_181->s_182->s_88, s_177->s_178->s_183->s_185->s_92, s_179->s_180->s_187->s_188->s_96. |  | C |  | Wiring inferred; all strings are SOE. |
| WOD-R026 | Client strings and journal text are authoritative | primary | high | The server uses the SOE 2011 string tables unchanged, including typos fixed or not fixed by HF19.1, and never ships replacement STFs. |  | C, K3, P1 | qa-testing#707 |  |
| WOD-R027 | Prologue rewards | client-data | high | Rewards are as the client questlists: herbs 2000 credits + jar; enemies one of three toys; wisdom one of four WoD scene paintings; walkabouts and gotos no item. |  | C |  |  |
| WOD-R028 | No GCW faction from prologue quests | client-data | medium | Prologue questlists name faction 'Rebel' with amount 0 (column default); no GCW faction is awarded. The herb quest's penalty amount 100 has no faction name and is inert. |  | C |  |  |
| WOD-R030 | Clan storyline quests | primary | medium | Each clan offers storyline quests and tasks (GU19). |  | C, P10, P1b, P4 | WOD-P002 |  |
| WOD-R031 | Clan vendors | primary | medium | Clan vendors sell speciality items including tapestry and house signs (GU19); more items from HF19.5. |  | P1b |  |  |
| WOD-R032 | New collections and badges | primary | medium | GU19 adds collections and badges (client collection.iff book col_bdg_wod_theme_park). |  | C, P1b |  |  |
| WOD-R033 | Crafting quests and altars | primary | medium | GU19 adds crafting quests (repair altar quests 01-04 per clan). |  | C, P1b | WOD-P003 |  |
| WOD-R034 | Schematics | primary | medium | Several clothing and weapon schematics (GU19). |  | P1b |  |  |
| WOD-R035 | Potted tree appearances | primary | medium | Nightsister Medium Potted Tree Style I correct appearance (HF18.3) and Singing Mountain Medium Potted Tree Style I non-default appearance (GU19). These are two separate fixes, not a contradiction. |  | P1, P1b | WOD-P004, qa-testing#185, qa-testing#700 |  |
| WOD-R036 | Voidsister Huntress offerings | primary | medium | Malkloc Plainswalkers count for the Voidsister Huntress offerings (HF19.1). |  | P1b | WOD-P005, qa-testing#708 |  |
| WOD-R037 | Mutant Rancor Boss loot | primary | medium | The Mutant Rancor Boss drops loot (HF19.2). Drop tables and rates: no evidence. |  | P1b | WOD-P006, qa-testing#695 |  |
| WOD-R038 | Boss quest retake | primary | medium | Eligible players can retake boss quests (HF19.2). |  | P1b | WOD-P008, qa-testing#693 |  |
| WOD-R039 | Group boss updates | primary | medium | All group members get quest updates when a boss fight starts (HF19.2); boss quests update correctly (HF19.3). |  | P1b | WOD-P009, qa-testing#692, qa-testing#674 |  |
| WOD-R040 | Huts: move items up | primary | medium | Items may be moved up in both WoD huts (HF19.2). |  | P1b | WOD-P010, qa-testing#691 |  |
| WOD-R041 | Witch special abilities | primary | low | Some witch special abilities tweaked (HF19.2). Values: no evidence. |  | P1b | qa-testing#690 |  |
| WOD-R042 | Singing Mountain headgear | primary | medium | Wearable by both genders and all species except Wookiees and Ithorians (HF19.2). |  | P1b | WOD-P011, qa-testing#689 |  |
| WOD-R043 | Huts are not merchant tents | primary | medium | WoD huts are not restricted as merchant tents (HF19.2). |  | P1b | WOD-P012, qa-testing#688 |  |
| WOD-R044 | Voidsister Huntress waypoints | primary | medium | Correct waypoints (HF19.2). |  | P1b | WOD-P013, qa-testing#687 |  |
| WOD-R045 | Nightsisters' Toil and Trouble category | primary | medium | Appears in the correct journal section (HF19.2). |  | P1b | WOD-P014, qa-testing#686 |  |
| WOD-R046 | ...And Found return waypoint | primary | medium | Waypoint back to the cave entrance during Cause a Distraction (HF19.2). |  | P1b | WOD-P015, qa-testing#685 |  |
| WOD-R047 | No combat XP for trader/entertainer quests | primary | medium | (HF19.2) |  | P1b | WOD-P016, qa-testing#684 |  |
| WOD-R048 | Everybody Hates the Spiderclan waypoints | primary | medium | Cave-return waypoints (HF19.2). |  | P1b | WOD-P017, qa-testing#683 |  |
| WOD-R049 | House sign locations | primary | medium | WoD house signs correctly placed on several structures (HF19.4). |  | P1 | qa-testing#673 |  |
| WOD-R050 | The Package after clan change | primary | medium | Players who change clan after The Last Recruit can do The Package for the new clan (HF19.4). |  | P1 | qa-testing#672 |  |
| WOD-R051 | War Fan reconstruction | primary | medium | The Witches' War Fan can be reconstructed with a Vibro Blade Unit and is not limited to acid damage (HF19.5). |  | P1b | WOD-P018, WOD-P019, qa-testing#647 |  |
| WOD-R052 | Kirby's pirates on Dathomir | primary | low | Kirby and his pirates returned to Dathomir (HF19.7). WoD-adjacent. |  | P1b |  |  |
| WOD-R053 | Hut appearances | client-data | high | The Nightsister hut uses appearance/ply_all_dant_small_mud_hut.pob and the Singing Mountain hut uses appearance/ply_all_dath_mtn_clan_hut.pob. |  | C |  | K2 has them swapped; K1 fixed this in 8a8910f76. |
| WOD-R054 | Rubina's follow-on quests | primary | medium | GU19's teaser about Rubina's new plans for people who worked for her before maps to the Clan Mother's data-cylinder chain: wod_rubina_chest ("The Package") and wod_left_behind ("Left Behind"), Rubina keys s_159..s_195 (patch_57). |  | C, P1b, P3 |  |  |
| WOD-R055 | Witch altar cooldown | inferred | low | Altar encounters have a reuse delay. Its value is unknown; K2 (and the older dsrc 'wod' branch) set 90 s and never clear it. K1 has no delay. | X11 | K2 |  | Value invented if needed. |
| WOD-R056 | No WoD changes after HF19.12 | primary | medium | No WoD change in the captured notes for HF19.13-HF22.1. Title-only hotfixes in that range (no change text captured, WoD content unknown, none found): HF19.15, 19.16, 19.17, 19.18 (2011-04-21..05-31) and HF21.7 (2011-11-12). HF19.16.1 text was captured (no WoD change). HF19.14 is unattested. GU23 (finale) notes have no change list. |  | P18, P1b |  | An earlier draft wrongly said HF19.14-19.18 do not exist; the SOE Announcements board lists 19.15-19.18. |

## Invented parameters (X)

These are the research's own choices, labelled as inventions. "K1" is the SWG-Source `3.1` branch (WoD import from PR #307, 2021); "K2" is the SWG-Source `feature/wod-integration` branch as of May 2026.

| X | Text |
|---|---|
| X1 | Enemies task picks kill_rancor or kill_spider_clan uniformly at random (as K1). |
| X2 | Wisdom task picks one of wod_outcast_1..7 uniformly at random (as K1). |
| X3 | Each turn-in moves standing by exactly 1 toward the chosen clan. |
| X4 | Bands: \|s\| 1-3 slight, 4-7 most, >=8 full. K1 uses >1, >4, >7, which leaves \|s\|=1 with no 'slight' line; this choice gives each SOE status line a contiguous range and puts 'full' exactly at the secondary threshold of 8. Both are invented. |
| X5 | Standing is clamped to [-8, +8] (as K1). |
| X6 | After a turn-in confirmation Rubina ends the conversation with no further line. |
| X7 | A turn-in count distinguishes 'never supported' (s_204) from 'balanced' (s_196). |
| X9 | The badge check runs at conversation start, before branch selection. |
| X10 | Standing is a player objvar (name wod_prologue_quests, as K1), positive = Nightsisters. Labelled invention: the 2011 client supports neither this nor the baseline faction-table option (factions are server-only). |
| X11 | Altar reuse delay (if implemented): 90 s with a working reset handler. The 90 s value comes from K2 (and the older dsrc 'wod' branch) only; K1 has no altar delay. |
| X12 | Rubina's reply to s_22 at the first meeting is s_66 followed by the task menu (s_68/s_104/s_154). Invented after review: no SOE wiring evidence; chosen because s_66 answers 'suiting your purpose' in SOE text. The SOE s_8 text is a rejection and is not used here. |
| X16 | The SM door keeper is the existing baseline Vurlene, extended rather than replaced. wod_sm_guide handles a conversation only while wod_rubina_goto_sm task 'arrived' is active (s_10 -> s_12 -> s_14, arrivedSm) and returns SCRIPT_OVERRIDE; otherwise it returns SCRIPT_CONTINUE so her existing npc.static_quest.quest_convo conversation runs. This skips the SM rejection lines (s_4, s_6) for Vurlene, because they would hide her existing conversation. Invented; no SOE evidence for the gate. |

## Source IDs

| ID | Source |
|---|---|
| P1 | SOE 'Current update' page, Wayback 20110124024528 (GU18.0-HF19.4) |
| P1b | SOE 'Current update' page, Wayback 20110808203138 (GU19-HF19.21) |
| P2 | SOE forum 'TCPrime/TestCenter Update Notes - October 29th, 2010' topic 1147634, Wayback 20101107211057 (Teesquared notes; Hjal developer replies) |
| P3 | SOE forum 'TCPrime/TestCenter Update Notes - December 3rd, 2010' topic 1157828, Wayback 20101210171315 |
| P4 | SOE forum 'Game Update 19 -- Tuesday, December 14, 2010' topic 1160720, Wayback 20101219225256 |
| P5 | SOE forum 'Hotfix 18.5' topic 1154396, Wayback 20101222023157 |
| P6 | SOE news id 68975 'Friday Feature - The Witches of Dathomir Prologue' 10/29/2010, Wayback 20111218033311 |
| P7 | SOE news id 68981 'Witches of Dathomir Prologue Game Update Highlights' 11/04/2010, Wayback 20110924001717 |
| P8 | SOE news id 68996 'Friday Feature - Factions in the Galaxy' 11/20/2010, Wayback 20110924001654 |
| P9 | SOE news id 69005 'Behind the Scenes of the Witches of Dathomir' 12/03/2010, Wayback 20110924001645 |
| P10 | SOE news id 69017 'Teesquared's Producer Note: December 2010' 12/16/2010, Wayback 20110924001614 |
| P11 | SOE news id 69138 'Teesquared Producer Letter: April 2011' 04/05/2011, Wayback 20110924001222 |
| P12 | SOE news id 69125 'Teesquared Producer Note: March 2011' 03/25/2011, Wayback 20110924000438 |
| P13 | SOE news id 69029 'SWG Recap of 2010: Part 1' 01/07/2011, Wayback 20110924001538 |
| P14 | SOE news id 69020 'The Witches of Dathomir Gallery' 12/18/2010, Wayback 20111223201815 |
| P15 | SOE news archive month indexes 10/2010-12/2010 (release dates) |
| P16 | SOE news archive month indexes 01/2011-03/2011 (hotfix dates) |
| P17 | SOE 'Current update' page, Wayback 20110628164347 (intermediate capture; same WoD text as P1b) |
| P18 | SOE 'Current update' page, Wayback 20111124000421 (to HF22.1) |
| C | SOE 2011 client data, TOC-resolved SOE trees in the SWGSource v3.0 client copy (unverified bundle) |
| S1 | SWG Legends wiki patch transcriptions (the source of the older WOD-P001..P021 candidates) |
| S2 | swg.fandom.com search snippets (Witches of Dathomir Theme Park; Travel to the Singing Mountain); page bodies blocked by Cloudflare, not read |
| S3 | SWG-Source qa-testing tracker transcriptions (26 GU-numbered WoD records) |
| S4 | SWG-Source dsrc issues #87-#129 (2020 community QA eyewitness reports against the 2020 wod branch) |
| S5 | Player report of SOE Galactic Gathering 2010, SOE forum topic 1119202, Wayback 20101223204636 (player-authored) |
| K1 | SWG-Source dsrc branch 3.1 @2f93050dda8d (WoD import 49e6b3a4b 2021-07-12; follow-up 90577ca18) - comparison reference only |
| K2 | SWG-Source dsrc feature/wod-integration @c1e02d069c68 (tip as of 2026-05-30) - comparison reference only |
| K3 | SWG-Source client-assets fbdb8c93 (2021-07-15) replaced SOE conversation STFs; 87b865b7 restored, 6e3483ca rolled back |
