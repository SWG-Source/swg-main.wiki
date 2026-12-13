← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: entering space

Citation keys (CU, SWGL, TRK) are defined on [Planets and airspace](Atmospheric-Flight-Planets-and-Airspace). Ranks are explained on [Ranking schemes](Atmospheric-Flight-Ranking-Schemes). Client claims come from static analysis of the shutdown client `0.0.203.189`; their confidence strings (ES-C01 to ES-C07) are listed on the ranking page.

## In short

Above 6000 m the pilot's HUD showed an **ENTER SPACE** button. Clicking it opened a list of hyperspace points in the matching space zone; picking one sent the ship to space. There was no automatic transfer, no hard ceiling and no seamless climb into orbit. The client gate is **world Y > 6000**, not height above terrain.

## Findings

**F-SPACE-1. Above 6000 m the pilot's HUD shows ENTER SPACE; clicking opens a popup of hyperspace destinations in the matching space zone.**
- Rank: **primary / high** (GU-21.0-012), and the client side is confirmed by static analysis. Web verification: "Above 6000 m, an 'ENTER SPACE' button appears on the pilot's HUD."
- Not established by any source: an automatic forced transfer at 6000 m, a hard ceiling there, continuous flight into a seamless planet-to-orbit world, or a seamless descent from space.
- Citations: CU; SWGL GU21; TRK src#15.
- Video: no video reaches 6000. The highest clear reading is 504, with MED readings of about 1,800 and 2,500. No transfer, prompt, ceiling or warning appears in any climb (V-SPACE-1, V-A).

**F-SPACE-2. The 6000 m datum is world Y, not height above terrain.** The shutdown client's eligibility helper (`0x4ebd00`) requires a non-null ship, a non-space scene, the player's piloted ship, in-world state, the world cell, and **world Y strictly greater than 6000.0**. It rejects Y below 6000, exactly 6000, and an unordered (NaN) comparison.
- Rank: **ES-C04, high (static); helper identities source-correlated.** This covers client selection only; the full button-visibility path and any server rule are unverified.
- Why it mattered: the 21.0 note says "altitude", while the 21.6 radar addition says "elevation above terrain".
- Video: the pilot's HUD coordinate triplet's middle value behaves as world Y. It goes negative under water and reads non-zero standing on the ground. No height-above-ground readout appears before 10 Nov.

**F-SPACE-3. The client request is `AtmoFlightEnterSpace`, a `GenericValueTypeMessage<std::string>` carrying the selected hyperspace point name, sent reliably.** An explanatory reconstruction of the call (not recovered SOE source, and not a packet specification):

```cpp
GenericValueTypeMessage<std::string> message(
    "AtmoFlightEnterSpace", popup->GetSelectedName());
GameNetwork::send(message, true);
```

- Rank: ES-C01 "high, direct bytes and RTTI"; ES-C02 "high, source-correlated layout and calls"; ES-C03 "high, diagnostic and source-correlated control flow".
- The message carries no ship ID or target-scene field. The ordinary space map queues the `hyperspace` command instead. A candidate serialization (member count + CRC + length-prefixed string) is a lead only.

**F-SPACE-4. The snow speeder cannot use Enter Space.** Selection compares the ship template CRC with `0xfe06e8eb`; the only matching indexed asset is `object/ship/player/shared_player_snow_speeder_s01.iff`.
- Rank: ES-C06 "high source and asset-index correlation". The snow speeder's role is an open question (Q6). dsrc has no server template for it.

**F-SPACE-5. Popup entries are filtered by a required-command field.** ES-C05; the exact player command predicate and the effective table were not recovered. In dsrc, `hyperspace_locations.tab`'s `REQUIRED_COMMAND` column is empty for every gated-zone point, so the client's effective table was not compared.

**F-SPACE-6. SWG-Source client code hides the Enter Space button.** The sequence, traced through public commits:
1. client-assets `6d8e9c5f` (Nov 2018) lacks the button;
2. `829ba410` TRE packing;
3. client-assets `d00d8a5a` (22 Nov 2020) reimports the HUD with the button;
4. client-tools `7ee9724deeed3d692a4a9d292836e78f350b68e2` binds `buttonEnterSpace` and then calls `SetVisible(false)` in the constructor;
5. the change was discussed at the time (community report, SWG Source Discord).

Assets: the shutdown `hotfix_59_client_00.tre` `ui_hud_space.inc` is 159,802 B (binding at line 1258, button at line 2483); the SWG-Source `swgsource_3.0.tre` override is 159,408 B without it; the 2020 reimport is 157,754 B with a matching opening tag. None has `OnPress` event attributes. This is a default-hide change, not a recovered altitude rule or wire contract.

**F-SPACE-7. Droid overload programs survive flight and Enter Space (from 29 Sep).** GU-21.2-007 fixed programs being cleared in flight; -008 kept them when launching into space; the same patch fixed retention across hyperspace between zones.
- Rank: **primary / high**. Citations: CU; TRK dsrc#257.
- Video: droid programs run in atmospheric flight, e.g. "Engine power safeties over-ridden: engine power settings now at stage-three overload" on 18 Sep.

**F-SPACE-8. Longer invulnerability over the load screen after ship destruction (22 Sep).**
- Rank: **primary / low** (GU-21.1-007). Duration and exact start and end conditions are unknown.
- Citations: CU; TRK dsrc#256.
- Video: seven ship destructions in atmospheric PvP in one video, but the respawn and load screen are edited out.

## Space-zone mapping

The popup uses `space_` + the ground scene name, with **Rori → Naboo** and **Talus → Corellia** (ES-C05). Kills score the same way (see [Planets and airspace](Atmospheric-Flight-Planets-and-Airspace), F-ZONE-4).

## Comparison footage (space only)

Two same-era space videos show what going to space from a terminal looked like, for contrast:
- **V-SPACE-2.** A terminal trip to space used a loading screen, unlike atmospheric launch. Space-side strings include "(You must complete the mission before leaving this sector.)".
- **V-SPACE-3.** Space has a sublight boundary message ("You are nearing the effective limitations of your sublight engine…"). The atmospheric videos show no edge-of-map warning.
