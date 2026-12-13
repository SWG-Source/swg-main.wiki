# Game Update 17 (2010) and its hotfixes

Game Update 17 went live on 24 June 2010 and was followed by twelve hotfixes up to 16 October 2010 (17.1 to 17.12, with 17.6 "Galactic Leaders" released as a game update of its own). Together they brought Empire Day VII / Remembrance Day VII, the Bounty Hunter revamp, rules for player-placed factional bases, the GCW Leaderboard, Guild and City Waypoint Registries, the Fishing Leaderboard and records, ELUSIVE fish, the Rare Loot System and reverse engineering changes. These pages list all 222 catalogued patch-note lines, describe what changed on live, and compare each line with SWG-Source `master`.

## Key findings

1. **13 releases, 222 lines.** 17.0 (2010-06-24), 17.1 (06-29), 17.2 (07-15), 17.3 (07-20), 17.4 (08-03), 17.5 (08-19), 17.6 (09-02), 17.7 (09-09), 17.8 (09-23), 17.9 (09-30), 17.10 (10-07), 17.11 (10-14), 17.12 (10-16). 189 lines are actionable; the rest are announcements, legal footers and flavour. Empire Day VII was extended to 3 August 2010, and HF17.4 marks its end.
2. **The HF17.2 Bounty Hunter revamp is mostly missing from master.** 22 of 36 Bounty Hunter and combat rows are ABSENT: the expertise boxes (Intense Assault 5/10/15%, Ambush Intensity 10/20/30%, Honed Reflexes, Reactive Armor, Improved Kinetic Armor 500 per point, Survival Instinct, Enduring Assault, the 3-point Man Hunter, Assault/Ambush Efficiency) still hold pre-17.2 values. The new skill-mod keys (`cooldown_line_sh`, `assult_action_buff`, `bh_detect_camo_chance`, `dm_crit_advanced`) do not exist on master.
3. **Flawless Strike was changed twice.** 17.0 fixed its +15% bead chance; 17.2 replaced that with a deterministic bead and cut the cooldown by 5 seconds to 49. Master's cooldown is still 54, while `bh_flawless_proc_chance_1` already holds the post-17.2 client value 25 (from the 2013 initial commit `485a01919`).
4. **GCW base rules and officer perks exist only on the `3.1` branch.** The 17.2 base map category, 51% contested-region rule, per-base score bonus, officer cloning-sickness perks at 70% planet control and proximity-scaled Factional Presence (GU-17.2-035 to 045), plus the 17.6 rule that PvP kills count only when the killer is FP-eligible, are in `04a32e3e9`, `ebd13f157`, `530f543e3` and `2fc6ea8e3`. **None of these four commits is on master**, yet about 15 dsrc issues were closed as implemented via them. Reviewers found that the base-bonus values do not come from the notes and that the officer-perk values differ from them.
5. **HF17.8 invasion quest values are not on master.** Live required 20 fatigue ticks for Cure Fatigue and paid 250 GCW for Rally Troops. Master still has 10 and 12; the fix (`2fc6ea8e3`) is 3.1 only.
6. **The GCW Leaderboard (GU17.6) is not on master.** Master has only the badge/title collection rows (`collection.tab` `bdg_gcw_leaderboard_*`, line 608 onward) and src has a `gcw_leaderboard.tab` DB schema. The leaderboard scripts (`systems.leaderboard`, `library/leaderboard.java`) are on 3.1 only, and dsrc #202-#209 are still open. Master's join-time tracking (`788a36dc3`) was found on review to always evaluate false.
7. **Guild and City Waypoint Registries do not exist anywhere in SWG-Source.** Live had 25-waypoint registries for guilds of 10+ members and for cities, opened with `/guildWaypoints` and `/cityWaypoints`. There is no registry identifier in dsrc master or src. The guild/city travel-point perk (2 points for 1st and 2nd place, 1 for 3rd to 5th, a list of allowed planets, a 1-minute reactivation wait) is also absent. `travel.java:471` `qualifiesForGcwTravelPerks` is a separate perk.
8. **Waypoint limit.** Live raised it to 250 in 17.2. SWG-Source src `ConfigServerGame.cpp:343` is still 100.
9. **Fishing (HF17.9) exists only as a community approximation.** Live ranked anglers by their 10 longest non-collection fish and guilds/cities by their 25 longest, in weekly periods ending Thursday 19:00 GMT. It tracked galaxy and personal records for 70 fish (7 types by 10 planets), started all records with NPC holders, and capped ELUSIVE fish at 70 per galaxy. Master has a 2020 community system (`ed2d71784`, `ce2d8cd7f`, `03e716c80`; `library/fishing.java`, `elusive_fish.tab`) and the collection rows. The weekly leaderboard, NPC record holders and titles are not verified.
10. **Rare Loot System (17.10, 17.12).** Master has a 2018 community RLS (`4ff6a046c`, `datatables/loot/loot_items/rls/rare_loot.tab`). SOE's 17.12 list revamp is not verified against it.
11. **Beast Master changes on master are community versions.** The BFF threshold is halved (`beast_lib.java:183-185`, `8f34a1c3e`), but that change halves every threshold. Supplement loyalty (`ddb9fad13`) multiplies loyalty by the percent and was judged defective. Pet mission XP uses a community 50% (`4e31f6023`, `mission_base.java:161`). The new mounts (`beasts.tab:91,143`) and nexu/reek/hawk bat (`beasts.tab:154-156`) are present.
12. **Storyteller placement is on master.** There is an `allow_roof` column in `storyteller_item.tab`, and `storyteller.java:404` `allowTokenPlacementOnRoofs` (`81b3d9210`, 2014) handles roof placement. The token examine-window text is not verified.
13. **No-Trade changes are mixed.** Officer stims are tradable on master (`officer_drop_item.java`, since `cd4436fc0`), and the two anniversary paintings lost their no-trade flag. The re-deeded YT-2400 deed still has `item.special.nomove` (`yt2400_deed.tpf:9`). A `no_trade_removable.java` mechanism exists (`476b70543`), but SOE's removal lists were in forum topic 1080498, which was never captured.
14. **Crafting-station buffs.** Live made them undispellable in 17.9; master has `ea388c6e8`. PR #336 sets `PLAYER_REMOVABLE 0`, which differs from the December 2011 client data.
15. **7th anniversary gifts (17.1 to 17.10).** The notes never name the gift items. No 7th-anniversary identifiers exist on master, so these rows are UNKNOWN. dsrc #324 (Year 4 gift) was closed via `1fdcf9f21`, an unrelated 3.1-only vehicle-kit commit.
16. **Bounty Hunter respec.** Master's `respec_version.tab` value of 5 for bounty_hunter comes from a community global reset, not from the 17.2 free respec.
17. **Reverse engineering (17.11).** Live guaranteed +1 per iteration, with up to +5 (previously +1). Master's `b358dfe35` caps power-ups; the +1/+5 rule is not verified.
18. **Invasions.** City invasions were staggered across Bestine, Dearic and Keren in 17.5, and 17.8 added a 30-minute start delay after restart. Master has `0f0f0ce17` ("Updated city invasion order to match live", 2021) and an invasion-timer rewrite (`a9767f6f3`), but dsrc #198 is still open and the 30-minute delay is not verified.

