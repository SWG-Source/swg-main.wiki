# Atmospheric Flight (Game Update 21, 2011): how it worked on live

Game Update 21 (live Thursday 15 September 2011) let players take their Jump to Lightspeed ships out of the datapad and fly them over the ten original ground planets. Over the next three months SOE added one kind of ground interaction per hotfix: invasion turrets, rat target practice, full air-to-ground PvP, a shoulder-fired anti-ship launcher and, in the last weeks, pilot-dropped bombs. The servers closed on 15 December 2011. None of SOE's server code for the feature survives (the 2010 source SWG-Source is built on predates it), so these pages collect what can be established from SOE's patch notes, the shutdown client, 27 contemporary YouTube videos and later accounts, with a confidence rank on every finding. The last section compares the live rules with what SWG-Source `dsrc` master implements today.

## Key findings

1. **Ten planets only:** Corellia, Dantooine, Dathomir, Endor, Lok, Naboo, Rori, Talus, Tatooine and Yavin 4. Not Kashyyyk, Mustafar, dungeons or instances. (primary / high)
2. **Launch and land from the ship control device radial** ("Launch Ship" / "Land Ship"), the toolbar or `/landShip`. No starport needed. From 29 Sep you had to be standing still (treading water was allowed). (primary / high)
3. **Launch was instant and placed the ship hovering at speed 0 a few metres above the avatar** (+6 to +62 world-Y units observed, varying by ship), at the same x/z. (video, V-A)
4. **Landing was a short countdown** ("You will land in N seconds. Please remain still." on live; "eject" on Test Center), after which the avatar stood directly below the ship and the ship was stored. No parked ships. (video, V-A)
5. **Enter Space was a HUD button, not a ceiling.** Above 6000 m an ENTER SPACE button opened a list of hyperspace points in the matching space zone (Rori → Naboo, Talus → Corellia). The client gate is **world Y strictly greater than 6000**, not height above terrain; there was no automatic transfer. The request is `AtmoFlightEnterSpace` carrying the chosen point name. (primary / high; client static, high)
6. **Flight worked like space flight:** same HUD, same top speeds (HUD speed ≈ 10 × m/s), hovering at zero speed with no gravity, rolls and inverted flight, booster and S-foils. No atmospheric physics were documented. (primary; video V-A)
7. **Terrain hits cost shield points, scaled by mass and speed.** Most buildings, trees and other ships could be flown through. No formula survives. (primary / high for the dependency; video V-A)
8. **Ground observers saw ships normally**, and city region and welcome messages fired for pilots. No city was a no-fly zone. (video, V-A)
9. **Passengers and gunners** joined with `/inviteShip` (POB ships carry passengers, ships with a free turret carry gunners), left with `/escapePod` or the hatch, and could be removed with the existing `/kickFromShip`. Pilots could walk around inside a hovering POB. (primary / high; video V-A)
10. **All ship-to-ship PvP worked from day one**, and each planet had its own `<planet>_airspace` GCW category, initially weighted like one ground contested region. Final weights after the 13 Oct retune are unknown. (primary)
11. **Restuss (Rori):** from 29 Sep a ship-size-dependent minimum altitude, enforced by pushing the ship up with collision damage; from 10 Nov factional PvP ships were exempt, Special Forces could land from within 150 m, and `/spacepvp*` was blocked there. (primary / medium–high)
12. **Invasion turrets (13 and 20 Oct)** traded fire with opposing ships within 500 m; ship guns only, Vs. Armor counts. Turrets used 12 of 14 missile types, adding space bombs against gunships from 20 Oct. (primary / medium)
13. **Rats and womp rats (27 Oct)** became ship-gun practice targets with a Ship Gun Mastery collection; hits only count above about run speed; no loot. (primary / medium)
14. **Air-to-ground PvP (from 10 Nov):** all PvP forms between ships and ground characters within **500 m**, never into battlefields; ship guns cannot target vehicles, mounts or pets but can hit riders. (primary / high)
15. **Final ship-gun rule against characters (22 Nov):** energy damage mitigated by armour, gun Vs. Armor rated +35 % against ground characters, PvP reduction applies, and **no ship-speed requirement**: GU22 added one on 17 Nov and 22.1 removed it five days later. (primary / high)
16. **Shoulder-fired launcher (10 Nov, revised 17 Nov):** loaded with any player-crafted missile pack; only Commandos may *fire* space bombs; 2–3 s warm-up; per-launcher cooldowns with at most two cooling (GU22); ×1.85 permanent overload. (primary / high)
17. **Pilot ground bombing (Hotfix 22.2):** pilot-only space bombs at a point 250–500 m away, 32 m warning and blast radius, with distance falloff. Known only from a 2021 tracker transcription of the SOE text; the live date (29 Nov index date or about 12–15 Dec by client build) is unresolved. (secondary / medium)

