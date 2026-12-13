← [Game Update 21](Game-Update-21)

# Game Update 21: other systems

The remaining 30 rows: events, collections, quests, items, space, missions, beast mastery and client options.

Columns: **live (2011)** is the catalogue paraphrase of what changed on the live game. **rank** is the baseline classification (status against the original server code as first committed to SWG-Source in 2013, its confidence, gameplay impact 1-5 and client evidence score 0-3; see [Sources and ranking](Game-Update-21-Appendix-Sources-And-Ranking)) plus, for atmospheric rows, the verdict from AI-assisted review of pre-2014 gameplay videos. **superseded by** lists later catalogue rows that change the rule. **SWG-Source master** is PRESENT / PARTIAL / ABSENT / UNKNOWN / N/A with file:line evidence.

Path shorthands in the SWG-Source column: `AF` = `dsrc/sku.0/sys.server/compiled/game/script/library/atmospheric_flight.java`; `TP` = `.../script/library/atmospheric_target_practice.java`; `ML` = `.../script/item/weapon/atmospheric_missile_launcher.java`; `CTG` = `dsrc/sku.0/sys.shared/compiled/game/datatables/command/command_table_ground.tab`; base_player = `.../script/player/base/base_player.java`; collection.tab = `dsrc/sku.0/sys.shared/compiled/game/datatables/collection/collection.tab`. dsrc line numbers are at master `3ed6a44e8` (13 Dec 2026, after the atmospheric-flight merges dsrc PR #432 and src PR #58); src paths are at `4659a0ac8`.

## Events: Galactic Moon Festival and flavour lines

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.4-003 | 21.4 (2011-10-20) | Jabba's festival returns bringing spooky rewards and a badge; join at the Moenia starport (waypoint 4790 -4777) and Mos Eisley starport (waypoint 3523 -4806) for another haunted season. | PARTIAL (medium), impact 2, client evidence 1 | — | **PRESENT**: GMF 2011: halloween_badge_11 (collection.tab :552) granted by conversation/halloween_vendor.java :101-325 (bd1f84437, 2018); halloween_vendor.tab "2010/2011 items" (27535b1b7) | [qa-testing #770](https://github.com/SWG-Source/qa-testing/issues/770) |
| GU-21.4-004 | 21.4 (2011-10-20) | Halloween flavour text about trick or treating and zombies. | not classified (announcement) | — | **N/A**: announcement | none found |
| GU-21.4-005 | 21.4 (2011-10-20) | The GMF vendor stocks a new hutt costume. | ABSENT (high), impact 1, client evidence 3 | — | **PRESENT**: item_costume_hutt_female in datatables/item/vendor/halloween_vendor.tab :44 (600, 2011); command_table.tab :1828 costume_hutt_female; player_utility.java :2006 | [qa-testing #770](https://github.com/SWG-Source/qa-testing/issues/770) |
| GU-21.6-003 | 21.6 (2011-11-10) | Announces the Galactic Moon Festival has ended. | not classified (announcement) | — | **N/A**: announcement | none found |
| GU-21.6-035 | 21.6 (2011-11-10) | Flavour text: Rebel and Imperial data is stolen and players must hunt for another factional data disk. | not classified (announcement) | — | **N/A**: announcement | [qa-testing #747](https://github.com/SWG-Source/qa-testing/issues/747) |
| GU-21.6-036 | 21.6 (2011-11-10) | Under the Imperial Community Building ordinance, personal packs of high yield ordnance go to all. | ABSENT (low), impact 1, client evidence 0 | — | **UNKNOWN**: item not identified (no high_yield/ordnance item rows found) | [qa-testing #746](https://github.com/SWG-Source/qa-testing/issues/746) |

## Collections: Scavenger Hunt

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.5-017 | 21.5 (2011-10-27) | Conversation with the Reprogrammed Collection Droid was adjusted. | ABSENT (medium), impact 1, client evidence 3 | — | **PARTIAL**: eow_scavenger_* rows in collection.tab (final-day table, 11dbe6a4d 2018); no Reprogrammed Collection Droid script (systems/event_perk/scavenger_droid.java is the older event-perk game) | [qa-testing #758](https://github.com/SWG-Source/qa-testing/issues/758) |
| GU-21.5-018 | 21.5 (2011-10-27) | The Corellia Times vendor offers the Meatlump scavenger collection item. | ABSENT (high), impact 1, client evidence 2 | — | **ABSENT**: datatables/item/vendor/mtp_corellia_times_vendor.tab has no scavenger item | [qa-testing #758](https://github.com/SWG-Source/qa-testing/issues/758) |
| GU-21.6-027 | 21.6 (2011-11-10) | A hint about the collection's final required item comes from the Scavenger Droid. | ABSENT (medium), impact 1, client evidence 3 | — | **ABSENT**: no Scavenger Droid conversation (eow_scavenger only in collection.tab) | [qa-testing #751](https://github.com/SWG-Source/qa-testing/issues/751) |
| GU-21.6-028 | 21.6 (2011-11-10) | Corrected the Scavenger droid handing out an incorrect disk/badge. | ABSENT (medium), impact 1, client evidence 3 | — | **ABSENT**: as GU-21.6-027 | [qa-testing #751](https://github.com/SWG-Source/qa-testing/issues/751) |
| GU-21.6-029 | 21.6 (2011-11-10) | A Rebel or Imperial disk can be traded for the other. | ABSENT (medium), impact 1, client evidence 2 | — | **ABSENT**: no disk exchange | [qa-testing #751](https://github.com/SWG-Source/qa-testing/issues/751) |

## Quest content: Jabba's Palace and Mustafar

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.5-015 | 21.5 (2011-10-27) | A new NPC appears outside Jabba's palace. | ABSENT (low), impact 2, client evidence 0 | — | **UNKNOWN**: NPC not identified (baseline classification) | [qa-testing #759](https://github.com/SWG-Source/qa-testing/issues/759) |
| GU-21.5-016 | 21.5 (2011-10-27) | Entering sections of Jabba's Palace no longer requires quests or prerequisites. | ABSENT (medium), impact 2, client evidence 0 | — | **ABSENT**: theme_park/gating/jabba/throne_block.java :22-30 and stairs_block.java still require quests | [qa-testing #759](https://github.com/SWG-Source/qa-testing/issues/759) |
| GU-21.6-026 | 21.6 (2011-11-10) | On Mustafar, creatures can drop 3 Rebel and Imperial data disk fragment components, which are combined in the Chu-Gon Dar cube. | ABSENT (high), impact 2, client evidence 3 | — | **PARTIAL**: col_chugon_cube_imperial/rebel collection rows only (collection.tab); som_cube_loot.tab has no fragments; no final_data_disk templates | [qa-testing #752](https://github.com/SWG-Source/qa-testing/issues/752) |

## Creatures and NPCs: Meatlump Hideout

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.6-033 | 21.6 (2011-11-10) | The Corellia Meatlump Hideout is open to all players. | ABSENT (high), impact 2, client evidence 0 | — | **ABSENT**: theme_park/meatlump/hideout/mtp_instance_enter.java :97 still checks quest task | [qa-testing #748](https://github.com/SWG-Source/qa-testing/issues/748) |

## Items: no-trade-removable flags and data disks

SWG-Source has had a removable-no-trade mechanism since 2020 (commit 476b70543: `script/item/special/no_trade_removable.java` and `datatables/no_trade/no_trade_removable.tab`, 74 rows), but none of the GU21 items is listed in its table yet.

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.0-022 | 21.0 (2011-09-15) | Datapad objects Cloud City Airspeeder and Deluxe Floater are now marked no trade removable. | ABSENT (medium), impact 1, client evidence 2 | — | **ABSENT**: removable-no-trade mechanism PRESENT since 2020 (476b70543, script item/special/no_trade_removable.java, datatables/no_trade/no_trade_removable.tab 74 rows) but neither item_tcg_loot_reward_series6_a1_deluxe_floater nor series8_single_pod_airspeeder is listed (master_item.tab :7939/:8325 still item.special.nomove) | [qa-testing #783](https://github.com/SWG-Source/qa-testing/issues/783) |
| GU-21.4-009 | 21.4 (2011-10-20) | The Imperial Flight suit can have NO TRADE removed. | ABSENT (high), impact 1, client evidence 2 | — | **ABSENT**: item_tcg_loot_reward_series1_black_flightsuit (master_item.tab :5803) still item.special.nomove; not in no_trade_removable.tab | [qa-testing #768](https://github.com/SWG-Source/qa-testing/issues/768) |
| GU-21.6-030 | 21.6 (2011-11-10) | Data Disks stack. | ABSENT (medium), impact 1, client evidence 1 | — | **ABSENT**: final_data_disk templates absent | [qa-testing #750](https://github.com/SWG-Source/qa-testing/issues/750) |

## Jedi: no-trade-removable crystals and robes

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.6-031 | 21.6 (2011-11-10) | Many Jedi color crystals are flagged no trade removable. | ABSENT (high), impact 2, client evidence 1 | — | **ABSENT**: no crystals in no_trade_removable.tab | [qa-testing #749](https://github.com/SWG-Source/qa-testing/issues/749) |
| GU-21.6-032 | 21.6 (2011-11-10) | Elder robes are flagged no trade removable. | ABSENT (high), impact 2, client evidence 1 | — | **ABSENT**: no elder robes in no_trade_removable.tab | [qa-testing #749](https://github.com/SWG-Source/qa-testing/issues/749) |

## Space

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.2-010 | 21.2 (2011-09-29) | Fix ship booster stopping until the computer is restarted. | ABSENT (low), impact 2, client evidence 0 | — | **UNKNOWN**: engine (ShipObject_Components.cpp booster); not checked | [qa-testing #779](https://github.com/SWG-Source/qa-testing/issues/779) |
| GU-21.2-011 | 21.2 (2011-09-29) | Droid overload programs persist when hyperspacing between space zones. | ABSENT (low), impact 2, client evidence 0 | — | **UNKNOWN**: space hyperspace path not checked | [qa-testing #778](https://github.com/SWG-Source/qa-testing/issues/778) |
| GU-21.3-016 | 21.3 (2011-10-13) | Space loot no longer triggers an erroneous "inventory full" message for players. | ABSENT (low), impact 1, client evidence 1 | GU-21.4-015 refix (high) | **UNKNOWN**: space loot inventory check not compared | none found |
| GU-21.3-017 | 21.3 (2011-10-13) | Raise the chance of GCW2 components dropping from tier 3+ ships. | ABSENT (high), impact 2, client evidence 2 | — | **PARTIAL**: GCW2 components exist (ship_components.tab wpn_borstel_experimental, eng_kuat_experimental; sold by imperial/rebel_space_gcw_vendor.java) but not in space_loot/space_rls drop tables | [qa-testing #771](https://github.com/SWG-Source/qa-testing/issues/771) |
| GU-21.4-015 | 21.4 (2011-10-20) | Fix a false inventory-full warning when picking up space loot. | ABSENT (low), impact 1, client evidence 1 | — | **UNKNOWN**: not compared | [qa-testing #765](https://github.com/SWG-Source/qa-testing/issues/765) |

## Mission terminals

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.2-016 | 21.2 (2011-09-29) | Destroy mission payouts are no longer reduced for Traders and Entertainers. | ABSENT (high), impact 3, client evidence 0 | — | **ABSENT**: library/missions.java :135-142 still adds +10 (entertainer) / +20 (trader) to the payout divisor | [qa-testing #776](https://github.com/SWG-Source/qa-testing/issues/776) |
| GU-21.2-017 | 21.2 (2011-09-29) | Remove daily mission limits on XP and credit bonuses. | ABSENT (high), impact 3, client evidence 0 | — | **PARTIAL**: XP daily limit made configurable (config Custom.dailyMissionXpLimit, missions.java :36-42, 34d5919da, 2018) and traders/entertainers excluded (:120); cash daily divisor kept (alterMissionPayoutDivisorDaily :149, DAILY_MISSION_CASH_REWARD 15) | [qa-testing #776](https://github.com/SWG-Source/qa-testing/issues/776) |

## Beast mastery

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.6-034 | 21.6 (2011-11-10) | Beast mutation chances are five times higher. | ABSENT (high), impact 2, client evidence 0 | — | **ABSENT**: library/incubator.java :40 BASE_MUTATION_CHANCE 2.0f, unchanged since conversion (no commit after 2015 changes it) | none found |

## Client UI (graphics options)

| id | update | live (2011) | rank | superseded by | SWG-Source master | issues |
|---|---|---|---|---|---|---|
| GU-21.0-020 | 21.0 (2011-09-15) | Add a "Disable Fog" option to the Graphics tab of Options. | UNKNOWN (high), impact 1, client evidence 0 | — | **N/A**: client-only | [qa-testing #784](https://github.com/SWG-Source/qa-testing/issues/784) |
| GU-21.0-021 | 21.0 (2011-09-15) | Hint: the Graphics tab's "Viewing Distance" slider in Options sets the "look ahead" detail level to suit you and your system. | not classified (announcement) | — | **N/A**: client hint | [qa-testing #784](https://github.com/SWG-Source/qa-testing/issues/784) |
