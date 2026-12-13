# Game Update 20 (2011) and its hotfixes

Game Update 20, "Galactic Civil War 2 - Space", went live on 2011-08-18. It brought scheduled capital-ship battles to five space zones, token vendors selling new ships and components, tier 7 factional duty missions with Ace pilots, PvP damage scaling for fighters, POBs and gunships, ground GCW changes, and revamps of the Smuggler and Medic expertise trees. Hotfix 20.1 (2011-08-30) added smuggler spice crafting, moved Drag Corpse onto the medic profession wheel and fixed several GCW2 problems; Hotfix 20.2 (2011-09-08) fixed a vendor position and extended no-trade removal for TCG items. The three releases produced 110 lines in the SOE patch-note catalogue (104 requirements and 6 release notices). These pages say what each line changed on live and whether SWG-Source `master` has it, with file and line evidence and the matching qa-testing issue.

## Key findings

1. **Integer-division bug in the GCW2 POB payout.** `sku.0/sys.server/compiled/game/script/systems/gcw/space/battle_spawner.java:547` computes `playerCeiling / playerCount` with two `int`s, so any POB crew above the ceiling gets **0 GCW points** instead of a share (tokens are unaffected). Fix: `(float) playerCeiling / playerCount`. The default ceiling is also 4 (`:29`), while Hotfix 20.1 says a crew of 5 keeps full payout. Found by reading the code; not run.
2. **SWG-Source master has most of the GCW2 battle system**, rebuilt in 2018: five battle zones (`battle_controller.java:25-31`), three-hour cycle (`:10-14`), alternating PvE/PvP, qualification rules, tokens and points (`battle_spawner.java:21-32`), both vendors with 300-token schematics and 1000-token deeds (`space_gcw_stuff_rebel.tab:7,10`), `/spacebattlestatus` (`command_table_space.tab:57`) and battle POIs. Its token rates and battle composition are reconstructions, not SOE values.
3. **Ships above tier 5 grant GCW points** on master (`library/gcw.java:1651-1663`), matching Hotfix 20.1.
4. **Tier 7 factional duty missions with Ace pilots do not exist** on master (none of 330 `destroy_duty` files is tier 7). This is the biggest missing piece of GU20 space content, and the Hotfix 20.1 neutral-ace fix depends on it.
5. **Ace pilot collections are missing** (no `col_bdg_*ace*` rows in `collection.tab`).
6. **POB PvP damage rules are missing.** Live: fighters 50, POBs 25, gunships 12.5 per 100 damage. Master (`library/space_combat.java:3401-3408`): fighters 50, no POB rule, gunships 25 and only for non-missile hits.
7. **The Smuggler and Medic expertise revamps are almost entirely missing.** Master still has 2010 values for unlinks, tier moves, stat boxes (10/10/10/20 instead of 25 per box), costs and cooldowns (e.g. Break the Deal 2000, Shoot First 60 s, Serotonin Purge -38). The Dec 2011 client tables carry the live values, so most of this is a datatable import. Issues #720 to #723 cover it.
8. **What master does have of the revamps:** Spot a S\*cker (no removal, 12 s), the Scoundrel set bonus, Doom 20%, Flurry snare 10 s, and the profession resets (via a blanket respec bump, `d6d7d5c24`).
9. **Bacta Burst exists but is unreachable**: `me_hot_ae_1..3` rows are in `command_table.tab:1934-1936` and `combat_data.tab:1305-1307`, but nothing grants them and there is no script handler.
10. **Illegal Weapon Modules is half-imported**: the buff rows carry melee mods (`buff.tab:782-784`), but `command_table.tab:463` still restricts the command to pistols.
11. **Smuggler spice crafting (20.1) is missing**: no `spices/*_s01` schematics or grants.
12. **Base-busting GCW split above eight players is missing** (`library/gcw.java:1665-1744` pays everyone the full value). SOE's example: 2000 points each for up to 8 players, 1600 each for 10.
13. **Invasion generals still use carbines** (`creatures.tab:6592-6595`), not 64 m rifles.
14. **TCG no-trade removal is open**: the mechanism exists (GU16.9, `476b70543`) but no TCG items, vehicles or the Stuffed TaunTaun are listed.
15. **Drag Corpse on the medic wheel (20.1)** is missing; the expertise box is still in the tree.
16. **qa-testing #716 is closed but its lines are not all done**: 20.1-016 is present, 20.1-013 is not (and has the bug above), 20.1-014 targets missions that do not exist.

