← [Game Update 16 (2010) and its hotfixes: what changed on live and how SWG-Source master compares](Game-Update-16)

# Appendix: method, ranking and confidence

This page explains where the GU16 rows come from, how they were graded, and how much each status can be trusted.

## The catalogue of note lines

- **Source.** SOE's *Current update* page on the Wayback Machine. The CDX index lists 20 captures between 2010-03-09 and 2011-11-24. Each update's section is taken from the **latest capture that still holds it**. The **first capture** that holds a section bounds when it was published. All 399 GU16-era rows come from the capture of 2010-07-06 (`20100706071233`).
- **Dates.** Release dates come from SOE's news archive month indexes and items, and from the SOE forum Announcements board.
- **Test Center threads.** Captured SOE forum *Test Update Notes* threads (January-May 2010) were used only as corroboration. 31 GU16 rows match one. No row depends on Test Center text alone.
- **One record per note line.** Each record has:
  - an id (`GU-<update>-<nnn>`) and the update and date;
  - an own-words paraphrase of 35 words or fewer, sharing no run of 7 or more words with SOE's text;
  - a subsystem, a type and a temporal flag (persistent or temporary), and whether the line is testable in game;
  - a sha256 of the exact extracted line, plus its line number and word count, so the line can be re-extracted from the capture and checked.

  The [patch notes pages](Game-Update-16#contents) show the paraphrase, a blank slot for SOE's wording and the capture link.
- **Kinds of line.** `highlight_summary` rows (7, all in the Spring Update) restate items that also appear in the full notes. `announcement_only` rows (13) are flavour, legal or marketing lines. Downtime notices are kept apart as date evidence only.
- **Types used in GU16 rows.** mechanic 118, bugfix 101, balance 84, content 28, ui_text 25, reward_item 16, event_temporary 14, announcement_only 13.
- **Evidence class.** Every GU16 row is `primary`: an SOE-published page read from a Wayback capture.
- **Wings of Dathomir.** Three rows that refer to Wings of Dathomir content (GU-16.8-003, GU-16.8-036, GU-16.10-003) are marked reference-only and were left to separate WoD research.

## Supersession links

40 rows carry `superseded_by` links to later rows that change the same thing. Each link has a relation (`modifies_value`, `extends_scope`, `narrows_scope`, `replaces`, `removes`, `reverts`, `refix`) and a confidence (high, medium or low). The links were made by **model-assisted comparison of paraphrases** and have not been reviewed. Treat them as leads. See [Superseded changes](Game-Update-16-Superseded-Changes).

## The static check against the original source

Each row was first checked against the original 2010-era server source that SWG-Source descends from. Statuses:

| status | meaning |
|---|---|
| PRESENT | the source already shows the post-change state; a line is cited |
| ABSENT | the change is not in the source; the pre-change line is cited where one exists |
| PARTIAL | some parts are present, others are missing or still pre-change |
| UNKNOWN | client-only, not decidable from server files, or not locatable |

Each row also got:

- a **confidence** (high, medium or low);
- a **gameplay impact** score from 1 to 5. This is the reviewer's judgment, not a measured value;
- a **scope**: what a fix would touch (`none`, `datatable`, `script`, `src`, `client`, `template` or `mixed`).

The ranking rule for "most important rows" was: impact score first, then rows not superseded, then confidence, then catalogue order.

Every cited line was checked to exist, and a sample of 8 citations was checked by hand against the notes.

## The SWG-Source master comparison

For each line the static check cited (484 lines across the GU16 rows), the same line was looked up in SWG-Source `dsrc`/`src` `master` (2026-12-13):

- `.script` files were mapped to `.java`;
- datatable rows were matched by key and occurrence, ignoring quoting and trailing-column differences;
- script lines were matched by their ordered identifier tokens.

About 120 rows were then read by hand: every line that differed, and every ABSENT row that a qa-testing issue marks approved. The tables record the path and line.

Status meanings on the requirements pages:

- **PRESENT**: master shows the post-change state.
- **PRESENT\***: master carries the later, superseding state.
- **PARTIAL**: master has part of the change.
- **ABSENT**: master shows the pre-change state or lacks the content.
- **ABSENT?**: the static check says missing, but no line could be compared.
- **UNKNOWN**: not verified concretely. This covers client-side rows and rows the static check could not decide.
- **N/A**: announcement only.

No status is guessed. Each one cites a path, and a line where one exists, or says "not verified".

## How far to trust each status

- **"inherited:" rows** are lines unchanged from the original source. Script matches by identifier token are strong but not certain. One false positive was caught by hand (GU-16.6-027), so others may exist.
- **Hand-checked rows** (those with a full `sku.0/...` path and a note) are the most reliable.
- **`ABSENT?` and most `UNKNOWN` rows** were not searched by hand. A per-row term search for ABSENT rows that had no cited line was started but not finished.
- **qa-testing matching** was automatic (similarity score 0.75 or higher) with hand annotation below that. A few matches may be wrong.
- **Client-only rows** cannot be settled from server files. They need the game client or video evidence.
