← [Game Update 20 (2011) and its hotfixes](Game-Update-20)

# GU20 appendix: sources, method and grading

## How the line catalogue was built

The GU20 lines come from a catalogue of SOE patch notes for GU16 to GU23. One record per note line, each with:

- an id (`GU-<update>-<nnn>`), the update and its release date;
- an own-words paraphrase of at most 35 words that shares no run of seven or more words with SOE's text (no SOE text is reproduced);
- a SHA-256 hash, line number and word count of the exact SOE line, so anyone with the Wayback capture can find and check it;
- the Wayback URL and timestamp of the capture it was read from, and the first capture that holds it.

GU20 has 110 catalogued lines: 104 requirements and 6 release notices (downtime boilerplate kept as date evidence: GU-20.0-001/002, GU-20.1-001/002, GU-20.2-001/002). All 110 hashes were recomputed against the text extracted from the captures, and all match. Every record is `primary` evidence (an SOE page read from a Wayback capture). None has Test Center corroboration; the catalogue only matched Test Center threads for GU16.

**Witches of Dathomir:** no GU20 line is WoD content. None mentions Dathomir or a witch clan, and the GCW2 battle zones exclude Dathomir space.

**Atmospheric flight** starts at GU21 and is outside these pages.

## Release dates

| update | date | basis | first Current update capture holding the section |
|---|---|---|---|
| 20.0 | 2011-08-18 | SOE news 69206 and 69207 (August 2011 month index); forum Announcements topic 1230987 | 2011-08-29 |
| 20.1 | 2011-08-30 | SOE news 69211 (August 2011 month index) | 2011-09-03 |
| 20.2 | 2011-09-08 | SOE news 69216 (September 2011 month index) | 2011-09-23 |

The captures are later than the release dates, so they confirm the order, not the dates. Downtime notices: news 69204 (Aug 18), 69210 (Aug 30), 69215 (Sep 8). No Hotfix 20.3 exists; the next release is GU21 on 2011-09-15 (news 69219).

## The "grade" column on the topic pages

The grade column combines two assessments.

**1. Catalogue classification** (e.g. "mechanic; T"): the line type (`mechanic`, `balance`, `bugfix`, `content`, `reward item`, `UI text`, `announcement` for flavour or marketing lines with no behaviour) and whether it can be tested in game (T).

**2. Assessment against the 2010 server source** (e.g. "2010: ABSENT, high, i4, c2, R"). Each of the 100 actionable lines was compared, by an automated classifier, against the 2010 server source that SWG-Source descends from. The four announcement lines were not assessed. Totals: PRESENT 2, PARTIAL 2, ABSENT 90, UNKNOWN 6.

| part | meaning |
|---|---|
| status | PRESENT: the 2010 source already shows the end state. PARTIAL: some of it. ABSENT: not there (new content, or an existing system still in its pre-change state). UNKNOWN: client-only behaviour, or not decidable from server source. A bug fix counts as PRESENT only when the fixed behaviour is visible. |
| confidence | high / medium / low |
| i1 to i5 | gameplay impact, a judgement: 5 = core system or major feature many players use, 1 = cosmetic or text |
| c0 to c3 | client evidence: +1 each for client assets, client string keys, client datatable rows, and rows that carry the post-change state (capped at 3) |
| R | the Dec 2011 client datatable rows are concrete enough to rebuild the change from |

Ten GU20 lines are in the classifier's top 50 of ABSENT items across GU18 to GU23 (ranked by impact, then client evidence): GU-20.0-006, 020, 009, 010, 035, 064, GU-20.1-003, GU-20.0-040, 007 and 011.

## "Later changes" links

Some lines are linked to later notes that replace, extend, modify or re-fix them. Each link has a relation, scope and confidence. They were made by model-assisted comparison of the paraphrases and have not been reviewed by a person.

| earlier | later | relation | note |
|---|---|---|---|
| GU-20.0-017 | GU-20.1-013 | modifies value (medium) | POB crews up to 5 no longer get reduced payout |
| GU-20.0-024, 025 | GU-20.1-008 | refix (medium) | base destruction GCW reward calculation corrected |
| GU-20.0-040 | GU-21.3-017 | modifies value (medium) | GCW2 component drop chance raised (GU21) |
| GU-20.0-062 | GU-20.1-009 | removes (high) | Drag Corpse removed from the Medic tree |
| GU-20.0-062 | GU-20.1-010 | replaces (high) | Drag Corpse granted by the profession wheel at level 10 |
| GU-20.1-019 | GU-20.2-004 | extends scope (medium) | no-trade removal extended to TCG vehicles in the datapad |

