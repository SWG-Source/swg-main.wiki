← [Game Update 17 (2010) and its hotfixes](Game-Update-17)

# Requirements: items, loot, crafting and storyteller

Subsystems `items_no_trade`, `loot`, `crafting`, `economy_bazaar`, `storyteller` and the GU17.10 Rare Loot collection rows: No-Trade removals, the Rare Loot System, reverse engineering, crafting-station buffs, bazaar fixes and storyteller placement.

Columns: **live behaviour** is the own-words paraphrase of the SOE note line (see the patch-notes pages for line numbers and Wayback links). **rank** is the evidence grade, the gameplay impact score (1-5) and whether the line is testable; see [Ranking and status definitions](Game-Update-17-Ranking-and-Status-Definitions). **SWG-Source master** is the status on SWG-Source dsrc `master` @ `3ed6a44e8` (engine: src `master` @ `cb441fb1`) with file:line evidence; paths are relative to the dsrc root unless they start with `src`. "origin/3.1 only" means the change exists on the `3.1` branch but not on `master`. **qa-testing** lists the matching SWG-Source/qa-testing issue (and the dsrc issue it was transferred to, if any).

SWG-Source master here: PRESENT 4, PARTIAL 7, ABSENT 2, UNKNOWN 6, N/A 13 (of 32 rows).

## `storyteller` (5 rows)

