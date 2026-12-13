← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: weapons and air-to-ground combat

This page covers everything that let ships and the ground shoot at each other apart from player-versus-player rules (on [PvP and targeting](Atmospheric-Flight-PvP-and-Targeting)): invasion turrets, rat target practice, the shoulder-fired missile launcher and pilot ground bombing. Citation keys (CU, SWGL, TRK) are defined on [Planets and airspace](Atmospheric-Flight-Planets-and-Airspace). Ranks are explained on [Ranking schemes](Atmospheric-Flight-Ranking-Schemes).

**No video in the collection shows turrets, rats, launchers or bombing** (see [Video evidence](Atmospheric-Flight-Video-Evidence)). Everything here rests on SOE text, tracker transcriptions and static client analysis.

## Invasion turrets (13 and 20 Oct)

**F-TUR-1. Opposing factional or helper ships (PvE or PvP) within 500 m can damage attackable invasion turrets with ship guns, not missiles.** The gun's Vs. Armor counts; Vs. Shields does not. GU-21.3-004, -006. Primary / medium.
- Unknown: which turret templates were eligible, where the 500 m is measured from, and the damage equation. "Invasion turret" is not evidence that every player-base turret, installation or ground structure was eligible (Q4).
- Citations: CU; SWGL Hotfix 21.3; TRK dsrc#258.

**F-TUR-2. Turrets fire chaff-able missiles back at opposing ships within 500 m.** GU-21.3-005. Primary / high.

**F-TUR-3. Missile choice.** At first turrets used 12 of the 14 player missile types, never Space Bomb 1 or 2, with random stats within each type's limits, preferring more damaging types (GU-21.3-007, -008). **From 20 Oct both space bombs were added, against gunships only** (GU-21.4-013, superseding -007).
- The client's `missiles.iff` has 14 `player_*` types (3 concussion, 2 imagerec, 4 proton, 3 seismic, 2 spacebomb) and a new column `draft_schematic_shared_template`.
- Rank: primary / medium. Citations: CU; SWGL Hotfix 21.4; TRK dsrc#258, #259, #260.

**F-TUR-4. Target preference.** Turrets preferred large, slow, near ships and might skip small, fast, distant ones; they always fired below a speed threshold or inside a range threshold (GU-21.3-009). From 20 Oct they fired less often at non-gunships moving faster than about run speed (GU-21.4-014).
- Rank: primary / **low**. Exact probabilities and thresholds are absent; no numeric test can be derived from the notes.

**F-TUR-5. Neutrals can become PvE helpers with `/spacerebelhelper` and `/spaceimperialhelper` (13 Oct).** GU-21.3-012. Primary / high. The helper commands exist for space in the 2010 server source; the atmospheric and turret context does not.

## Rats and womp rats (27 Oct)

**F-RAT-1. Rats and womp rats became gunnery targets for ship guns.**
- Not the storyteller or pet versions.
- Ship kills drop no loot or resources.
- A hit counts only if the ship is moving faster than about run speed; shooting slowly eventually triggers a reminder.
- A **Ship Gun Mastery** collection (with a server-first) awards badges and titles. Client collection rows: `bdg_gunner_target_practice`, `_1` to `_5`.
- Rank: primary / medium (GU-21.5-011 to -014). Citations: CU; SWGL Hotfix 21.5; TRK dsrc#261.
- **Open:** 22.1 removed "a speed threshold for hits on ground characters". Whether that also removed the rat speed rule is unresolved; the research keeps the rat rule as separate (C12).

## Shoulder-fired missile launcher (10 and 17 Nov)

**F-LCH-1. A revived shoulder-fired launcher**, distinct from the TCG rocket-launcher buff item, sold by faction recruiters and the Aurilia token vendor, with no level or profession requirement. GU-21.6-006, -007, -012. Primary / medium.
- Client: object `object/tangible/item/shared_ground_air_rocket.iff`, static item `item_ground_air_launcher`, toolbar cooldown group `fireGroundToAirMissile`. Prices are unknown.

