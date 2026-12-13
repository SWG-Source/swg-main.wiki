← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: launching and landing

Citation keys (CU, SWGL, TRK) are defined on [Planets and airspace](Atmospheric-Flight-Planets-and-Airspace). Ranks are explained on [Ranking schemes](Atmospheric-Flight-Ranking-Schemes). Video IDs (`V-…`) refer to [Video evidence](Atmospheric-Flight-Video-Evidence) section 4.2.

## In short

- Launch from the ship control device radial **Launch Ship**, or the toolbar. No starport is needed.
- From 29 Sep 2011 you had to be standing still to launch or board (treading water was allowed).
- The ship appeared instantly, hovering at speed 0 above your position. No load screen.
- Land with the radial **Land Ship**, the toolbar or `/landShip`. Live showed a short countdown, "You will land in N seconds. Please remain still.", then put you on the ground directly below the ship and stored the ship.

## Launching

**F-LAUNCH-1. Launch from the ship control device radial "Launch Ship" (`ATMOSPHERIC_FLIGHT_FLY`) or the toolbar.**
- Rank: **primary / high** (GU-21.0-004, -007).
- Client data: `radial_menu.iff` captions `ATMOSPHERIC_FLIGHT_FLY` and `_LAND`; `ui_radial.stf` has `atmospheric_flight_fly`, `_land` and `_store`. The caption "Store Ship" exists, but `radial_menu.iff` has only FLY and LAND rows; how "store" was used in 2011 is unknown.
- Citations: CU; SWGL GU21; TRK dsrc#253. Web verification: "Launch and land from the ship control device in the datapad, the toolbar, or `/landShip`."
- Video: "Launch Ship" on the radial is seen on Test Center and live. **The radial order changed before release (V-LAUNCH-5):** Test Center showed "View Components, Examine, Destroy, Rename Ship, Deed Ship (or Store Ship), Launch Ship"; live showed "1) Launch Ship 2) View Components 3) Examine 4) Destroy". In the air, live showed "1) Land Ship 2) Examine 3) Destroy 4) Rename Ship". One video shows a launch from a toolbar button (V-LAUNCH-6, V-C).

**F-LAUNCH-2. Stationary-only launch and boarding (from 29 Sep).** Walking, running and swimming were refused; treading water was allowed.
- Rank: **primary / high** (GU-21.2-005). Invitation distance, timeout and motion of the receiving ship are unknown.
- Citations: CU; SWGL Hotfix 21.2; TRK dsrc#257.
- Video: every launch filmed starts from a standing avatar; no refusal is shown.

**F-LAUNCH-3. Launch placement.** 21.2 made ships "appear slightly higher above terrain when launching" (GU-21.2-004) and fixed ships being moved to a random planet location right after launching (GU-21.2-006); 21.3 fixed "another cause" of that relocation (GU-21.3-013).
- Rank: **primary / medium**. No clearance constant survives. The repeated relocation fix argues against assuming one launch bug explained everything.
- Citations: CU; SWGL Hotfix 21.2 and 21.3; TRK dsrc#257.

What the videos add (section 4.2 of [Video evidence](Atmospheric-Flight-Video-Evidence)):

| ID | finding | rank |
|---|---|---|
| V-LAUNCH-1 | **Launch is instant, with no load screen.** The avatar is replaced by the airborne ship in 0.2–0.6 s. Going to space from a terminal, by contrast, shows a loading screen. | V-A (6 uploaders) |
| V-LAUNCH-2 | **The ship spawns hovering at speed 0, at the avatar's x/z and a few units higher.** Measured world-Y offsets: +62 (A-Wing, Test Center, MED), +26 (YT-1300, Test Center), +6 (Scyk, live, before 21.2), +15 (starter fighter, live, after 21.2). The base is the avatar's own Y (for example a bay floor), not the terrain. | V-A (4) |
| V-LAUNCH-3 | **No starport is needed.** Launches from grassland, desert, a meadow, a courtyard, beside buildings and from a mining outpost. | V-A (9) |
| V-LAUNCH-4 | A ship launched in a starport bay rises vertically out of the pit. | V-A (3, Test Center) |

The 21.2 note "appear slightly higher" cannot be checked from these numbers, because the before and after launches are different ships.

## Landing

**F-LAND-1. Land or store via radial, toolbar, or the new `/landShip`** (in both the ground and atmospheric command tables; script hook `cmdAtmosphericFlightLandShip`).
- Rank: **primary / high** (GU-21.0-008). Client data: the shutdown ground command table links `landShip` to `cmdAtmosphericFlightLandShip` and `inviteShip` to `inviteAboardShip`, with a new `autoAddToToolbar` column.
- This supports a deploy-and-store lifecycle. It does not show that an unoccupied ship stayed parked as a persistent object. Video agrees: after landing the ship is gone and no parked hull is visible.
- Citations: CU; TRK dsrc#253.

**F-LAND-2. Landing during a pending `/spacepvpimperial` or `/spacepvprebel` used to break those commands; fixed 22 Sep.**
- Rank: **primary / high** (GU-21.1-008). The exact timer and cancellation outcome are not described. In the 2010 server source the pending timer lives in `combat_ship_player.script:1456-1634`.
- Citations: CU; TRK dsrc#256.

**F-LAND-3. Landing anywhere (overland travel).** On 23 Sep 2011 Yeebo used the tutorial reward ship to reach Legacy quest destinations more than 10 km away ([blog](https://yfernbottom.blogspot.com/2011/09/where-did-september-go.html)). An October 2020 recollection says landing put the player where they were travelling (Theed to Moenia).
- Rank: **contemporaneous** (Yeebo) and **retrospective** (the 2020 recollection is a community report on the SWG Source Discord). Neither proves every ship entitlement or landing restriction.
- Video: landings in a wilderness quest camp, a Rebel player metropolis, an Imperial player city, a Theed plaza and starport bays.

**F-LAND-4. No general landing-height limit is documented outside Restuss.** A universal 150 m landing cap would overgeneralise the Restuss exception. Still an open question (Q5).
- Video: landings started 2 to 25 world-Y units above the ground point all succeeded. No landing from high altitude and no refusal message was filmed.

What the videos add:

| ID | finding | rank |
|---|---|---|
| V-LAND-1 | **Landing is a 5-second countdown, one line per step, ending "Please remain still."** At the end the avatar appears on foot and the ship disappears. | V-A (7) |
| V-LAND-2 | **The wording changed from "eject" (Test Center) to "land" (live).** Test Center: "You will eject in N seconds. Please remain still." Live: "You will land in N seconds. Please remain still." | V-A (4 TC + 3 live) |
| V-LAND-3 | **Live chat logs skip the "4" line and run fast:** 5, 3, 2, 1 within about 3 seconds of in-game clock time. Test Center showed a 4 line and about 5–6 s. | V-A (3) |
| V-LAND-4 | **The avatar is set down directly below the ship** (same x/z within 1 unit) on the ground or floor. Drops of 2 to 25 world-Y units. In a starport the avatar lands on the bay floor. | V-A (5) |
| V-LAND-5 | **The ship slows to 0 during the countdown.** Every filmed landing started while hovering; no landing at speed is shown. | V-A (5) |
| V-LAND-6 | An "eject" countdown can start during combat on live; the ship was destroyed a second later. Trigger not visible. | V-C |
| V-LAND-7 | **Landing works inside starports and on built-up ground.** | V-A (4) |

**Still unknown:** where occupants other than the pilot were placed, what happens when the point below the ship is blocked, the maximum landing height, and whether a ship could land while moving.