| id | update / date | type | live behaviour | rank | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|---|
| GU-17.0-011 | 17.0 / 2010-06-24 | mechanic | Some storyteller items can be placed inside player structures, others on their balconies. | A; impact 2; testable | - | **PRESENT**: sku.0/sys.server/compiled/game/datatables/item/master_item/storyteller_item.tab allow_roof column + script/library/storyteller.java:404 allowTokenPlacementOnRoofs (81b3d9210, 2014) | [qa#393](https://github.com/SWG-Source/qa-testing/issues/393) (closed), [qa#392](https://github.com/SWG-Source/qa-testing/issues/392) (closed), [qa#391](https://github.com/SWG-Source/qa-testing/issues/391) (closed), [qa#390](https://github.com/SWG-Source/qa-testing/issues/390) (closed), [qa#389](https://github.com/SWG-Source/qa-testing/issues/389) (closed), [qa#388](https://github.com/SWG-Source/qa-testing/issues/388) (closed), [qa#387](https://github.com/SWG-Source/qa-testing/issues/387) (closed), [qa#386](https://github.com/SWG-Source/qa-testing/issues/386) (closed) |
| GU-17.0-012 | 17.0 / 2010-06-24 | ui_text | Examine window of tokens indicates whether roof placement is allowed; these can also go on balconies or porches. | A; impact 1; testable | - | **PARTIAL**: allow_roof data present (81b3d9210); examine-window text not verified | [qa#212](https://github.com/SWG-Source/qa-testing/issues/212) (closed) |
| GU-17.0-013 | 17.0 / 2010-06-24 | mechanic | Storyteller Blueprints cannot be used indoors or on building roofs. | A; impact 1; testable | - | **UNKNOWN**: not verified | [qa#385](https://github.com/SWG-Source/qa-testing/issues/385) (closed) |
| GU-17.0-014 | 17.0 / 2010-06-24 | bugfix | Multiple NPCs cannot be deployed from a building roof, preventing spawns over the edge. | A; impact 1; testable | - | **UNKNOWN**: not verified | [qa#384](https://github.com/SWG-Source/qa-testing/issues/384) (closed) |
| GU-17.0-015 | 17.0 / 2010-06-24 | mechanic | Technical problems mean the storyteller item for Tuskan Raider Combat NPCs cannot be put inside player structures or on their roof/balcony. | A; impact 1; testable | - | **UNKNOWN**: not verified | [qa#213](https://github.com/SWG-Source/qa-testing/issues/213) (closed) |

## `items_no_trade` (5 rows)

| id | update / date | type | live behaviour | rank | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|---|
| GU-17.0-016 | 17.0 / 2010-06-24 | mechanic | NO TRADE removed from additional items. | A; impact 2; not testable | - | **PARTIAL**: sku.0/sys.server/compiled/game/script/item/special/no_trade_removable.java (476b70543, GU16.9 community) exists; the 17.0 item list not verified | [qa#383](https://github.com/SWG-Source/qa-testing/issues/383) (open) |
| GU-17.0-017 | 17.0 / 2010-06-24 | mechanic | Re-deeded YT-2400 becomes tradable; existing re-deeded ones are No Trade Removable. | A; impact 2; testable | - | **ABSENT**: sku.0/sys.server/compiled/game/object/tangible/ship/crafted/chassis/yt2400_deed.tpf:9 still has nomove | [qa#382](https://github.com/SWG-Source/qa-testing/issues/382) (open) |
| GU-17.0-018 | 17.0 / 2010-06-24 | bugfix | Two paintings, "Six Years of Galaxies" and "Five Years of Galaxies", are fixed to be tradable or No Trade Removable. | A; impact 1; testable | - | **PRESENT**: master_item.tab item_vet_5_year_painting_01_01 and item_empire_day_6yr_painting lose nomove (datatable row comparison) | [qa#381](https://github.com/SWG-Source/qa-testing/issues/381) (open) |
| GU-17.2-050 | 17.2 / 2010-07-15 | mechanic | More items are added to the NO TRADE, BIOLINK-ON-PURCHASE and BIOLINK-ON-DECONSTRUCTION removal list. | A; impact 2; not testable | - | **PARTIAL**: no_trade_removable.java mechanism (476b70543); 17.2 list additions not verified | [qa#331](https://github.com/SWG-Source/qa-testing/issues/331) (open) |
| GU-17.11-005 | 17.11 / 2010-10-14 | content | More costume icons are added. | A; impact 1; testable | - | **N/A**: client icons (community costumes) | [qa#215](https://github.com/SWG-Source/qa-testing/issues/215) (open) |

## `loot` (9 rows)

| id | update / date | type | live behaviour | rank | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|---|
| GU-17.6-044 | 17.6 / 2010-09-02 | mechanic | All Restuss weapons can be deconstructed. | A; impact 2; testable | GU-17.7-005 (modifies_value, medium) | **PRESENT**: 3e183b2db (2021) adds wp.canBeDisMantled=1 | [qa#284](https://github.com/SWG-Source/qa-testing/issues/284) (open) |
| GU-17.10-001 | 17.10 / 2010-10-07 | content | New Rare Loot System gives a chance at bonus rewards for defeating encounters, including items no longer obtainable, extremely rare items and entirely new items. | A; non-actionable; testable | GU-17.12-001 (modifies_value, medium) | **N/A** | [qa#218](https://github.com/SWG-Source/qa-testing/issues/218) (open) |
| GU-17.10-002 | 17.10 / 2010-10-07 | mechanic | Anti-farming restrictions stop mob farming or spam-killing trash with area abilities; challenging mobs are required to earn rare loot chances. | A; non-actionable; testable | - | **N/A** | - |
| GU-17.10-003 | 17.10 / 2010-10-07 | mechanic | Rare loot comes in Rare, Exceptional and Legendary tiers; qualifying kills can drop a chest that must be looted and opened in inventory, and items carry a Rare Loot tag when examined. | A; non-actionable; testable | - | **N/A** | - |
| GU-17.10-008 | 17.10 / 2010-10-07 | announcement_only | Announces rare, exceptional and legendary loot discoverable while adventuring. | A; non-actionable; not testable | - | **N/A** | - |
| GU-17.10-009 | 17.10 / 2010-10-07 | mechanic | Mobs may drop a chest containing rare loot. | A; impact 3; testable | - | **PARTIAL**: 4ff6a046c (2018 community RLS), datatables/loot/loot_items/rls/rare_loot.tab | - |
| GU-17.10-010 | 17.10 / 2010-10-07 | content | Many old and new loot items are added to the Rare Loot System. | A; impact 2; testable | GU-17.12-001 (modifies_value, medium) | **PARTIAL**: 4ff6a046c (2018 community RLS), datatables/loot/loot_items/rls/rare_loot.tab | - |
| GU-17.10-012 | 17.10 / 2010-10-07 | announcement_only | Good-luck sign-off for the Rare Loot System announcement. | A; non-actionable; not testable | - | **N/A** | - |
| GU-17.12-001 | 17.12 / 2010-10-16 | balance | Rare Loot Lists are revamped: many more previously unavailable items and far fewer Life Day and Mustafarian items. | A; impact 2; testable | GU-19.7-014 (narrows_scope, medium) | **PARTIAL**: community RLS lists; SOE 17.12 revamp not verified | - |

## `crafting` (7 rows)

| id | update / date | type | live behaviour | rank | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|---|
| GU-17.7-004 | 17.7 / 2010-09-09 | balance | Crafting any of these items grants an appearance damage bonus: Deadbolt Pistol, C-M Reaper Rifle, Crusader Rifle, Crusader Carbine, Crusader Pistol. | A; impact 2; testable | - | **UNKNOWN**: not verified | [qa#279](https://github.com/SWG-Source/qa-testing/issues/279) (open) |
| GU-17.7-005 | 17.7 / 2010-09-09 | bugfix | Deconstructing Restuss weapons no longer biolinks the schematic. | A; impact 2; testable | - | **ABSENT**: sku.0/sys.server/compiled/game/script/library/weapons.java:2297-2304 same | [qa#278](https://github.com/SWG-Source/qa-testing/issues/278) (open) |
| GU-17.9-047 | 17.9 / 2010-09-30 | mechanic | Crafting station buffs cannot be dispelled or purged. | A; impact 2; testable | - | **PRESENT**: ea388c6e8 (2021) "GU 17.9 - Buffs - Crafting Stations"; PR #336 sets PLAYER_REMOVABLE 0, which differs from the December 2011 client data | [qa#221](https://github.com/SWG-Source/qa-testing/issues/221) (open) |
| GU-17.11-001 | 17.11 / 2010-10-14 | announcement_only | Introduces reverse engineering changes meant to reduce time and junk loot used. | A; non-actionable; not testable | - | **N/A** | - |
| GU-17.11-002 | 17.11 / 2010-10-14 | balance | Any RE module guarantees at least +1 per iteration regardless of luck or RE score. | A; impact 3; testable | - | **UNKNOWN**: b358dfe35 caps powerups; +1/+5 iteration rule not verified | [qa#217](https://github.com/SWG-Source/qa-testing/issues/217) (open) |
| GU-17.11-003 | 17.11 / 2010-10-14 | balance | Depending on module quality, RE score and luck, an iteration can add up to +5, versus a previous maximum of +1. | A; impact 3; testable | - | **UNKNOWN**: b358dfe35 caps powerups; +1/+5 iteration rule not verified | [qa#216](https://github.com/SWG-Source/qa-testing/issues/216) (open) |
| GU-17.11-004 | 17.11 / 2010-10-14 | announcement_only | Refers readers to a forum thread for more details on the RE changes. | A; non-actionable; not testable | - | **N/A** | - |

## `economy_bazaar` (4 rows)

| id | update / date | type | live behaviour | rank | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|---|
| GU-17.8-012 | 17.8 / 2010-09-23 | bugfix | Bazaar window codestrings for some items are corrected. | A; impact 1; testable | - | **N/A**: client strings | [qa#266](https://github.com/SWG-Source/qa-testing/issues/266) (open) |
| GU-17.9-045 | 17.9 / 2010-09-30 | bugfix | Portable Bazaar Terminals with certain names that were non-functional now work. | A; impact 1; testable | - | **N/A**: client-side (not verified) | [qa#223](https://github.com/SWG-Source/qa-testing/issues/223) (open) |
| GU-17.9-046 | 17.9 / 2010-09-30 | bugfix | The All Auctions tab's Place Bid button no longer vanishes after a Portable Bazaar Terminal is used and the player then switches to the real bazaar terminal. | A; impact 1; testable | - | **N/A**: client-side (not verified) | [qa#222](https://github.com/SWG-Source/qa-testing/issues/222) (open) |
| GU-17.9-049 | 17.9 / 2010-09-30 | bugfix | More bazaar codestrings are fixed. | A; impact 1; testable | - | **N/A**: client-side (not verified) | [qa#219](https://github.com/SWG-Source/qa-testing/issues/219) (open) |

## `collections` (2 rows)

| id | update / date | type | live behaviour | rank | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|---|
| GU-17.10-004 | 17.10 / 2010-10-07 | reward_item | New collections, a badge and the title 'Fortune Hunter' are earned through the Rare Loot System. | A; non-actionable; testable | - | **N/A** | - |
| GU-17.10-011 | 17.10 / 2010-10-07 | reward_item | New collections plus a badge and the title 'Fortune Hunter' are available. | A; impact 2; testable | - | **PARTIAL**: 4ff6a046c (2018 community RLS), datatables/loot/loot_items/rls/rare_loot.tab | - |

