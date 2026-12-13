← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: community reimplementation history (2017–2026)

This page is about attempts to rebuild atmospheric flight on SWG-Source and related forks. **It is not evidence of how the feature worked in 2011.** The 2010 server source that SWG-Source is built on predates the feature, so none of SOE's atmospheric-flight server code survives; every reimplementation is new code.

Most of this history comes from the SWG Source Discord `#atmospheric_flight` channel (about 1,670 messages, December 2019 to May 2026) and keyword hits in other channels. Individual messages are not linked here; every item is a community report, ranked as "community message: historical testimony, prototype observation or proposal".

## Timeline

| date | what happened | limits of the evidence |
|---|---|---|
| March 2018 | A reposted older prototype warning describes god-mode underground launch, POB invisibility and client crashes, plus removal from the repository. | Context says the warning came from the previous September; it cannot be dated as a new March 2018 failure. |
| December 2018 | A developer reports private fixes for POB crashes and non-god visibility, and says ground command tables still need the command for leaving the pilot chair. | Availability and merge status of those fixes are not established. |
| December 2019 | The channel opens with a proposed city timer, restricted launch points, hangars and auto-levelling; the next message calls these deviations from SOE. Terrain collision is traced through the server terrain code; by 29 December ground collision and a corrected camera calculation are reported working. | Proposals, not history. |
| January 2020 | The code is described as a proof of concept for boarding, placing a ship above terrain and collision. | — |
| April 2020 | Problems handing a ship between GameServers, and ground objects disappearing after roughly ten seconds. Another developer says this resembles their 2016 tests. | Prototype observations plus proposed explanations, not proof of a 2011 defect. |
| June 2020 | NPC-city structures stay visible while player-city objects vanish and do not return until landing. | A useful comparison scenario, not a proven root cause. |
| September 2020 | Recollection mixed with proposals for approved landing locations, wilderness raiders and ship penalties. | Proposed balance rules must not become historical requirements. |
| Dec 2020 – Mar 2022 | Ground/static collision reported as present; portals remain troublesome (Theed starport's rear opening is a named case). | — |
| August 2021 | The archived SOE announcement RSS is identified as the source of the newly recovered 22.1 and 22.2 notes. | Supplies provenance for the 22.2 ground-bomb rules; the RSS item itself was not recovered. |
| Sep – Oct 2021 | Disappearance while other players watch; immediate ejection at a GameServer boundary; proposed portal trigger volumes tried only on people; Theed objects disappear even at very close range. | Argues for separate tests of authority, observation and portal behaviour. |
| Feb – Mar 2023 | A cell script detects a pedestrian entering but not a ship; a building can still collide after it disappears visually; the older launch hack is distinguished from the branch with C++ collision changes. An end-of-life client passes the version gate but crashes after character selection. | The packet explanation is speculation. |
| December 2024 | A branch tester reports invisible ships for outsiders, loss of observed objects after about 20 seconds, unavailable boosters and S-foils, and ineffective ground combat. | An audit corroborates several policy gaps but does not prove every symptom shares one cause. |
| October 2025 | A missing Launch Ship radial is resolved after re-pulling the branch: the script had not been in the tested checkout. Discussion clarifies the separate src/dsrc repositories and swg-main commit pointers. | Build-composition evidence, not a 2011 restriction. |
| March 2026 | A separate implementation reports fixes to rotated POB navigation and disappearing buildouts and shares a change list and design document. Automated shuttles, docking queues and seamless transitions are discussed as new ideas. | The author does not claim multi-GameServer experience. |
| May 2026 | The channel distinguishes the original Source branch, Titan work and an older basic-flight repository. The Source branch is described as crude: disappearing buildings, portal bouncing, ground/server-building collision, and inability to shoot other things. | Titan changes had not been merged into Source. |
| Jul – Aug 2026 | Custom implementations advertise a Master Pilot unlock, parked POB bases, ITV travel and space transitions at 1000 m and later 1500 m. Other testers report POB control failures. | Modern design and regression leads. 1000 m and 1500 m are not SOE's 6000 m rule. |

A community member also stated that atmospheric flight was released after the point of the leak, so none of the original atmospheric-flight code is available.

## The March 2026 custom implementation (Titan fork)

Reported changes: `isSpaceScene()` replaced by `isShipScene()` in `Client.cpp`, `ObserveTracker.cpp`, `CreatureObject.cpp` and `ServerObject.cpp`; `SpaceVisibilityManager` limit raised from 4096 to 8192; a POB yaw fix. Its design document specifies launch at terrain +200 m, automatic space entry above 5000 m, a fixed descent location, a 10 m splash at 50 %, kinetic damage, 512 m targeting and 150 m loot range. All of these differ from or go beyond the 2011 rules (live: launch a few metres above the avatar, a 6000 m button with no automatic entry, energy damage, 500 m range, a 32 m bomb radius).

## SWG-Source branch history (as of October 2026)

- dsrc prototype `8a982726f` (January 2020) was merged and then reverted on `master` by `2d661a23f`.
- The engine base `7294eaa2` was reverted on `master` by `693e8483` (October 2020). Four further atmospheric-only commits, `1e7b8cc6`, `c7a9a975`, `edd6fe93` and `b12f98ec`, live on the `atmo` branch.
- Titan commits `ce14172a01ad904e9eafc81fd62668964593f473` (adds world-to-parent conversion for rotated POBs) and `eafb0b8d5e90779c30312ab141b5c4bd67107b2d` (removes it while changing the camera), plus `a4c28af3d`, `b2171ee9a` and `bdd89c162`.
- A branch being ancestral, or only a few commits ahead, does not mean its atmospheric behaviour is present in today's endpoint.

In December 2026 dsrc `master` gained a new server-side implementation. See the hub's [comparison section](Atmospheric-Flight#how-swg-source-master-compares).

## Technical theories that did not hold

The channel contains confident statements that were later corrected or never tested: a terrain-cast error, an object-type change breaking controls, portal volumes assumed to work for ships, and local containment coordinates. Keep these as investigation history, not requirements.