## How SWG-Source master compares

SWG-Source `dsrc` master gained a server-side atmospheric-flight implementation in 18 commits between 4 and 13 December 2026 (`6be1df0577` "Add Corellia atmospheric flight prototype" to `30d3214ddb` "Share minimum ship-to-ground speed rule across rats and player PvP"). The line numbers below are for dsrc master at `30d3214ddb`, in `sku.0/sys.server/compiled/game/script/`:
- `library/atmospheric_flight.java` (written `af` below),
- `library/atmospheric_target_practice.java` (`tp`),
- `item/weapon/atmospheric_missile_launcher.java` (`ml`).

Only these three files were checked. Other areas (turrets, pilot bombing, airspace GCW categories, the `src` engine and `client-tools`) were not, and are listed as "not checked", not as missing.

**Matches live**

| live rule | master |
|---|---|
| Enter Space at 6000 m, with the chosen hyperspace point name | `ENTER_SPACE_ALTITUDE = 6000.0f` (`af:33`); `enterSpace(player, hyperspacePoint)` (`af:1026`) |
| Talus → Corellia and Rori → Naboo space zones | `getDestructionSpaceScene` (`af:880-900`), used for destruction recovery |
| Stationary-only launch (21.2) | walking and running refused (`af:383-384`) |
| Air-to-ground range 500 m, not into battlefields | `GROUND_TO_AIR_RANGE = 500.0f` (`af:27`); range and battlefield check (`af:283`) |
| Rat target practice: rat and womp-rat templates, speed rule, no loot, Ship Gun Mastery badges | `RAT_TYPES` (`tp:19-23`); speed check (`tp:95`); resources removed (`tp:177`); badge progress (`tp:205-229`) |
| Launcher: ×1.85 overload; at most two launchers cooling | `OVERLOAD_MULTIPLIER = 1.85f` (`ml:21`); `countCoolingLaunchers(...) >= 2` (`ml:230-232`) |
| Launcher warm-up of 2–3 s | `WARMUP_SECONDS = 2.5f` (`ml:20`); the exact live value is unknown |

**Differs from live**

