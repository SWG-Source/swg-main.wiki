← [Game Update 17 (2010) and its hotfixes](Game-Update-17)

# Ranking and status definitions

This page explains how the GU17 rows were catalogued, graded and compared with SWG-Source.

## The catalogue

The rows come from a catalogue of every SOE patch-note line from GU16 to GU23. It was built from:

- Wayback Machine captures of the SOE **"Current update"** page (found through the Wayback CDX index, March 2010 to November 2011). Each update's section is taken from the latest capture that still holds it; the first capture holding it bounds when it was published.
- SOE **news archive** month indexes (March 2010 to October 2011) and individual news items, for release dates.
- SOE forum **Announcements** and **Test Update Notes** boards. Test Center threads were used only to corroborate; none of them match a GU17 row.

There is one record per note line. Each record has:

| field | meaning |
|---|---|
| `id` | `GU-<update>-<nnn>`, for example `GU-17.2-033` |
| `update`, `update_date` | the update number and its live release date |
| `requirement` | an own-words paraphrase of the line (at most 35 words, sharing no run of 7 or more words with SOE's text) |
| `subsystem`, `req_type` | a topic label and the kind of change (mechanic, balance, bugfix, content, ui_text, reward_item, event_temporary, announcement_only and so on) |
| `testable` | whether the line describes something that can be checked in game |
| `cited_text` | SHA-256 of the exact extracted line, its line number in the section and its word count (see [Appendix: line hashes](Game-Update-17-Appendix-Line-Hashes)) |
| `source` | Wayback URL and timestamp; evidence class |
| `superseded_by` | later rows that change this behaviour again, with relation and confidence (see [Supersession chains](Game-Update-17-Supersession-Chains)) |

No SOE wording is reproduced. The hash and line number let anyone re-extract and check the exact line from the cited capture.

Some rows are **non-actionable**: announcements, legal footers, flavour text, developer sign-offs, and highlight lines that restate something listed in full elsewhere in the same notes. They are kept for completeness and marked "non-actionable" in the rank column. 189 of the 222 GU17 rows are actionable.

## Evidence classes

- **primary**: an SOE-published page or an SOE staff forum post, read from a Wayback capture. Every GU17 row is primary.
- **secondary**: a community mirror, tracker or search summary. Not used for any GU17 row.

## Evidence grades (A to D)

| grade | meaning |
|---|---|
| A | primary and dated: an SOE patch-note line in the catalogue |
| B | implied by client data: rows in the December 15 2011 client (0.0.203.189) that differ from the original server data |
| C | secondary: community wikis, emulators or recollection, used only for interpretation |
| D | inferred: a reading of how the data must be used, with no direct evidence |

Every GU17 row is grade **A**.

## Gameplay impact (1 to 5)

A static audit of the original server source gave each actionable row a gameplay impact score from 1 (cosmetic) to 5 (major). It is the auditor's judgment, not a measurement. The rank column shows it as "impact N".

## Supersession confidence

Each `superseded_by` link carries a confidence of **high**, **medium** or **low**. The links were assigned with model assistance and have not been reviewed by hand.

## SWG-Source master status

Each row was checked against SWG-Source dsrc `master` @ `3ed6a44e8` and, for engine questions, src `master` @ `cb441fb1`. The `3.1` branch was checked where relevant.

| status | meaning |
|---|---|
| **PRESENT** | master shows the end state the note describes, at the cited file and line |
| **PARTIAL** | some of the end state is on master and some is not, or a community implementation exists but its values or logic are not confirmed against the note |
| **ABSENT** | master does not show the end state. Either the pre-change value is still there or the feature is missing. "origin/3.1 only" means the change exists on the `3.1` branch but not on master |
| **UNKNOWN** | could not be decided from source; "not verified" means no concrete check was made, never a guess |
| **N/A** | client-only (strings, icons, art, UI) or a non-actionable row |

Evidence was gathered by reading files, comparing datatable rows and keys against the original server data, and searching both repositories by name. "Not verified" and "UNKNOWN" mark the limits of that check; they are not claims that the behaviour is missing.

Several values marked PRESENT or PARTIAL come from SWG-Source's initial commit `485a01919` (2013). That commit already contains some post-GU17 client values, so a PRESENT data row does not mean the matching server logic exists.