## "Dec 2011 client" values

Where a topic page gives a "Dec 2011 client" value, it is the value in the final live client's datatables (`skills`, `expertise`, `command_table`, `combat_data`, `buff`). Those tables are the best evidence for what live ran after GU20, because the patch notes rarely give numbers. Server-only tables such as `movement.tab` have no client copy, so lines like Narrow Escape speed and Flurry snare strength have no known target value.

## SWG-Source master status

| status | meaning |
|---|---|
| PRESENT | master shows the live end state |
| PARTIAL | some of it is on master |
| ABSENT | not on master |
| UNKNOWN | could not be decided from dsrc (engine or client asset), or not checked |
| N/A | announcement-only lines |

Each status was checked by reading the concrete row, value, template or script named, at [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc) `master` `3ed6a44e8` (2026-12-13). The engine repository [SWG-Source/src](https://github.com/SWG-Source/src) was not checked.

## Sources

### SOE pages via the Wayback Machine (primary)

- [Current update page, 2011-11-24](https://web.archive.org/web/20111124000421/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current%20update): source of all 110 GU20 lines.
- [Current update page, 2011-08-29](https://web.archive.org/web/20110829055611/http://starwarsgalaxies.station.sony.com:80/en_US/players/content.vm?page=Current+update): first capture with 20.0. The same page captured 20110903050959 is the first with 20.1, and 20110923234815 the first with 20.2. Variant captures: 20110828165735 and 20111109221459.
- [News archive, August 2011](https://web.archive.org/web/20111124000630/http://starwarsgalaxies.station.sony.com/players/news_archive.vm?month=082011) and [September 2011](https://web.archive.org/web/20111124000630/http://starwarsgalaxies.station.sony.com/players/news_archive.vm?month=092011): dated titles.
- [SOE forum Announcements board, 2011-08-28](https://web.archive.org/web/20110828124641/http://forums.station.sony.com/swg/forums/show.m?forum_id=19): topic 1230987 (Hotfix 20).

### SOE original URLs (listed in the Wayback index, not fetched)

- News items 69204, 69206, 69207 ("Game Update 20: Galactic Civil War 2 - Space"), 69208 ("Galactic Civil War 2 - Space: The Ships"), 69209 ("The Battle Comes To An Explosive End"), 69210, 69211, 69215, 69216, at `http://starwarsgalaxies.station.sony.com/players/news_archive.vm?id=<id>&month=<MMYYYY>`.
- Forum topic `http://forums.station.sony.com/swg/posts/list.m?topic_id=1230987`.

### Secondary

- SWG Legends wiki mirrors: [Game Update 20](https://swglegends.com/wiki/index.php?title=Game_Update_20), [Hotfix 20.1](https://swglegends.com/wiki/index.php?title=Hotfix_20.1), [Hotfix 20.2](https://swglegends.com/wiki/index.php?title=Hotfix_20.2). Recorded only, not reviewed.
- [Engadget, 2011-08-18: GU20 brings the GCW to space](https://www.engadget.com/2011-08-18-star-wars-galaxies-gu20-brings-the-gcw-to-space.html). Not re-read for these pages.

### SWG-Source on GitHub

- [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc): file and commit evidence on the topic pages.
- [SWG-Source/swg-main wiki: Missing Game Updates](https://github.com/SWG-Source/swg-main/wiki/Missing-Game-Updates): summary index.
- Tracker issues: [Appendix: Tracker Issues](Game-Update-20-Appendix-Tracker-Issues).

## What was not checked

- SWG-Source `src` (engine C++): GU-20.0-026 (load-in red dots) and related engine behaviour.
- Client appearance assets: collision (GU-20.0-032 to 034) and YE-4 speed (039).
- The individual SOE news items were not opened; dates rest on the month indexes and forum board.
- The POB integer-division bug and the other master findings were found by reading source; nothing was run on a server.
