← [Game Update 18 (2010) and its hotfixes](Game-Update-18)

# GU18 appendix: sources, method and grading

## How the line catalogue was built

The GU18 lines come from a catalogue of SOE patch notes for GU16 to GU23. One record per note line, each with:

- an id (`GU-<update>-<nnn>`), the update and its release date;
- an own-words paraphrase of at most 35 words that shares no run of seven or more words with SOE's text (no SOE text is reproduced);
- a SHA-256 hash, line number and word count of the exact SOE line, so anyone with the Wayback capture can find and check it;
- the Wayback URL and timestamp of the capture it was read from, and the first capture that holds it.

All 67 GU18 hashes were re-checked against the text extracted from the captures, and all 67 match. Every GU18 record is graded `primary` evidence (an SOE page read from a Wayback capture). None has Test Center corroboration; the catalogue only matched Test Center threads for GU16.

Release-date evidence is the SOE news archive month index (dated titles), or the SOE forum Announcements board. Hotfix 18.6 has no dated notice; see [Patch notes: Hotfixes 18.4 to 18.6](Game-Update-18-Patch-Notes-Hotfixes-18-4-to-18-6).

## The "grade" column on the topic pages

The grade column combines two assessments.

**1. Catalogue classification** (the first part, e.g. "mechanic; T"):

| field | values |
|---|---|
| kind | `change`, or `highlight` for lines that restate items found elsewhere in the notes |
| type | `mechanic`, `balance`, `bugfix`, `content`, `reward item`, `UI text`, `event content`, `announcement` (flavour, legal or marketing lines with no behaviour) |
| T / not testable | whether the line describes something that can be tested in game |

**2. Assessment against the 2010 server source** (the "2010:" part, e.g. "2010: ABSENT, high, i2, c1"). Each actionable line was compared, by an automated classifier with later corrections, against the 2010 server source that SWG-Source descends from. Lines that are WoD content, announcements or highlight duplicates were not assessed.

| part | meaning |
|---|---|
| status | PRESENT: the 2010 source already shows the end state. PARTIAL: some of it. ABSENT: not there (either new content, or an existing system still in its pre-change state). UNKNOWN: client-only behaviour, or not decidable from server source. A bug fix counts as PRESENT only when the fixed behaviour is visible. |
| confidence | high / medium / low |
| i1 to i5 | gameplay impact, a judgement: 5 = core system or major feature many players use, 1 = cosmetic or text |
| c0 to c3 | client evidence: +1 each for client assets, client string keys, client datatable rows, and rows that carry the post-change state (capped at 3) |

A later correction reclassified GU-18.3-004, GU-18.3-005 and GU-18.4-002 from ABSENT to client-only: the Dec 2011 client implements them against an unchanged server.

## "Later changes" links

Some lines are linked to later notes that replace, extend or modify them. Each link has a relation, scope and confidence (high / medium / low). They were made by model-assisted comparison of the paraphrases and have not been reviewed by a person. GU18 has six such links; they are listed on the topic pages.

## SWG-Source master status

| status | meaning |
|---|---|
| PRESENT | master shows the live end state |
| PARTIAL | some of it is on master |
| ABSENT | not on master. "ABSENT (master)" marks lines whose fix exists on another SWG-Source branch (`3.1`) but not on master |
| UNKNOWN | could not be decided from dsrc (client or engine side), or not checked; "not verified" says which |
| N/A | announcement-only lines, and client-only lines with no dsrc work |

Refs read: [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc) `master` at `3ed6a44e8` (2026-12-13), and `origin/3.1` at `2f93050dd` (2022-01-03) where it matters. Each status was checked by searching for the concrete string, row or template named in the evidence. The engine repository [SWG-Source/src](https://github.com/SWG-Source/src) and the client-tools source were not searched; client-tools commits are cited by title.

## Sources

### SOE pages via the Wayback Machine (primary)

- [Current update page, 2011-11-24](https://web.archive.org/web/20111124000421/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current%20update): source of all 67 GU18 catalogue lines.
- [Current update page, 2011-01-24](https://web.archive.org/web/20110124024528/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current%20update): earliest capture holding the GU18 sections. Other captures holding them: 20110208, 20110628, 20110808, 20110829055611, 20110903050959, 20110923234815, 20111015071621, 20111023235559, 20111102162509, 20111108232420. None of the eight 2010 captures holds them.
- [News archive, October 2010](https://web.archive.org/web/20111124000639/http://starwarsgalaxies.station.sony.com/en_US/players/news_archive.vm?month=102010): news 68965 (GU18), 68969 (HF18.1), and festival features 68956, 68959, 68967 ("The Galactic Moon Festival Game Update Highlights"), 68968.
- [News archive, November 2010](https://web.archive.org/web/20111124000638/http://starwarsgalaxies.station.sony.com/en_US/players/news_archive.vm?month=112010): news 68978 (GU18.2), 68987 (HF18.3), 68995 (HF18.4), 68999 (HF18.5), 68994 (festival end reminder), 69000 (free return week), 68991 (Producer Note).
- [Forum topic 1147634](https://web.archive.org/web/20101107211057/http://forums.station.sony.com/swg/posts/list.m?topic_id=1147634): WoD prologue Test Center notes, 2010-10-29.
- [Producer Note, November 2010](https://web.archive.org/web/20110924001658/http://starwarsgalaxies.station.sony.com/players/news_archive.vm?id=68991&month=112010).
- `http://starwarsgalaxies.station.sony.com/en_US/players/news_archive.vm?id=68959&month=102010`: the "read more" link inside the GU18.0 section (original URL; no capture of the item was checked).

### Community mirror (secondary)

- [SWG Legends wiki](https://swglegends.com/wiki/) patch-note pages. Its Hotfix 18.6 date of 2010-12-31 is noted but not used.

### SWG-Source on GitHub

- [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc): file and commit evidence on the topic pages.
- Tracker issues: see [Appendix: Tracker Issues](Game-Update-18-Appendix-Tracker-Issues).

## What was not checked

- SWG-Source `src` (C++) and client-tools source: GU-18.4-008, GU-18.4-009 and the client-tools commits are reported from commit titles and earlier reviews only.
- The individual SOE news items (68959 and the six release notices) were not opened; dates rest on the month indexes.
- Dec 2011 client datatables such as `appearance_table` (for the festival jacket) and `static_item_n` (for item names) were not read for this page set.
