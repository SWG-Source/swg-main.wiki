← [Game Update 17 (2010) and its hotfixes](Game-Update-17)

# Appendix: qa-testing and dsrc issues

Source: the SWG-Source/qa-testing issue list (679 issues read) and SWG-Source/dsrc issues, restricted to issues whose title starts "GU 17.x". Issues were mapped to requirement ids by automatically matching each issue body against the catalogue lines (score 0.6 or higher), with manual assignment where the match was weak; treat the mapping as a guide.

Totals: 160 issues still in qa-testing (145 open, 15 closed with the label qa-approved); 26 transferred to SWG-Source/dsrc; 3 native dsrc GU17 issues.

## Issues closed on dsrc but not on master

About 15 transferred GCW issues (14 listed below) were closed in 2021 as implemented "via" commits `04a32e3e9`, `ebd13f157`, `530f543e3` or `2fc6ea8e3`. **All four commits are only on the `origin/3.1` branch**: `git merge-base --is-ancestor <commit> origin/master` fails for each, and dsrc `master` @ `3ed6a44e8` does not contain these changes. Affected dsrc issues: #286, #287, #288, #290, #292, #293, #294, #295, #296, #328, #329, #330, #331, #332 (from qa-testing #272-275, #290, #336-346).

Closure notes from the dsrc issues: #328-#332 "via 2fc6ea8" (2021-09-19); #284 "via 2bfd64f4 + 8025be77" (2021-03-07); #282 "via ddb9fad1"; #283 "via 8f34a1c3"; #286, #287, #288, #290 "via 04a32e3e" (2021-03-31); #292 "via 04a32e3e and ebd13f15"; #293-#296 "via 530f543e" (2021-04-14); #324 "via 1fdcf9f21", a lava-resistance vehicle kit commit (also 3.1 only) that is unrelated to the anniversary gift the issue is about. The GCW Leaderboard issues #202-#209 are still open. Native issues: #67 closed 2020-02-05 with no fix, #197 closed 2020-11-20, #198 still open although `0f0f0ce17` changed the invasion order on master. (qa-testing #209 → dsrc #217 is GU16 and out of scope.)

Actionable GU17 rows with no qa-testing or dsrc issue: GU-17.2-002, GU-17.7-001, GU-17.10-009, GU-17.10-010, GU-17.10-011, GU-17.12-001.

## Issue list

