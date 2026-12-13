← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: NPCs, bugs, what observers saw, and player accounts

Ranks are explained on [Ranking schemes](Atmospheric-Flight-Ranking-Schemes). Video IDs (`V-…`) refer to [Video evidence](Atmospheric-Flight-Video-Evidence) sections 4.10 to 4.12.

## NPCs, pilots and missions

- **No NPC atmospheric pilots or flight missions are documented.** No SOE note adds NPC ships to planetary skies, atmospheric space quests or flight missions. The only "NPC" interactions are invasion turrets and rats/womp rats (see [Weapons and air-to-ground combat](Atmospheric-Flight-Weapons-and-Air-to-Ground-Combat)). Video agrees: no NPC aircraft were identified in 24 atmospheric videos.
- **V-NPC-1 (V-A, 7 uploaders).** Capital-ship silhouettes (Star Destroyer wedges) hang in planetary skies over many planets. They never move toward or engage the player.
- **Scripted sky content is a separate subject.** Scripted sky battles, ordinary JTL NPCs and player-controlled atmospheric ships should stay separate research subjects until shared machinery is shown. The final-day Death Star over Endor was "in-construction" and destroyed near shutdown (PC Gamer, 16 Dec 2011), but no source describes discrete stages or their timing (web verification: **narrowed**). Wookieepedia says GU21 added "the Death Star II to the night sky of Endor" (secondary, unsourced). This is finale content, not flight. Test Center night footage over Endor shows no Death Star.
- **Quest travel.** Ships were used for ordinary overland quest travel (Yeebo, Legacy quest, 23 Sep 2011). Videos show a Jabba's Palace quest run and a bunker-to-Theed quest hand-in.
- **Collections.** Ship Gun Mastery is the only directly documented atmospheric achievement progression.
- **Concurrent war content** (GU21 strike teams, October city raids): being released at the same time does not prove they used atmospheric-flight code.
- **Vendors.** Faction recruiters and the Aurilia token vendor sold the shoulder-fired launcher.

## Environment and weather (video)

| ID | finding | rank |
|---|---|---|
| V-ENV-1 | Weather affects visibility in flight: rain and thunder reduced visibility nearly to zero; dense fog; possibly snow. | V-B |
| V-ENV-2 | The Disable Fog toggle makes distant trees and terrain appear and disappear immediately in flight. | V-B |
| V-ENV-3 | Objects and terrain detail pop in at flight speed. | V-B |
| V-ENV-4 | Terrain seams and gaps are visible from above, and the camera can drop below the ground. | V-B |
| V-ENV-5 | Ambient NPC voice lines are heard while flying over cities. | V-B (MED) |
| V-ENV-6 | Day/night cycle visible in flight. | V-A |

## What ground observers saw (video)

Three videos are filmed from the ground by a pedestrian.

| ID | finding | rank |
|---|---|---|
| V-OBS-1 | **Pedestrians saw flying ships at full detail, and their radar tracked them.** | V-A (3) |
| V-OBS-2 | Many ships could be airborne in one place at once (two at Argos on Test Center; a crowd over Mos Eisley on launch day). | V-A (2) |
| V-OBS-3 | Ships hovered among pedestrians at head height, nose-down into plazas, standing on end, and diving into the round starport. Nothing forced them away from ground players. | V-B |
| V-OBS-4 | Ship weapon effects were visible to the observer. | V-A (2) |

This matters for reimplementations: see "Problems in community reimplementations" below.

## Live-era bugs fixed by SOE (primary)

| bug | fixed in | id |
|---|---|---|
| long loads after ship destruction left players unprotected | 21.1 (22 Sep) | GU-21.1-007 |
| landing during a pending `/spacepvp*` broke those commands after relaunch | 21.1 | GU-21.1-008 |
| occasional ship rubber-banding | 21.1 | GU-21.1-009 |
| ships moved to a random planet location right after launch | 21.2 (29 Sep), again 21.3 (13 Oct) | GU-21.2-006, GU-21.3-013 |
| droid overload programs cleared during flight; not kept into space | 21.2 | GU-21.2-007, -008 |
| cockpit used the previous ship's offset | 21.2 | GU-21.2-009 |

Bugs and anomalies seen in the videos:

| ID | finding | rank |
|---|---|---|
| V-BUG-1 | Stuck inside a building on Test Center for about 16 s; the speed display kept falling while the ship did not move. | V-B |
| V-BUG-2 | After landing, the ground coordinate readout briefly kept the ship's last position. | V-B |
| V-BUG-3 | A ship can be left inverted at speed 0 and the pilot walks the interior upside down. | V-B |
| V-BUG-4 | The camera can drop below the ground and water surface during launch. | V-B |
| V-ANOM-1 | A 2006 video (`_tNybHfEa0I`, credited "Sunrunner, November 2006") shows a ship on Endor's ground scene with the JTL HUD, five years before the feature. The uploader calls it a bug he could never reproduce. Treated as a hack, mod or unexplained anomaly; never used to support a 2011 rule. | V-C |

## Shortcuts SOE accepted (engineering testimony, medium)

In December 2019 a community member relayed SOE engineering testimony (community report, SWG Source Discord; the only source, so confidence is **medium**):
- basic flight was easy to prototype, but making it correct was a major project;
- space zones had not used several GameServer workers under one PlanetServer, while ground planets did, so ship movement and combat across worker boundaries needed changes to combat, collision, AI, chat, inventory and containment;
- the team built "flight with basic collision on a single worker first; general game systems and cross-worker ship combat afterward";
- the coming shutdown let them accept travel disruption, access to unintended areas, and visual problems from seeing terrain from above.

Other community members said this matched what an SOE developer had told them; that developer mainly wrote scripts and someone else wrote the C++.

Video agrees with the last point: terrain gaps and cut-off patches are visible from above (V-ENV-4).

## Problems in community reimplementations (not SOE bugs)

These come from an audit of the SWG-Source community `atmo` branch and from community test reports (October 2026 and earlier). They describe obstacles in particular replacement implementations and **must not be relabelled as bugs in SOE's final game**. They were not re-checked against current SWG-Source master; see the hub's [comparison section](Atmospheric-Flight#how-swg-source-master-compares).

- `ShipObject::isVisibleOnClient` (`ShipObject.cpp:571-579`) shows a ground-scene ship only to contained clients and gods, so ordinary outsiders cannot see it. **In 2011 pedestrians did see ships** (V-OBS-1).
- Authority-change callbacks pack the ship; the prototype ignored a failed unpack and set no return location.
- Ground servers do not load space command tables (`ServerCommandTable.cpp:58-69`).
- Portal and building collision were unfinished; terrain cleanup read erased iterators; movement validation reversed the acceleration/deceleration subtraction.
- Community testers reported disappearing buildings and player-city objects, ejection at GameServer boundaries, invisible-but-collidable buildings, objects lost after about 10 or 20 seconds (a lead is the client's `clientOutOfRangeObjectCacheTimeMs` of 20,000 ms), POB yaw frame errors, and a Tatooine (5, 195, 5) fallback location. **In 2011 player-city buildings rendered normally from the air**, with only ordinary late pop-in.
- A December 2024 branch test reported boosters and S-foils unavailable. **Both worked in 2011.**

## Player accounts

| account | date | what it adds | rank | link |
|---|---|---|---|---|
| Yeebo blog | 23 Sep 2011 | tutorial ship used for more than 10 km of Legacy quest travel | contemporaneous | [blog](https://yfernbottom.blogspot.com/2011/09/where-did-september-go.html) |
| Lianorm Telegraph 68 | 25 Sep 2011 | launch and landing freedom as local news; crowds at Mos Eisley; roleplayed property damage is not evidence of destructible buildings | contemporaneous | [post](https://lianorm.wordpress.com/2011/09/25/lianorm-telegraph-68/) |
| MMORPG.com thread | Sep 2011 | links a flight video; almost no mechanical description | contemporaneous (video lead) | [thread](https://forums.mmorpg.com/discussion/326348/atmospheric-flight) |
| VideoGamer article | 15 Sep 2011 | release coverage | press | — |
| Reddit qz8aan | 2021 | fired from a ship at a Spy on the ground | retrospective | [thread](https://www.reddit.com/r/swg/comments/qz8aan/) |
| Reddit vw17la | 2022 | X-wings attacking Restuss; separate zones; lag disputed; a launcher-came-later claim that the patch notes contradict | retrospective | [comment](https://www.reddit.com/r/SWGLegends/comments/vw17la/comment/ifqkgtr/) |
| Reddit 15fsclv | 2023 | launch, fly, land, return to space; confuses Hoth and "all planets" | retrospective | [thread](https://www.reddit.com/r/swg/comments/15fsclv/qol_changes_youve_enjoyed_from_different_servers/) |
| video `g97RVEp1t6Q` | 17 Sep 2011 | launch-day mishaps over Mos Eisley on Starsider, filmed from the ground; now reviewed | video | [YouTube](https://www.youtube.com/watch?v=g97RVEp1t6Q) |