## How SWG-Source master compares

Status of the 222 rows on SWG-Source dsrc `master` @ `3ed6a44e8` (engine src `master` @ `cb441fb1`): **PRESENT 10, PARTIAL 45, ABSENT 65, UNKNOWN 60, N/A 42**.

| area | rows | PRESENT | PARTIAL | ABSENT | UNKNOWN | N/A |
|---|---|---|---|---|---|---|
| [Bounty Hunter and combat](Game-Update-17-Requirements-Bounty-Hunter-and-Combat) | 36 | 1 | 4 | 22 | 9 | 0 |
| [Galactic Civil War](Game-Update-17-Requirements-GCW) | 39 | 1 | 10 | 21 | 6 | 1 |
| [Guilds, cities and waypoints](Game-Update-17-Requirements-Guilds-Cities-and-Waypoints) | 27 | 0 | 0 | 20 | 4 | 3 |
| [Beast Master](Game-Update-17-Requirements-Beast-Master) | 12 | 1 | 8 | 0 | 1 | 2 |
| [Fishing](Game-Update-17-Requirements-Fishing) | 41 | 0 | 14 | 0 | 18 | 9 |
| [Events and rewards](Game-Update-17-Requirements-Events-and-Rewards) | 27 | 3 | 2 | 0 | 16 | 6 |
| [Items, loot, crafting and storyteller](Game-Update-17-Requirements-Items-Loot-Crafting-and-Storyteller) | 32 | 4 | 7 | 2 | 6 | 13 |
| [Other](Game-Update-17-Requirements-Other) | 8 | 0 | 0 | 0 | 0 | 8 |

