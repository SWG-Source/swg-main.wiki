← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: contradictions and open questions

The "after video" column gives the status once the 27 videos were reviewed (see [Video evidence](Atmospheric-Flight-Video-Evidence) section 5). Contradiction numbers follow the research's own list; C4, C14, C15 and C16 concerned a private reimplementation and are not reproduced here.

## Contradictions

| # | topic | position A | position B | resolution | after video |
|---|---|---|---|---|---|
| C1 | **Live date of Hotfix 22.2** | 29 Nov 2011 (SOE news-archive/announcement index; index date, no body) | about 12–15 Dec: the first client with `FireMissileAtGround` is 0.0.203.128, exe dated 2011-12-12 (static analysis, grade B) | **Unresolved.** 22.2 and 22.3 are undated between 2011-11-22 and 2011-12-14. Announcements topic 1242466 has no Wayback capture. | Open; no bombing footage. |
| C2 | **Release month** | 15 Sep 2011 (SOE Current Update page, primary; press 15 and 19 Sep; Yeebo 23 Sep; Lianorm 25 Sep) | December (2011 SOE postmortem video); "~Oct 2011, client 0.0.202.534" (an earlier claim); "March 2011" (SWG Legends GU21 page) | **15 Sep stands.** October was contradicted by web verification; March is the producer note; December is a retrospective error. | **Resolved for 15 Sep**: live flight filmed on launch day on Starsider. One uploader calls it "Game Update 20" (an error, C-V3). |
| C3 | **What "6000 m" measures** | 21.0 note says "altitude" | 21.6 radar addition says "elevation above terrain" | The client gate is world Y > 6000 with no terrain subtraction (high, static). Server rule unverified. | **Narrowed**: the pilot's only altitude number is world Y. |
| C5 | **Launcher timing vs ground PvP** | Reddit 2022: launchers came after ground PvP | 21.6 introduces both on 10 Nov (primary) | Primary wins. | Open (no footage). |
| C6 | **Per-launcher cooldown in 21.6** | earlier claim: per-launcher cooldown in 21.6 | 21.6 shared cooldown; per-launcher from GU22 | Web verification: **narrowed**. GU-21.6-011 superseded by GU-22.0-008. | Open (no footage). |
| C7 | **Planets** | "all planets" (2023 Reddit) | ten planets (primary) | Primary wins. | **Supports primary**: 8 of the 10 seen, none outside. |
| C8 | **Building and object collision** | little or no object collision (community memory, video lead) | SOE documents terrain damage only; community builds disagree | Kept separate: the terrain rule is documented, an object rule is not. | **Partly resolved**: most objects were passed through on live, but contact was not uniform and one Test Center building trapped a ship. |
| C9 | **Space-transition threshold** | 1000 m, later 1500 m (2026 custom forks); 5000 m automatic entry and +200 m launch (a March 2026 custom design) | a 6000 m button, no forced transfer (primary) | Custom values are not SOE's rule. | **Supports primary**: no transfer up to about 2,500; launch offsets +6 to +62. |
| C10 | **Unlock requirement** | Master Pilot unlock (2026 custom implementation) | the tutorial starter ship flew in Sep 2011 | No unlock in the 2011 evidence. | **Supports primary**: level 23 and 34 pilots flew. |
| C11 | **`/kickFromShip`** | described as a "new command" in an implementation outline | "existing /kickFromShip" (GU-21.0-011) | The outline was wrong. | Open (not filmed). |
| C12 | **Rat speed gate after 22.1** | 22.1 removed "a speed threshold for hits on ground characters" | the 21.5 rat rule is a separate rule | **Unresolved.** The research keeps the rat rule. | Open (no rats filmed). |
| C13 | **Commando restriction** | an earlier reading: only Commandos may *load* space bombs | the notes restrict *firing* | Corrected: firing only. | Open. |
| C17 | **Literal reading of the 38-name whitelist** | if every unlisted command is refused in flight, chat, `getAttributes`, `target` and container commands would all be refused | — | Decision needed for any reimplementation. | **Refined**: `/find` was refused but `/wp` worked and chat worked, so the 2011 filter did not refuse every unlisted command. |
| C18 | **Hotfix 21.7** | SWG Legends Updates page lists a 21.7 section | index date 12 Nov, no body found | Web verification could not confirm it. | Open. |
| C19 | **Death Star stages over Endor (finale)** | three flag-gated stage shaders are present in Endor terrain data | no source names or times stages; PC Gamer: "in-construction" Death Star destroyed near shutdown | Web verification: **narrowed**. Finale, not flight. | Open; no Death Star in Test Center Endor night footage. |
| C20 | **Community technical theories** | terrain-cast error; object type change breaking controls; portal volumes assumed to work for ships; local containment coordinates | each corrected or untested later | Keep as investigation history, not requirements. | — |