| topic | live (Dec 2011) | master |
|---|---|---|
| **Speed gate on hits against players** | Removed by Hotfix 22.1 (GU-22.1-003), so it does not apply to player targets | `MINIMUM_SHIP_TO_GROUND_SPEED = 7.0f` (`af:30`) is applied to player targets: `canShipGunDamageGroundPlayer` returns `pvpCanAttack(...) && checkShipToGroundSpeed(ship, shooter)` (`af:287`). This is the GU22 rule that live dropped five days later. The same gate for rats (`tp:95`) matches 21.5; whether 22.1 also lifted it for rats is unresolved. |
| Enter Space boundary | Client gate: world Y strictly greater than 6000 | Server accepts Y ≥ 6000 (rejects only `y < 6000`, `af:1057`). Harmless with the live client, which never sends at exactly 6000. |
| Planets | Fixed ten planets | Off unless configured: `atmosphericFlightEnabled` and a configured planet list (`atmosphericFlightPlanets`, `af:10-11`, `af:344-361`). Planets outside the ten are not refused by code. |
| Launch height | +6 to +62 units above the avatar, varying by ship (video) | Default 100 m above the player (`DEFAULT_LAUNCH_ALTITUDE`, `af:32`; applied at `af:489`), configurable |
| Landing | Short "You will land in N seconds. Please remain still." countdown; avatar placed directly below, on the floor in starports and buildings | Immediate; the ship and occupants are placed at **terrain** height under the ship (`getHeightAtLocation`, `af:631`), ignoring floors. No countdown or message. |
| Swimming | Launch refused while swimming (21.2) | Only walking and running refused (`af:383-384`) |
| Passengers | `/inviteShip` (optionally after `/target`) for POB passengers or turret gunners | POB passengers must be in the pilot's group, active and own the space expansion, and are boarded at launch up to the number of interior start points (`af:530-552`). POB support is limited to nine chassis (`LIVE_POB_CHASSIS`, `af:38-48`). |
| Ground-to-air launcher targets | "All PvP forms" between ground characters and ships (GU-21.6-004/-005) | Both the shooter and the pilot must be Special Forces of opposing Rebel/Imperial factions, and the ship must be registered Special Forces (`af:99-124`). Duels, bounties and guild wars are not valid launcher targets. |
| Commando space-bomb rule | Only Commandos may **fire** space-bomb packs; loading is not restricted | Non-Commandos may not **load** them either (`ml:196-198`) as well as fire (`ml:316-318`). The check also needs the skill `class_commando_phase4_master`, a fully trained Commando, which the live note does not say. |
| Launcher firing | From the radial or toolbar at a targeted enemy ship | `/fireAtmosphericMissile` with the launcher equipped in the right hand (`ml:115`). The missile's flight time is distance / 200 (`ml:285`), an invented value. |
| Ship-gun damage against characters | Energy damage mitigated by armour; gun Vs. Armor rated +35 % against ground characters; PvP reduction applies | `getShipGunDamageAgainstGroundPlayer` scales weapon damage by armour effectiveness and a flat ×0.5 (`af:307`) that no published source supports. This function does not apply the +35 %; whether armour mitigation and PvP reduction are applied downstream was not checked. |