**What master has.** Empire Day NPC and quest rows (Theed and Coronet recruiters). Tradable officer stims (`sku.0/sys.server/compiled/game/script/item/special/officer_drop_item.java`). Storyteller roof/interior placement (`script/library/storyteller.java:404`). The two anniversary paintings without no-trade. Restuss weapon deconstruction (`3e183b2db`). Crafting-station buffs (`ea388c6e8`). The BFF threshold change (`script/library/beast_lib.java:183-185`). Several post-GU17 data values from the 2013 initial commit, such as flawless bead rows, the jewelry set bonus value of 2 and a second AT-XT seat.

**What master has only as community approximations.** Fishing leaderboard, records and ELUSIVE fish (2020). Rare Loot System (2018). Recruiter helmets (`eaaaf5236`; costs are not from the notes). Invasion order and timers. The no-trade-removable mechanism. Beast Master loyalty, supplements and mission XP. These are marked PARTIAL or UNKNOWN because their values or logic have not been confirmed against the notes.

**What master lacks (live had it).**

- The HF17.2 Bounty Hunter expertise data and the Flawless Strike cooldown of 49.
- Probe-droid AFK and structure alerts. These are UNKNOWN: name searches found nothing.
- The GCW base rules, officer cloning-sickness perks, FP-eligible PvP kills, and the Cure Fatigue / Rally Troops values. All are on 3.1 only.
- The GCW Leaderboard logic, the guild/city travel-point perk, and the Guild and City Waypoint Registries.
- The waypoint limit of 250 (`src/engine/server/library/serverGame/src/shared/core/ConfigServerGame.cpp:343` is 100).
- The RemoteCityHousePackup cooldown fix (no hits in dsrc or src).
- No biolink on Restuss schematic deconstruction (`script/library/weapons.java:2297-2304` unchanged).
- The tradable YT-2400 deed (`object/tangible/ship/crafted/chassis/yt2400_deed.tpf:9`).

**Where master differs from live.** The BFF change halves every loyalty threshold, not just the one in the notes. Supplement loyalty multiplies by the percent. The crafting-station buff flag (PR #336) differs from the December 2011 client. The bounty_hunter respec version of 5 is a community reset. Master's guild join-time check always evaluates false.

## Contents

Patch notes (summary plus fill-in slot for every line):

- [Patch notes: GU17.0 and Hotfix 17.1](Game-Update-17-Patch-Notes-17-0-and-17-1)
- [Patch notes: Hotfixes 17.2 to 17.5](Game-Update-17-Patch-Notes-17-2-to-17-5)
- [Patch notes: GU17.6 "Galactic Leaders" and Hotfixes 17.7, 17.8](Game-Update-17-Patch-Notes-17-6-to-17-8)
- [Patch notes: Hotfixes 17.9 to 17.12](Game-Update-17-Patch-Notes-17-9-to-17-12)

Requirements and SWG-Source status, by subsystem:

- [Requirements: Bounty Hunter and combat](Game-Update-17-Requirements-Bounty-Hunter-and-Combat)
- [Requirements: Galactic Civil War](Game-Update-17-Requirements-GCW)
- [Requirements: guilds, cities and waypoints](Game-Update-17-Requirements-Guilds-Cities-and-Waypoints)
- [Requirements: Beast Master](Game-Update-17-Requirements-Beast-Master)
- [Requirements: fishing (HF17.9)](Game-Update-17-Requirements-Fishing)
- [Requirements: events and rewards](Game-Update-17-Requirements-Events-and-Rewards)
- [Requirements: items, loot, crafting and storyteller](Game-Update-17-Requirements-Items-Loot-Crafting-and-Storyteller)
- [Requirements: other](Game-Update-17-Requirements-Other)

Method and evidence:

- [Ranking and status definitions](Game-Update-17-Ranking-and-Status-Definitions)
- [Supersession chains](Game-Update-17-Supersession-Chains)
- [Open questions and contradictions](Game-Update-17-Open-Questions)
- [Appendix: qa-testing and dsrc issues](Game-Update-17-Appendix-QA-Testing-Issues)
- [Appendix: catalogue line hashes](Game-Update-17-Appendix-Line-Hashes)
- [Appendix: sources](Game-Update-17-Appendix-Sources)

## Sources and confidence

Every row is a paraphrase of one line of SOE's own patch notes. The notes were read from the Wayback capture [20111124000421](https://web.archive.org/web/20111124000421/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current%20update) of the SOE "Current update" page, so every row is primary evidence, grade A. Release dates come from the SOE news archive. No Test Center thread matched a GU17 row. SWG-Source statuses come from reading the public dsrc and src repositories at the commits named above. "UNKNOWN" and "not verified" mean no concrete check was possible or made. Supersession links and the issue-to-row mapping were produced with automated help and are unreviewed, so treat them as guides. The catalogue rows themselves have not been reviewed by a second person yet.
