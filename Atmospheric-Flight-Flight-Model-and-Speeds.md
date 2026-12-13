← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: flight model, speeds, altitudes and collision

Citation keys (CU, SWGL, TRK) are defined on [Planets and airspace](Atmospheric-Flight-Planets-and-Airspace). Ranks are explained on [Ranking schemes](Atmospheric-Flight-Ranking-Schemes). Video IDs (`V-…`) refer to [Video evidence](Atmospheric-Flight-Video-Evidence) sections 4.4 and 4.5.

## In short

Ships flew over the ground exactly as they flew in space: the same HUD, the same top speeds, hovering at zero speed with no gravity or stall, full rolls and inverted flight. Hitting terrain cost shield points, scaled by the ship's mass and speed. Most buildings, trees and other ships could be flown straight through. SOE published no numeric flight limits.

## Published rules

**F-FLY-1. Terrain impact damages the ship according to its mass and speed.**
- Rank: **primary / high** for the dependency (GU-21.0-013). Mass and speed are *dependencies*, not a recovered collision equation; a test that assumes `damage = constant × mass × speed` tests an invention.
- Client evidence: the final client has a new `ShipTerrainCollision` client-to-server message (first in 0.0.202.534) and a sender for it.
- Citations: CU; SWGL GU21; TRK src#15. Web verification: "Terrain collision damage scales with the ship's mass and speed."

**F-FLY-2. Terrain collision is separate from buildings and objects.** A community memory (SWG Source Discord) reports little or no object collision. Only terrain damage is documented by SOE. A further video lead ([`4SLmErlaZxY` at 2:00](https://youtu.be/4SLmErlaZxY?t=120)) has not been reviewed.
- Rank: retrospective; lead only. The video review largely supports it (see below).

**F-FLY-3. No atmosphere-specific flight physics is documented.** No sourced atmosphere-specific fuel system, wind model, aerodynamic stall model or universal speed multiplier appears in the live notes.

**F-FLY-4. Rubber-banding was a live bug, fixed 22 Sep** (GU-21.1-009, "Fix an issue sometimes causing ship rubberbanding").
- Rank: **primary / medium**. The note names a symptom without a cause or tolerance.
- Citations: CU; TRK dsrc#256.

**F-FLY-5. Altitudes and distances SOE published:** 6000 m (Enter Space); 500 m (turret and air-to-ground range); 150 m (Restuss Special Forces landing); 250 to 500 m (bomb impact distance); 32 m (bomb warning and blast radius). The full list of numbers SOE published for the feature: 10 planets, 6000 m, 500 m, 150 m, 2–3 s, 2 launchers, ×1.85, +35 %, 250–500 m, 32 m and 12 of 14 missile types. Every other number in any reimplementation is an invention.

**F-FLY-6. The HUD radar shows elevation above terrain (from 10 Nov).** GU-21.6-025. Primary; client-only.

**F-FLY-7. Viewing options.** GU21 added a Disable Fog option and a reminder about the Viewing Distance slider. They say nothing about the server's interest-management distances.

**F-FLY-8. Speeds.** The only speed rules SOE published are relative to "about a character's run speed": rat hits (21.5), turret fire frequency (21.4), and the GU22 player-hit gate that 22.1 removed. No numeric flight speeds or limits survive in SOE text.

## What the videos show

| ID | finding | rank |
|---|---|---|
| V-FLY-1 | **Ships can hover at speed 0 indefinitely and rotate in place.** No stall, sink or gravity. | V-A (11 uploaders) |
| V-FLY-2 | **Displayed top speeds by ship** (HUD number, normal maximum unless boost): Scyk 427; starter fighter 475; Eta-2 about 910; TIE type about 935; YT-1300 944; Advanced X-Wing 839 (boost 1253); X-wing 1051 (boost 1209); A-Wing about 990–1050; YT-2400 about 1190–1225; TIE Interceptor about 770 (boost 1525); Luxury Yacht cruising at 241. A starter fighter also reads 427 in space. | V-A (11) |
| V-FLY-3 | **The HUD speed number is about 10 × metres per second.** Measured by waypoint distance or coordinate change: 427 ≈ 42 m/s; 475 ≈ 46 m/s; 944 ≈ 91 m/s; 839 ≈ 82 m/s. The same scale holds in space (427 ≈ 41 m/s), which supports flight limits identical to space. | V-B (5) |
| V-FLY-4 | **Full rolls and sustained inverted flight, no auto-levelling.** A yacht left inverted at speed 0 stayed inverted for over a minute while its pilot walked inside. | V-A (4) |
| V-FLY-5 | **Booster:** a separate reserve drains under boost, "Booster energy depleted." appears, speed falls back to normal maximum, then the reserve recharges. | V-A (3) |
| V-FLY-6 | X-wing S-foils open and close in atmosphere. | V-B (2, Test Center) |
| V-FLY-7 | **Ships can fly below the ground and water surface** (world Y down to −20). | V-B (4) |
| V-FLY-8 | **Ships pass through most buildings, walls, trees and other ships** (Jabba's Palace walls, Mos Eisley street, trees, overlapping hulls). | V-A (5) |
| V-FLY-9 | **But object contact was inconsistent:** sparks and an impact sound without stopping, a fireball at a tower, a jolt on a roof. In one Test Center run a ship was stuck inside a building for about 16 s until boost freed it. | V-B (4) |
| V-FLY-10 | **Throttling to 0 takes several seconds** (e.g. 604 → 0 in about 7 s); reaching cruise also takes seconds. | V-A (5) |
| V-FLY-11 | **Very low flight is possible:** under tree canopy at world Y about 9, under the Theed arches at Y 21, at street level. | V-A (5) |
| V-FLY-12 | A POB ship holds its position in the air for minutes while the pilot leaves the seat. | V-B |
| V-FLY-13 | Turn and roll estimates: roll about 45°/s (YT-1300), yaw about 11°/s (yacht at 241). | V-C |
| V-FLY-14 | Small drift while speed reads 0 (11 units over 5 s). | V-B |

### Crashes and damage

| ID | finding | rank |
|---|---|---|
| V-DMG-1 | **Terrain collision removes shield points only.** Armor, Systems and Chassis stayed 100 % in every hit, and the ship kept flying. Drops seen: 100→91 % (X-wing at about 839), 100→93 % (Scyk at 167), 97→82 % (Scyk in a faster dive at about 427). | V-A (3) |
| V-DMG-2 | **A bigger hit at higher speed** (15 points at about 427 against 7 points at 167, same ship). Consistent with the published mass-and-speed dependence; not enough to fit a formula. | V-C |
| V-DMG-3 | **Shields regenerate after impact** (97 % → 100 % in about 16 s). | V-A (3) |
| V-DMG-4 | The radar's shield arc shows a gap on the hit side after an impact. | V-A (2) |
| V-DMG-5 | Impact visuals: flash or sparks, sometimes a lavender shield sphere, and an impact sound. | V-B |
| V-DMG-6 | Narrated live confirmation: "I'm taking collision damage!" | V-C |

**Still unknown:** the collision formula and its clamps, how damage was split between shield faces, whether any solid object other than terrain caused damage by rule, and any per-ship flight limit that differed from space.
