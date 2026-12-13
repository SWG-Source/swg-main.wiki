← [Game Update 16 (2010) and its hotfixes: what changed on live and how SWG-Source master compares](Game-Update-16)

# Requirements: economy, items, loot and crafting

Every catalogued GU16-era patch-note line in this area, with what the live game did and where SWG-Source master stands. Rows are grouped by subsystem and listed in release order within each group.

**62 rows.** SWG-Source master: PRESENT 38, PARTIAL 5, ABSENT 3, UNKNOWN 12, HIGHLIGHT 4.

## How to read the tables

- **Live behaviour** is an own-words summary of one SOE patch-note line (what the live game did after that update). The update column says which update or hotfix it came from; dates are on the [hub](Game-Update-16).
- **Type / static check** gives the catalogue type (`mechanic`, `bugfix`, `balance`, `content`, `ui_text`, `reward_item`, `event_temporary`, `announcement_only`), then the result of a static check against the original 2010-era server source that SWG-Source descends from: status / confidence, a 1-5 gameplay impact score (a reviewer's judgment, not measured) and the scope a fix would need (`none`, `datatable`, `script`, `src`, `client`, `template`, `mixed`). Whether the line can be tested in game follows. "Test Center" links are SOE Test Center forum threads that corroborate the line.
- **Superseded by** names later catalogue rows that change the same thing (relation and confidence; these links were made by model-assisted comparison of paraphrases and are unreviewed).
- **SWG-Source master** is the state of SWG-Source `dsrc`/`src` `master` (checked 2026-12-13):
  - `PRESENT` the post-change state is in master; `PRESENT*` master carries the later, superseding state; `PARTIAL` part of it is; `ABSENT` master still shows the pre-change state or lacks the content; `ABSENT?` the static check says missing but no line was compared by hand; `UNKNOWN` client-only or not decidable from server files, or not verified; `N/A` announcement or flavour line; `HIGHLIGHT` a highlight line that restates another row.
  - "inherited:" means the cited line is unchanged from the original source, so master has had it from the start. Paths without a prefix are in the same relative place as the original file (`sku.0/...`; `.script` files are `.java` in SWG-Source). Line numbers are 1-based.
- **qa-testing** links SWG-Source/qa-testing issues for the row ("approved" = the issue carries the `qa-approved` label).

## Economy, bazaar and junk dealers

19 rows. SWG-Source master: PRESENT 14, ABSENT 3, UNKNOWN 1, HIGHLIGHT 1.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.BugBash-005 | 16.BugBash | Junk Dealers improved: buy back the last 10 items sold, inspect items prior to selling, and flag items as NO SALE. | mechanic; testable | - | **HIGHLIGHT**: highlight restating GU-16.BugBash-065 | - |
| GU-16.BugBash-028 | 16.BugBash | Search attributes for ship components now work as intended for both Back Shield Hitpoints (Ship Component) and Front Shield Hitpoints (Ship Component). | bugfix; static check UNKNOWN/low, impact 1, scope mixed; testable | - | **UNKNOWN**: inherited: advanced_search_attribute.tab:1931, ShipComponentDataShield.cpp:159 | [#118](https://github.com/SWG-Source/qa-testing/issues/118) closed, approved |
| GU-16.BugBash-029 | 16.BugBash | The Shield Maximum Front/Back Hitpoints search attributes are removed; items having them are found via the Front/Back Shield Hitpoints (Ship Component) attributes instead. | mechanic; static check ABSENT/medium, impact 1, scope datatable; testable | - | **ABSENT**: sku.0/sys.shared/compiled/game/datatables/commodity/advanced_search_attribute.tab:1910-1911 shield_max_back_hp/front_hp still listed (qa-testing [#117](https://github.com/SWG-Source/qa-testing/issues/117) closed qa-approved: contradiction) | [#117](https://github.com/SWG-Source/qa-testing/issues/117) closed, approved |
| GU-16.BugBash-054 | 16.BugBash | On Kashyyyk the Rodian Junk Dealer lost his Wookiee conversation and Wookiee noises. | bugfix; static check PRESENT/medium, impact 1, scope none; testable | - | **PRESENT**: inherited: sku.0/sys.server/compiled/game/script/conversation/ep3_rodian_junk_dealer.java:57 (per the static check; not line-verified) | - |
| GU-16.BugBash-055 | 16.BugBash | Jawa junk dealer traders on Tatooine use their own unique conversation. | content; static check PRESENT/high, impact 1, scope none; testable | - | **PRESENT**: inherited: creatures.tab:2473, junk_dealer.java:18 | - |
| GU-16.BugBash-056 | 16.BugBash | All junk dealers share one conversation, except the Jawa dealer and player City Recycling Terminals. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: junk_dealer.java:22, junk_dealer.java:18 | [#130](https://github.com/SWG-Source/qa-testing/issues/130) closed, approved |
| GU-16.BugBash-057 | 16.BugBash | Players can flag junk items as no-sell or sellable again via city junk dealers and the smuggler "Off the Books" junk dealers. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: smuggler.java:1310, terminal_city_junk_dealer.java:170, junk_dealer_smuggler.java:171 | [#132](https://github.com/SWG-Source/qa-testing/issues/132) closed, approved<br>[#131](https://github.com/SWG-Source/qa-testing/issues/131) closed, approved |
| GU-16.BugBash-058 | 16.BugBash | Junk that was sold earlier can be repurchased from smuggler "Off the Books" dealers and from city junk dealers. | mechanic; static check PRESENT/high, impact 3, scope none; testable | - | **PRESENT**: inherited: smuggler.java:1210, junk_dealer_smuggler.java:152, terminal_city_junk_dealer.java:34 | [#139](https://github.com/SWG-Source/qa-testing/issues/139) closed, approved<br>[#132](https://github.com/SWG-Source/qa-testing/issues/132) closed, approved<br>[#131](https://github.com/SWG-Source/qa-testing/issues/131) closed, approved |
| GU-16.BugBash-059 | 16.BugBash | City junk dealers, Off the Books dealers and smuggler fence windows let players inspect items before selling. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: smuggler.java:232, base_player.java:11112 | [#129](https://github.com/SWG-Source/qa-testing/issues/129) closed, approved |
| GU-16.BugBash-061 | 16.BugBash | Items sold to any junk dealer type, including City Recycling Terminals, go into the player's buy back container. | mechanic; static check PRESENT/high, impact 2, scope none; testable | GU-16.5-003 (refix, low) | **PRESENT**: inherited: base_player.java:11190, smuggler.java:1004 | [#140](https://github.com/SWG-Source/qa-testing/issues/140) closed, approved |
| GU-16.BugBash-063 | 16.BugBash | Buy back price equals the sale price, whichever type of junk dealer was used. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: smuggler.java:1061, smuggler.java:1302 | [#137](https://github.com/SWG-Source/qa-testing/issues/137) closed, approved |
| GU-16.BugBash-064 | 16.BugBash | The credits received for the junk must be repaid before the item is returned. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: smuggler.java:1307, base_player.java:12445 | [#141](https://github.com/SWG-Source/qa-testing/issues/141) closed, approved |
| GU-16.BugBash-065 | 16.BugBash | After selling 11 items, buy back offers only the last 10 sold; the first one is unavailable. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: smuggler.java:1031 | [#138](https://github.com/SWG-Source/qa-testing/issues/138) closed, approved |
| GU-16.BugBash-066 | 16.BugBash | Buy back needs free inventory space and enough credits to pay for the item. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: smuggler.java:1225, smuggler.java:1307 | [#127](https://github.com/SWG-Source/qa-testing/issues/127) closed, approved |
| GU-16.BugBash-067 | 16.BugBash | The junk dealer hides the buy back conversation option when the player has nothing to buy back. | mechanic; static check PRESENT/high, impact 1, scope none; testable | - | **PRESENT**: inherited: junk_dealer_generic.java:625, terminal_city_junk_dealer.java:34 | [#128](https://github.com/SWG-Source/qa-testing/issues/128) closed, approved |
| GU-16.BugBash-068 | 16.BugBash | Buying back returns the very same item that was sold. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: smuggler.java:1069 | [#143](https://github.com/SWG-Source/qa-testing/issues/143) closed, approved |
| GU-16.BugBash-069 | 16.BugBash | Selling or buying back junk fails if the player moves too far from the dealer or City Recycling Terminal; smuggler fence ignores distance. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: smuggler.java:160, smuggler.java:1282 | - |
| GU-16.5-003 | 16.5 | Items can be sold again at the recycling station and through the Fence Items ability. | bugfix; static check ABSENT/medium, impact 3, scope script; testable | - | **ABSENT**: pre-change line still present: smuggler.java:281, base_player.java:11190 | - |
| GU-16.5-004 | 16.5 | Unsellable items whose message says they are still being sold become sellable once more after a logout and roughly 15 minutes of waiting. | bugfix; static check ABSENT/high, impact 3, scope script; testable | - | **ABSENT**: pre-change line still present: smuggler.java:281 | [#133](https://github.com/SWG-Source/qa-testing/issues/133) open |

## Items and No Trade

13 rows. SWG-Source master: PRESENT 8, PARTIAL 3, UNKNOWN 2.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-120 | 16.0 | Master Crafted EE3 Carbine is restricted to Bounty Hunters, matching live. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: weapon_level.tab:269 | - |
| GU-16.0-121 | 16.0 | Tenebrous Edge weapons are restricted to Spies, matching live. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: master_item.tab:6057, weapon_level.tab:288 | - |
| GU-16.0-141 | 16.0 | As a collection weapon, the Bounty Hunter DC-15 should be restricted to the Bounty Hunter profession. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: weapon_level.tab:270 | [#170](https://github.com/SWG-Source/qa-testing/issues/170) open |
| GU-16.0-142 | 16.0 | Smuggler DL-T regains its profession restriction. | mechanic; static check PRESENT/medium, impact 2, scope none; testable | - | **PRESENT**: inherited: weapon_level.tab:266, master_item.tab:5274 | [#170](https://github.com/SWG-Source/qa-testing/issues/170) open |
| GU-16.BugBash-011 | 16.BugBash | The Imperial Command Hat can be worn by both Humans and Zabraks. | bugfix; static check PARTIAL/low, impact 1, scope datatable; testable | - | **PRESENT**: sku.0/sys.shared/compiled/game/datatables/appearance/appearance_table.tab:1435 Zabrak m/f appearances added (dsrc [c66ab311c](https://github.com/SWG-Source/dsrc/commit/c66ab311c), 2020-06-09) | [#122](https://github.com/SWG-Source/qa-testing/issues/122) closed, approved |
| GU-16.BugBash-088 | 16.BugBash | The Mercenary Bandolier is renamed Mercenary Pilot Bandolier. | ui_text; static check UNKNOWN/high, impact 1, scope client; testable | - | **UNKNOWN**: client-side; not verified | - |
| GU-16.7-004 | 16.7 | Players can sit and dance while wearing the Lando costume, which now uses a Lando icon. | mechanic; static check ABSENT/medium, impact 1, scope mixed; testable | - | **PARTIAL**: sku.0/sys.shared/compiled/game/datatables/command/command_table.tab:1817 costume row: skillAnimating/sittingOnChair/disguised flags changed; Lando icon is client art | - |
| GU-16.8-011 | 16.8 | NO TRADE restriction is removed from a set of items listed in a forum post. | mechanic; static check ABSENT/low, impact 2, scope datatable; not testable; Test Center: [1080505](https://web.archive.org/web/20100516172716/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1080505) | GU-16.9-002 (modifies_value, medium) | **PARTIAL**: sku.0/sys.shared/compiled/game/datatables/../../sys.server/compiled/game/datatables/no_trade/no_trade_removable.tab (community list, dsrc [476b70543](https://github.com/SWG-Source/dsrc/commit/476b70543)); SOE forum list not compared | - |
| GU-16.8-033 | 16.8 | All costume icons now depict the creature or NPC the costume represents. | ui_text; static check UNKNOWN/medium, impact 1, scope client; testable; Test Center: [1080505](https://web.archive.org/web/20100516172716/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1080505) | GU-17.11-005 (extends_scope, low) | **UNKNOWN**: client-side; not verified | [#123](https://github.com/SWG-Source/qa-testing/issues/123) closed, approved |
| GU-16.8-035 | 16.8 | ITV deeds cannot be consumed for an ITV command the player already owns. | mechanic; static check ABSENT/high, impact 1, scope script; testable; Test Center: [1080505](https://web.archive.org/web/20100516172716/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1080505) | - | **PRESENT**: sku.0/sys.server/compiled/game/script/systems/veteran_reward/instant_travel_terminal_deed.java:37-38 hasCommand -> "already used" | [#146](https://github.com/SWG-Source/qa-testing/issues/146) closed, approved |
| GU-16.9-001 | 16.9 | Heroic Jewelry loses its Unique flag, for all past, present and future pieces. | mechanic; static check ABSENT/high, impact 3, scope datatable; testable | - | **PRESENT**: sku.0/sys.server/compiled/game/datatables/item/master_item/master_item.tab:4639 unique cleared on heroic jewelry (dsrc [555033a18](https://github.com/SWG-Source/dsrc/commit/555033a18)) | - |
| GU-16.9-002 | 16.9 | Owners can use the radial menu to permanently strip no trade from listed items; examine shows 'No Trade Removable' until done. | mechanic; static check ABSENT/high, impact 2, scope script; testable | GU-17.2-050 (extends_scope, medium) | **PRESENT**: sku.0/sys.server/compiled/game/datatables/no_trade/no_trade_removable.tab + sku.0/sys.server/compiled/game/script/item/special/no_trade_removable.java (dsrc [476b70543](https://github.com/SWG-Source/dsrc/commit/476b70543); src [49032118](https://github.com/SWG-Source/src/commit/49032118)) | [#121](https://github.com/SWG-Source/qa-testing/issues/121) open |
| GU-16.14-001 | 16.14 | NO TRADE restriction removed from more items. | mechanic; static check ABSENT/low, impact 2, scope datatable; not testable | - | **PARTIAL**: same mechanism as GU-16.8-011: community no_trade_removable.tab; SOE list not compared | - |

## Crafting

10 rows. SWG-Source master: PRESENT 6, PARTIAL 1, UNKNOWN 2, HIGHLIGHT 1.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-048 | 16.0 | New Domestics draft schematic: Imperial Command Hat, a wearable for humans only. | reward_item; static check PRESENT/high, impact 1, scope none; testable | GU-16.BugBash-011 (extends_scope, high); GU-16.0-143 (modifies_value, medium) | **PRESENT**: inherited: clothing_hat_imperial_command.tpf:14, schematic.tab:38 | - |
| GU-16.0-107 | 16.0 | A droid given only armor gets its level set correctly. | bugfix; static check PRESENT/medium, impact 2, scope script; testable; Test Center: [1058903](https://web.archive.org/web/20100317020729/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1058903) | - | **PRESENT**: inherited: pet_lib.java:5498 | - |
| GU-16.0-126 | 16.0 | Structure traders can now learn the Diagnostic Screen loot schematic, which they could craft but only engineers could learn. | bugfix; static check PRESENT/high, impact 1, scope none; testable | - | **PRESENT**: inherited: diagnostic_screen_schematic.tpf:10 | - |
| GU-16.0-127 | 16.0 | Profession restrictions on finished products from weapon trader draft schematics are removed. | mechanic; static check PRESENT/medium, impact 3, scope none; testable; Test Center: [1058903](https://web.archive.org/web/20100317020729/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1058903) | - | **PRESENT**: inherited: weapon_level.tab:47 | [#160](https://github.com/SWG-Source/qa-testing/issues/160) open |
| GU-16.0-143 | 16.0 | Command hat appearance gains female versions and no longer forces black color. | mechanic; static check PARTIAL/medium, impact 1, scope mixed; testable | - | **PARTIAL**: sku.0/sys.shared/compiled/game/datatables/appearance/appearance_table.tab:1435 shared_hat_imp_s02 adds Zabrak appearances; colour/female parts not verified | [#171](https://github.com/SWG-Source/qa-testing/issues/171) open |
| GU-16.0-144 | 16.0 | More palette colors are added for the long formal jacket and wearables sharing that palette. | content; static check UNKNOWN/medium, impact 1, scope client; testable | - | **UNKNOWN**: client-side; not verified | [#172](https://github.com/SWG-Source/qa-testing/issues/172) open |
| GU-16.BugBash-006 | 16.BugBash | A new Reverse Engineering Module is added to help produce better crafted components. | mechanic; testable | GU-17.11-002 (modifies_value, medium) | **HIGHLIGHT**: highlight restating GU-16.BugBash-053 | - |
| GU-16.BugBash-051 | 16.BugBash | RE Enhanced Module description now explains how to use it. | ui_text; static check UNKNOWN/high, impact 1, scope client; testable | - | **UNKNOWN**: client-side; not verified | [#103](https://github.com/SWG-Source/qa-testing/issues/103) open |
| GU-16.BugBash-052 | 16.BugBash | The tool refuses an Enhanced Module that is equal to or worse than the one already installed. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: reverse_engineering_tool.java:259 | [#102](https://github.com/SWG-Source/qa-testing/issues/102) open |
| GU-16.BugBash-053 | 16.BugBash | New enhance module lowers the chance of power-ups and power bits turning out worse than the values placed in the tool. | reward_item; static check PRESENT/high, impact 3, scope none; testable | GU-17.11-003 (modifies_value, medium); GU-17.11-002 (modifies_value, medium) | **PRESENT**: inherited: reverse_engineering_tool.java:253, reverse_engineering_tool.java:552 | [#101](https://github.com/SWG-Source/qa-testing/issues/101) open |

## Trader

6 rows. SWG-Source master: PRESENT 2, PARTIAL 1, UNKNOWN 3.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-101 | 16.0 | High-end foods and drinks get larger buff amounts, applied retroactively to already crafted food. | balance; static check UNKNOWN/low, impact 3, scope datatable; testable | - | **UNKNOWN**: sku.0/sys.shared/compiled/game/datatables/buff/buff.tab:134 drink_starshine_surprise: only schema columns differ; no pre-change values | [#148](https://github.com/SWG-Source/qa-testing/issues/148) open |
| GU-16.0-102 | 16.0 | Starshine Surprise becomes an artisan skill level item. | balance; static check PRESENT/medium, impact 2, scope datatable; testable | - | **PRESENT**: inherited: schematic_group.tab:289, skills.tab:244, drink_starshine_surprise.tpf:48 | - |
| GU-16.0-103 | 16.0 | Uncraftable bio-engineer subcomponents are removed as optional components from synthetic cloth and fiber panels. | bugfix; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: clothing_synthetic_cloth.tpf:16, clothing_reinforced_fiber_panels.tpf:16 | - |
| GU-16.0-104 | 16.0 | Experience from beast food is raised. | balance; static check UNKNOWN/low, impact 2, scope template; testable | - | **UNKNOWN**: inherited: beastfood_cooked_meat_substitute.tpf:47 | [#147](https://github.com/SWG-Source/qa-testing/issues/147) open |
| GU-16.0-105 | 16.0 | Field kit could not be crafted due to an uncraftable subcomponent; fixed. | bugfix; static check UNKNOWN/low, impact 2, scope template; testable | - | **UNKNOWN**: no original source line to compare; not verified | [#126](https://github.com/SWG-Source/qa-testing/issues/126) open |
| GU-16.0-106 | 16.0 | Food stat bonuses no longer show tiny decimals such as .000004; values are rounded to whole integers. | bugfix; static check PARTIAL/low, impact 1, scope script; testable | - | **PARTIAL**: inherited: food.java:141, food.java:99 | - |

## Loot

3 rows. SWG-Source master: PRESENT 1, UNKNOWN 2.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.6-032 | 16.6 | Looting odds were raised for the DXR6 Rifle Schematic and for the Geonosian Sonic Pistol schematic. | balance; static check UNKNOWN/low, impact 2, scope datatable; testable; Test Center: [1076251](https://web.archive.org/web/20100430043705/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1076251) | - | **UNKNOWN**: inherited: geo_bunker.tab:46, geo_bunker.tab:42 | - |
| GU-16.7-005 | 16.7 | Cornburr's Brain drop chance is increased. | balance; static check UNKNOWN/low, impact 1, scope datatable; testable | - | **UNKNOWN**: undead.tab: one cornburr_brain entry, as in original source; odds not comparable | - |
| GU-16.8-004 | 16.8 | Some Hoth enemies and enemies aboard the Imperial Star Destroyer may drop a Darktrooper costume. | reward_item; static check ABSENT/high, impact 2, scope datatable; testable | - | **PRESENT**: sku.0/sys.server/compiled/game/datatables/loot/loot_items/dungeon/heroic_drops.tab + master_item.tab carry the Darktrooper costume (qa-testing [#37](https://github.com/SWG-Source/qa-testing/issues/37) closed qa-approved) | [#37](https://github.com/SWG-Source/qa-testing/issues/37) closed, approved |

## Heroics

5 rows. SWG-Source master: PRESENT 4, HIGHLIGHT 1.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.BugBash-002 | 16.BugBash | Instances of Star Destroyer, Tusken, IG-88, Exar Kun and Axkva Min now offer 23 additional decorative loot drops of the heroic kind. | content; testable | - | **HIGHLIGHT**: highlight restating GU-16.BugBash-032 | [#116](https://github.com/SWG-Source/qa-testing/issues/116) closed, approved |
| GU-16.BugBash-032 | 16.BugBash | Star Destroyer, Tusken Invasion, IG-88, Exar Kun and Axkva Min instances gained 23 more heroic loot drops that are decorative. | content; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: heroic_drops.tab:22, heroic_drops.tab:25 | [#116](https://github.com/SWG-Source/qa-testing/issues/116) closed, approved |
| GU-16.BugBash-033 | 16.BugBash | IG-88 third-phase flamethrower droids stop pathing toward the mouse droids and back to home positions. | bugfix; static check PRESENT/medium, impact 2, scope none; testable | - | **PRESENT**: inherited: ig88_super_battle_droid.java:75 | [#115](https://github.com/SWG-Source/qa-testing/issues/115) open |
| GU-16.BugBash-034 | 16.BugBash | IG-88 spawning multiple times is fixed. | bugfix; static check PRESENT/medium, impact 2, scope none; testable | - | **PRESENT**: sku.0/sys.server/compiled/game/script/theme_park/heroic/ig88/ig88_controller.java:39-77 failure_time timestamp de-dup | [#114](https://github.com/SWG-Source/qa-testing/issues/114) closed, approved |
| GU-16.BugBash-035 | 16.BugBash | Resolved a defect in which destroyed objects failed to unregister from the dungeon controller. | bugfix; static check PRESENT/medium, impact 2, scope none; not testable | - | **PRESENT**: sku.0/sys.server/compiled/game/script/systems/dungeon_sequencer/ai_controller.java:120 unregisterObjectWithSequencer | [#113](https://github.com/SWG-Source/qa-testing/issues/113) open |

## Reward vendors

5 rows. SWG-Source master: PRESENT 2, UNKNOWN 2, HIGHLIGHT 1.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.BugBash-004 | 16.BugBash | GCW invasion tokens buy either a Toy AT-ST or a Toy AT-XT from faction recruiters. | reward_item; testable | - | **HIGHLIGHT**: highlight restating GU-16.BugBash-015 | - |
| GU-16.BugBash-015 | 16.BugBash | Toy AT-ST and Toy AT-XT are added to faction recruiters, purchasable with GCW invasion tokens. | reward_item; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: gcw_imperial_recruiter_vendor.tab:69, gcw_rebel_recruiter_vendor.tab:67 | - |
| GU-16.7-003 | 16.7 | Hoth Reward Vendors sell a Snowspeeder ITV that can store two preset destinations. | reward_item; static check ABSENT/high, impact 2, scope mixed; testable | - | **PRESENT**: sku.0/sys.server/compiled/game/datatables/item/itv_command_list.tab, item/master_item/master_item.tab and buildout/adventure2/echo_base.tab carry the Snowspeeder ITV (qa-testing [#44](https://github.com/SWG-Source/qa-testing/issues/44) closed qa-approved) | [#44](https://github.com/SWG-Source/qa-testing/issues/44) closed, approved |
| GU-16.8-003 | 16.8 | Infiltrator Armor is purchasable from the token vendor in Aurillia. | reward_item; testable; Test Center: [1080505](https://web.archive.org/web/20100516172716/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1080505) | - | **UNKNOWN**: not verified; see qa-testing column | [#38](https://github.com/SWG-Source/qa-testing/issues/38) closed, approved |
| GU-16.10-003 | 16.10 | Jabba's Sail Barge structure deed is now a Heroic Token Vendor item in Aurillia. | reward_item; testable | - | **UNKNOWN**: not verified; see qa-testing column | [#5](https://github.com/SWG-Source/qa-testing/issues/5) closed |

## Veteran rewards

1 rows. SWG-Source master: PRESENT 1.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.13-001 | 16.13 | 81 and 84 month veteran rewards are added. | reward_item; static check ABSENT/high, impact 2, scope datatable; testable | - | **PRESENT**: sku.0/sys.server/compiled/game/datatables/veteran_rewards/events.tab:29-30 81mo / 84mo rows | - |

