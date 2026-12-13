← [Game Update 21](Game-Update-21)

# Game Update 21: how SWG-Source master compares

This page summarises the per-row statuses on the three requirement pages. Paths are in SWG-Source `dsrc` at master `3ed6a44e8` unless marked src (at `4659a0ac8`). `AF` is `sku.0/sys.server/compiled/game/script/library/atmospheric_flight.java`, `ML` is `.../script/item/weapon/atmospheric_missile_launcher.java` and `TP` is `.../script/library/atmospheric_target_practice.java`.

## What SWG-Source master has

- **Launch and landing** (21.0). Datapad radial launch (`ship_control_device.java` :105/:296), `AF` `launch()` :469 and `land()` :621, and ground command rows pilotShip, landShip and enterSpace (`command_table_ground.tab` :3, :6, :7). The ship launches 100 m above the player (`DEFAULT_LAUNCH_ALTITUDE`, `AF` :32); that height is SWG-Source's own choice, and live only says "slightly higher" (21.2).
- **Enter Space** (21.0) above 6000 m (`ENTER_SPACE_ALTITUDE`, `AF` :33; `enterSpace` :1026).
- **Ship crew removal** with `/kickFromShip` (`command_table_ground.tab` :16).
- **Air PvP gating** by config `atmosphericFlightPvpEnabled` (`AF` :14), with `/spacepvp*`, `/spacefaction`, `/spacerebelhelper` and `/spaceimperialhelper` rows in the ground command table (:17-21), and PvP status recovery on attach and launch (`restorePvpStatus` :451).
- **Rat target practice and Ship Gun Mastery** (21.5). 14 rat and womp rat types (`TP` :19-23); pets, beasts, mastered and storyteller NPCs excluded (`isEligibleRat` :38); no loot (`corpse.java` :686/:1014) and no resources (`TP` :177); a 7 m/s speed gate with a reminder every 10 s (`AF` :30, :244, :249-256); badges at 25, 50, 100, 250 and 400 kills (`collection.tab` :369-374, granted by `TP` `grantKillCredit` :191-229). "Server first" is not verified.
- **Air-to-ground and ground-to-air combat** (21.6). Ship hits on players go through `base_player` `OnShipWasHit` :4963 to `canShipGunDamageGroundPlayer` (`AF` :269). Range is 500 m both ways (`GROUND_TO_AIR_RANGE`, `AF` :27). Battlefield targets are refused for air to ground (`AF` :283). Hits on mounted players are redirected to the rider (src 26c3bb460). Damage uses the ship weapon's Vs. Armor effectiveness (`AF` :300-306).
- **The shoulder-fired missile launcher** (21.6). Template `object/weapon/ranged/heavy/atmospheric_missile_launcher` and script `ML` (dsrc 3cbfa663b); sold by faction recruiters for 165,000 credits (`perk_inventory/gcw_rewards.tab` :178); fired from the radial or `/fireAtmosphericMissile` (`command_table_ground.tab` :25); no level or profession check apart from the Commando bomb rule.
- **Ground ship-targeting commands** targetClosestEnemyShip, targetNextEnemyShip and targetPreviousEnemyShip (`command_table_ground.tab` :22-24).
- **Galactic Moon Festival 2011.** `halloween_badge_11` (`collection.tab` :552) granted by `conversation/halloween_vendor.java` :101-325, and the female Hutt costume on the vendor (`halloween_vendor.tab` :44) and in the command table (:1828). Both were added in 2018.
- **Daily mission XP limit** made configurable (`Custom.dailyMissionXpLimit`, `missions.java` :36-42, 2018), with traders and entertainers excluded (:120). The daily cash divisor remains.

## What it lacks

