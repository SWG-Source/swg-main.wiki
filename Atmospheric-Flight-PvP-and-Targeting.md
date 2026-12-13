← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: PvP and targeting rules

Citation keys (CU, SWGL, TRK) are defined on [Planets and airspace](Atmospheric-Flight-Planets-and-Airspace). Ranks are explained on [Ranking schemes](Atmospheric-Flight-Ranking-Schemes). Weapons that hit the ground (turrets, rats, the shoulder-fired launcher and pilot bombing) are on [Weapons and air-to-ground combat](Atmospheric-Flight-Weapons-and-Air-to-Ground-Combat).

## In short

- **From launch (15 Sep):** every ship-to-ship PvP form worked in the air, under the space ruleset. Ship guns could fire at the ground, but did nothing to players.
- **From 21.6 (10 Nov):** full air-to-ground and ground-to-air PvP between ships and ground characters within **500 m**, with all normal PvP rewards, except into battlefields.
- **GU22 (17 Nov):** ship-gun hits on characters became energy damage mitigated by armour, and required the ship to move faster than about run speed.
- **22.1 (22 Nov):** the speed requirement on hits against characters was removed, and ship-gun Vs. Armor became +35 % against ground characters. This is the final live rule.

## Ship-to-ship PvP and GCW (from launch)

**F-CMB-1. Every ship-to-ship PvP form works in flight:** duel, guild squad PvP, guild war, player bounty, and factional and privateer helper (`/spacepvprebel`, `/spacepvpimperial`, `/spacefaction`). Bounty and guild-war exemption and exclusive status follow the space ruleset.
- Rank: **primary / high** (GU-21.0-014, -015). The final space PvP policy itself still has to be pinned down for any reimplementation.
- Citations: CU; TRK src#15.
- Video: factional atmospheric PvP on live Starsider, 17 Sep, with in-flight registration: "Your allegiance with the Imperial Navy has been registered. You can now accelerate freely. Your Special Forces status will start in 15 seconds." (V-CMB-3).

**F-CMB-2. A Special Forces ship grants factional presence to same-faction occupants, whatever their own status.** It is listed in the War Terminal presence window but not pinned on the map.
- Rank: **primary / medium** (GU-21.0-016). Mixed crews and presence timing are not fully established.
- Citations: CU; TRK dsrc#254.

**F-CMB-3. Atmospheric factional kills score to the matching space zone's PvP category and (from 21.6) to the planet's airspace category.** GU-21.0-019, GU-21.6-020. Primary / medium. See [Planets and airspace](Atmospheric-Flight-Planets-and-Airspace) for the zone mapping.
- Video (V-CMB-7, MED): "You have been awarded 420 GCW Points for defeating…" and "…440…" after atmospheric kills, plus a "Chronicle Relic: PvP Kill" item. Probably rank-scaled; not a constant.

## Air-to-ground PvP (10, 17 and 22 Nov)

**F-AG-1. All PvP forms work between ground characters and player ships, with all rewards** (bounty set/collect and tracking, guild kill tracking, GCW points and score, PvP kill count), under the space ruleset. GU-21.6-004, -005, -020. Primary / high.
- Video: before 21.6, ship fire at the ground was cosmetic. A ground observer's counters stayed at "Total Taken: 0" while bolts landed around him (Test Center), and a live player said "I don't think the shooting does anything. It makes pretty effects." (V-CMB-2).

**F-AG-2. Range 500 m; impossible when the ground player is inside a battlefield.** GU-21.6-018, -019. Web verification: "Air <-> Ground PvP range is 500m." Primary / high.
- Client: `ShipGroundTargetHit` (from 0.0.202.534) reports a gun bolt hitting a ground object and requires range ≤ 500 m (grade A).

**F-AG-3. Ship guns cannot target vehicles, mounts or pets, but can hit their riders**, including passengers of multi-seat vehicles. GU-21.6-017. Primary / high.

**F-AG-4. Ship-gun damage to ground characters, final form:**
- energy damage, mitigated by armour including buff, special, ability and expertise bonuses (GU22, replacing 21.6's no-mitigation rule GU-21.6-016);
- the gun's Vs. Armor applies and is **+35 % against ground characters** (22.1);
- Vs. Shields has no effect;
- the PvP damage reduction applies;
- verbose combat spam shows mitigation.
- Rank: **primary / medium**. The +35 % is an adjustment to the Vs. Armor rating, not proof of a flat 35 % increase to final damage. No damage formula survives.
- Citations: CU; SWGL Game Update 22; [qa-testing#791](https://github.com/SWG-Source/qa-testing/issues/791); TRK dsrc#263, #266.

**F-AG-5. No ship-speed gate on hits against characters (final).** GU22 required the ship to be moving faster than about run speed for hits on ground characters to count (GU-22.0-010); **22.1 removed that requirement five days later** (GU-22.1-003).
- Rank: **primary / high**. The GU22 gate must not be kept as a final-era rule against player targets. Whether 22.1's removal also covered the 21.5 rat-practice speed rule is unresolved (see [Weapons and air-to-ground combat](Atmospheric-Flight-Weapons-and-Air-to-Ground-Combat) and [Open questions](Atmospheric-Flight-Open-Questions), C12).

## Targeting

- **Ground targeting of ships (10 Nov):** Target Closest, Next and Previous Enemy Ship commands and keymaps (GU-21.6-024). See [HUD and UI](Atmospheric-Flight-HUD-and-UI), F-UI-2.
- **Turrets in the targeting cycle (13 Oct):** TAB, T and SHIFT+T include attackable turrets. See F-UI-3.
- **Video:** ship-to-ship targeting, missile lock and missile warnings all work in atmosphere (V-UI-8, V-CMB-4: "Your target is out of range of your missiles.", "Incoming Missile").

## Restuss

Inside the Restuss PvP airspace on Rori, factional PvP ships were exempt from the height floor from 10 Nov, Special Forces could land from within 150 m, and `/spacepvpimperial` / `/spacepvprebel` were blocked. Details on [Planets and airspace](Atmospheric-Flight-Planets-and-Airspace).

## Other combat footage

| ID | finding | rank |
|---|---|---|
| V-CMB-1 | Ship guns fire in atmosphere from the first Test Center build, with visible bolts and impact effects on buildings and terrain. | V-A (7) |
| V-CMB-4 | Missile messages and warnings work in atmosphere. | V-B |
| V-CMB-5 | Droid and capacitor programs run in atmosphere. | V-A (3) |
| V-CMB-6 | "Your booster is disabled." in combat. | V-B |
| V-CMB-8 | PvP pace on 17 Sep: seven of the recorder's ship destructions in about 11 minutes. | V-B |
| V-CMB-10 | Ship-to-ship air combat over a city at a roleplay event. | V-B |
| V-CMB-11 | Shield-hit ripples on the target in atmospheric PvP. | V-B |

No video shows air-to-ground PvP after 10 Nov.