## How SWG-Source master compares

Across the 104 requirement lines: **PRESENT 24, PARTIAL 11, ABSENT 54, UNKNOWN 11, N/A 4** (announcements).

- **Space (38 lines):** strongest area. PRESENT 15, PARTIAL 5, ABSENT 6, UNKNOWN 9, N/A 3. Has the battle system and vendors; lacks tier 7 duty missions, Ace collections and POB damage rules; collision, speed and load-in items are client or engine side.
- **Smuggler (26 lines):** PRESENT 4, PARTIAL 1, ABSENT 20, N/A 1. Almost nothing of the revamp; no spice crafting.
- **Medic (23 lines):** PRESENT 3, PARTIAL 2, ABSENT 18. Bacta Burst rows present but ungranted; innate armour still split 150 typed + 75 all (`skills.tab:2068-2076`) where the client has 225 all.
- **Ground GCW (4 lines):** all ABSENT.
- **Items and other (13 lines):** TCG no-trade lines PARTIAL (mechanism only); Jedi Meditation resource quality and the build-a-buff duration PRESENT; HK-47 access, exceptional components, language manuals and the build-a-buff chance ABSENT.

**Where master differs from live rather than lacking it:** the POB crew ceiling (4, not 5, plus the integer-division bug); the gunship multiplier (x0.25, non-missile only, instead of 12.5 per 100); the Illegal Weapon Modules command restriction; reconstructed (non-SOE) token rates and battle composition.

## Contents

Patch notes (summary plus blank SOE-text slots for every catalogued line):

- [Patch notes: GU20.0, Galactic Civil War 2 - Space](Game-Update-20-Patch-Notes-GCW2-Space)
- [Patch notes: Hotfixes 20.1 and 20.2](Game-Update-20-Patch-Notes-Hotfixes-20-1-and-20-2)

Requirements by subsystem (live behaviour, SWG-Source master status, evidence, issues):

- [Space GCW Battles](Game-Update-20-Space-GCW-Battles) (includes the integer-division bug)
- [Space Combat and Duty Missions](Game-Update-20-Space-Combat-and-Duty-Missions)
- [Smuggler](Game-Update-20-Smuggler)
- [Medic](Game-Update-20-Medic)
- [Ground GCW](Game-Update-20-Ground-GCW)
- [Items and Other](Game-Update-20-Items-and-Other)

Appendices:

- [Appendix: Tracker Issues](Game-Update-20-Appendix-Tracker-Issues)
- [Appendix: Sources and Grading](Game-Update-20-Appendix-Sources-and-Grading)

## Open questions

- Did live's gunship 12.5-per-100 rule apply to all damage, or (like the 2010 code) only to non-missile hits?
- What was the exact base-busting split formula? `value × 8 / players` fits SOE's single example; Hotfix 20.1 then "fixed the calculation".
- Is Kessel really free of Lancer and Nebulon spawns on master (no rows found, spawner not traced)?
- What were live's GCW2 token rates, battle composition and component drop chances? The notes do not say, and master's values are reconstructions.
- The catalogue counts 35 qa-testing issues by update; a title search finds 31.

## Sources and confidence

Every line comes from SOE's "Current update" page as captured by the Wayback Machine (primary evidence); release dates come from the SOE news archive month indexes and the forum Announcements board. No SOE text is reproduced: the pages carry paraphrases, and the patch-note pages leave a fill-in slot for each original line. "Dec 2011 client" values come from the final live client's datatables. SWG-Source statuses were checked against `master` at `3ed6a44e8` (2026-12-13) by reading the rows and scripts named; the engine (`src`) was not checked, and nothing was run on a server. Links from earlier lines to later notes are model-assisted and unreviewed. Details: [Appendix: Sources and Grading](Game-Update-20-Appendix-Sources-and-Grading).
