← [Game Updates 22 and 23](Game-Updates-22-23)

# Air-to-ground combat: the December 2011 rules

Atmospheric air-to-ground PvP arrived in Hotfix 21.6 (10 November 2011) and was rebalanced twice in the following two weeks. This page folds the three sets of notes into the rule set that applied at shutdown, and checks each rule against SWG-Source master (dsrc `3ed6a44e8`, src `4659a0ac8`). `AF` is `dsrc/sku.0/sys.server/compiled/game/script/library/atmospheric_flight.java`; `ML` is `.../script/item/weapon/atmospheric_missile_launcher.java`. For the history of the feature and the video evidence, see [Atmospheric Flight](Atmospheric-Flight).

## Ship guns against ground players

| rule | how it got there | SWG-Source master |
|---|---|---|
| Ship guns can hit ground players (and players riding vehicles, mounts or as passengers), not the vehicles, mounts or pets themselves. | 21.6 (GU-21.6-006, -017) | PRESENT: hits on mounts are redirected to the rider (src 26c3bb460); `canShipGunDamageGroundPlayer` requires a player target (`AF:275`). |
| Range 500 m; no air-ground PvP when the ground player is in a battlefield. | 21.6 (GU-21.6-018, -019) | PRESENT for air to ground (`GROUND_TO_AIR_RANGE`, `AF:27`; battlefield check `AF:283`). The ground-to-air side has no battlefield check. |
| Every PvP form applies (duel, bounty, guild war, guild squad, factional), with their rewards. | 21.6 (GU-21.6-004, -005) | PARTIAL: air to ground uses `pvpCanAttack`; ground to air is limited to opposing Rebel and Imperial special forces (`AF:79-128`). Reward paths not verified. |
| Ship-gun damage is energy damage, reduced by the target's ground armour and its bonuses (buffs, specials, abilities, expertise). | 21.6 said armour did **not** reduce it (GU-21.6-016); GU22 reverted that (GU-22.0-007). | ABSENT: `OnShipWasHit` applies raw damage through `doDamage` with no armour or damage type. |
| The ship gun's Vs. Armor rating applies, raised by 35 % against ground characters; Vs. Shields does not apply. | 21.6 (GU-21.6-014), modified by 22.1 (GU-22.1-004). The 35 % adjusts the rating; it is not proof of a flat 35 % damage increase. | PARTIAL: Vs. Armor is a straight multiplier (`AF:300-306`), with no 35 % and an extra unsourced x0.5. |
| PvP damage reduction applies, as in space. | 21.6 (GU-21.6-015) | UNKNOWN. |
| **No ship-speed requirement** for hitting characters. | GU22 added one (GU-22.0-010); 22.1 removed it (GU-22.1-003). | **Contradicted**: `checkShipToGroundSpeed` at `AF:287` requires more than 7 m/s (`MINIMUM_SHIP_TO_GROUND_SPEED`, `AF:30`). |
| Verbose combat spam on ship-gun hits, showing mitigation. | GU22 (GU-22.0-007) | ABSENT. |

## The shoulder-fired missile launcher

| rule | how it got there | SWG-Source master |
|---|---|---|
| Sold by faction recruiters and the Aurilia token vendor. | 21.6 (GU-21.6-007) | PARTIAL: recruiter only, 165,000 credits (`gcw_rewards.tab:178`). |
| Load by dragging a player-crafted missile pack onto it; fire at a targeted enemy ship from its radial or a toolbar slot. | 21.6 (GU-21.6-008, -009) | PARTIAL: loading uses a radial "load" menu (`ML:89-104`, `showLoadMenu` :149); firing is the radial or `/fireAtmosphericMissile`. |
| No level or profession requirement, except that only Commandos may fire space bombs. | 21.6 (GU-21.6-012, -013) | PARTIAL: Commando is required to load as well as fire space bombs (`ML:196`, `:316`). |
| Each launcher has its own cooldown equal to the loaded pack's Refire Rate; at most two launchers can be cooling; the 2-3 second warm-up is shared. | 21.6 had one shared cooldown (GU-21.6-010, -011); GU22 replaced it (GU-22.0-008). | PRESENT: `ML:225-232`, `:278-279`, `:323-332`; warm-up 2.5 s (`ML:19-20`). |
| Permanent Weapon Overload "Two-And-A-Half" (x1.85 damage). | GU22 (GU-22.0-009) | PRESENT as a flat `OVERLOAD_MULTIPLIER = 1.85f` (`ML:21`, `:280`), not as an overload state. |
| Combat spam when a ground player's missile hits a ship. | GU22 (GU-22.0-011) | PARTIAL: a testing-only system message (`combat_ship.java` `applyAtmosphericGroundMissile` :21-61). |
| The item is the 2011 client's `object/tangible/item/shared_ground_air_rocket.iff`, loaded through `LoadGroundMissileLauncher`. | December 2011 client | Different: a new `object/weapon/ranged/heavy/atmospheric_missile_launcher.iff` weapon in `hold_r`. Whether the retail client can drive it is not verified. |

## Pilot ground bombing (Hotfix 22.2, tracker text only)

| rule | SWG-Source master |
|---|---|
| Only the pilot can fire, from a Ship keymap entry or `/ui action fireMissileAtGround` (client message `FireMissileAtGround`). | Not handled: no `FireMissileAtGround` handler in src `Client.cpp`. src PR #58's `ProjectileManager::createAtmosphericSpaceBomb` triggers from the normal ship missile fire path instead, behind `atmosphericFlightSpaceBombsEnabled` (default false). |
| Aim point fixed at fire time: under a targeted non-ship object, otherwise under the ship; refused inside a battlefield or outside 250-500 m. | Not implemented: the impact point is projected along the ship's forward vector within min(400 m, weapon range). |
| Line of sight and a 2-3 second warm-up only when an object is targeted. | Not implemented. |
| A marker appears at the aim point and enemies within 32 m are warned. | Not implemented. |
| Area damage within 32 m with distance falloff; overload, PvP reduction and Vs. Armor apply; Energy armour mitigates it. Cooldown = Refire Rate. | Not implemented: only the visual missile messages are sent, with no damage. |

## Rat target practice after 22.1

The 21.5 rule required ships to move faster than about run speed for hits on rats and womp rats to count. 22.1 removed the speed requirement for hits on *ground characters*. Whether rats were also freed is not stated anywhere found. SWG-Source keeps the 7 m/s gate for rats (`atmospheric_target_practice.java`, commit `b53003cd0`), which is a reasonable reading, but it also applies the same gate to players, which is not.