**Not checked:** invasion turrets (21.3/21.4), pilot ground bombing (22.2), the ten `<planet>_airspace` GCW categories and airspace scoring, Restuss rules, `/kickFromShip` and `/escapePod` in flight, ground targeting of ships, collision damage scaling (master has an `atmosphericFlightCollisionDamageEnabled` switch, `af:13`), and the `src` and `client-tools` side, including:
- the `ShipObject::isVisibleOnClient` observer rule (`ShipObject.cpp:571-579`, flagged in the October 2026 `atmo` branch audit; master's launch code marks the ship active before unpacking so "nearby non-god clients must pass the ship visibility check", `af:490-492`);
- client-tools `7ee9724deeed3d692a4a9d292836e78f350b68e2`, which hides the Enter Space HUD button with `SetVisible(false)`. The live client showed that button above 6000 m.

Before December 2026 the SWG-Source atmospheric-flight prototypes lived only on the `atmo` branches; master had reverted them in 2020. See [Community history](Atmospheric-Flight-Community-History).

## Contents

- [Timeline and patch history](Atmospheric-Flight-Timeline)
- [Planets, zones and airspace (including Restuss)](Atmospheric-Flight-Planets-and-Airspace)
- [Launching and landing](Atmospheric-Flight-Launching-and-Landing)
- [Entering space](Atmospheric-Flight-Entering-Space)
- [Flight model, speeds, altitudes and collision](Atmospheric-Flight-Flight-Model-and-Speeds)
- [Ships allowed, passengers and crew](Atmospheric-Flight-Ships-and-Crew)
- [HUD, commands and UI](Atmospheric-Flight-HUD-and-UI)
- [PvP and targeting rules](Atmospheric-Flight-PvP-and-Targeting)
- [Weapons and air-to-ground combat (turrets, rats, launcher, bombing)](Atmospheric-Flight-Weapons-and-Air-to-Ground-Combat)
- [NPCs, bugs, ground observers and player accounts](Atmospheric-Flight-Bugs-NPCs-and-Player-Accounts)
- [Community reimplementation history](Atmospheric-Flight-Community-History)
- [Contradictions and open questions](Atmospheric-Flight-Open-Questions)
- [Ranking and confidence schemes](Atmospheric-Flight-Ranking-Schemes)
- [Video evidence (27 pre-2014 videos)](Atmospheric-Flight-Video-Evidence)
- Appendix: per-video reports, [videos 1–6](Atmospheric-Flight-Appendix-Video-Reports-1-to-6), [7–12](Atmospheric-Flight-Appendix-Video-Reports-7-to-12), [13–18](Atmospheric-Flight-Appendix-Video-Reports-13-to-18), [19–23](Atmospheric-Flight-Appendix-Video-Reports-19-to-23), [24–27](Atmospheric-Flight-Appendix-Video-Reports-24-to-27)
- Appendix: source URLs, [1. SOE pages and Wayback captures](Atmospheric-Flight-Appendix-Source-URLs-SOE-and-Wayback), [2. Wayback index queries and SWG-Source tracker](Atmospheric-Flight-Appendix-Source-URLs-Wayback-Queries-and-Tracker), [3. Wikis, press, video, GitHub and other sites](Atmospheric-Flight-Appendix-Source-URLs-Wikis-Press-and-Other)

## Sources and confidence

- **Up to Hotfix 22.1** everything rests on SOE's own *Current Update* page ([Wayback capture 20111124000421](https://web.archive.org/web/20111124000421/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current%20update)), graded **primary / high**, corroborated by the SWG Legends wiki mirrors and the SWG-Source tracker transcriptions ([dsrc#253](https://github.com/SWG-Source/dsrc/issues/253)–[#266](https://github.com/SWG-Source/dsrc/issues/266), [src#15](https://github.com/SWG-Source/src/issues/15)–[#16](https://github.com/SWG-Source/src/issues/16), [qa-testing#791](https://github.com/SWG-Source/qa-testing/issues/791)–[#792](https://github.com/SWG-Source/qa-testing/issues/792), [client-tools#9](https://github.com/SWG-Source/client-tools/issues/9)). These pages paraphrase the SOE text; they do not reproduce it.
- **Hotfix 22.2 bombing** rests only on [qa-testing#792](https://github.com/SWG-Source/qa-testing/issues/792), graded **secondary / medium**. The transcriber said in 2021 that it came from an archived SOE announcement RSS feed (community report, SWG Source Discord). The 22.2 and 22.3 SOE originals, and any 21.7 text, were not recovered.
- **Client side:** static analysis of the shutdown client `0.0.203.189` recovered the Enter Space and fire-at-ground requests and the command whitelist (grades A/B). No server formula, coefficient or threshold beyond the numbers SOE published survives.
- **Video:** 27 YouTube videos uploaded before 2014 (24 with atmospheric footage, 19 uploaders) were reviewed in full with AI assistance (gpt-6.3-astra). They confirm the September release and fill in launch, landing, HUD, speed and collision behaviour, but none shows turrets, rats, launchers, bombing or air-to-ground PvP after 10 Nov.
- **Community reports** from the SWG Source Discord are used only for history and leads, marked as such, and never as the sole basis of a live rule without saying so.
- Ranks and how they were assigned: [Ranking schemes](Atmospheric-Flight-Ranking-Schemes). Everything still unknown: [Open questions](Atmospheric-Flight-Open-Questions).
