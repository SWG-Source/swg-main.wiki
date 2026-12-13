← [Game Update 16 (2010) and its hotfixes: what changed on live and how SWG-Source master compares](Game-Update-16)

# Requirements: professions, NPCs, cities, chat and other

Every catalogued GU16-era patch-note line in this area, with what the live game did and where SWG-Source master stands. Rows are grouped by subsystem and listed in release order within each group.

**73 rows.** SWG-Source master: PRESENT 31, PARTIAL 1, ABSENT 5, ABSENT? 1, UNKNOWN 29, N/A 5, HIGHLIGHT 1.

## How to read the tables

- **Live behaviour** is an own-words summary of one SOE patch-note line (what the live game did after that update). The update column says which update or hotfix it came from; dates are on the [hub](Game-Update-16).
- **Type / static check** gives the catalogue type (`mechanic`, `bugfix`, `balance`, `content`, `ui_text`, `reward_item`, `event_temporary`, `announcement_only`), then the result of a static check against the original 2010-era server source that SWG-Source descends from: status / confidence, a 1-5 gameplay impact score (a reviewer's judgment, not measured) and the scope a fix would need (`none`, `datatable`, `script`, `src`, `client`, `template`, `mixed`). Whether the line can be tested in game follows. "Test Center" links are SOE Test Center forum threads that corroborate the line.
- **Superseded by** names later catalogue rows that change the same thing (relation and confidence; these links were made by model-assisted comparison of paraphrases and are unreviewed).
- **SWG-Source master** is the state of SWG-Source `dsrc`/`src` `master` (checked 2026-12-13):
  - `PRESENT` the post-change state is in master; `PRESENT*` master carries the later, superseding state; `PARTIAL` part of it is; `ABSENT` master still shows the pre-change state or lacks the content; `ABSENT?` the static check says missing but no line was compared by hand; `UNKNOWN` client-only or not decidable from server files, or not verified; `N/A` announcement or flavour line; `HIGHLIGHT` a highlight line that restates another row.
  - "inherited:" means the cited line is unchanged from the original source, so master has had it from the start. Paths without a prefix are in the same relative place as the original file (`sku.0/...`; `.script` files are `.java` in SWG-Source). Line numbers are 1-based.
- **qa-testing** links SWG-Source/qa-testing issues for the row ("approved" = the issue carries the `qa-approved` label).

## Bounty Hunter

9 rows. SWG-Source master: PRESENT 4, UNKNOWN 5.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-097 | 16.0 | The Armor Break debuff stat appears in the character statistic summary. | ui_text; static check PRESENT/low, impact 1, scope client; testable | - | **PRESENT**: inherited: skill_mod_listing.tab:46 | [#149](https://github.com/SWG-Source/qa-testing/issues/149) open |
| GU-16.0-098 | 16.0 | Armor Break debuff icon hover text shows correct statistics. | ui_text; static check UNKNOWN/low, impact 1, scope client; testable | - | **UNKNOWN**: sku.0/sys.shared/compiled/game/datatables/buff/buff.tab:67 armorBreak: only SWG-Source schema columns added; tooltip text is client data | - |
| GU-16.0-099 | 16.0 | Ambush expertise Advanced Armor Break shows Ambush Critical Chance in character statistics; the stat already worked in combat. | ui_text; static check PRESENT/medium, impact 1, scope none; testable | GU-17.2-006 (modifies_value, low) | **PRESENT**: inherited: skill_mod_listing.tab:31 | - |
| GU-16.0-100 | 16.0 | Armor Break effect descriptions are updated. | ui_text; static check UNKNOWN/high, impact 1, scope client; testable | - | **UNKNOWN**: client-side; not verified | [#161](https://github.com/SWG-Source/qa-testing/issues/161) open |
| GU-16.0-128 | 16.0 | Armor break effect descriptions are updated. | ui_text; static check UNKNOWN/high, impact 1, scope client; not testable | - | **UNKNOWN**: client-side; not verified | [#161](https://github.com/SWG-Source/qa-testing/issues/161) open |
| GU-16.BugBash-046 | 16.BugBash | Probe and Probot tracking response times are reduced significantly, though randomly. | balance; static check UNKNOWN/low, impact 2, scope script; testable | - | **UNKNOWN**: inherited: mission_bounty.java:267 | [#108](https://github.com/SWG-Source/qa-testing/issues/108) open |
| GU-16.BugBash-047 | 16.BugBash | Defensive expertise is no longer linked to the sprint and duelist expertise. | balance; static check PRESENT/medium, impact 2, scope none; testable | - | **PRESENT**: inherited: skills.tab:1624, skills.tab:1632 | - |
| GU-16.BugBash-048 | 16.BugBash | Killing a player adds a flat 1000 credits to their bounty, unless the same killer recently killed that player. | mechanic; static check PRESENT/high, impact 3, scope none; testable | - | **PRESENT**: inherited: pvp.java:839, pvp.java:849 | [#106](https://github.com/SWG-Source/qa-testing/issues/106) open |
| GU-16.8-012 | 16.8 | Bounty hunter shield protection value now decrements correctly. | bugfix; static check UNKNOWN/low, impact 3, scope script; testable | - | **UNKNOWN**: inherited: bh_shields.java:28 | [#27](https://github.com/SWG-Source/qa-testing/issues/27) open |

## Smuggler

7 rows. SWG-Source master: PRESENT 4, PARTIAL 1, UNKNOWN 2.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-019 | 16.0 | Smugglers who take part in the Piracy event receive underworld faction plus several contraband items. | event_temporary; static check PARTIAL/medium, impact 2, scope script; testable | - | **PARTIAL**: inherited: space_duty_crate.java:103 | [#198](https://github.com/SWG-Source/qa-testing/issues/198) open |
| GU-16.0-123 | 16.0 | Lucky Break always lands a critical hit against NPCs. | bugfix; static check UNKNOWN/low, impact 2, scope datatable; testable | - | **UNKNOWN**: no original source line to compare; not verified | - |
| GU-16.0-124 | 16.0 | Lucky Break never misses. | bugfix; static check UNKNOWN/low, impact 2, scope datatable; testable; Test Center: [1058903](https://web.archive.org/web/20100317020729/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1058903) | - | **UNKNOWN**: no original source line to compare; not verified | - |
| GU-16.0-125 | 16.0 | Warping no longer loses the range bonus that Underworld rank provides to the weapon in hand. | bugfix; static check PRESENT/low, impact 2, scope script; testable; Test Center: [1058903](https://web.archive.org/web/20100317020729/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1058903) | - | **PRESENT**: inherited: base_player.java:1789, base_player.java:1792 | [#159](https://github.com/SWG-Source/qa-testing/issues/159) open |
| GU-16.BugBash-045 | 16.BugBash | Camouflage Ally has no effect on a target you are dueling. | bugfix; static check PRESENT/high, impact 1, scope none; testable | - | **PRESENT**: inherited: stealth.java:2894 | [#109](https://github.com/SWG-Source/qa-testing/issues/109) open |
| GU-16.BugBash-060 | 16.BugBash | The smuggler's spawned Off the Books junk dealer lets the smuggler's group buy back junk they previously sold. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: junk_dealer_smuggler.java:48, junk_dealer_smuggler.java:106 | [#139](https://github.com/SWG-Source/qa-testing/issues/139) closed, approved |
| GU-16.BugBash-062 | 16.BugBash | Fence special does not offer buy back; players must use a town junk dealer or Off the Books dealer to reach their buy back container. | mechanic; static check PRESENT/medium, impact 1, scope none; testable | - | **PRESENT**: inherited: base_player.java:11078, smuggler.java:152 | [#135](https://github.com/SWG-Source/qa-testing/issues/135) closed, approved |

## Entertainer

7 rows. SWG-Source master: PRESENT 6, UNKNOWN 1.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-108 | 16.0 | /stoplisten on a musician no longer makes the musician stop listening to themself. | bugfix; static check UNKNOWN/low, impact 1, scope script; testable | - | **UNKNOWN**: inherited: performcommands.java:389 | - |
| GU-16.0-109 | 16.0 | Dance commands (start, stop, change, pause) now take effect for every entertainer in the group. | mechanic; static check PRESENT/high, impact 3, scope none; testable | GU-19.12-064 (reverts, high); GU-19.12-065 (replaces, high) | **PRESENT**: sku.0/sys.server/compiled/game/script/player/skill/performcommands.java:92-99,116,140 loop over group `member` | - |
| GU-16.0-110 | 16.0 | The new /groupdance command switches whether you are available for group dancing and lets you give group dance commands. | mechanic; static check PRESENT/high, impact 2, scope none; testable | GU-19.12-066 (modifies_value, medium); GU-19.12-067 (extends_scope, medium) | **PRESENT**: sku.0/sys.shared/compiled/game/datatables/command/command_table.tab:751 groupdance (S:disguised 0->1 vs original source) | - |
| GU-16.0-146 | 16.0 | Dance start/stop/change commands no longer display option menus to players who did not issue them. | mechanic; static check PRESENT/high, impact 1, scope none; testable | GU-19.12-064 (narrows_scope, low) | **PRESENT**: sku.0/sys.server/compiled/game/script/player/skill/performcommands.java:99 startDance(member, params, false) | [#173](https://github.com/SWG-Source/qa-testing/issues/173) closed, approved |
| GU-16.0-147 | 16.0 | Dance start/stop/change commands report who made the change via system message. | mechanic; static check PRESENT/high, impact 1, scope none; testable | GU-19.12-064 (narrows_scope, low) | **PRESENT**: sku.0/sys.server/compiled/game/script/player/skill/performcommands.java:97 performanceMessageToSelf(member, self, ...start_dance) | - |
| GU-16.1-029 | 16.1 | Aqua, Lime and Orange prop ribbons are sold at GCW recruiters for GCW tokens. | reward_item; static check PRESENT/high, impact 1, scope none; testable | - | **PRESENT**: inherited: gcw_rebel_recruiter_vendor.tab:61, master_item.tab:8250 | - |
| GU-16.BugBash-049 | 16.BugBash | Mystical Ribbons prop is sold through GCW City Invasion token vendors. | reward_item; static check PRESENT/high, impact 1, scope none; testable | - | **PRESENT**: inherited: gcw_rebel_recruiter_vendor.tab:61, gcw_imperial_recruiter_vendor.tab:63 | [#105](https://github.com/SWG-Source/qa-testing/issues/105) open |

## Medic

2 rows. SWG-Source master: PRESENT 2.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-118 | 16.0 | Rheumatic Calamity strongly lowers the chance that its effects are strikethrough, blocked, parried or dodged. | balance; static check PRESENT/high, impact 3, scope none; testable | GU-20.0-075 (modifies_value, medium) | **PRESENT**: inherited: combat_data.tab:340 | - |
| GU-16.0-119 | 16.0 | Rheumatic Calamity damage appears in the combat log; Traumatize drains action from a target even if it has less action than the drain amount. | bugfix; static check PRESENT/medium, impact 2, scope none; testable | - | **PRESENT**: inherited: buff_handler.java:2374, combat_data.tab:340 | - |

## Officer

1 rows. SWG-Source master: PRESENT 1.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-122 | 16.0 | Paint Target 1-3 (non-expertise) works with every weapon except heavy; earlier only pistols and melee weapons. | balance; static check PARTIAL/medium, impact 2, scope datatable; testable; Test Center: [1058903](https://web.archive.org/web/20100317020729/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1058903) | - | **PRESENT**: sku.0/sys.shared/compiled/game/datatables/command/command_table.tab:334 of_deb_def_1 invalidWeapon=HEAVY (original source blank; static check PARTIAL) | - |

## Creatures and NPCs

11 rows. SWG-Source master: PRESENT 4, ABSENT 2, ABSENT? 1, UNKNOWN 4.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-149 | 16.0 | Vekis Kiyanu moves from (-63, 2727) to (-113, 2714). | content; static check PRESENT/high, impact 1, scope none; testable | - | **PRESENT**: inherited: lok_4_6.tab:8, areas_lok.tab:33 | - |
| GU-16.1-031 | 16.1 | Fixes an issue that could keep an AI from using its weapons or special attacks. | bugfix; static check UNKNOWN/low, impact 2, scope mixed; not testable | - | **UNKNOWN**: no original source line to compare; not verified | [#181](https://github.com/SWG-Source/qa-testing/issues/181) open |
| GU-16.BugBash-084 | 16.BugBash | Hutt Expeditionary Force Surveyor NPCs stop using a flame weapon. | bugfix; static check ABSENT/medium, impact 1, scope datatable; testable | - | **ABSENT**: pre-change line still present: creatures.tab:2249, ai_combat_profiles.tab:9, combat_data.tab:96 | - |
| GU-16.BugBash-089 | 16.BugBash | Many Mos Eisley NPCs turn to face players who interact with them. | mechanic; static check UNKNOWN/low, impact 1, scope mixed; testable | - | **UNKNOWN**: no original source line to compare; not verified | - |
| GU-16.BugBash-091 | 16.BugBash | Errik Darksider, an old Tatooine direction NPC, stops charging credits for misleading waypoints. | bugfix; static check ABSENT/high, impact 1, scope script; testable | - | **ABSENT**: pre-change line still present: herald_tatooine_01_errik.tpf:9, heraldtatooine2.java:70 | - |
| GU-16.BugBash-093 | 16.BugBash | All Recruiters face the player while interacting. | mechanic; static check PRESENT/medium, impact 1, scope none; testable | - | **PRESENT**: inherited: faction_recruiter_imperial.java:18, faction_recruiter_rebel.java:18 | - |
| GU-16.BugBash-097 | 16.BugBash | At Theed starport on Naboo, Imperial/Rebel guards used to appear within the walls, producing "Can't See Target" errors when attacked; this was fixed. | bugfix; static check UNKNOWN/low, impact 1, scope mixed; testable | - | **UNKNOWN**: no original source line to compare; not verified | [#79](https://github.com/SWG-Source/qa-testing/issues/79) closed, approved |
| GU-16.BugBash-098 | 16.BugBash | Nitra Vendallan in the Anchorhead cantina wears a single clothing set only. | bugfix; static check UNKNOWN/medium, impact 1, scope client; testable | - | **PRESENT**: sku.0/sys.server/compiled/game/object/mobile/dressed_tatooine_nitra_vendallan.tpf:11 sharedTemplate -> tatooine_npc/shared_nitra_vendallan.iff (qa-testing [#78](https://github.com/SWG-Source/qa-testing/issues/78) closed qa-approved) | [#78](https://github.com/SWG-Source/qa-testing/issues/78) closed, approved |
| GU-16.5-002 | 16.5 | Special load-bearing NPCs stand at chosen spots across Lok to counter sinking ground; players are asked not to kill or distract them. | content; static check ABSENT/low, impact 1, scope mixed; testable; Test Center: [1075490](https://web.archive.org/web/20100430044118/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1075490) | - | **ABSENT?**: static check found the change missing and cited no line; not searched by hand in SWG-Source (not verified) | [#77](https://github.com/SWG-Source/qa-testing/issues/77) closed, approved |
| GU-16.6-036 | 16.6 | Pfibee Jhorn near Bestine now wears just one clothing set. | bugfix; static check ABSENT/medium, impact 1, scope script; testable | - | **PRESENT**: sku.0/sys.server/compiled/game/datatables/mob/creatures.tab:3932 pfilbee_jhorn has no static_npc script; static_npc/pfilbee_jhorn.java deleted (dsrc [4d033ba4a](https://github.com/SWG-Source/dsrc/commit/4d033ba4a), [PR #311](https://github.com/SWG-Source/dsrc/pull/311)) | - |
| GU-16.12-006 | 16.12 | Sound problems on several creatures are fixed; in-fiction BBP notice appears hijacked by Rebel Alliance propaganda. | bugfix; static check UNKNOWN/medium, impact 1, scope client; not testable | - | **UNKNOWN**: client-side; not verified | - |

## Housing and player cities

9 rows. SWG-Source master: PRESENT 2, UNKNOWN 7.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-134 | 16.0 | Citizens of a player city get a CityChat channel. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: CityInterface.cpp:402, Chat.cpp:237 | [#165](https://github.com/SWG-Source/qa-testing/issues/165) closed, approved |
| GU-16.0-150 | 16.0 | Sandcrawler house provides proper storage of 350 items. | bugfix; static check PRESENT/high, impact 1, scope none; testable | - | **PRESENT**: inherited: structure_storage_override.tab:3 | - |
| GU-16.BugBash-082 | 16.BugBash | A structure cannot be destroyed when the player is inside it together with a callable droid or pet. | bugfix; static check UNKNOWN/low, impact 2, scope script; testable | - | **UNKNOWN**: no original source line to compare; not verified | [#91](https://github.com/SWG-Source/qa-testing/issues/91) closed, approved |
| GU-16.BugBash-085 | 16.BugBash | Diorama radial options work inside POB ships. | bugfix; static check UNKNOWN/low, impact 1, scope client; testable | - | **UNKNOWN**: client-side; not verified | [#89](https://github.com/SWG-Source/qa-testing/issues/89) closed, approved |
| GU-16.BugBash-086 | 16.BugBash | Fixed a problem that could stop House Admins from picking up items. | bugfix; static check UNKNOWN/low, impact 2, scope src; testable | - | **UNKNOWN**: no original source line to compare; not verified | [#88](https://github.com/SWG-Source/qa-testing/issues/88) open |
| GU-16.BugBash-090 | 16.BugBash | Fixed placement of the custom Imperial and Rebel hanging signs on a number of structures. | bugfix; static check UNKNOWN/high, impact 1, scope client; testable | - | **UNKNOWN**: client-side; not verified | [#86](https://github.com/SWG-Source/qa-testing/issues/86) open |
| GU-16.BugBash-094 | 16.BugBash | House greeters now play louder sound effects and voice-over for the Bomarr Monk, Serving Droid, Toydarian, Ewok, Jawa, Gungan, Tusken and Battle Droid types. | bugfix; static check UNKNOWN/high, impact 1, scope client; testable | - | **UNKNOWN**: client-side; not verified | [#83](https://github.com/SWG-Source/qa-testing/issues/83) closed, approved |
| GU-16.6-035 | 16.6 | City signs across many Corellia, Naboo, Rori, Talus and Tatooine cities now show the name of their city or region. | content; static check UNKNOWN/low, impact 1, scope mixed; testable | - | **UNKNOWN**: no original source line to compare; not verified | [#47](https://github.com/SWG-Source/qa-testing/issues/47) open |
| GU-16.7-007 | 16.7 | Positions of several structure signs are corrected. | bugfix; static check UNKNOWN/low, impact 1, scope mixed; testable | - | **UNKNOWN**: no original source line to compare; not verified | - |

## Chat

6 rows. SWG-Source master: PRESENT 4, ABSENT 2.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-085 | 16.0 | System creates the RebelWarRoom and ImperialWarRoom chat rooms. | mechanic; static check PRESENT/high, impact 1, scope none; testable | - | **PRESENT**: inherited: Chat.cpp:211 | - |
| GU-16.0-086 | 16.0 | Requirement: entry to these rooms is restricted to mayors and guild leaders whose city or guild shares their faction alignment and has 10 or more guild members. | mechanic; static check PRESENT/high, impact 1, scope none; testable | GU-17.6-012 (replaces, high) | **PRESENT**: inherited: Chat.cpp:603, Chat.cpp:625 | - |
| GU-16.0-135 | 16.0 | /city and /citysay send messages to the CityChat channel. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: command_table.tab:571, CommandCppFuncs.cpp:5194 | [#165](https://github.com/SWG-Source/qa-testing/issues/165) closed, approved |
| GU-16.0-136 | 16.0 | /cityTextChatRoomRejoin leaves and rejoins the city text chat room to fix chat problems. | mechanic; static check PRESENT/high, impact 1, scope none; testable | - | **PRESENT**: inherited: command_table.tab:573, CommandCppFuncs.cpp:5212 | [#166](https://github.com/SWG-Source/qa-testing/issues/166) closed, approved |
| GU-16.BugBash-030 | 16.BugBash | A Mayor chat room is created at server start and only mayors may join. | mechanic; static check ABSENT/high, impact 1, scope src; testable | - | **ABSENT**: pre-change line still present: Chat.cpp:237 | [#125](https://github.com/SWG-Source/qa-testing/issues/125) open, approved<br>[#124](https://github.com/SWG-Source/qa-testing/issues/124) open |
| GU-16.BugBash-031 | 16.BugBash | A Guild Leader chat room is created at server start and only guild leaders may join. | mechanic; static check ABSENT/high, impact 1, scope src; testable | - | **ABSENT**: pre-change line still present: Chat.cpp:236 | [#125](https://github.com/SWG-Source/qa-testing/issues/125) open, approved<br>[#124](https://github.com/SWG-Source/qa-testing/issues/124) open |

## Guilds

3 rows. SWG-Source master: PRESENT 3.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-065 | 16.0 | The guild management terminal lets the guild leader choose the guild's faction alignment. | mechanic; static check PRESENT/high, impact 3, scope none; testable | - | **PRESENT**: inherited: terminal_guild.java:257 | - |
| GU-16.0-066 | 16.0 | Changing guild faction alignment has a 1 day wait; realigning to the most recent faction has no wait. | mechanic; static check PRESENT/high, impact 2, scope none; testable | - | **PRESENT**: inherited: terminal_guild.java:534 | - |
| GU-16.0-067 | 16.0 | The guild's faction alignment shows in the guild status window. | ui_text; static check PRESENT/medium, impact 1, scope none; testable | - | **PRESENT**: inherited: guild.java:1653 | - |

## Travel and vehicles

3 rows. SWG-Source master: PRESENT 1, UNKNOWN 1, HIGHLIGHT 1.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-133 | 16.0 | Mos Eisley shuttleport travel point is lowered so players flying to it no longer get stuck. | bugfix; static check UNKNOWN/low, impact 1, scope datatable; testable | - | **UNKNOWN**: no original source line to compare; not verified | - |
| GU-16.BugBash-003 | 16.BugBash | Datapad capacity for stored vehicles is raised to 60. | mechanic; testable | - | **HIGHLIGHT**: highlight restating GU-16.BugBash-081 | - |
| GU-16.BugBash-081 | 16.BugBash | Datapad vehicle/mount limit raised to 60. | mechanic; static check ABSENT/high, impact 3, scope script; testable | - | **PRESENT**: sku.0/sys.server/compiled/game/script/library/callable.java:27 BASE_MAX_STORED_RIDEABLES = 60 (dsrc [f3936e055](https://github.com/SWG-Source/dsrc/commit/f3936e055), 2018-05-05) | [#92](https://github.com/SWG-Source/qa-testing/issues/92) closed, approved |

## User interface

3 rows. SWG-Source master: UNKNOWN 3.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-140 | 16.0 | Datapad waypoint count and ratio graphic show correct values. | bugfix; static check UNKNOWN/high, impact 1, scope client; testable | - | **UNKNOWN**: client-side; not verified | [#169](https://github.com/SWG-Source/qa-testing/issues/169) closed, approved |
| GU-16.6-034 | 16.6 | Countdown timer zip bar, like Forsake Fear's, no longer switches automatically to mouse pointer mode. | bugfix; static check UNKNOWN/medium, impact 1, scope client; testable | - | **UNKNOWN**: inherited: combat_actions.java:1395 | - |
| GU-16.10-008 | 16.10 | Character Sheet's Personal tab now lists the total play time a character has accumulated. | mechanic; static check PARTIAL/low, impact 1, scope client; testable | - | **UNKNOWN**: client source (SwgCuiCharacterSheet.cpp) is not in the SWG-Source src repo; not verified | - |

## Miscellaneous

12 rows. SWG-Source master: ABSENT 1, UNKNOWN 6, N/A 5.

| id | update | live behaviour | type / static check | superseded by | SWG-Source master | qa-testing |
|---|---|---|---|---|---|---|
| GU-16.0-001 | 16.0 | Announces Game Update 16, titled Stronghold of the Lok Revenants. | announcement_only; not testable | - | **N/A**: announcement only | - |
| GU-16.0-002 | 16.0 | Publish header for Game Update 16, Stronghold of the Lok Revenants, dated March 22nd 2010. | announcement_only; not testable | - | **N/A**: announcement only | - |
| GU-16.0-151 | 16.0 | Announces the official Star Wars Galaxies Facebook fan page. | announcement_only; not testable; Test Center: [1058903](https://web.archive.org/web/20100317020729/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1058903), [1076683](https://web.archive.org/web/20111108180918/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1076683) | - | **N/A**: announcement only | - |
| GU-16.BugBash-001 | 16.BugBash | Spring update summary: new heroic encounter loot, expanded datapad storage for vehicles and mounts, and new faction recruiter rewards purchasable with GCW invasion tokens. | announcement_only; not testable | - | **N/A**: announcement only | - |
| GU-16.BugBash-083 | 16.BugBash | /unstick at NPE Gamma Station no longer puts the player in space. | bugfix; static check ABSENT/low, impact 1, scope script; testable | - | **ABSENT**: pre-change line still present: player_instance.java:49 | - |
| GU-16.BugBash-087 | 16.BugBash | The Lucky Despot in Mos Eisley no longer contains two Dejarik tables and a Lugjack machine, which had been clipping through neighboring objects. | bugfix; static check UNKNOWN/high, impact 1, scope client; testable | - | **UNKNOWN**: client-side; not verified | - |
| GU-16.BugBash-092 | 16.BugBash | A computer terminal in the Mauler Stronghold on Naboo is rotated to face the room rather than the wall. | bugfix; static check UNKNOWN/high, impact 1, scope client; testable | - | **UNKNOWN**: client-side; not verified | [#84](https://github.com/SWG-Source/qa-testing/issues/84) closed, approved |
| GU-16.BugBash-095 | 16.BugBash | Presents no longer display wrongly above some NPCs' heads. | bugfix; static check UNKNOWN/high, impact 1, scope client; testable | - | **UNKNOWN**: client-side; not verified | [#82](https://github.com/SWG-Source/qa-testing/issues/82) open |
| GU-16.BugBash-096 | 16.BugBash | Bestine Election reward is always granted to anyone who voted in the current election. | bugfix; static check UNKNOWN/low, impact 1, scope script; testable | - | **UNKNOWN**: no original source line to compare; not verified | - |
| GU-16.5-001 | 16.5 | Lok's water level must stop rising: the planet-wide temperature on Lok was lowered to counter the water-level rise (in-fiction wording). | mechanic; static check UNKNOWN/medium, impact 1, scope client; testable; Test Center: [1075490](https://web.archive.org/web/20100430044118/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1075490) | - | **UNKNOWN**: client-side; not verified | [#77](https://github.com/SWG-Source/qa-testing/issues/77) closed, approved |
| GU-16.5-005 | 16.5 | Yellow and white crowns are removed from the Lucky Despot. | bugfix; static check UNKNOWN/high, impact 1, scope client; testable | - | **UNKNOWN**: client-side; not verified | [#76](https://github.com/SWG-Source/qa-testing/issues/76) closed, approved |
| GU-16.6-033 | 16.6 | Humorous fashion report: Gendra in Mos Eisley and Dagorel near Moenia each lose one of two backpacks worn simultaneously. | announcement_only; not testable; Test Center: [1075490](https://web.archive.org/web/20100430044118/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1075490) | - | **N/A**: announcement only | [#49](https://github.com/SWG-Source/qa-testing/issues/49) closed, approved |