| issue | title | state | requirements |
|---|---|---|---|
| [qa #212](https://github.com/SWG-Source/qa-testing/issues/212) | GU 17.0 - Storyteller - Token Examine Window Detail | closed (2021-08-30) | GU-17.0-012 |
| [qa #213](https://github.com/SWG-Source/qa-testing/issues/213) | GU 17.0 - Storyteller - Tusken Raider Combat NPC Placement | closed (2021-08-30) | GU-17.0-015 |
| [qa #214](https://github.com/SWG-Source/qa-testing/issues/214) | GU 17.0 - Event - Empire/Remembrance Day | open | GU-17.0-002, GU-17.0-003, GU-17.0-004, GU-17.0-005 |
| [qa #215](https://github.com/SWG-Source/qa-testing/issues/215) | GU 17.11 - Costume Icons | open | GU-17.11-005 |
| [qa #216](https://github.com/SWG-Source/qa-testing/issues/216) | GU 17.11 - Reverse Engineering | open | GU-17.11-003 |
| [qa #217](https://github.com/SWG-Source/qa-testing/issues/217) | GU 17.11 - Reverse Engineering | open | GU-17.11-002 |
| [qa #218](https://github.com/SWG-Source/qa-testing/issues/218) | GU 17.10 - SWG 7th Anniversary | open | GU-17.10-005, GU-17.10-006, GU-17.10-007, GU-17.10-001 |
| [qa #219](https://github.com/SWG-Source/qa-testing/issues/219) | GU  17.9 - Bazaar Broken Strings | open | GU-17.9-049 |
| [qa #220](https://github.com/SWG-Source/qa-testing/issues/220) | GU  17.9 - Guild Sponsorship Message | open | GU-17.9-048 |
| [qa #221](https://github.com/SWG-Source/qa-testing/issues/221) | GU  17.9 - Buffs - Crafting Stations | open | GU-17.9-047 |
| [qa #222](https://github.com/SWG-Source/qa-testing/issues/222) | GU  17.9 - Portable Bazaar Terminal | open | GU-17.9-046 |
| [qa #223](https://github.com/SWG-Source/qa-testing/issues/223) | GU  17.9 - Portable Bazaar Terminal | open | GU-17.9-045 |
| [qa #224](https://github.com/SWG-Source/qa-testing/issues/224) | GU  17.9 - Fishing - Elusive Fish | open | GU-17.9-044 |
| [qa #225](https://github.com/SWG-Source/qa-testing/issues/225) | GU  17.9 - Fishing - Elusive Fish | open | GU-17.9-043 |
| [qa #226](https://github.com/SWG-Source/qa-testing/issues/226) | GU  17.9 - Fishing - Elusive Fish | open | GU-17.9-042 |
| [qa #227](https://github.com/SWG-Source/qa-testing/issues/227) | GU  17.9 - Fishing - Elusive Fish | open | GU-17.9-041 |
| [qa #228](https://github.com/SWG-Source/qa-testing/issues/228) | GU  17.9 - Fishing - Elusive Fish | open | GU-17.9-040 |
| [qa #229](https://github.com/SWG-Source/qa-testing/issues/229) | GU  17.9 - Fishing - Elusive Fish | open | GU-17.9-039 |
| [qa #230](https://github.com/SWG-Source/qa-testing/issues/230) | GU  17.9 - Fishing - Elusive Fish | open | GU-17.9-038 |
| [qa #231](https://github.com/SWG-Source/qa-testing/issues/231) | GU  17.9 - Fishing - Records | open | GU-17.9-037 |
| [qa #232](https://github.com/SWG-Source/qa-testing/issues/232) | GU  17.9 - Fishing - Records | open | GU-17.9-036 |
| [qa #233](https://github.com/SWG-Source/qa-testing/issues/233) | GU  17.9 - Fishing - Records | open | GU-17.9-035 |
| [qa #234](https://github.com/SWG-Source/qa-testing/issues/234) | GU  17.9 - Fishing - Records | open | GU-17.9-034 |
| [qa #235](https://github.com/SWG-Source/qa-testing/issues/235) | GU  17.9 - Fishing - Records | open | GU-17.9-033 |
| [qa #236](https://github.com/SWG-Source/qa-testing/issues/236) | GU  17.9 - Fishing - Records | open | GU-17.9-032 |
| [qa #237](https://github.com/SWG-Source/qa-testing/issues/237) | GU  17.9 - Fishing - Records | open | GU-17.9-031 |
| [qa #238](https://github.com/SWG-Source/qa-testing/issues/238) | GU  17.9 - Fishing - Records | open | GU-17.9-030 |
| [qa #239](https://github.com/SWG-Source/qa-testing/issues/239) | GU  17.9 - Fishing - Records | open | GU-17.9-029 |
| [qa #240](https://github.com/SWG-Source/qa-testing/issues/240) | GU  17.9 - Fishing - Records | open | GU-17.9-028 |
| [qa #241](https://github.com/SWG-Source/qa-testing/issues/241) | GU  17.9 - Fishing - Records | open | GU-17.9-027 |
| [qa #242](https://github.com/SWG-Source/qa-testing/issues/242) | GU  17.9 - Fishing - Records | open | GU-17.9-026 |
| [qa #243](https://github.com/SWG-Source/qa-testing/issues/243) | GU  17.9 - Fishing - Records | open | GU-17.9-025 |
| [qa #244](https://github.com/SWG-Source/qa-testing/issues/244) | GU  17.9 - Fishing - Records | open | GU-17.9-024 |
| [qa #245](https://github.com/SWG-Source/qa-testing/issues/245) | GU  17.9 - Fishing - Records | open | GU-17.9-023 |
| [qa #246](https://github.com/SWG-Source/qa-testing/issues/246) | GU  17.9 - Fishing - Records | open | GU-17.9-022 |
| [qa #247](https://github.com/SWG-Source/qa-testing/issues/247) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-021 |
| [qa #248](https://github.com/SWG-Source/qa-testing/issues/248) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-020 |
| [qa #249](https://github.com/SWG-Source/qa-testing/issues/249) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-019 |
| [qa #250](https://github.com/SWG-Source/qa-testing/issues/250) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-018 |
| [qa #251](https://github.com/SWG-Source/qa-testing/issues/251) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-017 |
| [qa #252](https://github.com/SWG-Source/qa-testing/issues/252) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-016 |
| [qa #253](https://github.com/SWG-Source/qa-testing/issues/253) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-015 |
| [qa #254](https://github.com/SWG-Source/qa-testing/issues/254) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-014 |
| [qa #255](https://github.com/SWG-Source/qa-testing/issues/255) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-013 |
| [qa #256](https://github.com/SWG-Source/qa-testing/issues/256) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-012 |
| [qa #257](https://github.com/SWG-Source/qa-testing/issues/257) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-011 |
| [qa #258](https://github.com/SWG-Source/qa-testing/issues/258) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-010 |
| [qa #259](https://github.com/SWG-Source/qa-testing/issues/259) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-009 |
| [qa #260](https://github.com/SWG-Source/qa-testing/issues/260) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-008 |
| [qa #261](https://github.com/SWG-Source/qa-testing/issues/261) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-007 |
| [qa #262](https://github.com/SWG-Source/qa-testing/issues/262) | GU  17.9 - Fishing - Leaderboard | open | GU-17.9-006 |
| [qa #263](https://github.com/SWG-Source/qa-testing/issues/263) | GU 17.8 - Tuskens & Chronicles | open | GU-17.8-015 |
| [qa #264](https://github.com/SWG-Source/qa-testing/issues/264) | GU 17.8 - Crafting Relic Description | open | GU-17.8-014 |
| [qa #265](https://github.com/SWG-Source/qa-testing/issues/265) | GU 17.8 - Object Type Strings | open | GU-17.8-013 |
| [qa #266](https://github.com/SWG-Source/qa-testing/issues/266) | GU 17.8 - Bazaar - Broken Strings | open | GU-17.8-012 |
| [qa #267](https://github.com/SWG-Source/qa-testing/issues/267) | GU 17.8 - Nuna & Durni Chroicles Loot | open | GU-17.8-011 |
| [qa #268](https://github.com/SWG-Source/qa-testing/issues/268) | GU 17.8 - Chronicles | closed (2021-08-30) | GU-17.8-010 |
| [qa #269](https://github.com/SWG-Source/qa-testing/issues/269) | GU 17.8 - BM - Mission Bonuses | open | GU-17.8-009 |
| [qa #270](https://github.com/SWG-Source/qa-testing/issues/270) | GU 17.8 - BM - Beast Dye | open | GU-17.8-008 |
| [qa #271](https://github.com/SWG-Source/qa-testing/issues/271) | GU 17.8 - BM - Dietary Supplements | open | GU-17.8-007 |
| [qa #276](https://github.com/SWG-Source/qa-testing/issues/276) | GU 17.8 - Year 6 anniversary gift | open | GU-17.8-001 |
| [qa #277](https://github.com/SWG-Source/qa-testing/issues/277) | GU 17.7 - Restuss Commendation Officer conversation | open | GU-17.7-008 |
| [qa #278](https://github.com/SWG-Source/qa-testing/issues/278) | GU 17.7 - Restuss weapon schem bio-link | open | GU-17.7-005 |
| [qa #279](https://github.com/SWG-Source/qa-testing/issues/279) | GU 17.7 - Restuss Weapon Appearance Damage Bonus | open | GU-17.7-004 |
| [qa #280](https://github.com/SWG-Source/qa-testing/issues/280) | GU 17.7 - BM - Loyalty Progress | open | GU-17.7-007 |
| [qa #281](https://github.com/SWG-Source/qa-testing/issues/281) | GU 17.7 - BM - Loyalty Level (BFF) | open | GU-17.7-006 |
| [qa #282](https://github.com/SWG-Source/qa-testing/issues/282) | GU 17.7 - BM - Mission Bonuses | open | GU-17.7-003 |
| [qa #283](https://github.com/SWG-Source/qa-testing/issues/283) | GU 17.7 - BM - Dietary Supplements Description | open | GU-17.7-002 |
| [qa #284](https://github.com/SWG-Source/qa-testing/issues/284) | GU 17.6 - Restuss Weapon Deconstruction | open | GU-17.6-044 |
| [qa #285](https://github.com/SWG-Source/qa-testing/issues/285) | GU 17.6 - BM - Beast Experience | open | GU-17.6-043 |
| [qa #289](https://github.com/SWG-Source/qa-testing/issues/289) | GU 17.6 - Heroic - Hoth Flawless Victory Rewards | open | GU-17.6-039 |
| [qa #291](https://github.com/SWG-Source/qa-testing/issues/291) | GU 17.6 - City Waypoint Registry | open | GU-17.6-037 |
| [qa #292](https://github.com/SWG-Source/qa-testing/issues/292) | GU 17.6 - City Waypoint Registry | open | GU-17.6-036 |
| [qa #293](https://github.com/SWG-Source/qa-testing/issues/293) | GU 17.6 - City Waypoint Registry | open | GU-17.6-035 |
| [qa #294](https://github.com/SWG-Source/qa-testing/issues/294) | GU 17.6 - City Waypoint Registry | open | GU-17.6-034 |
| [qa #295](https://github.com/SWG-Source/qa-testing/issues/295) | GU 17.6 - Guild Waypoint Registry | open | GU-17.6-033 |
| [qa #296](https://github.com/SWG-Source/qa-testing/issues/296) | GU 17.6 - Guild Waypoint Registry | open | GU-17.6-032 |
| [qa #297](https://github.com/SWG-Source/qa-testing/issues/297) | GU 17.6 - Guild Waypoint Registry | open | GU-17.6-031 |
| [qa #298](https://github.com/SWG-Source/qa-testing/issues/298) | GU 17.6 - Guild Waypoint Registry | open | GU-17.6-030 |
| [qa #299](https://github.com/SWG-Source/qa-testing/issues/299) | GU 17.6 - Guild Waypoint Registry | open | GU-17.6-029 |
| [qa #300](https://github.com/SWG-Source/qa-testing/issues/300) | GU 17.6 - Guild/City Travel Perk | open | GU-17.6-028 |
| [qa #301](https://github.com/SWG-Source/qa-testing/issues/301) | GU 17.6 - Guild/City Travel Perk | open | GU-17.6-027 |
| [qa #302](https://github.com/SWG-Source/qa-testing/issues/302) | GU 17.6 - Guild/City Travel Perk | open | GU-17.6-026 |
| [qa #303](https://github.com/SWG-Source/qa-testing/issues/303) | GU 17.6 - Guild/City Travel Perk | open | GU-17.6-025 |
| [qa #304](https://github.com/SWG-Source/qa-testing/issues/304) | GU 17.6 - Guild/City Travel Perk | open | GU-17.6-024 |
| [qa #305](https://github.com/SWG-Source/qa-testing/issues/305) | GU 17.6 - Guild/City Travel Perk | open | GU-17.6-023 |
| [qa #306](https://github.com/SWG-Source/qa-testing/issues/306) | GU 17.6 - Guild/City Travel Perk | open | GU-17.6-022 |
| [qa #307](https://github.com/SWG-Source/qa-testing/issues/307) | GU 17.6 - Guild/City Travel Perk | open | GU-17.6-021 |
| [qa #308](https://github.com/SWG-Source/qa-testing/issues/308) | GU 17.6 - Titles, Badges and Collections | open | GU-17.6-020 |
| [qa #309](https://github.com/SWG-Source/qa-testing/issues/309) | GU 17.6 - Titles, Badges and Collections | open | GU-17.6-019 |
| [qa #310](https://github.com/SWG-Source/qa-testing/issues/310) | GU 17.6 - Titles, Badges and Collections | open | GU-17.6-018 |
| [qa #311](https://github.com/SWG-Source/qa-testing/issues/311) | GU 17.6 - Titles, Badges and Collections | open | GU-17.6-017 |
| [qa #312](https://github.com/SWG-Source/qa-testing/issues/312) | GU 17.6 - Titles, Badges and Collections | open | GU-17.6-016 |
| [qa #313](https://github.com/SWG-Source/qa-testing/issues/313) | GU 17.6 - Titles, Badges and Collections | open | GU-17.6-015 |
| [qa #319](https://github.com/SWG-Source/qa-testing/issues/319) | GU 17.6 - Year 5 Anniversary Gift | open | GU-17.6-004, GU-17.6-006 |
| [qa #320](https://github.com/SWG-Source/qa-testing/issues/320) | GU 17.6 - City Waypoint Registry | open | GU-17.6-003 |
| [qa #321](https://github.com/SWG-Source/qa-testing/issues/321) | GU 17.6 - Guild Waypoint Registry | open | GU-17.6-002 |
| [qa #325](https://github.com/SWG-Source/qa-testing/issues/325) | GU 17.5 - BH - Probe/Seeker Droids | open | GU-17.5-003 |
| [qa #327](https://github.com/SWG-Source/qa-testing/issues/327) | GU 17.4 - Year 3 Anniversary Gift | open | GU-17.4-001 |
| [qa #328](https://github.com/SWG-Source/qa-testing/issues/328) | GU 17.3 - BH - Relentless Onslaught buff | open | GU-17.3-004 |
| [qa #329](https://github.com/SWG-Source/qa-testing/issues/329) | GU 17.3 - RemoteCityHousePackup command | open | GU-17.3-003 |
| [qa #330](https://github.com/SWG-Source/qa-testing/issues/330) | GU 17.3 - GCW - Factional Base Status Message | open | GU-17.3-002 |
| [qa #331](https://github.com/SWG-Source/qa-testing/issues/331) | GU 17.2 - No Trade Items | open | GU-17.2-050 |
| [qa #332](https://github.com/SWG-Source/qa-testing/issues/332) | GU 17.2 - Waypoints | open | GU-17.2-049 |
| [qa #333](https://github.com/SWG-Source/qa-testing/issues/333) | GU 17.2 - Vehicle Repair Cost | open | GU-17.2-048 |
| [qa #334](https://github.com/SWG-Source/qa-testing/issues/334) | GU 17.2 - Star Destroyer Solar Console | open | GU-17.2-047 |
| [qa #335](https://github.com/SWG-Source/qa-testing/issues/335) | GU 17.2 - Empire Day Events | open | GU-17.2-046 |
| [qa #343](https://github.com/SWG-Source/qa-testing/issues/343) | GU 17.2 - GCW - Factional Base Status Message | open | GU-17.2-038 |
| [qa #345](https://github.com/SWG-Source/qa-testing/issues/345) | GU 17.2 - GCW - Factional Base | open | GU-17.2-036 |
| [qa #347](https://github.com/SWG-Source/qa-testing/issues/347) | GU 17.2 - GCW - Chat Announcements | open | GU-17.2-034 |
| [qa #348](https://github.com/SWG-Source/qa-testing/issues/348) | GU 17.2 - BH - Flawless Jewelry Set | open | GU-17.2-028, GU-17.2-029, GU-17.2-030, GU-17.2-031, GU-17.2-032, GU-17.2-033 |
| [qa #349](https://github.com/SWG-Source/qa-testing/issues/349) | GU 17.2 - BH - Player Bounty | open | GU-17.2-027 |
| [qa #350](https://github.com/SWG-Source/qa-testing/issues/350) | GU 17.2 - BH - Arakyd Probe Droid | open | GU-17.2-026 |
| [qa #351](https://github.com/SWG-Source/qa-testing/issues/351) | GU 17.2 - BH - Arakyd Probe Droid | open | GU-17.2-025 |
| [qa #352](https://github.com/SWG-Source/qa-testing/issues/352) | GU 17.2 - BH - Expertise | open | GU-17.2-024 |
| [qa #353](https://github.com/SWG-Source/qa-testing/issues/353) | GU 17.2 - BH - Expertise | open | GU-17.2-023 |
| [qa #354](https://github.com/SWG-Source/qa-testing/issues/354) | GU 17.2 - BH - Expertise | open | GU-17.2-022 |
| [qa #355](https://github.com/SWG-Source/qa-testing/issues/355) | GU 17.2 - BH - Expertise | open | GU-17.2-021 |
| [qa #356](https://github.com/SWG-Source/qa-testing/issues/356) | GU 17.2 - BH - Cruelty | open | GU-17.2-020 |
| [qa #357](https://github.com/SWG-Source/qa-testing/issues/357) | GU 17.2 - BH - Trap Extension | open | GU-17.2-019 |
| [qa #358](https://github.com/SWG-Source/qa-testing/issues/358) | GU 17.2 - BH - Lethality | open | GU-17.2-018 |
| [qa #359](https://github.com/SWG-Source/qa-testing/issues/359) | GU 17.2 - BH - Expertise | open | GU-17.2-017 |
| [qa #360](https://github.com/SWG-Source/qa-testing/issues/360) | GU 17.2 - BH - Expertise | open | GU-17.2-016 |
| [qa #361](https://github.com/SWG-Source/qa-testing/issues/361) | GU 17.2 - BH - Expertise | open | GU-17.2-015 |
| [qa #362](https://github.com/SWG-Source/qa-testing/issues/362) | GU 17.2 - BH - Expertise | open | GU-17.2-014 |
| [qa #363](https://github.com/SWG-Source/qa-testing/issues/363) | GU 17.2 - BH - Expertise | open | GU-17.2-013 |
| [qa #364](https://github.com/SWG-Source/qa-testing/issues/364) | GU 17.2 - BH - Expertise | open | GU-17.2-012 |
| [qa #365](https://github.com/SWG-Source/qa-testing/issues/365) | GU 17.2 - BH - Expertise | open | GU-17.2-011 |
| [qa #366](https://github.com/SWG-Source/qa-testing/issues/366) | GU 17.2 - BH - Expertise | open | GU-17.2-010 |
| [qa #367](https://github.com/SWG-Source/qa-testing/issues/367) | GU 17.2 - BH - Specials | open | GU-17.2-009 |
| [qa #368](https://github.com/SWG-Source/qa-testing/issues/368) | GU 17.2 - BH - Expertise | open | GU-17.2-008 |
| [qa #369](https://github.com/SWG-Source/qa-testing/issues/369) | GU 17.2 - BH - Expertise | open | GU-17.2-007 |
| [qa #370](https://github.com/SWG-Source/qa-testing/issues/370) | GU 17.2 - BH - Advanced Armor Break | open | GU-17.2-006 |
| [qa #371](https://github.com/SWG-Source/qa-testing/issues/371) | GU 17.2 - BH - Advanced Armor Break | open | GU-17.2-005 |
| [qa #372](https://github.com/SWG-Source/qa-testing/issues/372) | GU 17.2 - BH - Specials | open | GU-17.2-004 |
| [qa #373](https://github.com/SWG-Source/qa-testing/issues/373) | GU 17.2 - BH - Tangle Bomb | open | GU-17.2-003 |
| [qa #374](https://github.com/SWG-Source/qa-testing/issues/374) | GU 17.2 - Year 2 Anniversary Gift | open | GU-17.2-001 |
| [qa #375](https://github.com/SWG-Source/qa-testing/issues/375) | GU 17.1 - AT-ST/XT Two Seats | closed (2021-11-10) | GU-17.1-002 |
| [qa #376](https://github.com/SWG-Source/qa-testing/issues/376) | GU 17.1 - Year 1 Anniversary Gift | open | GU-17.1-001 |
| [qa #377](https://github.com/SWG-Source/qa-testing/issues/377) | GU 17.0 - BM - Vir Vur | open | GU-17.0-022 |
| [qa #378](https://github.com/SWG-Source/qa-testing/issues/378) | GU 17.0 - Painting - Multi-Painting | open | GU-17.0-021 |
| [qa #379](https://github.com/SWG-Source/qa-testing/issues/379) | GU 17.0 - Flight of the Veteran description | open | GU-17.0-020 |
| [qa #380](https://github.com/SWG-Source/qa-testing/issues/380) | GU 17.0 - Vet Reward Description | open | GU-17.0-019 |
| [qa #381](https://github.com/SWG-Source/qa-testing/issues/381) | GU 17.0 - No Trade removal Paintings | open | GU-17.0-018 |
| [qa #382](https://github.com/SWG-Source/qa-testing/issues/382) | GU 17.0 - YT2400 Tradeable | open | GU-17.0-017 |
| [qa #383](https://github.com/SWG-Source/qa-testing/issues/383) | GU 17.0 - No Trade removed items | open | GU-17.0-016 |
| [qa #384](https://github.com/SWG-Source/qa-testing/issues/384) | GU 17.0 - Storyteller - Rooftop Spawning | closed (2021-11-10) | GU-17.0-014 |
| [qa #385](https://github.com/SWG-Source/qa-testing/issues/385) | GU 17.0 - Storyteller - Rooftop Spawning | closed (2021-11-10) | GU-17.0-013 |
| [qa #386](https://github.com/SWG-Source/qa-testing/issues/386) | GU 17.0 - Storyteller - Rooftop Spawning | closed (2021-11-10) | GU-17.0-011 |
| [qa #387](https://github.com/SWG-Source/qa-testing/issues/387) | GU 17.0 - Storyteller - Spawning | closed (2021-11-10) | GU-17.0-011 |
| [qa #388](https://github.com/SWG-Source/qa-testing/issues/388) | GU 17.0 - Storyteller - Spawning | closed (2021-11-10) | GU-17.0-011 |
| [qa #389](https://github.com/SWG-Source/qa-testing/issues/389) | GU 17.0 - Storyteller - Spawning | closed (2021-11-10) | GU-17.0-011 |
| [qa #390](https://github.com/SWG-Source/qa-testing/issues/390) | GU 17.0 - Storyteller - Spawning | closed (2021-11-10) | GU-17.0-011 |
| [qa #391](https://github.com/SWG-Source/qa-testing/issues/391) | GU 17.0 - Storyteller - Spawning | closed (2021-11-10) | GU-17.0-011 |
| [qa #392](https://github.com/SWG-Source/qa-testing/issues/392) | GU 17.0 - Storyteller - Spawning | closed (2021-11-10) | GU-17.0-011 |
| [qa #393](https://github.com/SWG-Source/qa-testing/issues/393) | GU 17.0 - Storyteller - Spawning | closed (2021-11-10) | GU-17.0-011 |
| [qa #394](https://github.com/SWG-Source/qa-testing/issues/394) | GU 17.0 - Officer Stims no trade | closed (2021-11-10) | GU-17.0-010 |
| [qa #395](https://github.com/SWG-Source/qa-testing/issues/395) | GU 17.0 - Jedi - Jedi Stance Glancing Blow | open | GU-17.0-009 |
| [qa #396](https://github.com/SWG-Source/qa-testing/issues/396) | GU 17.0 - BH - Flawless Strike | open | GU-17.0-008 |
| [qa #397](https://github.com/SWG-Source/qa-testing/issues/397) | GU 17.0 - GCW - Factional Bases | open | GU-17.0-006, GU-17.0-007 |
| [dsrc #67](https://github.com/SWG-Source/dsrc/issues/67) | GU 17.8 | closed (2020-02-05) | GU-17.8-016 |
| [dsrc #197](https://github.com/SWG-Source/dsrc/issues/197) | GU 17.8 - GCW - Invasion Delay | closed (2020-11-20) | GU-17.8-002 |
| [dsrc #198](https://github.com/SWG-Source/dsrc/issues/198) | GU 17.5 - GCW - City Invasions | open | GU-17.5-002 |
| [qa #272](https://github.com/SWG-Source/qa-testing/issues/272) → [dsrc #331](https://github.com/SWG-Source/dsrc/issues/331) | GU 17.8 - GCW - Rally Troops quest | closed (2021-09-19) | GU-17.8-006 |
| [qa #273](https://github.com/SWG-Source/qa-testing/issues/273) → [dsrc #330](https://github.com/SWG-Source/dsrc/issues/330) | GU 17.8 - GCW - Cure Fatigue quest | closed (2021-09-19) | GU-17.8-005 |
| [qa #274](https://github.com/SWG-Source/qa-testing/issues/274) → [dsrc #329](https://github.com/SWG-Source/dsrc/issues/329) | GU 17.8 - GCW - Cure Fatigue quest | closed (2021-09-19) | GU-17.8-004 |
| [qa #275](https://github.com/SWG-Source/qa-testing/issues/275) → [dsrc #328](https://github.com/SWG-Source/dsrc/issues/328) | GU 17.8 - GCW - Cure Fatigue quest | closed (2021-09-19) | GU-17.8-003 |
| [qa #286](https://github.com/SWG-Source/qa-testing/issues/286) → [dsrc #284](https://github.com/SWG-Source/dsrc/issues/284) | GU 17.6 - BM - "Destroy" Mission Experience | closed (2021-03-07) | GU-17.6-042 |
| [qa #287](https://github.com/SWG-Source/qa-testing/issues/287) → [dsrc #282](https://github.com/SWG-Source/dsrc/issues/282) | GU 17.6 - BM - Dietary Supplement Bonuses | closed (2021-03-07) | GU-17.6-041 |
| [qa #288](https://github.com/SWG-Source/qa-testing/issues/288) → [dsrc #283](https://github.com/SWG-Source/dsrc/issues/283) | GU 17.6 - BM - Beast Loyalty | closed (2021-03-07) | GU-17.6-040 |
| [qa #290](https://github.com/SWG-Source/qa-testing/issues/290) → [dsrc #287](https://github.com/SWG-Source/dsrc/issues/287) | GU 17.6 - GCW - Factional Presence Player Kills | closed (2021-03-31) | GU-17.6-038 |
| [qa #314](https://github.com/SWG-Source/qa-testing/issues/314) → [dsrc #202](https://github.com/SWG-Source/dsrc/issues/202) | GU 17.6 - GCW - Leaderboard | open | GU-17.6-014 |
| [qa #315](https://github.com/SWG-Source/qa-testing/issues/315) → [dsrc #203](https://github.com/SWG-Source/dsrc/issues/203) | GU 17.6 - GCW - Leaderboard | open | GU-17.6-013 |
| [qa #316](https://github.com/SWG-Source/qa-testing/issues/316) → [dsrc #204](https://github.com/SWG-Source/dsrc/issues/204) | GU 17.6 - GCW - Leaderboard | open | GU-17.6-012 |
| [qa #317](https://github.com/SWG-Source/qa-testing/issues/317) → [dsrc #205](https://github.com/SWG-Source/dsrc/issues/205) | GU 17.6 - GCW - Leaderboard | open | GU-17.6-011 |
| [qa #318](https://github.com/SWG-Source/qa-testing/issues/318) → [dsrc #206](https://github.com/SWG-Source/dsrc/issues/206) | GU 17.6 - GCW - Leaderboard | open | GU-17.6-010 |
| [qa #322](https://github.com/SWG-Source/qa-testing/issues/322) → [dsrc #207](https://github.com/SWG-Source/dsrc/issues/207) | GU 17.6 - GCW - Leaderboard | open | GU-17.6-008 |
| [qa #323](https://github.com/SWG-Source/qa-testing/issues/323) → [dsrc #208](https://github.com/SWG-Source/dsrc/issues/208) | GU 17.6 - GCW - Leaderboard | open | GU-17.6-009 |
| [qa #324](https://github.com/SWG-Source/qa-testing/issues/324) → [dsrc #209](https://github.com/SWG-Source/dsrc/issues/209) | GU 17.6 - GCW - Leaderboard | open | GU-17.6-007 |
| [qa #326](https://github.com/SWG-Source/qa-testing/issues/326) → [dsrc #324](https://github.com/SWG-Source/dsrc/issues/324) | GU 17.5 - Year 4 Anniversary Gift | closed (2021-09-17) | GU-17.5-001 |
| [qa #336](https://github.com/SWG-Source/qa-testing/issues/336) → [dsrc #332](https://github.com/SWG-Source/dsrc/issues/332) | GU 17.2 -  GCW - City Invasion Quests | closed (2021-09-19) | GU-17.2-045 |
| [qa #337](https://github.com/SWG-Source/qa-testing/issues/337) → [dsrc #286](https://github.com/SWG-Source/dsrc/issues/286) | GU 17.2 - GCW - Factional Presence | closed (2021-03-31) | GU-17.2-044 |
| [qa #338](https://github.com/SWG-Source/qa-testing/issues/338) → [dsrc #296](https://github.com/SWG-Source/dsrc/issues/296) | GU 17.2 - GCW - Officer Cloning Sickness Perks | closed (2021-04-14) | GU-17.2-043 |
| [qa #339](https://github.com/SWG-Source/qa-testing/issues/339) → [dsrc #295](https://github.com/SWG-Source/dsrc/issues/295) | GU 17.2 - GCW - Officer Cloning Sickness Perks | closed (2021-04-14) | GU-17.2-042 |
| [qa #340](https://github.com/SWG-Source/qa-testing/issues/340) → [dsrc #294](https://github.com/SWG-Source/dsrc/issues/294) | GU 17.2 - GCW - Officer Cloning Sickness Perks | closed (2021-04-14) | GU-17.2-041 |
| [qa #341](https://github.com/SWG-Source/qa-testing/issues/341) → [dsrc #293](https://github.com/SWG-Source/dsrc/issues/293) | GU 17.2 - GCW - Officer Cloning Sickness Perks | closed (2021-04-14) | GU-17.2-040 |
| [qa #342](https://github.com/SWG-Source/qa-testing/issues/342) → [dsrc #292](https://github.com/SWG-Source/dsrc/issues/292) | GU 17.2 - GCW - Contribution Window Display | closed (2021-04-13) | GU-17.2-039 |
| [qa #344](https://github.com/SWG-Source/qa-testing/issues/344) → [dsrc #288](https://github.com/SWG-Source/dsrc/issues/288) | GU 17.2 - GCW - Factional Base | closed (2021-03-31) | GU-17.2-037 |
| [qa #346](https://github.com/SWG-Source/qa-testing/issues/346) → [dsrc #290](https://github.com/SWG-Source/dsrc/issues/290) | GU 17.2 - GCW - Factional Base | closed (2021-03-31) | GU-17.2-035 |
