← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: ships allowed, passengers and crew

Citation keys (CU, SWGL, TRK) are defined on [Planets and airspace](Atmospheric-Flight-Planets-and-Airspace). Ranks are explained on [Ranking schemes](Atmospheric-Flight-Ranking-Schemes). Video IDs (`V-…`) refer to [Video evidence](Atmospheric-Flight-Video-Evidence) sections 4.6 and 4.7.

## Ships allowed

**F-SHIP-1. Any datapad ship could launch** ("launching or landing via the ship icon in the datapad", GU-21.0-004). POB ships could carry passengers; non-POB ships with an empty turret slot could carry gunners (GU-21.0-009).
- Rank: **primary / high**.
- Contemporaneous: Yeebo flew the tutorial reward ship on 23 Sep 2011 ([blog](https://yfernbottom.blogspot.com/2011/09/where-did-september-go.html)).
- Video (V-SHIP-1, V-A, 14 uploaders): at least 16 chassis types flew in atmosphere: A-Wing, X-wing, Advanced X-Wing, YT-1300, YT-2400, YT-2000, Naboo N-1, Eta-2, TIE Interceptor, TIE Advanced and other TIE types, Scyk, Scurrg H-6, SoroSuub Luxury Yacht, a large gunship, a boxy transport and starter fighters.

**F-SHIP-2. The snow speeder was excluded from Enter Space** (see [Entering space](Atmospheric-Flight-Entering-Space), F-SPACE-4). The client's `ship_chassis.iff` includes the new `player_snow_speeder_s01`. Its role is an open question (Q6).

**F-SHIP-3. No profession or Master Pilot unlock was required.** The evidence does not show a separate atmospheric profession or Master Pilot requirement; a Master Pilot unlock appears only in a 2026 custom implementation, while the 2011 starter-ship account supports much earlier access.
- Video confirms: a level 23 character flies a Scyk Light Fighter, and a level 34 character flies "my starter vessel".

**F-SHIP-4. Gunships versus non-gunships mattered to invasion turrets** (21.4; see [Weapons and air-to-ground combat](Atmospheric-Flight-Weapons-and-Air-to-Ground-Combat)).

**F-SHIP-5. Ship size mattered at Restuss** (size-based height floor; see [Planets and airspace](Atmospheric-Flight-Planets-and-Airspace)). The client's `ship_chassis.iff` columns are unchanged from the 2010 client data, so any size measure would have to come from geometry.

Video also shows:
- **V-SHIP-2 (V-A).** Players owned several ships and vehicles; only the launched one appears. Datapad capacities seen: 3/250 to 28/250.
- **V-SHIP-3 (V-C).** Big ships are out of scale with buildings (a gunship towering over the Restuss ruins; a viewer comment "the ship is bigger then the buildings").

## Passengers and crew

**F-CREW-1. `/inviteShip`, optionally after `/target`, invites passengers (POB ships) or gunners (ships with a free turret).** The ground command table row `inviteShip` maps to the C++ hook `inviteAboardShip`.
- Rank: **primary / high** (GU-21.0-009).
- Unknown: exact boarding range, mixed-faction invitation policy, the invitation UI, where escape or kick placed a character, what happened to occupants when the owner disconnected, and whether occupants landed together.
- Citations: CU; TRK dsrc#253. The announcement suggested a yacht gathering with the Theed waterfall behind it.

**F-CREW-2. Occupants leave by `/escapePod` or the escape hatch.** GU-21.0-010. Primary / high.

**F-CREW-3. Owners remove crew with the already existing `/kickFromShip`.** GU-21.0-011. Primary / high. (It is an existing space command, not a new one.)

What the videos add:

| ID | finding | rank |
|---|---|---|
| V-CREW-1 | **Inside a flying POB, "Leave Ship Station" lets the pilot walk the interior; the chair radial "1) Examine 2) Pilot Ship" puts them back.** A pilot walked inside an airborne yacht over Mos Eisley. | V-A (4) |
| V-CREW-2 | Seen from inside, the ship keeps hovering with no one in the seat. | V-B |
| V-CREW-3 | Group members often flew separate fighters together rather than crewing one ship. | V-C |
| V-CREW-4 | The Starship Terminal's SHIP DETAILS window has "Manage", "Invite", "Launch Ship" and "Travel". | V-B |
| V-CMB-9 | A POB dorsal turret appears to fire in an atmospheric battle, so gunner stations probably worked in atmosphere. | V-C |

No video shows `/inviteShip`, `/escapePod` or `/kickFromShip` being used.
