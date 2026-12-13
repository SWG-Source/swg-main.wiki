← [Game Updates 22 and 23](Game-Updates-22-23)

# Game Updates 22 and 23: release timeline

All times are US Pacific (PST, UTC-8). Releases went live at 04:00 after about four hours of downtime.

| date (2011) | release | what it carried | date evidence | text evidence |
|---|---|---|---|---|
| Wed 16 Nov, 17:41 | GU22 notes posted | — | SOE forum Announcements topic 1241807 (post timestamp) | primary |
| **Thu 17 Nov, 04:00** | **Game Update 22** | Wookiee Life Day 2011; air-to-ground PvP rebalance (armour mitigation, per-launcher cooldowns, x1.85 launcher, ship-speed gate, combat spam); Mutant Acklay colours; vehicle garage and targeting fixes | forum topic 1241807 on the Announcements board listing | **primary**: SOE *Current update* page (Wayback 20111124000421) and forum topic 1241807 (Wayback 20111124181404) |
| **Tue 22 Nov, 04:00** | **Hotfix 22.1** | Removes the GU22 ship-speed gate; ship-gun Vs. Armor +35 % against ground characters | forum topic 1242128 (board listing only) | **primary**: *Current update* page 20111124000421. Topic 1242128 was never archived. |
| 29 Nov (index date) | **Hotfix 22.2** | Pilot-fired space bombs at the ground | title of forum topic 1242466 on the board listing | **No primary text.** The topic was never archived. Only the 2021 transcription in qa-testing #792 survives (secondary, medium). |
| Thu 1 Dec, 09:26 (edited 12:29) | "More Information About December 15th" | Freeze time, restart, event day and closing time | SOE forum topic 1242684 (Wayback 20111204213549) | primary |
| 8 Dec (index date) | **Hotfix 22.3** | Attributed by the tracker: Communications Specialist encrypted data disks | forum topic 1243036 | **No primary text.** The topic was never archived. Only the transcription in qa-testing #793 survives (secondary). |
| Mon 12 Dec, 16:19 | GU23 notes posted | — | SOE forum topic 1243376 | primary |
| **Tue 13 Dec, 04:00** | **Game Update 23** | "Preparations for December 15th": the Jabba and Sarlacc event and three event locations; no mechanic changes | forum topic 1243376 | **primary**: Wayback 20120109042622 |
| Wed 14 Dec, 21:00 | GCW score freeze | Winner announced; Jabba's event near the Sarlacc Pit starts | topics 1243376 and 1242684 | primary (plan announced in advance) |
| Thu 15 Dec, 04:00 | Scheduled restart | Endor (south-west of the Research Outpost near 700, -4500, Nub Shanda contested zone), Coronet and Theed events start | topic 1243376 | primary (plan announced in advance) |
| **Thu 15 Dec, 21:00 (16 Dec 05:00 UTC)** | **Servers close** | — | topic 1242684 | primary (plan announced in advance) |

Not in scope, listed for continuity: Hotfix 21.7 (12 November 2011, forum topic 1241407, no text), covered on [Game Update 21](Game-Update-21).

## The 22.2 date conflict

SOE's board listing dates 22.2 to 29 November. Static analysis of the client finds the `FireMissileAtGround` message first in client build 0.0.203.128, whose executable is dated 12 December 2011. That suggests 22.2's bombing may have gone live around 12 to 15 December (grade B: a strong but indirect inference). The conflict is unresolved.

## Headline features

1. **Wookiee Life Day 2011** (GU22). Dearic, Wayfar and Doaba Guerfel decorated. Faction organizers: Trandoshan Traders near shuttleports (Imperial) and Wookiee Freedom Fighters near cantinas (Rebel). The Life Day tree with gifts, music and a quest from Saun Dann. Faction Life Day vendors also stock Empire Day or Remembrance Day items plus Love Day items; Saun Dann stocks GMF items and the remaining Love Day items.
2. **Air-to-ground PvP, second balance pass** (GU22, 22.1). Ship-gun damage becomes energy damage mitigated by ground armour, and Vs. Armor is raised 35 % against ground characters (22.1). Each shoulder launcher gets its own cooldown, at most two cooling at once, with a shared 2-3 second warm-up. The launcher has a permanent x1.85 overload. Combat spam in both directions. A ship-speed gate on hits against characters was added in GU22 and removed five days later in 22.1.
3. **Pilot ground bombing** (22.2, tracker text only).
4. **Communications Specialist data disks** (22.3, tracker attribution only).
5. **End of the war** (the 1 December post and GU23). Score freeze, winner notice, the Jabba and Sarlacc event, three final-day battles and the shutdown. See [The final day](Game-Updates-22-23-Final-Day).

## Status counts

| subsystem | rows | SWG-Source master |
|---|---|---|
| events (Life Day, final events) | 6 | 1 PARTIAL, 5 ABSENT |
| atmospheric_flight | 7 | 3 PRESENT (one of them the superseded speed gate), 1 PARTIAL, 3 ABSENT |
| beast_master | 1 | 1 ABSENT |
| travel_vehicles | 1 | 1 UNKNOWN |
| misc | 1 | 1 UNKNOWN |
| **total** | **16** | **3 PRESENT, 2 PARTIAL, 9 ABSENT, 2 UNKNOWN** |

One of the three PRESENT rows, GU-22.0-010 (the ship-speed gate), is a rule that 22.1 reverted. SWG-Source therefore matches the end state of only two GU22 requirements (GU-22.0-008 and -009) and contradicts GU-22.1-003.

Against the original 2013 SWG-Source code, the baseline classification for the same 16 rows was PRESENT 0, PARTIAL 1 (GU-22.0-003), ABSENT 14 and UNKNOWN 1 (GU-22.0-014).
