← [Game Update 17 (2010) and its hotfixes](Game-Update-17)

# Requirements: events and rewards

Subsystems `events`, `veteran_rewards`, `chronicles` and `quest_content`: Empire Day VII / Remembrance Day VII, the 7th anniversary gifts and finale, the AT-ST/AT-XT walker changes, veteran reward text fixes, Chronicles relic fixes and two quest fixes (Restuss NPC dialog, Nym's Lok Revenant quest).

Columns: **live behaviour** is the own-words paraphrase of the SOE note line (see the patch-notes pages for line numbers and Wayback links). **rank** is the evidence grade, the gameplay impact score (1-5) and whether the line is testable; see [Ranking and status definitions](Game-Update-17-Ranking-and-Status-Definitions). **SWG-Source master** is the status on SWG-Source dsrc `master` @ `3ed6a44e8` (engine: src `master` @ `cb441fb1`) with file:line evidence; paths are relative to the dsrc root unless they start with `src`. "origin/3.1 only" means the change exists on the `3.1` branch but not on `master`. **qa-testing** lists the matching SWG-Source/qa-testing issue (and the dsrc issue it was transferred to, if any).

SWG-Source master here: PRESENT 3, PARTIAL 2, ABSENT 0, UNKNOWN 16, N/A 6 (of 27 rows).

## `events` (19 rows)

| id | update / date | type | live behaviour | rank | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|---|
| GU-17.0-002 | 17.0 / 2010-06-24 | event_temporary | Empire Day and Remembrance Day return: factions recruit players for propaganda posting and tearing down enemy propaganda, entertainers boost morale, and traders keep supplies flowing. | A; impact 2; testable | GU-19.20-001 (replaces, medium) | **PRESENT**: same NPC/quest rows in master (datatable row comparison) | [qa#214](https://github.com/SWG-Source/qa-testing/issues/214) (open) |
| GU-17.0-003 | 17.0 / 2010-06-24 | event_temporary | Imperials find Major Brenn Tantor (propaganda), Droid Kaythree (trader and entertainer) and Mara Jade (combat) in Theed. | A; impact 2; testable | GU-19.20-002 (replaces, low) | **PRESENT**: same NPC/quest rows in master (datatable row comparison) | [qa#214](https://github.com/SWG-Source/qa-testing/issues/214) (open) |
| GU-17.0-004 | 17.0 / 2010-06-24 | event_temporary | Rebels find Captain Derlin (propaganda), Major Carlist Rieekan (trader and entertainer) and Wedge Antilles (combat) in Coronet. | A; impact 2; testable | GU-19.20-003 (replaces, low) | **PRESENT**: same NPC/quest rows in master (datatable row comparison) | [qa#214](https://github.com/SWG-Source/qa-testing/issues/214) (open) |
| GU-17.0-005 | 17.0 / 2010-06-24 | event_temporary | New badges, collections and rewards, including AT-ST and AT-XT vehicles; Mara Jade and Wedge Antilles offer a fresh way to reward fans. | A; impact 3; testable | GU-19.20-004 (modifies_value, medium); GU-19.20-005 (extends_scope, medium) | **PARTIAL**: sku.0/sys.shared/compiled/game/datatables/collection/collection.tab:520,527; fcaed2b9c (2018, community) adds Empire Day AT-XT/AT-ST to vehicle_template/stats | [qa#214](https://github.com/SWG-Source/qa-testing/issues/214) (open) |
| GU-17.1-001 | 17.1 / 2010-06-29 | event_temporary | Log in to receive the 7th anniversary year 1 gift. | A; impact 2; testable | - | **UNKNOWN**: no 7th-anniversary identifiers found by name search; gift item names unknown | [qa#376](https://github.com/SWG-Source/qa-testing/issues/376) (open) |
| GU-17.1-002 | 17.1 / 2010-06-29 | balance | AT-XT and AT-ST become two-seaters and move slightly faster. | A; impact 2; testable | - | **PARTIAL**: saddle_appearance_map walker_at_xt capacity 2 (initial commit 485a01919); vehicle_stats.tab:31,39 speed still at the pre-17.1 value | [qa#375](https://github.com/SWG-Source/qa-testing/issues/375) (closed) |
| GU-17.2-001 | 17.2 / 2010-07-15 | event_temporary | The 7th anniversary Year 2 gift is available. | A; impact 2; testable | - | **UNKNOWN**: gift names unknown; not verified | [qa#374](https://github.com/SWG-Source/qa-testing/issues/374) (open) |
| GU-17.2-046 | 17.2 / 2010-07-15 | bugfix | Players who went neutral after starting an Empire Day quest are no longer blocked from recruitment and vandalism events. | A; impact 1; testable | - | **UNKNOWN**: not verified | [qa#335](https://github.com/SWG-Source/qa-testing/issues/335) (open) |
| GU-17.4-001 | 17.4 / 2010-08-03 | event_temporary | The Year 3 anniversary gift can be claimed. | A; impact 2; testable | - | **UNKNOWN**: gift names unknown; dsrc #324 (qa #326) closed via unrelated commit 1fdcf9f21 (3.1 only) | [qa#327](https://github.com/SWG-Source/qa-testing/issues/327) (open) |
| GU-17.4-002 | 17.4 / 2010-08-03 | announcement_only | Empire Day VII / Remembrance Day VII has ended. | A; non-actionable; not testable | - | **N/A** | - |
| GU-17.5-001 | 17.5 / 2010-08-19 | event_temporary | The Year 4 anniversary gift can be claimed. | A; impact 2; testable | - | **UNKNOWN**: gift names unknown; dsrc #324 (qa #326) closed via unrelated commit 1fdcf9f21 (3.1 only) | [qa#326](https://github.com/SWG-Source/qa-testing/issues/326) → [dsrc#324](https://github.com/SWG-Source/dsrc/issues/324) (closed) |
| GU-17.6-004 | 17.6 / 2010-09-02 | event_temporary | The Year 5 gift for the 7th Year Anniversary of Star Wars Galaxies can be claimed. | A; non-actionable; testable | - | **UNKNOWN**: not verified | [qa#319](https://github.com/SWG-Source/qa-testing/issues/319) (open) |
| GU-17.6-005 | 17.6 / 2010-09-02 | event_temporary | Bonus Everything Weekend returns for Labor Day, 4am PDT Sept 2 to 4am PDT Sept 7 2010: double XP, GCW points, heroic tokens, battlefield and invasion GCW tokens, pet XP, Chronicles XP and silver tokens. | A; non-actionable; testable | GU-19.7-001 (modifies_value, medium) | **N/A** | - |
| GU-17.6-006 | 17.6 / 2010-09-02 | event_temporary | The Year 5 gift can be claimed. | A; non-actionable; testable | - | **UNKNOWN**: not verified | [qa#319](https://github.com/SWG-Source/qa-testing/issues/319) (open) |
| GU-17.6-039 | 17.6 / 2010-09-02 | bugfix | Flawless victory on Hoth during a bonus weekend correctly awards the Badge and painting. | A; impact 2; testable | - | **UNKNOWN**: same code shape; bonus-weekend fix not verified | [qa#289](https://github.com/SWG-Source/qa-testing/issues/289) (open) |
| GU-17.8-001 | 17.8 / 2010-09-23 | event_temporary | The Year 6 anniversary gift can be claimed. | A; impact 1; testable | - | **UNKNOWN**: not verified | [qa#276](https://github.com/SWG-Source/qa-testing/issues/276) (open) |
| GU-17.10-005 | 17.10 / 2010-10-07 | event_temporary | 7th Anniversary: Year 7 gift and finale available, with the seventh collection item hand-built using the Chronicles system. | A; non-actionable; testable | - | **UNKNOWN**: not verified | [qa#218](https://github.com/SWG-Source/qa-testing/issues/218) (open) |
| GU-17.10-006 | 17.10 / 2010-10-07 | event_temporary | The Year 7 gift and finale can be claimed. | A; non-actionable; testable | - | **UNKNOWN**: not verified | [qa#218](https://github.com/SWG-Source/qa-testing/issues/218) (open) |
| GU-17.10-007 | 17.10 / 2010-10-07 | event_temporary | The seventh anniversary collection item is a developer-crafted Chronicles surprise. | A; non-actionable; testable | - | **UNKNOWN**: not verified | [qa#218](https://github.com/SWG-Source/qa-testing/issues/218) (open) |

## `veteran_rewards` (2 rows)

| id | update / date | type | live behaviour | rank | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|---|
| GU-17.0-019 | 17.0 / 2010-06-24 | ui_text | 81 month veteran reward description now says it resets a single instance lockout every two days. | A; impact 1; testable | GU-19.23-009 (modifies_value, low) | **N/A**: string is client-side; master has events.tab:29 81mo row and 69af8f4b9 cooldown fix | [qa#380](https://github.com/SWG-Source/qa-testing/issues/380) (open) |
| GU-17.0-020 | 17.0 / 2010-06-24 | ui_text | Typo in the Flight of the Veteran description is corrected. | A; impact 1; testable | - | **N/A**: client string | [qa#379](https://github.com/SWG-Source/qa-testing/issues/379) (open) |

## `quest_content` (2 rows)

| id | update / date | type | live behaviour | rank | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|---|
| GU-17.7-008 | 17.7 / 2010-09-09 | bugfix | Fixed conversation error in the Restuss NPC dialog for players lacking commendations for either schematic. | A; impact 1; testable | - | **UNKNOWN**: not verified | [qa#277](https://github.com/SWG-Source/qa-testing/issues/277) (open) |
| GU-17.8-016 | 17.8 / 2010-09-23 | bugfix | Failing the first attempt at Nym's Themepark quest Rescue the Lok Revenant carries no penalty. | A; impact 1; testable | - | **UNKNOWN**: dsrc #67 closed 2020-02-05 without a fix | [dsrc#67](https://github.com/SWG-Source/dsrc/issues/67) (closed) |

## `chronicles` (4 rows)

| id | update / date | type | live behaviour | rank | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|---|
| GU-17.8-010 | 17.8 / 2010-09-23 | ui_text | Tier 1 chronicler profession box shard text now reads 'shared'. | A; impact 1; testable | - | **N/A**: client strings | [qa#268](https://github.com/SWG-Source/qa-testing/issues/268) (closed) |
| GU-17.8-011 | 17.8 / 2010-09-23 | mechanic | Kill and kill/collect chronicle relics are dropped by Nunas and Durni from now on. | A; impact 1; testable | - | **UNKNOWN**: 0 hits by name search; not verified | [qa#267](https://github.com/SWG-Source/qa-testing/issues/267) (open) |
| GU-17.8-014 | 17.8 / 2010-09-23 | ui_text | The word 'component' is spelled correctly in the Component Analysis Tool relic name and description. | A; impact 1; testable | - | **N/A**: client strings | [qa#264](https://github.com/SWG-Source/qa-testing/issues/264) (open) |
| GU-17.8-015 | 17.8 / 2010-09-23 | bugfix | Kill and kill/loot Chronicle relics are now credited for the Vile Chieftain, Flesh Renders and Tusken Blood Hunters. | A; impact 1; testable | - | **UNKNOWN**: not verified | [qa#263](https://github.com/SWG-Source/qa-testing/issues/263) (open) |

