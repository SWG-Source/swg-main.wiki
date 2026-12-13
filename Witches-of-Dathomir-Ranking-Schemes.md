← [Witches of Dathomir (2010-2011): how it worked on live](Witches-of-Dathomir)

# Ranking and confidence schemes

The WoD research graded every fact by where it came from and how sure it was. Several grading schemes were used for different parts of the work. They overlap, and **the same letter does not always mean the same thing**, so each page of this wiki says which scheme a grade belongs to. This page defines them.

## 1. Evidence strength × confidence (the main scheme)

Used for the 55 reconstruction requirements (`WOD-R001`-`WOD-R056`) and most statements on these pages written as "primary/medium" and so on.

**Evidence strength:**

| Level | Meaning |
|---|---|
| primary | An SOE page or SOE developer post read from a Wayback capture (sources P1-P18). |
| client-data | An SOE 2011 client file, resolved through the client's TOC files to SOE's own data trees. The client bundle itself (a copy of the SWGSource v3.0 client) could not be checked against an independent retail copy. |
| secondary | A wiki page, a community tracker transcription, or an eyewitness report (S1-S5). |
| inferred | The researcher's reasoning from the evidence above. |
| invented | No evidence. Each invented value is labelled `X#` and must never be presented as SOE behaviour. |

**Confidence:** high, medium or low, recorded per requirement.

Inventions are carried as X-parameters inside requirements, not as requirements of their own. Prose markers: `[I]` marks inferred wiring, `[X#]` an invented parameter.

**Community code is never evidence of behaviour.** SWG-Source branches (`3.1`, `feature/wod-integration`, client-assets history) were used only as comparison references (labelled K1, K2, K3).

**Tally of the 55 requirements:**

| Strength | Confidence | Count |
|---|---|---|
| primary | high | 3 |
| primary | medium | 25 |
| primary | low | 2 |
| client-data | high | 7 |
| client-data | medium | 14 |
| client-data | low | 2 |
| secondary | low | 1 |
| inferred | low | 1 |

Totals: primary 30, client-data 23, secondary 1 (the eight-mission threshold, `WOD-R013`), inferred 1 (the altar cooldown, `WOD-R055`).

**Source IDs:** P1-P18 SOE Wayback captures; C the 2011 client; S1 SWG Legends wiki, S2 fandom snippets, S3 SWG-Source qa-testing tracker, S4 dsrc issues #87-#129 (2020 QA), S5 a player's Galactic Gathering 2010 report; K1-K3 community code. The full register is in [Appendix: requirements](Witches-of-Dathomir-Appendix-Requirements#source-ids).

## 2. A-D client-evidence grades

Used for the client extractions (quest tables, conversations, templates, loot names, huts and signs) and the boss design.

| Grade | Meaning |
|---|---|
| A | Verbatim SOE client data, with its tree and file hash. |
| B | A decoding of SOE structure (field types, what nesting means). |
| C | A link inferred from names, text or signals, or from baseline server source (not proof of live behaviour). |
| D | Unknown; needs server-side evidence. |

So "grade A" quest data is the client's own table; a boss ability assigned to a mob only because their names match is C; a boss's HP is D.

A variant used for NPC work reads: A primary SOE statement; B 2011 client data; C inferred; D invented. Here "A" means an SOE statement and "B" means client data. Pages in this wiki use the client-evidence meaning unless they say otherwise.

**Boss-design tally (96 claims):** A 10, B 61, C 11, D 14. The boss stats themselves are all invented; nothing in the client gives them.

## 3. Cross-system build grades

Used to rank combat and buff data across all late-era updates:

| Grade | Meaning |
|---|---|
| A | A dated SOE patch note. |
| B | Implied by December 2011 client data (rows that differ from older data). |
| C | Secondary or community: wikis, emulators, recollection; for interpretation only. |
| D | Inferred, no direct evidence. |

Under this scheme **all WoD ability values and boss buffs are grade B at best**: there is no dated patch note with numbers, only HF19.2's "some witch special abilities have been tweaked". The rule that followed: import B-only WoD rows as data, without inventing behaviour for them, until better evidence appears.

## 4. Repair-priority order (community branch audit)

An October 2026 audit of the public SWG-Source WoD branches ranked its findings 1-8:

| Order | Finding |
|---|---|
| 1 | Rubina response dispatch disabled. |
| 2 | Conversation action and parser mismatches. |
| 3 | Prologue and clan quest grants incomplete. |
| 4 | Client strings and hut assets don't match the scripts. |
| 5 | Sister-altar timeout never resets. |
| 6 | Altar eligibility and item turn-ins. |
| 7 | Entertainer encounters, herbs and concurrent bosses. |
| 8 | Full end-to-end acceptance on both clan paths. |

Within the lifecycle findings, WLC-01 (altar timeout) was marked highest priority. Old PR #307 review comments were re-checked against the newer code and some were marked "changed, still broken". The audit's own caveat: tracker requirements are evidence of expected behaviour and historical defects, not proof of current failures. Details are on [SWG-Source comparison](Witches-of-Dathomir-SWG-Source-Comparison).

## 5. Status vocabulary for the late-era candidates

The older `WOD-P001`-`WOD-P021` candidates (from the SWG Legends wiki) were mapped against community code with these fields: `baseline_status` (all "missing named implementation", P014 and P016 "unknown"), `community_status` (partial / unknown), `runtime_status` (not run) and `historical_acceptance` (pending SOE verification). Their dates carry confidence "medium": a dated community mirror, original publication unverified. They are superseded by the R-IDs.

## 6. Other markers

- **Gap inventory:** the WoD cluster in a whole-client gap count was 647 items (352 templates, 97 string tables, 177 quest tables), confidence 0.60 "medium". Of 81 client-only quests, 59 are WoD.
- **Template census:** a keyword census counted 342 WoD-tagged templates, mostly `object/mobile` (212), decorative furniture (66) and clothing schematics (33).
- **Source policy:** the research treated the SWG Legends wiki as secondary at best, because SWG Legends runs custom systems. Fan projects are context, always checked against SOE material.
- **Community testimony** (SWG Source Discord messages) is graded below secondary: useful leads, never proof of live behaviour. Where a fact on these pages rests only on such a report, the page says so.
