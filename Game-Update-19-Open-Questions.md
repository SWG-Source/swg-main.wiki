← [Game Update 19 (2010-2011) and its hotfixes](Game-Update-19)

# Open questions, contradictions and supersessions

## Contradictions and open questions

1. **Did Hotfix 19.14 exist as a published note?** The catalogue found no primary notice: SOE's Current Update table of contents jumps from 19.13 to 19.19, and no news or forum index lists it. Yet the qa-testing tracker has four 19.14 issues ([#502](https://github.com/SWG-Source/qa-testing/issues/502) to [#505](https://github.com/SWG-Source/qa-testing/issues/505)), the community mirror has a Hotfix 19.14 page, and one later research note dates it 2011-04-07 without a primary source in the catalogue. Issue #505 carries a 19.14 build-a-buff crafting rule. Needs a primary source.
2. **Hotfixes 19.15 to 19.18 have no captured SOE text.** Their forum topics were never captured by the Wayback Machine; the text exists only in the tracker (#456 to #501, about 45 issues: Bounty Hunter player bounties, synthetic bait, fishing UI, Emergency Shield appearance, Swift Heal and more) and on the community mirror. None of these has a catalogue row, so none is analysed on the requirement pages.
3. **Citizen removal timers.** Tracker issue [#458](https://github.com/SWG-Source/qa-testing/issues/458) (19.18 "Welcome Back") says the timers return to 90 days; GU-19.23-006 says they extend to 180 days. The order and final value need checking.
4. **Patch note versus Dec 2011 client values.** In four places the note and the shipped client data disagree: Tactical Advantage cooldown (the note says 60 s; the Dec 2011 client has 45 s); Encore (the note says 15% per point; the Dec 2011 client has 50/25/25); Hand Sampling (the note says up to 20%; the Dec 2011 client has 10% before the inspiration multiplier); Misdirect Anger (the note and box text say 50%; the Dec 2011 client skill mod is 10). The client data is the stronger evidence of what shipped.
5. **Life Day gift eligibility.** GU-19.0-012 says a character must be 10 or more days old; SWG-Source changed the default to 5 days ([35399d348](https://github.com/SWG-Source/dsrc/commit/35399d348)).
6. **The whole 19.0 section is flagged as Witches of Dathomir reference material.** The catalogue marks all 22 GU19.0 rows that way, including Life Day, the Jedi crystal modifiers (GU-19.0-017 to 019), the no-trade-removable transfer fix (GU-19.0-020), the quest reward count UI (016) and the TCG lines. These are not WoD content and are not in the WoD requirement set, so they were not gap-analysed; the requirement pages show the hand-checked SWG-Source notes where available.
7. **Duplicate rows across hotfixes.** Resource Scavenger 60% and Kick 2 s appear as GU-19.9-003/004 and again as GU-19.10-001/002; the entertainer watcher-name and out-of-range inspiration fixes appear as GU-19.12-009/010 and again as GU-19.12-026/027. The catalogue does not link them.
8. **Everything here is unreviewed.** The gap analysis and the SWG-Source row verdicts are mechanical comparisons, not runtime tests.

## Superseded chains

Rows that a later line appears to refix, extend or replace. These links are inferred from paraphrases and unreviewed.

| row | superseded by | relation | scope | confidence | SWG-Source master (row / successor) |
|---|---|---|---|---|---|
| GU-19.1-005 | GU-19.2-019 | refix | Chronicle tent hanging signs repaired again | medium | ABSENT / ABSENT |
| GU-19.1-006 | GU-19.2-020 | refix | Same Mouse Pointer Mode Default tooltip typo fixed again | high | UNKNOWN / UNKNOWN |
| GU-19.4-003 | GU-19.5-052 | modifies value | Cross-bazaar buy/bid failure fixed after purchase validation change | low | ABSENT / ABSENT |
| GU-19.4-003 | GU-19.5-053 | modifies value | Cross-vendor offer acceptance failure fixed after validation change | low | ABSENT / ABSENT |
| GU-19.5-020 | GU-19.6-032 | narrows scope | Lower-level Advanced Target Tracking debuff can no longer overwrite a higher-level one. | medium | PARTIAL / PARTIAL |
| GU-19.5-021 | GU-19.6-032 | narrows scope | Lower-level Advanced Target Identification debuff can no longer overwrite a higher-level one. | medium | PARTIAL / PARTIAL |
| GU-19.5-027 | GU-19.6-033 | extends scope | Faction-based trooper appearances gain a neutral variant. | medium | ABSENT / ABSENT |
| GU-19.5-033 | GU-19.7-007 | modifies value | Dead Eye set description text corrected; listed bonuses not stated to change. | low | PRESENT / UNKNOWN |
| GU-19.5-060 | GU-19.6-028 | extends scope | Chronicle Master badge also grants a new title | medium | PARTIAL / N/A |
| GU-19.5-065 | GU-19.7-013 | refix | Figrin D'an jacket clipping fixed again, plus palette | high | UNKNOWN / UNKNOWN |
| GU-19.6-012 | GU-19.6-030 | modifies value | Chak Heart reward prices lowered | medium | PRESENT / ABSENT |
| GU-19.6-012 | GU-19.6-031 | modifies value | Chak Heart quest payout increased | medium | PRESENT / PARTIAL |
| GU-19.6-014 | GU-19.7-005 | modifies value | 2011 festival painting texture resolution raised | low | PARTIAL / UNKNOWN |
| GU-19.6-015 | GU-19.12-083 | refix | Festival signs fixed to display correctly on all structures | low | PARTIAL / ABSENT |
| GU-19.6-036 | GU-19.13-009 | refix | Hidden Dagger badge granted retroactively to completers who missed it | medium | ABSENT / ABSENT |
| GU-19.7-001 | GU-19.16.1-004 | replaces | Bonus Everything Weekend rerun April-May 2011 | medium | PARTIAL / PARTIAL |
| GU-19.7-006 | GU-19.12-083 | extends scope | Sign display fix broadened from Mustafar bunker to all structures | medium | ABSENT / ABSENT |
| GU-19.9-003 | GU-19.10-001 | refix | Resource Scavenger 60% maximum change shipped again. | medium | PRESENT / PRESENT |
| GU-19.9-004 | GU-19.10-002 | refix | Kick 2-second stun at all ranks shipped again. | medium | PRESENT / PRESENT |
| GU-19.9-019 | GU-19.12-084 | extends scope | Bobber gains 2-minute retrieval window and is untargetable | low | ABSENT / ABSENT |
| GU-19.10-013 | GU-19.11-005 | modifies value | Exemption/Exclusive split into ground and space; Exclusive overrides Exemption | medium | ABSENT / ABSENT |
| GU-19.11-003 | GU-19.11-012 | extends scope | GuildWar channel also reports disband, surrender and truce events | medium | ABSENT / ABSENT |
| GU-19.11-005 | GU-19.12-075 | modifies value | New members default to ground and space Exemption enabled | medium | ABSENT / ABSENT |
| GU-19.12-077 | GU-19.13-013 | extends scope | Recruiting info adds PvP kills and GCW rank minimums | high | ABSENT / ABSENT |
| GU-19.12-078 | GU-19.13-016 | extends scope | Membership request mail includes PvP kills and GCW ranks | medium | ABSENT / ABSENT |
| GU-19.12-079 | GU-19.13-014 | extends scope | Request mail suppression covers new PvP/GCW requirements | medium | ABSENT / ABSENT |
| GU-19.13-003 | GU-20.2-005 | modifies value | Stuffed Tauntaun toy flagged No Trade Removable | medium | N/A / outside GU19 |
| GU-19.16.1-004 | GU-19.22-003 | replaces | Bonus Everything rerun July 2011 | medium | PARTIAL / PARTIAL |
| GU-19.16.1-004 | GU-19.22-004 | modifies value | RLS bonus specified as five times normal in July rerun | low | PARTIAL / ABSENT |
| GU-19.19-003 | GU-20.0-044 | modifies value | Meager Fortune restructured into a single 50-point box. | medium | PARTIAL / outside GU19 |
