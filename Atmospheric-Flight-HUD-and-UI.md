← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: HUD, commands and UI

Citation keys (CU, SWGL, TRK) are defined on [Planets and airspace](Atmospheric-Flight-Planets-and-Airspace). Ranks and the static-analysis grades A to D are explained on [Ranking schemes](Atmospheric-Flight-Ranking-Schemes). Video IDs (`V-…`) refer to [Video evidence](Atmospheric-Flight-Video-Evidence) section 4.8.

## In short

The atmospheric HUD was the Jump to Lightspeed space HUD drawn over the ground scene. A client-side whitelist of 38 command names decided which commands worked while piloting on a planet. Ground windows (datapad, planet map, chat) kept working. Later hotfixes added ground-side targeting of ships, turret targeting and a radar elevation readout; 22.2 added a fire-at-ground key.

## Command whitelist

**F-UI-1. The client has a 38-name atmospheric command whitelist**, `datatables/command/command_table_atmospheric_flight.iff` (in `hotfix_59_shared_00.tre`, 509 B, SHA-256 `b565bf38…`, one column `commandName`):
- 27 space-table commands (`pilotShip` … `spacefaction`);
- 2 new ground commands: `inviteShip`, `landShip`;
- 9 client-only space commands: `waypointAutopilot`, `openCloseWings`, `componentDetail`, `zoneMap`, `weaponGroupAssignment`, `boosterToggle`, `throttle`, `matchSpeed`, `targetPilot`.

Rank: **client-data / high; grade A**. The file is byte-identical in the shutdown client and the SWG-Source community client. It is a list of names; on its own it does not prove how the client enforced availability or that only those 38 actions could run.

How the shutdown client uses it (static analysis):
- **Loading:** by a hard-coded path from `ClientCommandTable::load`, behind a static guard, reading only `commandName` (grade A; function name grade B).
- **Enforcement:** the command queue does not queue a listed command when the player is outside space with no piloted ship (grade B); a chat-parser mode flag blocks typed matches (grade C); two callers are unidentified (grade C/D).

Video (REFINES): listed commands are seen working in flight (S-foils, booster, weapon groups, waypoint autopilot, throttle). `/find shuttleport` was refused with "You cannot Find while Piloting a Ship.", but `/wp start here` created a waypoint, although `wp` is not obviously on the 38-name list (V-UI-6, Test Center). So the 2011 filter probably did not refuse every unlisted command.

## Targeting

**F-UI-2. Ground and atmospheric targeting of ships (10 Nov).** New ground commands and keymaps Target Closest, Next and Previous Enemy Ship, also `/ui action targetClosestEnemyShip`, `targetNextEnemyShip`, `targetPreviousEnemyShip` (GU-21.6-024). Primary; client-side. Strings are in `cmd_ui_n.stf`.

**F-UI-3. Turrets in the targeting cycle and HUD (13 Oct).** Attackable invasion turrets are covered by Target Closest Enemy (TAB), Next Enemy Starship (T) and SHIFT+T, and the space target window's Chassis line shows a turret's remaining hit points as a percentage (GU-21.3-010, -011). Primary; client-dependent, low confidence on the details.

## Other UI changes

**F-UI-4. Cockpit offset fix (29 Sep).** GU-21.2-009: "Fix the cockpit using the previous ship's offset position when launching a different ship." Primary; client-only.

**F-UI-5. The fire-at-ground key (22.2).** Ship keymap tab "Fire Missile at Ground" plus `/ui action fireMissileAtGround` ([qa-testing#792](https://github.com/SWG-Source/qa-testing/issues/792)). Client side: `SwgCuiHudActionSpace::performAction` handles it in its first branch; the constructor registers 12 actions in 0.0.203.189 against 11 in 0.0.202.924 (grade A). The keymap rows and default key were not parsed.

**F-FLY-6 (radar).** From 10 Nov the HUD radar shows elevation above terrain (GU-21.6-025). See [Flight model and speeds](Atmospheric-Flight-Flight-Model-and-Speeds).

## Which client can do this

**F-UI-6. Only the shutdown client has the full client side.** Capability comparison of three clients (static):

| capability | shutdown 0.0.203.189 | SWG-Source community client | May 2011 Test Center | grade |
|---|---|---|---|---|
| whitelist path literal | present | absent | absent | A |
| whitelist loader called from `ClientCommandTable::load` | present | not found | not found | B |
| command queue refuses listed commands on foot in a ground scene | present | not checked | not checked | B |
| `AtmoFlightEnterSpace` request | present | absent | absent | A |
| `buttonEnterSpace` in the effective HUD | present | absent (override) | not checked | A |
| `FireMissileAtGround` request | present | absent | absent | A |
| `atmospheric_flight_fly` / `_land` radial literals | present | absent | absent | A |

A function-level comparison of 0.0.195.53 and 0.0.203.189 found 88 changed and 11 new functions in the space subsystem, a `ShipTerrainCollision` sender, `ProjectileManager` growing from 374 to 625 instructions, the hyperspace map from 337 to 1,080, and airspace-restriction messages. **Radial-menu types 109 to 112 were inserted in the final client, shifting every later type by 4**, which matters for anyone matching server radial IDs to the shutdown client.

## What the videos show

| ID | finding | rank |
|---|---|---|
| V-UI-1 | **The atmospheric HUD is the JTL space HUD over the ground scene:** speed number and throttle bar; an x / world-Y / z coordinate triplet; weapon-energy value (upper right); booster reserve (lower left); a status window with Shields / Armor / Systems / Chassis; the circular radar with shield and armour arcs. | V-A (9 uploaders) |
| V-UI-2 | The live status window had a fifth row, **Engine** 100 %. Test Center footage shows four rows. | V-B |
| V-UI-3 | Radar range 2048 (sometimes 512), with a "cm1: 0" counter. | V-A (4) |
| V-UI-4 | The game menu opens in flight and gains "Ship Details" and "Home Port". | V-A (2, Test Center) |
| V-UI-5 | Ground windows work while flying: datapad, planet map, Graphics Options, chat and tells. | V-A (6) |
| V-UI-6 | `/find` refused ("You cannot Find while Piloting a Ship."); `/wp` accepted. | V-B (Test Center) |
| V-UI-7 | Waypoint autopilot works in atmosphere ("Autopilot Engaged." … "Autopilot Disengaged."), passing city region messages on the way. | V-B |
| V-UI-8 | Ship targeting works in atmosphere: brackets, target window, missile lock, "You have lost the target, closing interface." | V-A (4) |
| V-UI-9 | Cockpit and chase camera toggle in flight ("Chase Camera Off"); cockpit free-look works. | V-A (7) |
| V-UI-10 | Weapon-group commands print "Group 1 activated." / "Group 1 selected." | V-B (Test Center) |
| V-UI-11 | Frame rate over cities was poor: 4 to 15 fps in several videos, 58 over a player city. | V-A (4) |

All on-screen and system messages recorded in the videos are listed in [Video evidence](Atmospheric-Flight-Video-Evidence) section 4.13.
