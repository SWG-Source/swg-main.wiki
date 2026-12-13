← [Game Updates 22 and 23](Game-Updates-22-23)

# Game Updates 22 and 23: open questions and superseded rules

## Contradictions and open questions

1. **SWG-Source contradicts 22.1.** dsrc PR #432 (merged 13 December 2026) keeps the GU22 ship-speed gate for player targets (more than 7 m/s, `atmospheric_flight.java:287`) and cites "GU21.5/GU22" in a comment. SOE's primary 22.1 text removed that gate five days after GU22, so it should not apply to players in a final-day ruleset. Whether 22.1 also lifted the separate 21.5 rat gate is unresolved; the 22.1 change should not be assumed to alter the rat collection rule.
2. **Ship-gun damage formula.** SWG-Source's formula (x0.5, Vs. Armor as a straight multiplier, no armour) has no 2011 source. No published source gives the live formula either.
3. **Launcher identity.** The December 2011 client knows the launcher as `object/tangible/item/shared_ground_air_rocket.iff` (static item `item_ground_air_launcher`, cooldown group `fireGroundToAirMissile`, `LoadGroundMissileLauncher` gated on CRC `0xA3AEF838`). SWG-Source introduced a new `object/weapon/ranged/heavy/atmospheric_missile_launcher.iff` and a `/fireAtmosphericMissile` command. Whether the retail client can drive SWG-Source's path is not verified.
4. **22.2 live date.** The SOE index says 29 November; client evidence points to about 12 to 15 December. The original text is not archived.
5. **22.3 attribution** rests only on qa-testing #793, which carries no date. The original topic 1243036 was never captured.
6. **Saun Dann's stock.** The baseline classification describes Saun Dann as an NPC with no vendor stock. That is wrong in detail: he has `vendor_table=lifeday_stuff` (`creatures.tab:6230`). The ABSENT status still stands, because that stock is Life Day consumables, not GMF or Love Day items.
7. **The GU23 label.** One earlier study treated "GU23" as a tracker label only. The archived SOE forum post (topic 1243376) is titled "Game Update 23", so the label is confirmed.
8. **Life Day on 15 December 2011.** Life Day was live (GU-22.0-003), but SWG-Source's public configs ship `lifeday=false` (`configs/linux/localOptions.cfg:266`). Dearic invasions are gated off while Life Day runs (GU-19.1-003, GU-19.2-002), so the flag matters for a final-day setup.
9. **Saun Dann's 2011 quest.** The 2009 quest `lifeday_stap_1` is in SWG-Source. Whether 2011 added a different "special quest" is not established.
10. **Final-day event content** was otherwise never published. SOE deliberately withheld the details in the 1 December post.
11. **Unidentified fixes.** The GU22 vehicle garage repair and targeting fixes (GU-22.0-013, -014) are not described anywhere found.

## Superseded chains touching this period

Links between catalogue rows were proposed by model-assisted comparison and are unreviewed.

| earlier | later | relation (confidence) | final-day rule |
|---|---|---|---|
| GU-21.6-016 (armour does not reduce ship-gun damage) | GU-22.0-007 | reverts (high) | armour mitigates (energy damage) |
| GU-21.6-014 (Vs. Armor affects damage to ground players; Vs. Shields does not) | GU-22.1-004 | modifies value (high) | Vs. Armor +35 % against ground characters |
| GU-21.6-010 (2-3 s warm-up; cooldown = pack Refire Rate) | GU-22.0-008 | modifies value (medium) | per-launcher cooldown, at most two cooling, shared warm-up |
| GU-21.6-011 (warm-up and cooldown shared across launchers) | GU-22.0-008 | replaces (high) | as above |
| GU-21.6-006 (ship guns target ground players; launcher revived) | GU-22.0-010 | narrows scope (medium) | then reverted, see next row |
| GU-22.0-010 (speed gate on character hits) | GU-22.1-003 | reverts (high) | **no speed gate** on player hits |
| 21.5 rat speed rule (GU-21.5-014) | 22.1? | unresolved | unknown |
