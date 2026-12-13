← [Game Updates 22 and 23](Game-Updates-22-23)

# Appendix: sources and ranking

## Evidence classes

- **Primary:** an SOE-published page or SOE staff forum post read from a Wayback capture. All 16 catalogue rows, the 1 December post and the GU23 notes are primary.
- **Secondary:** a community mirror, tracker transcription or search summary. The 22.2 and 22.3 texts are secondary: they survive only as 2021 transcriptions in SWG-Source qa-testing. According to a community report (SWG Source Discord), the 22.2 transcription was taken from an archived collection of SOE Announcement-forum RSS items; that collection has not been recovered, so this provenance rests on the community report alone.
- **Client data:** static analysis of the December 2011 client (message names, object templates, string keys). Grades run from A (read directly from the client) to D (weak inference); the 22.2 client contract is grade A, and the 22.2 live-date inference is grade B.

## The patch-note catalogue

The GU16-23 patch-note catalogue is the source of the 16 requirement rows. Each record is an own-words paraphrase (at most 35 words, sharing no run of seven or more words with SOE's text) of one line of SOE's notes, with the SHA-256, line number and word count of the exact line, the Wayback URL and capture timestamp, a subsystem and type, a testable flag, and `superseded_by` links (model-assisted, unreviewed). Downtime notices (GU-22.0-001/002, GU-22.1-001/002, GU-23.0-001/002) are kept separately as date evidence. Release dates come from dated titles on the SOE news archive and forum Announcements board. The catalogue's status is "research candidate, unreviewed; no game was built or run". For 22.2 and 22.3 it records "title and date only" and "not available from any primary capture".

## Baseline classification (the "rank" column)

Each row was classified against the original server code as first committed to SWG-Source in 2013:

| status | meaning |
|---|---|
| PRESENT | The 2013 code already shows the end state the note describes. |
| PARTIAL | Some aspects of that end state are in the 2013 code; others are not. |
| ABSENT | The 2013 code does not show the end state (new content, or an existing system still in its pre-change state). |
| UNKNOWN | Client-only behaviour, or the item cannot be decided from server source. |

Bug-fix notes count as PRESENT only when the fixed behaviour is visible. Each row also carries a confidence (high, medium, low), a gameplay impact from 1 to 5 (classifier judgement), and a client evidence score from 0 to 3 (+1 each for client assets, client string keys, client datatable rows and rows carrying the post-change state, capped at 3). The classification is unreviewed. A later correction notes that `FireMissileAtGround` belongs to 22.2 (qa-testing #792), not GU23.

## SWG-Source master status

PRESENT, PARTIAL, ABSENT or UNKNOWN, judged by searching SWG-Source for the concrete strings, templates, scripts, datatable rows or values: dsrc master `3ed6a44e8` (13 December 2026, including dsrc PR #432, merge `c3372abd4`), src `4659a0ac8` (merge of src PR #58) and the public `configs` repo. No server or client was run.

## Source URLs

### SOE pages via the Wayback Machine (primary)

| URL | what |
|---|---|
| <https://web.archive.org/web/20111124000421/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current%20update> | *Current update* page: the 22.0 and 22.1 sections |
| <http://web.archive.org/web/20111124181404id_/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1241807> | GU22 forum post |
| <https://web.archive.org/web/20120109042622/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1243376> | GU23 forum post |
| <http://web.archive.org/web/20111204213549id_/http://forums.station.sony.com:80/swg/posts/list.m?topic_id=1242684> | "More Information About December 15th" |
| <http://web.archive.org/web/20120112030411id_/http://forums.station.sony.com:80/swg/forums/show.m?forum_id=19> | Announcements board listing (dates and titles for 22.0 to 23.0) |
| <http://web.archive.org/web/20110828124641id_/http://forums.station.sony.com:80/swg/forums/show.m?forum_id=19> | earlier board listing |
| <http://web.archive.org/web/20111124000227id_/http://starwarsgalaxies.station.sony.com/en_US/players/news_archive.vm?month=current> | news archive, current month |
| <https://web.archive.org/cdx/search/cdx?url=forums.station.sony.com/swg/posts/list.m?topic_id=1242466> | CDX query for the 22.2 topic: no captures |

CDX queries of the form `http://web.archive.org/cdx/search/cdx?url=forums.station.sony.com/swg/posts/list.m&matchType=prefix&filter=original:.*topic_id=<N>.*&fl=timestamp,original,statuscode,length&from=2010&to=2013` were run for topics 1241807, 1242128, 1242466, 1242684, 1243036 and 1243376. Topics 1242128 (22.1), 1242466 (22.2) and 1243036 (22.3) have no captures.

### SWG-Source on GitHub

- Issues: see [Appendix: tracker issues](Game-Updates-22-23-Appendix-Tracker-Issues).
- <https://github.com/SWG-Source/dsrc/pull/432> (atmospheric flight slice 1, merged 13 December 2026)
- <https://github.com/SWG-Source/src/pull/58> (engine side, merged 13 December 2026)
- <https://github.com/SWG-Source/swg-main/wiki/Missing-Game-Updates> (community list)

### Wikis and mirrors (secondary)

- <https://swglegends.com/wiki/index.php?title=Game_Update_22> (also `&oldid=39220`)
- <https://swglegends.com/wiki/index.php?title=Updates> (also `&oldid=39533`)
- <https://swg.fandom.com/wiki/Game_Update_22>, <https://swg.fandom.com/wiki/Updates>, <https://swg.fandom.com/wiki/Category:Updates> (blocked when tried, HTTP 402)
- <https://starwars.fandom.com/wiki/Life_Day/Legends>

## Not accessible or not recovered

- The original SOE text of Hotfix 22.2 (topic 1242466) and Hotfix 22.3 (topic 1243036): never archived. The RSS collection the 22.2 transcription is said to come from has not been recovered.
- SOE forum topic 1242128 (22.1): never archived; the 22.1 text comes from the *Current update* page.
- SWG-Source `src` master was checked through the PR #58 diff and direct reads of `Client.cpp` at `4659a0ac8`, not searched in full. GitHub code search found no hits for `ShipGroundTargetHit`, `FireMissileAtGround` or `LoadGroundMissileLauncher`, but its index may lag.
- The atmospheric PvP defaults in SWG-Source's `configs` repo were not checked.
- What the GU22 garage and targeting fixes actually fixed.