**F-LCH-2. Loading:** drag any player-crafted missile pack onto it. **Only Commandos may fire space-bomb packs.** GU-21.6-008, -013. Primary / high.
- The rule restricts *firing*, not loading: the published restriction establishes who may use space bombs, not a ban on loading those packs beforehand.
- Client: `LoadGroundMissileLauncher` client-to-server message (from 0.0.202.924), gated on template CRC `0xA3AEF838`.

**F-LCH-3. Firing, warm-up and cooldown.** Fire at a targeted enemy ship from the radial or toolbar; **2 to 3 s warm-up**; cooldown equals the pack's Refire Rate.
- 21.6: all launchers share one warm-up and cooldown (GU-21.6-011).
- GU22: each launcher has its own cooldown, **at most 2 cooling at once**, shared warm-up kept (GU-22.0-008, superseding -011).
- Web verification on an earlier claim of per-launcher cooldowns in 21.6: **narrowed** ("in 21.6 all launchers shared one cooldown. Per-launcher cooldowns came in GU 22 (Nov 17)").
- A Reddit claim that launchers came after ground PvP conflicts with the published simultaneous 10 Nov introduction ([link](https://www.reddit.com/r/SWGLegends/comments/vw17la/comment/ifqkgtr/)).

**F-LCH-4. Permanent Weapon Overload "Two-And-A-Half" (×1.85 damage) and combat spam on ship hits (GU22).** GU-22.0-009, -011. Primary / high. Client string keys `ground_to_air_missile_combat_spam*`.

**F-LCH-5. "everyone will receive a personal pack of high yield ordnance"** (21.6, [qa-testing#746](https://github.com/SWG-Source/qa-testing/issues/746)). Web verification: this likely relates to the launcher, but the notes don't say so. Unresolved lead.

## Pilot ground bombing (Hotfix 22.2)

**F-BOMB-1. Only the pilot can fire a space-bomb missile at the ground**, by the Ship keymap or `/ui action fireMissileAtGround`:
- The impact point is fixed at fire time: under a targeted non-ship object, otherwise under the firing ship.
- Refused if the impact point is in a battlefield, or is not 250 to 500 m from the ship.
- Object-targeted shots need line of sight and a 2 to 3 s warm-up; drops under the ship need neither.
- Cooldown equals the missile's Refire Rate.
- A marker object appears at the impact point; enemies within 32 m get "!!! INCOMING MISSILE !!!".
- The blast hits enemies within 32 m with damage falling off by distance, modified by overload, PvP reduction and Vs. Armor, and mitigated by Energy armour. It is a "dumb" (unguided) missile.

Rank: **secondary / medium**. The only text is a 2021 tracker transcription, [qa-testing#792](https://github.com/SWG-Source/qa-testing/issues/792) ("GU 22.2 - Atmo - Air > Ground Missiles"). Web verification: "Version and every rule corroborated (copy of SOE notes). Live date has no source." The qa-testing copies match the official page word for word wherever both exist (#791 = 22.1, #745 = GU22, #222/#223 = GU17.9), which supports trusting #792 to #796 too.

Provenance: in August 2021 the transcriber said the missing 22.1 and 22.2 notes came from an archived collection of the SOE SWG Announcement Forum RSS feed (community report, SWG Source Discord). The RSS item itself was not recovered.

Client evidence (static analysis of the shutdown client, grade A unless stated):
- a bare `GameNetworkMessage("FireMissileAtGround")` with no payload, sent reliably;
- the client gates only on not being in space and on sitting at the pilot station: "nothing else is checked: no target, ammo, launcher, range, battlefield, LOS or altitude", so every rule above is server-side;
- probable wire body `01 00 30 A4 6C A4` (grade B);
- no reply handler; the missile is shown through the existing `CreateMissileMessage` with a target location (A/B);
- the marker `shared_ground_missile_marker.iff` (in hotfix_59) is probably a server object (C); the warning is server text (B).

Unknowns: keymap rows and default key; how the server picks a missile when several slots are loaded; cooldown feedback and refusal strings; whether the `CreateMissileMessage` target is the marker; no packet capture exists; the 2010 server source that SWG-Source is built on has no code for any of this.
