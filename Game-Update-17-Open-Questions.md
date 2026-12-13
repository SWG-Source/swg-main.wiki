← [Game Update 17 (2010) and its hotfixes](Game-Update-17)

# Open questions and contradictions

## dsrc issues closed, but master is unchanged

About 15 GCW issues that were transferred from qa-testing to SWG-Source/dsrc were closed in 2021 as implemented. The issues are dsrc #286, #287, #288, #290, #292, #293, #294, #295, #296 and #328 to #332, which came from qa-testing #272-#275, #290 and #336-#346. Each was closed "via" commit `04a32e3e9`, `ebd13f157`, `530f543e3` or `2fc6ea8e3`.

All four commits are on `origin/3.1` only. `git merge-base --is-ancestor <commit> origin/master` fails for each one, so dsrc `master` @ `3ed6a44e8` does not have these changes. The affected rows are GU-17.2-035 to GU-17.2-045 (base map category, 51% rule, base bonuses, officer cloning-sickness perks, Factional Presence, invasion quest turn-in), GU-17.6-038 (FP-eligible PvP kills) and GU-17.8-003, 005 and 006 (Cure Fatigue and Rally Troops). The statuses on these pages treat them as ABSENT on master.

Even on 3.1, review found two problems: the per-base bonus values (GU-17.2-039) do not come from the notes, and the officer-perk values (GU-17.2-040 to 043) differ from them.

## Other issue-tracker oddities

- **dsrc #324** (from qa #326, the Year 4 anniversary gift) was closed "via `1fdcf9f21`". That commit is an unrelated lava-resistance vehicle kit and is on 3.1 only.
- **dsrc #67** (GU 17.8, the Lok Revenant quest) was closed on 2020-02-05 without a fix, with the comment that it was unclear what to fix.
- **dsrc #198** (GU 17.5 city invasion stagger) is still open, although `0f0f0ce17` changed the invasion order on master.

## Flawless Strike: 17.0 versus 17.2

17.0 fixed Flawless Strike so it properly adds 15% to the flawless bead chance (GU-17.0-008). Three weeks later 17.2 replaced that mechanic (GU-17.2-033): using the ability now applies the bead buff directly, with no proc chance, and the cooldown dropped by 5 seconds (GU-17.2-031). The live end state is therefore the 17.2 behaviour.

On master, `bh_flawless_proc_chance_1` holds the post-17.2 client value 25 and the bead rows are in client form, but `combat_data` still holds pre-17.2 values and the cooldown is 54.

## Community implementations that may not match live

- **Bounty Hunter respec (GU-17.2-002).** On master, `respec_version.tab` has bounty_hunter = 5. That value comes from a community global reset, not from the 17.2 free respec.
- **Crafting-station buffs (GU-17.9-047).** SWG-Source PR #336 sets `PLAYER_REMOVABLE 0`. This differs from the December 2011 client data.
- **Beast Master.** The BFF change (`8f34a1c3e`) halves every loyalty threshold. Supplement loyalty (`ddb9fad13`) multiplies loyalty by the supplement percent and was judged defective on review. The pet mission-XP share of 50% (`4e31f6023`) needs checking against the notes.
- **Recruiter helmets (GU-17.7-001).** `eaaaf5236` restores the schematics to the GCW vendor, but its costs are not from the notes.
- **Guild join-time rule (GU-17.6-011).** `788a36dc3` adds guild join-time tracking, but on review the check always evaluates false.

## Unknown item lists and names

- **Seven anniversary gifts** (GU-17.1-001, 17.2-001, 17.4-001, 17.5-001, 17.6-004/006, 17.8-001, 17.10-005 to 007). The notes never name the gift items. Master has no 7th-anniversary rows in `veteran_rewards/events.tab`, so these rows stay UNKNOWN.
- **SOE forum topic 1080498** held the No-Trade removal list for GU-17.0-016 and GU-17.2-050. **Topic 1142535** held the reverse engineering details for GU-17.11-004. Neither was captured by the Wayback Machine, so their contents are unknown.
- **Topic 1093587** (the storyteller thread linked from 17.0) was not captured either.

## Undecided rows

60 rows are UNKNOWN on master. Most of them are numbers whose pre-change value is not recorded, behaviour that cannot be decided from static source (probe-droid alerts, bounty mail, fishing leaderboard periods, NPC record holders), or anniversary gifts with no names. Each one needs an in-game test or a deeper code read before it can be marked PRESENT or ABSENT.
