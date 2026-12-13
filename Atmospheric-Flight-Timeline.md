← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: timeline and patch history

Atmospheric flight shipped with Game Update 21 on **Thursday 15 September 2011** and was then extended almost weekly until the servers closed on 15 December 2011. SOE shipped it first as a ships-and-transport feature, then added one kind of ground interaction per hotfix.

**How sure this is.** Release dates of 21.0 to 22.1 are **primary**: each is dated by its title in SOE's news-archive month index and/or the SOE forum Announcements board, and the content comes from SOE's own *Current Update* page (Wayback capture `20111124000421`). 21.7, 22.2 and 22.3 have dates but no surviving SOE text. Catalogue IDs such as `GU-21.0-004` label individual patch-note lines.

## Release table

| date (2011) | release | atmospheric content (catalogue ids) | dated by |
|---|---|---|---|
| March | producer note quoted in GU21 | The producer jokes about players taking datapad ships out over the ground (GU-21.0-003, announcement only) | GU21 text |
| August | Test Center | 10 planets, radial launch/land, passengers ([MMORPG.com thread](https://forums.mmorpg.com/discussion/325377/atmospheric-flight-on-test-center), "Post Date: August 2011") | press/forum |
| **15 Sep (Thu) 04:00 PDT** | **GU21** | GU-21.0-004 to -019: the feature itself | news archive 092011, id 69219 |
| 22 Sep | 21.1 | -007 longer load-screen invulnerability; -008 landing during `/spacepvp*`; -009 rubber-banding | id 69221 |
| 29 Sep | 21.2 | -003 Restuss height floor; -004 higher launch; -005 stationary-only launch; -006 random relocation; -007/-008 droid overloads; -009 cockpit offset | id 69222; forum topic 1236972 |
| 13 Oct | 21.3 | -004 to -013 invasion turrets, PvE helpers, targeting, second relocation fix; GCW weights retuned | id 69224; topic 1238456 |
| 20 Oct | 21.4 | -013 turrets may fire space bombs at gunships; -014 fewer missiles at fast non-gunships | id 69225; topic 1239121 |
| 27 Oct | 21.5 | -011 to -014 rats and womp rats as targets, Ship Gun Mastery | id 69226; topic 1239963 |
| 10 Nov | 21.6 | -004 to -025 air-to-ground PvP, shoulder-fired launcher, Restuss revision, ground targeting of ships, radar elevation | topic 1241207 |
| 12 Nov | 21.7 | no body found | topic 1241407 |
| 17 Nov | GU22 | -007 to -011 energy damage mitigated by armour, per-launcher cooldowns, ×1.85 overload, ship-speed gate on player hits, combat spam | topic 1241807 |
| 22 Nov (Tue) | 22.1 | -003 speed gate removed; -004 Vs. Armor +35 % against ground characters | topic 1242128 |
| 29 Nov (index date) | 22.2 | pilot ground bombing (known only from a later tracker transcription) | index date; Announcements topic 1242466 has no Wayback capture |
| 8 Dec | 22.3 | body missing | index date; topic 1243036 |
| 15 Dec 21:00 PST | shutdown | — | [qa-testing#795](https://github.com/SWG-Source/qa-testing/issues/795) (finale schedule) |

- The web-verification pass independently corroborated the dates 21.1 to 22.1 against the official page and noted that each update was on "a Thursday or Tuesday 4:00 a.m. Pacific".
- The [SWG Legends wiki Updates page](https://swglegends.com/wiki/index.php?title=Updates) lists a "Hotfix 21.7" that could not be confirmed from SOE text.

## Corrections and conflicting dates

- **Not October.** An earlier claim that atmospheric flight launched "~GU 21 (Oct 2011, client 0.0.202.534 dated 2011-10-12)" was **contradicted** by web verification and later corrected: client 0.0.202.534 (2011-10-12) is Hotfix 21.3, not the launch build. No GU21-era client is in the collection that was studied.
- **Not December.** SOE's 2011 retrospective postmortem video ([YouTube, 50:32](https://www.youtube.com/watch?v=djJO1XSOwuI&t=3032s)) places the feature in December. Contemporary September use contradicts it: [Yeebo's blog, 23 Sep 2011](https://yfernbottom.blogspot.com/2011/09/where-did-september-go.html) and [Lianorm Telegraph 68, 25 Sep 2011](https://lianorm.wordpress.com/2011/09/25/lianorm-telegraph-68/).
- **Not March.** The SWG Legends GU21 page says "Release Date: March 2011"; that is the producer note, not the release.
- **Press corroboration of 15 September:** [Ten Ton Hammer](https://www.tentonhammer.com/news/star-wars-galaxies-adds-atmospheric-flight-with-gu21) ("Release Date: September 15, 2011"); [JediNews, 19 Sep 2011](https://www.jedinews.com/misc/articles/star-wars-galaxies-adds-atmospheric-flight/); the MMORPG.com thread [Now they decide to add atmospheric flight 2 months before they shut down](https://forums.mmorpg.com/discussion/326910/now-they-decide-to-add-atmospheric-flight-2-months-before-they-shut-down-swg).
- **Video agrees.** Live flight was filmed on Starsider on launch day ("Recorded on Starsider, on the launch day of Update 21", video `g97RVEp1t6Q` at 03:17), on Chilastra on 15 Sep and on Europe-FarStar on 17 Sep. Test Center footage is dated 26 to 28 August. See [Video evidence](Atmospheric-Flight-Video-Evidence).
- **Live date of 22.2 is unresolved.** The index date is 29 Nov; the first client build that can send the fire-at-ground request is 0.0.203.128 (exe dated 2011-12-12), which suggests 22.2 went live about 12 to 15 December. Web verification found only a window "after Nov 22 and before the Dec 14/15 GU 23 events". See [Open questions](Atmospheric-Flight-Open-Questions).

## Client builds

Static comparison of the client builds in the collection that was studied:

- The literals `atmospheric_flight_fly`, `atmospheric_flight_land` and `command_table_atmospheric_flight` first appear in **0.0.202.534** (exe 2011-10-12) and are absent from 0.0.202.103 (2011-08-29).
- 0.0.203.128 (exe 2011-12-12) and the shutdown client 0.0.203.189 (exe 2011-12-14T20:02:35Z) differ only in 36 bytes of build metadata.
- New client-to-server messages by first build: `ShipGroundTargetHit` and `ShipTerrainCollision` in 202.534; `LoadGroundMissileLauncher` in 202.924 (launcher template CRC `0xA3AEF838`); `FireMissileAtGround` in 203.128.

The paraphrased content of each patch is on the topic pages: [Launching and landing](Atmospheric-Flight-Launching-and-Landing), [Weapons and air-to-ground combat](Atmospheric-Flight-Weapons-and-Air-to-Ground-Combat), [PvP and targeting](Atmospheric-Flight-PvP-and-Targeting), and so on.
