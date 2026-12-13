← [Game Update 17 (2010) and its hotfixes](Game-Update-17)

# Supersession chains

Several GU17 lines were later changed again, either inside GU17 (a hotfix refixing an earlier hotfix) or by a later update. When reproducing live behaviour as of December 2011, target the **final** state of each chain, not the intermediate steps.

Supersession links were assigned with model assistance when the catalogue was built and have not been reviewed by hand; each carries a confidence of high, medium or low. Relations: **replaces** (the later line replaces the behaviour), **modifies_value** (same mechanic, new number), **extends_scope** / **narrows_scope** (applies to more / fewer cases), **refix** (a later fix of the same bug).

| row | superseded by | relation | confidence |
|---|---|---|---|
| GU-17.0-002 | GU-19.20-001 | replaces | medium |
| GU-17.0-003 | GU-19.20-002 | replaces | low |
| GU-17.0-004 | GU-19.20-003 | replaces | low |
| GU-17.0-005 | GU-19.20-004 | modifies_value | medium |
| GU-17.0-005 | GU-19.20-005 | extends_scope | medium |
| GU-17.0-007 | GU-17.2-036 | modifies_value | medium |
| GU-17.0-008 | GU-17.2-033 | replaces | high |
| GU-17.0-019 | GU-19.23-009 | modifies_value | low |
| GU-17.2-009 | GU-17.3-004 | refix | medium |
| GU-17.2-025 | GU-17.5-003 | refix | medium |
| GU-17.2-026 | GU-17.5-003 | refix | medium |
| GU-17.6-005 | GU-19.7-001 | modifies_value | medium |
| GU-17.6-008 | GU-21.4-006 | modifies_value | medium |
| GU-17.6-021 | GU-19.10-017 | modifies_value | high |
| GU-17.6-021 | GU-19.10-016 | extends_scope | high |
| GU-17.6-022 | GU-19.10-020 | modifies_value | medium |
| GU-17.6-042 | GU-17.7-003 | extends_scope | medium |
| GU-17.6-044 | GU-17.7-005 | modifies_value | medium |
| GU-17.7-002 | GU-17.8-007 | modifies_value | medium |
| GU-17.7-003 | GU-17.8-009 | refix | medium |
| GU-17.8-002 | GU-18.4-009 | refix | medium |
| GU-17.8-007 | GU-19.5-057 | modifies_value | low |
| GU-17.9-020 | GU-19.7-010 | extends_scope | low |
| GU-17.9-029 | GU-18.5-007 | modifies_value | high |
| GU-17.9-029 | GU-18.5-008 | modifies_value | high |
| GU-17.9-030 | GU-18.5-007 | modifies_value | medium |
| GU-17.9-031 | GU-18.5-007 | modifies_value | high |
| GU-17.9-031 | GU-18.5-008 | modifies_value | high |
| GU-17.9-032 | GU-18.5-007 | modifies_value | high |
| GU-17.9-033 | GU-18.5-007 | modifies_value | high |
| GU-17.9-039 | GU-19.23-004 | modifies_value | high |
| GU-17.10-001 | GU-17.12-001 | modifies_value | medium |
| GU-17.10-010 | GU-17.12-001 | modifies_value | medium |
| GU-17.12-001 | GU-19.7-014 | narrows_scope | medium |

## Chains

Inside GU17:

- 17.0-007 → 17.2-036 (per-planet base cap, then split between factions by GCW score share)
- 17.0-008 → 17.2-033 (Flawless Strike +15% bead chance, then a deterministic bead)
- 17.2-009 → 17.3-004 (Relentless Onslaught / Take Cover with every weapon, then the rifle refix)
- 17.2-025 / 17.2-026 → 17.5-003 (probe droid AFK and structure alerts, then the cross-server refix)
- 17.6-042 → 17.7-003 → 17.8-009 (pet share of mission experience)
- 17.6-044 → 17.7-005 (Restuss weapon deconstruction, then no biolink on the schematic)
- 17.7-002 → 17.8-007 → 19.5-057 (Beast Dietary Supplement descriptions)
- 17.10-001 / 17.10-010 → 17.12-001 → 19.7-014 (Rare Loot System lists)

Leaving GU17:

- Empire Day rows 17.0-002..005 → 19.20-001..005 (the 2011 Empire Day)
- 17.6-021 / 17.6-022 → 19.10-016 / 19.10-017 / 19.10-020 (guild/city travel points)
- 17.6-008 → 21.4-006 (leaderboard periods)
- 17.9-029..033 → 18.5-007 / 18.5-008 (record-fish badges and collections, Gigantic fish)
- 17.9-039 → 19.23-004 (ELUSIVE fish)
- 17.8-002 → 18.4-009 (invasion start after restart)
- 17.0-019 → 19.23-009 (81-month veteran reward)
- 17.6-005 → 19.7-001 (Bonus Everything Weekend)
- 17.9-020 → 19.7-010 (fishing travel point)