- **Restuss airspace** (21.2, 21.6): no Restuss logic in `AF`.
- **Airspace GCW** (21.0-016 to -019, 21.6-020): no `_airspace` string anywhere in dsrc; `gcw_score_category.tab` unchanged since the 2013 root.
- **Factional presence from special-forces ships** (21.0-016).
- **Invasion turrets against ships** (21.3, 21.4), including the turret as a ship target and its missile behaviour.
- **Factional Strike Teams** (21.0 to 21.5): no strike-team code.
- **The GU21 raid changes**: `event/gcwraids/gcwraid.java` still announces only to players within 256 m (:387), restarts after the full wave timer even when all invaders are dead (:312), and gives the raid badge to everyone within 255 m regardless of faction (:353-362).
- **GCW timing and weights**: one weekly recalculation (src `ConfigServerGame.cpp` :400-403, Thursday 19:00), no retune, no Dearic swap, no guild or city leaderboard.
- **Player bases**: `faction_perk/hq/terminal.java` :529-536 still refuses turret donation to special-forces bases.
- **Missions**: traders and entertainers still get reduced destroy-mission payouts (`library/missions.java` :135-142).
- **Content**: Jabba's Palace still needs quests (`theme_park/gating/jabba/throne_block.java` :22-30), the Meatlump Hideout still checks a quest task (`theme_park/meatlump/hideout/mtp_instance_enter.java` :97), and there are no Mustafar data-disk fragments, final data-disk templates, Scavenger Droid conversation or disk exchange.
- **Items**: none of the GU21 items (Cloud City Airspeeder, Deluxe Floater, Imperial flight suit, Jedi crystals, Elder robes) is in `no_trade_removable.tab`.
- **Beast mutation x5**: `library/incubator.java` :40 still has `BASE_MUTATION_CHANCE 2.0f`.
- **GCW2 component drops** from tier 3+ ships: the components exist (sold by the space GCW vendors) but are not in the space loot tables.

## Where it differs from live

| topic | live (2011) | SWG-Source master |
|---|---|---|
| Speed gate on ship-gun hits against players | None in GU21. GU22 added one; Hotfix 22.1 removed it five days later. Only rats needed run speed. | `canShipGunDamageGroundPlayer` ends with `checkShipToGroundSpeed` (`AF` :287), so players can only be hit from a ship moving faster than 7 m/s. The constant's comment cites "GU21.5/GU22". |
| Who the launcher can shoot | Every PvP form (duel, bounty, guild war, guild squad, factional) between air and ground (21.6). | `getGroundMissileTargetFailure` (`AF` :79-128) requires both the shooter and the pilot to be special forces of opposing Rebel and Imperial factions. Ground-to-air has no battlefield check. |
| Enter Space destination | A hyperspace point in the matching space zone. | `canEnterSpace` (`AF` :1047) accepts any point whose scene name starts with `space_`. The client's AtmoFlightEnterSpace message has no server handler. |
| Commando space-bomb rule | Only Commandos may *fire* space bombs from the launcher. | Ammo types 12 and 13 need `class_commando_phase4_master` to *load* as well as fire (`ML` :196, :316). |
| Crew | `/inviteShip` invites passengers or gunners, also to non-POB ships with a free turret; `/escapePod` or the hatch to leave. | No `inviteShip` row; POB passengers are the pilot's group, picked in a launch window (`getValidPobPassengers`, `AF` :509). `escapePod` is only in `command_table_space.tab`. |
| Launch and boarding motion | Not while running, walking or swimming (treading water allowed), for pilot and crew. | `canLaunch` refuses walking and running only (`AF` :384); no swimming or passenger check. |
| Launcher loading | Drag a missile pack onto the launcher. | A radial "load" menu (`ML` :89-104, `showLoadMenu` :149). |
| Launcher vendor | Faction recruiters or the Aurilia token vendor. | Recruiter only. |
| Launcher cooldown | 21.6: one cooldown shared by all launchers. GU22: per launcher, two cooling at most. | The GU22 form (`ML` :230, :278-279, `countCoolingLaunchers` :322; warm-up 2.5 s, :20). This is correct for December 2011. |
| Ship-gun damage to players | Vs. Armor applies, Vs. Shields does not (21.6); GU22 added armour mitigation and 22.1 raised Vs. Armor by 35 %. | Vs. Armor multiplier plus an extra x0.5 factor of SWG-Source's own; no armour mitigation and no 35 % bonus. |
| Planet list | The ten original planets. | Read from config `atmosphericFlightPlanets` (`AF` :11, `isPlanetEnabled` :344). The public configs repo only adds a two-Corellia preload (PR #9), so the list is not published; `getDestructionSpaceScene` (:880) maps all ten planets. |
| Terrain collision | Damage in proportion to ship mass and speed. | Gated by `atmosphericFlightCollisionDamageEnabled` (`AF` :13) and restricted to fighters (src a0e719850, 820f781d7); the mass-times-speed formula is not verified. |
