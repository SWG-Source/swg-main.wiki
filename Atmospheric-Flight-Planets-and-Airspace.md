← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: planets, zones and airspace

Each finding carries the research's rank (see [Ranking schemes](Atmospheric-Flight-Ranking-Schemes)). Citations use these short keys:

- **CU**: SOE *Current update* page, [Wayback 2011-11-24](https://web.archive.org/web/20111124000421/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current%20update) (primary, high). An [earlier capture](http://web.archive.org/web/20111109221459id_/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current+update&cid=EM3107&_mid=3107&_rid=3107.3001.39768) lists GU21 to 21.5.
- **SWGL**: SWG Legends wiki mirrors, e.g. [Game Update 21](https://swglegends.com/wiki/index.php?title=Game_Update_21) and the Hotfix 21.2 to 21.6 and Game Update 22 pages (secondary; corroboration).
- **TRK**: SWG-Source tracker transcriptions of the SOE notes: [dsrc#253](https://github.com/SWG-Source/dsrc/issues/253) to [#266](https://github.com/SWG-Source/dsrc/issues/266), [src#15](https://github.com/SWG-Source/src/issues/15), [src#16](https://github.com/SWG-Source/src/issues/16), [qa-testing#791](https://github.com/SWG-Source/qa-testing/issues/791), [#792](https://github.com/SWG-Source/qa-testing/issues/792), [client-tools#9](https://github.com/SWG-Source/client-tools/issues/9) (later transcription, medium).

## Planets

**F-ZONE-1. Flight was allowed on exactly ten planets:** Corellia, Dantooine, Dathomir, Endor, Lok, Naboo, Rori, Talus, Tatooine and Yavin 4. Not Kashyyyk, Mustafar, dungeons, instances or space.
- Rank: **primary / high** (GU-21.0-006). Corroborated by web verification ("Ten original planets").
- Citations: CU; SWGL GU21; the August 2011 Test Center thread; TRK dsrc#253.
- "All planets" in later memories is too broad. A [2023 Reddit thread](https://www.reddit.com/r/swg/comments/15fsclv/qol_changes_youve_enjoyed_from_different_servers/) confuses it with Hoth and "all planets" (retrospective, weaker).
- Video: flight is seen on 8 of the 10 planets and on none outside the list.

## GCW airspace

**F-ZONE-2. Ten airspace GCW categories, one per planet, each weighted like one ground contested region at launch.** GCW contributions made in flight, including presence, go to `<planet>_airspace`. The client's `gcw_regions.stf` has the ten keys.
- Rank: **primary / high** for existence (GU-21.0-017). The weight is launch-era only: Hotfix 21.3 retuned every GCW weight, and the values were published only in a feature post that was not found. Final weights are unknown.
- Citations: CU; TRK dsrc#254.
- Video: a GCW channel line "GCW score updated for Corellia Airspace - R:49% I:51% -> R:50% I:50%" (`ihYsL1TJxkE` 01:56, Test Center, 28 Aug) confirms the category exists.

**F-ZONE-3. While flying, the planet-map title shows only that planet's airspace score.**
- Rank: **primary / medium** (GU-21.0-018; client UI).
- Citations: CU; TRK dsrc#255.
- Video: the planet map and its "Show GCW Contested Zones" layer open in flight; the title text is unreadable.

**F-ZONE-4. Space-zone mapping for kills and Enter Space.** Atmospheric factional ship kills also score to the matching space zone's PvP category: Tatooine to Tatoo, Rori to Naboo, Talus to Corellia, the rest same-name (GU-21.0-019; primary / medium). The client's Enter Space popup uses `space_` + scene name with Rori remapped to Naboo and Talus to Corellia (static client analysis, high).
- Citations: CU; TRK dsrc#255, dsrc#264.

## Cities and other ground areas

The videos (see [Video evidence](Atmospheric-Flight-Video-Evidence), section 4.1) add:

- **V-ZONE-1 (V-A, 10 uploaders).** City region messages fire in flight, and no city is a no-fly zone. Crossing a boundary prints the same "You have entered X (type, specialisation, alignment)." / "You have left X." lines as on foot. Ships flew low over NPC and player cities and landed in several.
- **V-ZONE-2 (V-A, 5).** Player-city welcome messages fire for a flying pilot.
- **V-ZONE-4 (V-B).** "Corellia Airspace" appears by name in the GCW channel; region names use the form "<Planet> Airspace".
- **V-ZONE-5 (V-B, 2).** Ships flew into PvP-heavy ground areas with no gate: over the Restuss ruins (Test Center, before the 29 Sep floor) and around the Great Massassi Temple on Yavin 4 (live, 17 Sep).

## Restuss PvP airspace (Rori)

**F-ZONE-5 / F-RES-1. 29 Sep: a minimum flight altitude inside the Restuss PvP zone, proportional to ship size.** Flying below it moved the ship up and applied terrain-collision damage: an active correction with damage, not a warning or an invisible wall.
- Rank: **primary / medium** (GU-21.2-003). Web verification quotes it as "a minimum flight altitude inside the Restuss PvP zone, proportionate to the size of the ship."

**F-RES-2. 10 Nov revisions:**
- factional and factional-helper **PvP** ships are exempt from the floor (GU-21.6-023);
- a Special Forces player aboard a same-faction factional or helper PvP ship may land inside the Restuss PvP region from within **150 m** of the terrain (GU-21.6-022);
- `/spacepvpimperial` and `/spacepvprebel` cannot be used in Restuss airspace (GU-21.6-021).
- Rank: **primary / medium to high**. GU-21.6-023 supersedes the blanket floor of GU-21.2-003. Web verification: **corroborated by official notes**.
- Citations: CU; [dsrc#265](https://github.com/SWG-Source/dsrc/issues/265), [#257](https://github.com/SWG-Source/dsrc/issues/257), [#264](https://github.com/SWG-Source/dsrc/issues/264); SWGL Hotfix 21.2 and 21.6.
- **Unknown:** the region's geometry in December 2011, the size-to-height formula, how mixed crews were treated, and what happened exactly at the boundary. The 2010 server data's `region_rori.tab:55` circle (centre 5318, 5680, radius 700) is the only candidate footprint, and it predates these rules.
- No general landing-height limit is documented outside Restuss; a universal 150 m landing cap would overgeneralise the Restuss exception (see [Launching and landing](Atmospheric-Flight-Launching-and-Landing)).
- Player memory: a 2022 Reddit thread recalls "X-wings attacking Restuss" ([link](https://www.reddit.com/r/SWGLegends/comments/vw17la/comment/ifqkgtr/); retrospective).
- Video: only pre-rule Test Center footage of a large gunship low over the Restuss ruins (`y_Lrz6HIsqE` 05:52–06:23). Nothing shows the floor or the 10 Nov exemptions.
