← [Game Update 21](Game-Update-21)

# Game Update 21: Galactic Civil War requirements

The 26 GCW rows: factional strike teams (The Final Battle), NPC raids on cities, planetary-control scoring and rank timing, and player-base donations. None of the strike-team, raid or scoring changes is in SWG-Source master.

Columns: **live (2011)** is the catalogue paraphrase of what changed on the live game. **rank** is the baseline classification (status against the original server code as first committed to SWG-Source in 2013, its confidence, gameplay impact 1-5 and client evidence score 0-3; see [Sources and ranking](Game-Update-21-Appendix-Sources-And-Ranking)) plus, for atmospheric rows, the verdict from AI-assisted review of pre-2014 gameplay videos. **superseded by** lists later catalogue rows that change the rule. **SWG-Source master** is PRESENT / PARTIAL / ABSENT / UNKNOWN / N/A with file:line evidence.

Path shorthands in the SWG-Source column: `AF` = `dsrc/sku.0/sys.server/compiled/game/script/library/atmospheric_flight.java`; `TP` = `.../script/library/atmospheric_target_practice.java`; `ML` = `.../script/item/weapon/atmospheric_missile_launcher.java`; `CTG` = `dsrc/sku.0/sys.shared/compiled/game/datatables/command/command_table_ground.tab`; base_player = `.../script/player/base/base_player.java`; collection.tab = `dsrc/sku.0/sys.shared/compiled/game/datatables/collection/collection.tab`. dsrc line numbers are at master `3ed6a44e8` (13 Dec 2026, after the atmospheric-flight merges dsrc PR #432 and src PR #58); src paths are at `4659a0ac8`.

## Factional strike teams (The Final Battle)

Elite strike teams sent after players running factional missions. SWG-Source has no strike-team code (`rg strike_?team` over dsrc *.java: 0 hits).

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.0-005 | 21.0 (2011-09-15) | Describes The Final Battle: elite faction strike teams hunt players who accept factional missions and disrupt minor installations and patrols. | not classified (announcement) | — | **ABSENT**: announcement; no strike-team code (rg strike_?team in *.java: 0 hits) | [qa-testing #789](https://github.com/SWG-Source/qa-testing/issues/789) |
| GU-21.1-003 | 21.1 (2011-09-22) | Strike team troops get looser orders and move around after landing. | ABSENT (medium), impact 2, client evidence 0 | — | **ABSENT**: no strike-team code | [qa-testing #782](https://github.com/SWG-Source/qa-testing/issues/782) |
| GU-21.1-004 | 21.1 (2011-09-22) | A strike team has one fewer trooper when the target is ungrouped. | ABSENT (medium), impact 2, client evidence 0 | GU-21.2-012 modifies_value (low) | **ABSENT**: no strike-team code | [qa-testing #782](https://github.com/SWG-Source/qa-testing/issues/782) |
| GU-21.1-005 | 21.1 (2011-09-22) | Imperial strike teams arrive in lambda shuttles and Rebel teams in YT-2400s. | ABSENT (medium), impact 1, client evidence 0 | — | **ABSENT**: no strike-team code | [qa-testing #782](https://github.com/SWG-Source/qa-testing/issues/782) |
| GU-21.1-006 | 21.1 (2011-09-22) | Strike team difficulty, GCW reward and Encrypted Disk loot chance scale with group size. | ABSENT (medium), impact 2, client evidence 0 | GU-21.2-012 modifies_value (medium) | **ABSENT**: no strike-team code | [qa-testing #782](https://github.com/SWG-Source/qa-testing/issues/782) |
| GU-21.2-012 | 21.2 (2011-09-29) | As balance tuning continues, strike teams come in four tiers: solo, groups of 2, groups of 3-4, and groups of 5+. | ABSENT (medium), impact 2, client evidence 0 | — | **ABSENT**: no strike-team code | none found |
| GU-21.2-013 | 21.2 (2011-09-29) | Strike Team leaders can drop weapon augmentations; Gold leaders drop Heroic-level augmentations. | ABSENT (medium), impact 2, client evidence 0 | — | **ABSENT**: no strike-team code | none found |
| GU-21.2-014 | 21.2 (2011-09-29) | Raise leaders' loot item chance so the Data Disk drop chance stays unchanged. | ABSENT (medium), impact 1, client evidence 0 | — | **ABSENT**: no strike-team code | none found |
| GU-21.2-015 | 21.2 (2011-09-29) | Strike teams despawn after 30 minutes if alive and not in combat. | ABSENT (medium), impact 1, client evidence 0 | — | **ABSENT**: no strike-team code | none found |
| GU-21.5-007 | 21.5 (2011-10-27) | Strike team leaders and troopers can drop RLS items. | ABSENT (medium), impact 2, client evidence 0 | — | **ABSENT**: no strike-team code | [qa-testing #763](https://github.com/SWG-Source/qa-testing/issues/763) |

## NPC raids

SWG-Source has the older `event/gcwraids` system from the 2013 code (Theed, Coronet, Bestine and Anchorhead raid tables), still in its pre-GU21 state. The 21.5 Kor Vella raid fix line has no catalogue row (see [Patch notes](Game-Update-21-Patch-Notes)).

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.3-003 | 21.3 (2011-10-13) | Describes both factions launching raids on cities and settlements, stirring up local groups and creatures. | not classified (announcement) | — | **N/A**: announcement; baseline already has event/gcwraids (Theed/Coronet/Bestine/Anchorhead imperial/rebel raid tables, 2013 root) | [qa-testing #775](https://github.com/SWG-Source/qa-testing/issues/775) |
| GU-21.4-010 | 21.4 (2011-10-20) | Unreleased Jedi crystals and rare loot can drop from all raid mobs, Halloween Raid Zombies among them. | ABSENT (medium), impact 2, client evidence 1 | GU-21.5-003 narrows_scope (medium) | **ABSENT**: no zombie raid (zomb_raid_start: 0 hits); raid loot change not found | [qa-testing #767](https://github.com/SWG-Source/qa-testing/issues/767) |
| GU-21.4-011 | 21.4 (2011-10-20) | A raid's start posts the attackers' location and faction to the GCW chat channel. | ABSENT (medium), impact 1, client evidence 1 | — | **ABSENT**: event/gcwraids/gcwraid.java announces only to players within 256 m (announceStatusToPlayers :387); no GCW channel | [qa-testing #767](https://github.com/SWG-Source/qa-testing/issues/767) |
| GU-21.4-012 | 21.4 (2011-10-20) | Fix raids pausing 10 minutes between waves after all mobs die; a new wave triggers shortly once corpses are gone. | ABSENT (medium), impact 2, client evidence 0 | GU-21.5-005 refix (high) | **ABSENT**: gcwraid.java invaderDied :312 relaunches after TIMEBETWEENWAVES*60 s even when all are dead | [qa-testing #767](https://github.com/SWG-Source/qa-testing/issues/767) |
| GU-21.5-003 | 21.5 (2011-10-27) | Halloween afflicted raids lose the rarest RLS drops yet retain common RLS items, Jedi items and crystals, whereas non-Halloween raids drop all RLS items. | ABSENT (medium), impact 1, client evidence 1 | — | **ABSENT**: no Halloween-afflicted raids | [qa-testing #764](https://github.com/SWG-Source/qa-testing/issues/764) |
| GU-21.5-004 | 21.5 (2011-10-27) | Ewok raids drop the correct loot. | ABSENT (low), impact 1, client evidence 0 | — | **UNKNOWN**: Ewok raid loot table not compared (auto_invasion reduced to a 36-line stub in 2016, 167fa712e) | [qa-testing #764](https://github.com/SWG-Source/qa-testing/issues/764) |
| GU-21.5-005 | 21.5 (2011-10-27) | Fix raids pausing 10 minutes between waves after all mobs die; a new wave triggers shortly once corpses are gone. | ABSENT (medium), impact 2, client evidence 0 | — | **ABSENT**: same as GU-21.4-012 (gcwraid.java :312) | [qa-testing #764](https://github.com/SWG-Source/qa-testing/issues/764) |
| GU-21.5-006 | 21.5 (2011-10-27) | Rebel and Imperial raid badges are earned only by members or faction helpers of the matching faction. | ABSENT (high), impact 1, client evidence 0 | — | **ABSENT**: gcwraid.java :353-362 grants the badge to every player within 255 m, no faction check | [qa-testing #764](https://github.com/SWG-Source/qa-testing/issues/764) |

## Planetary control, ranks and leaderboard

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.3-014 | 21.3 (2011-10-13) | Retune the weights of regions and categories in the planetary control system. | ABSENT (medium), impact 3, client evidence 0 | — | **ABSENT**: gcw_score_category.tab unchanged since 2013 root (git log) | [qa-testing #772](https://github.com/SWG-Source/qa-testing/issues/772) |
| GU-21.3-015 | 21.3 (2011-10-13) | The GCW window shows the weight each region or category contributes to planet and galaxy score. | UNKNOWN (low), impact 1, client evidence 0 | — | **N/A**: client UI | [qa-testing #772](https://github.com/SWG-Source/qa-testing/issues/772) |
| GU-21.4-006 | 21.4 (2011-10-20) | Tuesday, Thursday, and Saturday are the three weekly times GCW rank updates run, at 19:00 GMT (11:00 PST / 12:00 PDT). | ABSENT (high), impact 3, client evidence 0 | — | **ABSENT**: src ConfigServerGame.cpp :400-403 single gcwRecalcTimeDayOfWeek (4 = Thursday) 19:00 @4659a0ac8 | [qa-testing #769](https://github.com/SWG-Source/qa-testing/issues/769) |
| GU-21.4-007 | 21.4 (2011-10-20) | The leaderboard update continues weekly on Thursday at 19:00 GMT. | ABSENT (medium), impact 1, client evidence 0 | — | **ABSENT**: no GCW guild/city leaderboard found | [qa-testing #769](https://github.com/SWG-Source/qa-testing/issues/769) |
| GU-21.4-008 | 21.4 (2011-10-20) | GCW region values for North of Dearic and Dearic were exchanged. | ABSENT (low), impact 1, client evidence 0 | — | **ABSENT**: gcw_score_category.tab unchanged since 2013 root | [qa-testing #769](https://github.com/SWG-Source/qa-testing/issues/769) |

## Player bases

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.5-008 | 21.5 (2011-10-27) | Donating mines and turrets to SF Player Bases is possible, with both deeds buyable at faction recruiters. | ABSENT (high), impact 2, client evidence 0 | — | **ABSENT**: faction_perk/hq/terminal.java :529-536 still refuses turret donation to special-forces bases | [qa-testing #761](https://github.com/SWG-Source/qa-testing/issues/761) |
| GU-21.5-009 | 21.5 (2011-10-27) | SF and PvE Player Bases spawn NPCs patrolling around the base. | ABSENT (low), impact 2, client evidence 0 | — | **UNKNOWN**: base patrol spawning not verified concretely | [qa-testing #762](https://github.com/SWG-Source/qa-testing/issues/762) |
| GU-21.5-010 | 21.5 (2011-10-27) | Turrets and mines can be donated to a PvP base only while it is vulnerable. | ABSENT (medium), impact 2, client evidence 0 | — | **ABSENT**: no vulnerability gate in the donation path (terminal.java :529ff); not exhaustively checked | [qa-testing #761](https://github.com/SWG-Source/qa-testing/issues/761) |