New contradictions raised by the videos:
- **C-V1, landing wording.** Test Center said "You will eject in N seconds"; live said "You will land in N seconds". A reimplementation built from Test Center footage would show the wrong string.
- **C-V2, launch placement.** Launch offsets differ by ship and site (+6 to +62), and no published rule explains it. The 21.2 "appear slightly higher" note cannot be checked yet.
- **C-V3, "Game Update 20".** One uploader labels the feature GU20; outweighed by the primary dating.
- **C-V4, ship-on-ship contact.** Live atmospheric footage shows ships overlapping with no reaction, while a space narrator says ships take damage from other ships in space. Atmosphere and space seem to have handled ship-to-ship contact differently.

## Open questions

| # | question | after video |
|---|---|---|
| Q1 | The client's Enter Space request and selection gate are recovered statically. The full callback/visibility routing, exact serializer, server receiver and runtime behaviour are unverified. | Open (no Enter Space footage). |
| Q2 | The bodies of 22.2 and 22.3 are not archived. | Open. |
| Q3 | Final GCW weights are unknown. | Open; data points added (Corellia Airspace R:49 % I:51 % → R:50 % I:50 %; kill rewards 420 and 440 GCW points). |
| Q4 | Which objects are the invasion turrets? | Open. |
| Q5 | Do landing and ejection have height limits outside Restuss? | **Partly answered**: low-hover landings put the avatar directly below the ship; the upper limit is unknown. |
| Q6 | What is the role of the snow speeder ship? | Open. |
| Q7 | What was the December 2011 Restuss PvP footprint? | Open (only pre-rule footage). |
| Q8 | How did the client load the whitelist? | **Answered statically** for the load step: a hard-coded path from `ClientCommandTable::load`. |

## Missing details and the best next evidence

| missing detail | best next evidence | after video |
|---|---|---|
| Exact landing/ejection location and height limits outside Restuss | Dated live videos showing the HUD, coordinates and occupant positions; original script or protocol traces | **Largely answered** for location (directly below, 5 s countdown, "land" wording on live); maximum height open |
| Invitation distance, combat restrictions, mixed crews and owner logout | Contemporary help/error strings, official forum reports, multi-character footage | Open |
| Collision formula and solid-object behaviour | Final executable analysis plus measured trials; separate terrain, buildings and portal openings | **Partly answered**: shields-only damage, three data points; objects mostly pass-through |
| Server transition eligibility, full HUD visibility and reverse space-to-atmosphere travel | Client gate now known as world Y > 6000; server and runtime evidence still needed | Open |
| Restuss size-height formula and final footprint | Late region data and the final handler | Open |
| Numeric turret probabilities and final GCW weights | Actual final tables/handlers and the 13 October GCW explanation | Open |
| Rat-speed rule after 22 November | Late patch text, live footage or the final damage/collection handler | Open |
| GU22.2 original wording and GU22.3 changes | The SOE announcement RSS collection; preserved topics 1242466 and 1243036, official news mirrors or alternate captures | Open |
| Exact code behind the March 2026 community visibility and POB fixes | Pin the fork revisions, compare each claimed change, reproduce the failures | 2011 reference behaviour now available (ground observers saw ships; pilots walked inside flying POBs) |
| Remaining visual evidence | Review dated live footage | 27 videos reviewed; the [`4SLmErlaZxY`](https://youtu.be/4SLmErlaZxY?t=120) lead is still not reviewed |

## Remaining client and server unknowns

- **Static client:** what a literal appended before the Unicode insert is for; which hash goes in a second container; what sets the chat-parser mode flag; how a ground-scene client gets the space command definitions; the Enter Space visibility-update and click-dispatch path; the keymap rows and default key for `fireMissileAtGround`.
- **Fire-at-ground:** keymap rows and default key; how the server picks the missile among several slots; cooldown feedback and refusal strings; whether the `CreateMissileMessage` target is the marker; no packet capture; build 203.128 was not opened directly; no server code survives.
- **Not recovered by web search:** the exact live date of 22.2 and the content and date of 22.3 ([qa-testing#793](https://github.com/SWG-Source/qa-testing/issues/793), "Communications Specialist, data disks", has no date); any first-hand description of Death Star stages; the Portable Space Terminal. swg.fandom.com was blocked during the search. qa-testing issues 742–744, 753–757, 760, 766, 773–774, 780–781 and 785–788 no longer resolve, so no qa-testing issue covers GU21.0 atmospheric flight itself.
- **Parameters no published source pins down:** launch height (now observed per ship: +6 to +62); collision damage scaling; the Restuss floor against ship size and the Restuss footprint; the exact "about run speed"; turret fire probability and fire-rate reduction; turret missile weighting and stat distribution; turret hit points; the ship-gun-to-character damage formula; the exact warm-up within 2–3 s; post-destruction invulnerability and respawn; landing and ejection placement when blocked; invite range and timeout; how many slow hits before the reminder; launcher prices; bomb falloff, marker lifetime and flight time; airspace point values; the exact rat template list; the collection counter; observer visibility radius; GCW points per kill (420 and 440 seen); turret weapon values.
