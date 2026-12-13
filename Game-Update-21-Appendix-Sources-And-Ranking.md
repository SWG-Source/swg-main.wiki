← [Game Update 21](Game-Update-21)

# Appendix: sources and ranking

## How the change list was built

The rows come from the GU16-23 patch-note catalogue. It was built from SOE's *Current update* page (20 Wayback captures between March 2010 and November 2011), the SOE news archive month indexes, and the SOE forum Announcements board. Each update section is taken from the latest capture that holds it, and the first capture that shows it bounds when it was published. Each record has:

- an id (`GU-<update>-<nnn>`), the update and its date;
- an own-words paraphrase of one SOE line, at most 35 words, sharing no run of seven or more words with the source;
- a subsystem, a type (mechanic, bugfix, balance, announcement_only, ui_text, content, reward_item, event_temporary), whether it is testable, and whether it is temporary;
- the SHA-256, line number and word count of the exact SOE line, so a copy of the archived page can be checked against it;
- the Wayback URL and capture timestamp (evidence class "primary": an SOE-published page read from a Wayback capture);
- `superseded_by` links to later rows, with a relation (extends scope, narrows scope, modifies value, re-fix, replaces, reverts) and a confidence (high, medium, low). These links come from model-assisted comparison of the paraphrases and are unreviewed.

The downtime notices at the top of each section are kept separately as date evidence. Release dates come from the dated titles in the SOE news archive and forum board. Every GU21 row is marked "extracted, unreviewed". For this page set all 120 requirement hashes and 14 release-notice hashes were recomputed against the extracted SOE text, and all of them match.

## Baseline classification (the "rank" column)

Each non-announcement row was classified against the original server code as first committed to SWG-Source in 2013, by five classifier batches that searched that code, the client file names, the client English string files and client datatable dumps.

| status | meaning |
|---|---|
| PRESENT | The 2013 code already shows the end state the note describes. |
| PARTIAL | Some aspects of that end state are in the 2013 code; others are not. |
| ABSENT | The 2013 code does not show the end state, either because the subject is new or because an existing system is still in its pre-change state. |
| UNKNOWN | Client-only behaviour (UI, rendering, client crash), or the item cannot be decided from server source. |

Bug-fix notes count as PRESENT only when the fixed behaviour is visible in the code; otherwise they are ABSENT with low confidence, or UNKNOWN. Each row also carries a confidence (high, medium, low), a **gameplay impact** from 1 to 5 (the classifier's judgement), and a **client evidence score** from 0 to 3 (+1 for client assets, +1 for client string keys, +1 for client datatable rows, +1 for rows that carry the post-change state, capped at 3). ABSENT rows were ranked by impact, then client evidence, then whether the client supports reconstruction, with non-superseded rows first. The classification is unreviewed and the impact scores are subjective. GU21 rows in its overall top 50 ABSENT list: GU-21.0-004 (#1), -006 (#3), -007 (#4), -008 (#5), -014 (#6), -012 (#9), GU-21.6-006 (#10), GU-21.6-004 (#13), GU-21.3-004 (#27), GU-21.3-005 (#28) and GU-21.0-009 (#31).

Because this classification is against the 2013 code, it does not reflect SWG-Source's later work. The **SWG-Source master** column on the requirement pages is a separate, current check.

## SWG-Source master status

PRESENT, PARTIAL, ABSENT, UNKNOWN or N/A (client-only or announcement), judged by reading dsrc master at `3ed6a44e8` (13 December 2026, including the merge `c3372abd4` of dsrc PR #432 "Add slice 1 atmospheric flight gameplay and combat"), src at `4659a0ac8` (merge of src PR #58 "Restore atmospheric flight and combat in the server engine") and configs PR #9 (`920845a9f`). UNKNOWN means not verified concretely. No server or client was run.

## Video verdicts

Atmospheric rows show the verdict from AI-assisted review of 27 pre-2014 YouTube videos: CONFIRMS (the video shows the behaviour), REFINES (the video adds detail or narrows it) or NO EVIDENCE-SEEN. The finding labels (for example F-LAUNCH-1) and the per-video reports are on [Atmospheric Flight](Atmospheric-Flight).

## Source URLs

### SOE pages via the Wayback Machine

| URL | used for |
|---|---|
| <https://web.archive.org/web/20111124000421/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current%20update> | all 120 rows and 14 release notices (latest capture holding 21.0 to 21.6) |
| <https://web.archive.org/web/20110923234815/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current%20update> | first capture of 21.0 and 21.1 |
| <https://web.archive.org/web/20111015071621/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current%20update> | first capture of 21.2 and 21.3 |
| <https://web.archive.org/web/20111023235559/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current%20update> | first capture of 21.4 |
| <https://web.archive.org/web/20111102162509/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current%20update> | first capture of 21.5 |
| <http://web.archive.org/web/20111109221459id_/http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current+update&cid=EM3107&_mid=3107&_rid=3107.3001.39768> | a capture listing GU21 to 21.5 |
| <https://web.archive.org/web/20111124000630/http://starwarsgalaxies.station.sony.com/en_US/players/news_archive.vm?month=092011> | release dates of 21.0 to 21.2 |
| <https://web.archive.org/web/20111124000629/http://starwarsgalaxies.station.sony.com/en_US/players/news_archive.vm?month=102011> | release dates of 21.3 to 21.5 |
| <https://web.archive.org/web/20120112030411/http://forums.station.sony.com/swg/forums/show.m?forum_id=19> | forum Announcements board: release dates of 21.2 to 21.7 |

### SOE original addresses (as indexed)

- <http://starwarsgalaxies.station.sony.com/en_US/players/content.vm?page=Current%20update>
- News items: <http://starwarsgalaxies.station.sony.com/en_US/players/news_archive.vm?id=69219&month=092011> (GU21); ids 69221 (21.1), 69222 (21.2), 69224 with month=102011 (21.3), 69225 (21.4), 69226 (21.5).
- Forum topics: <http://forums.station.sony.com/swg/posts/list.m?topic_id=1236972> (21.2); topic ids 1238456 (21.3), 1239121 (21.4), 1239963 (21.5), 1241207 (21.6), 1241407 (21.7).
- News archive months: `news_archive.vm?month=092011`, `?month=102011`, `?month=current`.

### Wikis (secondary, used only as leads)

- <https://swglegends.com/wiki/index.php?title=Game_Update_21>, and the pages `Hotfix_21.2` to `Hotfix_21.6` and `Updates` on the same wiki.

### SWG-Source on GitHub

- <https://github.com/SWG-Source/dsrc/pull/432>, <https://github.com/SWG-Source/src/pull/58>, <https://github.com/SWG-Source/configs/pull/9>
- Issues: see [Appendix: tracker issues](Game-Update-21-Appendix-Tracker-Issues).

### Video

- The 2011 SOE postmortem video cited in the date dispute: <https://www.youtube.com/watch?v=djJO1XSOwuI&t=3032s>.
- The 27 gameplay videos and their reports are listed on [Atmospheric Flight](Atmospheric-Flight).

## Not accessed or not verified

- Hotfix 21.7: no text exists in any source found.
- SWG-Source's runtime server configuration (which holds the real `atmosphericFlightPlanets` list and other atmospheric settings) is not public and was not read.
- Engine behaviour in SWG-Source src (boosters, rubber-banding, collision formula, load-screen invulnerability, PvP reduction, armour mitigation) was not checked; only the GCW recalculation config was read. Those rows are UNKNOWN.
- No game server or client was run.
