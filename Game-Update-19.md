# Game Update 19 (2010-2011) and its hotfixes

Game Update 19 went live on 14 December 2010 with the Witches of Dathomir theme park, Life Day 2010 and a rework of named Jedi saber crystals. Over the next eight months it was followed by hotfixes 19.1 to 19.23. Two of them were full profession revamps: the Officer in Hotfix 19.5 (1 February 2011) and the Entertainer in Hotfix 19.12 (24 March 2011). Others added guild squad PvP and new ways to end guild wars (19.10 to 19.13), Beast Master specials (19.9, 19.23) and a run of seasonal events. These pages describe what changed on the live game, line by line from SOE's archived patch notes, and how `SWG-Source/dsrc` `master` (at 3ed6a44e8, 13 December 2026) compares. There are 378 catalogued patch-note lines across 21 updates with text. Hotfixes 19.14 to 19.18 have no captured SOE text.

## Key findings

1. **Officer revamp (19.5):** free expertise reset; Rally Point with no minimum range, a 20 s base duration (50 s with Leadership 1 and 2, 75 s with the full general's set) and 5% damage reduction on the defensive version; one merged supply drop usable in cities; carbines added to the pistol line (Overcharge, Called Shot, Dire Strikes); new Leg Strike, Advanced Target Tracking, Advanced Target Identification and Emergency Shield boxes; Lethal Aim as a 5/10/15% three-point box; Misdirect Anger moving 50% of hate (was 10%); Anger Management removed; indoor Artillery Strike; reworked Dead Eye set with Tactical Advantage. See [Officer](Game-Update-19-Officer).
2. **Entertainer revamp (19.12):** free reset; Holographic Image moved to the level-26 wheel box; Stylist removed; new Focused Control, Improvised Footwork, The Show Must Go On, Encore, Show Stopper and Stage Presence boxes; Thrill became a critical-hit vulnerability debuff and Unhealthy Fixation a melee-range stun; group dance commands; a "perform" command-browser tab; buff builder additions; the Tragedy heroic jewelry set. See [Entertainer](Game-Update-19-Entertainer).
3. **SWG-Source master has the pre-revamp Officer and Entertainer trees.** Most of their expertise, command and combat rows still have pre-update values; the Dec 2011 client has the changed rows (for example skill/skills.tab:1910-1953 for the Officer and expertise/expertise.tab:742-772 for the Entertainer).
4. **Emergency Shield is half there in SWG-Source:** the command, combat and buff rows exist, but there is no expertise box, so no player can buy it (GU-19.5-025/026).
5. **Thrill in SWG-Source** still uses the old handler: `en_thrill` tests `thrillEffectMod == 10` (combat_actions.java:8540). On live it became a critical-hit vulnerability debuff that To the Hilt scales.
6. **The 19.10 to 19.13 guild systems are missing from SWG-Source master:** squad PvP (`/guildSquadPvp`), ship-to-ship guild war, war endings by surrender, truce or disband, the GuildWar channel, and recruiting information (`/guildRecruitingInfo`). More than 30 qa-testing issues for them are open. See [Guilds and GCW](Game-Update-19-Guilds-and-GCW).
7. **SWG-Source master has several things live had:** 87- and 90-month veteran rewards (veteran_rewards/events.tab:31-32), Dearic's invasion paused for Life Day (library/gcw.java:2678, [97dafdf4c](https://github.com/SWG-Source/dsrc/commit/97dafdf4c)), a 0-5 m range for newly crafted melee weapons ([24ea50c39](https://github.com/SWG-Source/dsrc/commit/24ea50c39)), the no-trade-removable mechanism, and much of the event content (Life Day, Festival of Love 2011, Empire Day).
8. **Where SWG-Source master differs from live:** Life Day gift eligibility is 5 days in SWG-Source ([35399d348](https://github.com/SWG-Source/dsrc/commit/35399d348)); the 19.0 note says 10.
9. **The patch notes and the Dec 2011 client disagree in four places:** Tactical Advantage cooldown (the note says 60 s; the client has 45 s), Encore (15% per point; the client has 50/25/25), Hand Sampling (up to 20%; the client has 10% before the inspiration multiplier) and Misdirect Anger (50%; the client skill mod is 10). See [Open questions](Game-Update-19-Open-Questions).
10. **19.23 removed lockouts and keys from heroic and Mustafar instances.** SWG-Source master still has daily lockouts and key requirements (instance/instance_datatable.tab is unchanged from the original source).
11. **Beast Master (19.9, 19.23):** specials became teachable by creature family; Enfeeble, Defensive, Charge, Health Leech and Wind Buffet were rebalanced; a Beast Master bazaar category was added; DNA quality and the Mooc and Pangrack mutations followed. SWG-Source has the 2018 Beast Master work but not most of these rows. See [Beast Master](Game-Update-19-Beast-Master).
12. **Hotfix 19.14 is unattested:** SOE's Current Update page jumps from 19.13 to 19.19. The tracker has four 19.14 issues, but there is no primary source.
13. **The citizen removal timer is unclear:** one tracker issue says it went back to 90 days (19.18), while GU-19.23-006 says 180 days.
14. **The catalogue flags all of 19.0 as Witches of Dathomir reference material,** including Life Day, Jedi crystals and the TCG lines. Those rows were not gap-analysed; Witches of Dathomir itself is covered on [Witches of Dathomir](Witches-of-Dathomir).

## How SWG-Source master compares

Across all 378 rows, SWG-Source master has: PRESENT 30, PARTIAL 71, ABSENT 175, UNKNOWN 65, N/A (no mechanic) 37.

**What it has (as live did)**
- 87- and 90-month veteran rewards: `veteran_rewards/events.tab:31-32` (GU-19.6-034). The original source stops at 78 months.
- Dearic GCW invasion off during Life Day: `library/gcw.java:2678` ([97dafdf4c](https://github.com/SWG-Source/dsrc/commit/97dafdf4c), GU-19.1-003).
- Newly crafted melee weapons with a 0-5 m range: [24ea50c39](https://github.com/SWG-Source/dsrc/commit/24ea50c39), 96 templates (GU-19.5-062).
- The no-trade-removable mechanism: `no_trade/no_trade_removable.tab` and `item/special/no_trade_removable.java` ([PR #151](https://github.com/SWG-Source/dsrc/pull/151)), which GU-19.0-020, GU-19.2-018, GU-19.7-002/012 and GU-19.13-008 rely on.
- Elusive fish and the fishing leaderboard groundwork: `library/fishing.java` ([ed2d71784](https://github.com/SWG-Source/dsrc/commit/ed2d71784), [ce2d8cd7f](https://github.com/SWG-Source/dsrc/commit/ce2d8cd7f), [788a36dc3](https://github.com/SWG-Source/dsrc/commit/788a36dc3)). The weekly guild/city travel-point award (GU-19.7-010) was not found.
- Event content: Festival of Love 2011 vendor rows ([665c98e3c](https://github.com/SWG-Source/dsrc/commit/665c98e3c)), Life Day 2010/2011 items and final-day Empire Day vendor items (2018 commits). Completeness against the 2011 notes was not verified.
- Buff rows that match the Dec 2011 client: the Dead Eye set (`buff/buff.tab:1407-1409`), the defensive Rally Point (`buff/buff.tab:1669`), Last Word recourse (`buff/buff.tab:1155`), Beast Master Kick and Resource Scavenger (`buff/buff.tab:1288`, `1445`), and the buff builder attribute, healer, hand sampling and critical hit defense rows.
- `respec_version.tab` bumped to 5 for most classes ([f59de3813](https://github.com/SWG-Source/dsrc/commit/f59de3813)). That gives officers a reset, but the table has no entertainer row.

**Where it differs from live**
- Officer, Entertainer and Beast Master rows with pre-update values: SWG-Source master has the pre-hotfix rows, while the Dec 2011 client has the changed rows. Examples: `skill/skills.tab:1910-1953` (Officer attributes, pistol and Lethal Aim), `command/command_table.tab:1756/1766` (Overcharge, Called Shot), `expertise/expertise.tab:742-772` and `skill/skills.tab:2323-2379` (Artiste and Drama trees), `combat/combat_data.tab:837-870` (Entertainer attacks), and `combat/combat_data.tab:878-959` (Beast Master Charge, Health Leech, Wind Buffet).
- Life Day gift eligibility: 5 days in SWG-Source ([35399d348](https://github.com/SWG-Source/dsrc/commit/35399d348)) against 10 days in the note.
- Officer supply drops: SWG-Source still grants `of_tactical_sup_1` and keeps separate medical and tactical drops (GU-19.5-011/039).
- Some `of_deadeye_debuff` rows exist (`buff/buff.tab:1979`, `command/command_table.tab:1924`, `combat/combat_data.tab:1295`), but their cells differ from the Dec 2011 client row.
- The buff builder crafting row exists but differs from the Dec 2011 client row, and the crafting assembly fan-out in the buff handler is absent (GU-19.12-023/024/032).

**What it lacks**
- Officer: a purchasable Emergency Shield box; the Paint Target proxy buffs `of_pt_proxy_*` and `of_adv_paint_debuff_*` and `expertise_of_paint_debuff_1`; indoor Artillery (`of_alt_ae_dm_1..3`); the 50% Misdirect Anger transfer (`combat.java` addHateProcess); the Advanced Target Identification debuff; reinforcement trooper changes; the Rally Point duration rework; stim stacking and timers.
- Entertainer: Focused Control, Show Stopper, Stage Presence, The Show Must Go On and Encore (no expertise or skills rows); the Last Dance hologram duration; the entertainer reset; group dance commands; breakdance 3-6 (`performance/performance.tab`); the Unhealthy Fixation stun handler.
- Guilds: everything from 19.10 to 19.13 (squad PvP, space guild war, war endings, the GuildWar channel, recruiting, leaderboard places 6-10 and their travel points).
- Instances: the 19.23 removal of lockouts and keys.
- Beast Master: the bazaar category rows (`commodity/advanced_search_attribute.tab`), most 19.9 special and family rows, and the 19.23 DNA changes.
- Droid toolbar: the Dec 2011 client command tables have an `autoAddToToolbar` column; SWG-Source command tables do not (GU-19.5-067).

## Contents

**Background**
- [Timeline and method](Game-Update-19-Timeline-and-Method): every update with dates, how the data was gathered, grade and status definitions, and SWG-Source status by subsystem
- [Open questions, contradictions and supersessions](Game-Update-19-Open-Questions)

**Patch notes (summary plus a blank SOE-text slot for every line)**
- [Patch notes: Game Update 19 and hotfixes 19.1 to 19.4](Game-Update-19-Patch-Notes-19-0-to-19-4)
- [Patch notes: Hotfix 19.5 (Officer revamp)](Game-Update-19-Patch-Notes-19-5-Officer)
- [Patch notes: Hotfixes 19.6 to 19.11](Game-Update-19-Patch-Notes-19-6-to-19-11)
- [Patch notes: Hotfix 19.12 (Entertainer revamp)](Game-Update-19-Patch-Notes-19-12-Entertainer)
- [Patch notes: Hotfixes 19.13 to 19.23](Game-Update-19-Patch-Notes-19-13-to-19-23)

**Requirements by subsystem (live behaviour and SWG-Source master status)**
- [Officer](Game-Update-19-Officer)
- [Entertainer](Game-Update-19-Entertainer)
- [Beast Master](Game-Update-19-Beast-Master)
- [Guilds and GCW](Game-Update-19-Guilds-and-GCW)
- [Events, storyteller and veteran rewards](Game-Update-19-Events)
- [Witches of Dathomir reference rows](Game-Update-19-Witches-of-Dathomir-Rows)
- [Other systems](Game-Update-19-Other-Systems)

**Appendices**
- [Appendix: qa-testing issues](Game-Update-19-Appendix-QA-Testing-Issues): all 268 GU19 issues
- [Appendix: sources](Game-Update-19-Appendix-Sources)

## Sources and confidence

Every patch-note line comes from a Wayback Machine capture of SOE's "Current Update" page or an SOE forum announcement (primary evidence). Each line was paraphrased; SOE's wording is not republished, and each line has a blank fill-in slot linked to its capture. The community mirror (swglegends.com) is listed but was not used as evidence. The SWG-Source comparison is a static, mechanical comparison of `dsrc` `master` at 3ed6a44e8 (datatable rows cell by cell, plus code and term searches, with about 50 rows checked by hand). Nothing was run on a server. The gap grades and supersession links are unreviewed. Dec 2011 client values come from the shipped client datatables. Text for 19.14 to 19.18 exists only in the qa-testing tracker and on the mirror, so treat it as secondary.
