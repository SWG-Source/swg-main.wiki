← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: video evidence (27 pre-2014 videos)

This page covers contemporaneous gameplay video of atmospheric flight. 27 YouTube videos uploaded before 2014 were each reviewed in full by an AI model (gpt-6.3-astra), with continuous audio and frame samples every 1 to 4 seconds. Section 3 checks every written finding against the footage; section 4 lists behaviour only the videos show (IDs `V-<TOPIC>-n`); section 5 revisits the open questions. The full per-video reports are on the appendix pages linked below and in the catalogue.

Verdicts: **CONFIRMS**, **CONTRADICTS**, **REFINES**, **NO EVIDENCE-SEEN**. Finding IDs (`F-ZONE-1` and so on) are the ones used on the topic pages. "Research rank" quotes the rank the written finding carries there.


This page adds a new kind of evidence to the research: contemporaneous gameplay video. It does not change any finding, rank or label on the topic pages. Where the videos agree with a research finding, add to it, or disagree with it, section 3 says so beside the research's own rank. Behaviour that only the videos show gets new IDs of the form `V-<TOPIC>-n` (section 4).

**Citation format.** Every observation cites `<YouTube id> mm:ss`, using the elapsed playback time given in that video's report. Example: `PoEm_-cgt_U 06:09` means about 6 minutes 9 seconds into <https://www.youtube.com/watch?v=PoEm_-cgt_U>. Full per-video reports are on the appendix pages: [videos 1–6](Atmospheric-Flight-Appendix-Video-Reports-1-to-6), [7–12](Atmospheric-Flight-Appendix-Video-Reports-7-to-12), [13–18](Atmospheric-Flight-Appendix-Video-Reports-13-to-18), [19–23](Atmospheric-Flight-Appendix-Video-Reports-19-to-23), [24–27](Atmospheric-Flight-Appendix-Video-Reports-24-to-27). The confidence labels HIGH / MED / LOW are gpt-6.3-astra's own and are reproduced unchanged. Times in chat logs (for example `08:42:59`) are in-game clock times, not playback times. They are always labelled as such.

---

## 1. Method

**Search and selection.**
- Videos were found with a `yt-dlp` YouTube search, kept only if the upload date was before 1 January 2014, and then filtered by hand for SWG atmospheric flight.
- The search returned 47 pre-2014 hits. 27 were kept. Excluded were SWGEmu tours (emulator footage) and uploads from after 2011.
- Each kept video was downloaded with its metadata: the `.info.json` (title, channel, upload date, tags, comments) and the description, plus subtitles where they existed.

**Viewing.**
- Each video was watched from start to finish by gpt-6.3-astra (AI-assisted review).
- The viewing used continuous audio and visual samples every 1 to 4 seconds (stated per report), with extra native-resolution checks of HUD text.
- Each observation carries HIGH (directly clear), MED (likely or partly legible) or LOW (inference).
- Each report notes its own sampling gaps. Short events between samples may have been missed, so the absence of an event in a report is weak evidence.

**What was kept.** The 27 videos include three that are not direct evidence of the live 2011 atmospheric system:
- `_tNybHfEa0I` (uploaded 2007-12-19) shows a ship flying over Endor's ground scene and is credited "Sunrunner / November 2006" (`_tNybHfEa0I 02:03`). This is four to five years before the feature existed. The uploader calls it a random live-game bug that he could never reproduce. This chapter treats it as a **likely client hack/mod or unexplained anomaly** and uses it only as a comparison point. It never supports a 2011 rule.
- `opSVRyXc8sU` (2011-11-14) and `X9hTOnH_EfI` (2011-12-15) show **space** flight only. They are kept as same-era comparisons for the space HUD, the speed scale and refusal messages, and are never cited as atmospheric observations.

That leaves 24 videos with atmospheric footage:
- 10 recorded on the Test Center (TC Prime) between 26 and 28 August 2011.
- 8 on a named or self-declared live galaxy (Starsider, Chilastra, Europe-FarStar).
- 6 uploaded in the live period with no galaxy identified.

**Independence.** Agreement counts in section 4 count **uploaders, not videos**. These videos are not independent of each other:
- **darevsool / pilot "laertes", one TC session:** `9OvbZsH7xAg`, `PoEm_-cgt_U`, `pRpFleBLBjc`. They share the same chat lines and coordinates.
- **ReshaSkyslider:** `VMKiShBwTsU`, `e-jW2GtEErk` (TC), and `ABtW9SnQtTQ`, `DIYX_cIARRg` (live).
- **Kuokka77:** `L1Ijx56wqVc`, `Zdqxid-oCGU`, `jCcLKlx4xW8`.
- **elorfinthendt:** `opSVRyXc8sU`, `CHpQIex-adQ`.

Altogether the 27 videos come from 19 uploaders.

**Ranking of new findings (section 4).**
- **V-A:** seen clearly (HIGH) in two or more independent videos.
- **V-B:** one video at HIGH, or several videos at MED.
- **V-C:** MED or LOW, single source.

**Where video evidence sits among the research's schemes ([Ranking schemes](Atmospheric-Flight-Ranking-Schemes)).** Video is a new tier. It does not replace any existing scheme. It is placed beside them as follows:
- **Against the history synthesis tiers ([Ranking schemes](Atmospheric-Flight-Ranking-Schemes)):** video is *direct observation of client behaviour as it ran in 2011*. It is stronger than "Contemporaneous experience" (player writing) and "Retrospective accounts" for *what appeared on screen and in what order*. It is weaker than "Published behavior" (SOE notes) for *intended rules, effective dates and anything server-side*. It cannot show formulas, thresholds that were never crossed, or server reasons for an outcome. A video shows one path through the game, not the rule behind it.
- **Against the evidence-strength labels ([Ranking schemes](Atmospheric-Flight-Ranking-Schemes), primary / client-data / secondary / inferred):** video would be a fifth class, "observed-2011-runtime". Like `client-data`, it shows the client side. Unlike `client-data`, it shows the client running with a live server behind it. It is also the only class that preserves 2011 system-message wording. TC footage (August 2011) is pre-release. It needs a live corroboration before it stands for the shipped build, and section 3 and section 4 mark TC-only results.
- **Against grades A–D ([Ranking schemes](Atmospheric-Flight-Ranking-Schemes)) and the ES-C confidence strings ([Ranking schemes](Atmospheric-Flight-Ranking-Schemes)):** these grade static analysis of code and bytes. Video does not compete with them. It can confirm that a statically recovered behaviour actually happened, or show behaviour that static analysis cannot reach, such as timings, placement and message text.
- **Against web-verification verdicts ([Ranking schemes](Atmospheric-Flight-Ranking-Schemes)):** the cross-reference verdicts below (CONFIRMS / CONTRADICTS / REFINES / NO EVIDENCE-SEEN) are deliberately separate from the web-verification pass's corroborated / contradicted / narrowed / no source, which judged written sources.
- **Limits common to every video:** what is on screen is limited by resolution (some are 426×240 or 640×480), edits and cuts, music laid over game audio, HUDs that are hidden for most of a clip, and unknown capture dates (section 6).

---

## 2. Video catalogue

Server column: **TC Prime** = Test Center build, by title, chat channel `[tcpa]`, an on-screen "Welcome to Test Center", or uploader statement plus the August date. **live (name)** = galaxy named on screen, in the title or by the uploader. **unknown (live-era)** = uploaded between 15 Sep and 15 Dec 2011 with no galaxy evidence. **mod/anomaly** = predates the feature.

| # | upload date | channel | title | server | planet(s) | ship(s) | duration | YouTube URL | report |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2007-12-19 | JustDurgan | SWG - Atmospheric Flight | **mod/anomaly** (credit "Sunrunner, November 2006", `_tNybHfEa0I 02:03`) | Endor | unidentified small fighter | 02:05 | <https://www.youtube.com/watch?v=_tNybHfEa0I> | [report 1](Atmospheric-Flight-Appendix-Video-Reports-1-to-6) |
| 2 | 2011-08-26 | ReshaSkyslider | SWG Atmospheric Flight Teaser | TC Prime (description "latest patch on the test server"; HIGH TC, MED Prime) | Tatooine (Mos Eisley, MED) | YT-1300 | 01:02 | <https://www.youtube.com/watch?v=VMKiShBwTsU> | [report 2](Atmospheric-Flight-Appendix-Video-Reports-1-to-6) |
| 3 | 2011-08-27 | DursosZeroPred | SWG - Atmospheric Flight | TC Prime (MED; comment "tc update") | Corellia (Coronet → Tyrena) | A-Wing | 02:23 | <https://www.youtube.com/watch?v=4xNv-cZk72k> | [report 3](Atmospheric-Flight-Appendix-Video-Reports-1-to-6) |
| 4 | 2011-08-27 | YesterGearPC II | SWG Atmospheric Flight - Tatooine - TC Prime | TC Prime (title) | Tatooine (Mos Entha, Mos Espa) | X-wing | 01:26 | <https://www.youtube.com/watch?v=77eXA6sOc6M> | [report 4](Atmospheric-Flight-Appendix-Video-Reports-1-to-6) |
| 5 | 2011-08-27 | darevsool | SWG atmo flight no audio part 2 | TC Prime (`[tcpa]` chat, MED) | Tatooine (Argos) | X-wing (ground-observer view) | 00:44 | <https://www.youtube.com/watch?v=9OvbZsH7xAg> | [report 5](Atmospheric-Flight-Appendix-Video-Reports-1-to-6) |
| 6 | 2011-08-27 | licoden | SWG Atmospheric Flight | TC Prime (description "Newest build on Test Center") | Corellia (Coronet) | A-Wing ("Sabre 1", MED) | 01:25 | <https://www.youtube.com/watch?v=FTf6BWcCtFM> | [report 6](Atmospheric-Flight-Appendix-Video-Reports-1-to-6) |
| 7 | 2011-08-27 | darevsool | X Wing atmo flight on TCPrime | TC Prime (title) | Tatooine (Mos Eisley, Argos) | Advanced X-Wing (pilot Laertes) | 06:21 | <https://www.youtube.com/watch?v=PoEm_-cgt_U> | [report 7](Atmospheric-Flight-Appendix-Video-Reports-7-to-12) |
| 8 | 2011-08-27 | ReshaSkyslider | Atmospheric Flight Teaser 2 - without music | TC Prime (MED test build, LOW Prime) | Tatooine (two suns; Mos Espa LOW) | Naboo N-1 | 04:56 | <https://www.youtube.com/watch?v=e-jW2GtEErk> | [report 8](Atmospheric-Flight-Appendix-Video-Reports-7-to-12) |
| 9 | 2011-08-27 | darevsool | SWG atmo flight no audio | TC Prime (`[tcpa]`, MED) | Tatooine (Argos) | X-wing, boxy transport (ground-observer view) | 00:36 | <https://www.youtube.com/watch?v=pRpFleBLBjc> | [report 9](Atmospheric-Flight-Appendix-Video-Reports-7-to-12) |
| 10 | 2011-08-28 | Chris Keller (@Goatdude33) | Return to base: Atmospheric Flight! | TC Prime (on-screen "Welcome to Test Center", login dated Sun Aug 28 2011, HIGH) | Tatooine, Naboo (Theed), Corellia (Coronet, Rebel Hideout) | YT-1300 | 02:32 | <https://www.youtube.com/watch?v=ihYsL1TJxkE> | [report 10](Atmospheric-Flight-Appendix-Video-Reports-7-to-12) |
| 11 | 2011-08-28 | Anthony (@Anthony-TXS) | SWG - The Hjal Update -Atmospheric Flight- [RIP] | TC Prime (MED; comments "TC", "Can't wait for live!") | Rori, Dantooine, Corellia, Naboo, Endor, Yavin 4, Tatooine (location cards) | Scurrg H-6 "Havoc"; a large gunship at Restuss | 06:23 | <https://www.youtube.com/watch?v=y_Lrz6HIsqE> | [report 11](Atmospheric-Flight-Appendix-Video-Reports-7-to-12) |
| 12 | 2011-09-15 | mikench | SWG - Karma Flight | live (Chilastra, title card; MED live) | Dantooine (Karma) | Eta-2 Actis (MED) | 01:40 | <https://www.youtube.com/watch?v=TYFVMyJcd4Q> | [report 12](Atmospheric-Flight-Appendix-Video-Reports-7-to-12) |
| 13 | 2011-09-16 | 1969Lohengrin | AmberFlight.avi | unknown (live-era) | desert planet, Amber Plains / Amber Ridge (player cities) | Advanced X-Wing | 04:36 | <https://www.youtube.com/watch?v=63vdPBLD5Us> | [report 13](Atmospheric-Flight-Appendix-Video-Reports-13-to-18) |
| 14 | 2011-09-16 | prowlie | SWG Atmospheric Flight | unknown (live-era; 426×240) | Dantooine? (LOW), "DARC Vision" | unidentified compact fighter | 04:21 | <https://www.youtube.com/watch?v=W3X9j41EJT0> | [report 14](Atmospheric-Flight-Appendix-Video-Reports-13-to-18) |
| 15 | 2011-09-17 | Kuokka77 | Star Wars Galaxies: Atmospheric flight over Prometheus (Europe-FarStar) | live (Europe-FarStar, title) | Lok (Prometheus) | SoroSuub Luxury Yacht | 03:25 | <https://www.youtube.com/watch?v=L1Ijx56wqVc> | [report 15](Atmospheric-Flight-Appendix-Video-Reports-13-to-18) |
| 16 | 2011-09-17 | Kuokka77 | Star Wars Galaxies: Atmospheric flight over Mos Eisley | live (uploader "No mods or emu servers here"; FarStar LOW) | Tatooine (Mos Eisley) | SoroSuub Luxury Yacht (POB interior) | 05:54 | <https://www.youtube.com/watch?v=Zdqxid-oCGU> | [report 16](Atmospheric-Flight-Appendix-Video-Reports-13-to-18) |
| 17 | 2011-09-17 | Jakin Irali | Why Some People Shouldn't Fly (SWG Atmospheric Flight) | live (Starsider, launch day 15 Sep, credit card HIGH) | Tatooine (Mos Eisley) | many: TIE variants, Eta-2, yachts, YT-2000 (ground-observer view) | 03:24 | <https://www.youtube.com/watch?v=g97RVEp1t6Q> | [report 17](Atmospheric-Flight-Appendix-Video-Reports-13-to-18) |
| 18 | 2011-09-17 | Kuokka77 | Star Wars Galaxies: Atmospheric flight over Theed | unknown (live-era; same uploader as #15–16) | Naboo (Theed) | SoroSuub Luxury Yacht (POB interior) | 05:20 | <https://www.youtube.com/watch?v=jCcLKlx4xW8> | [report 18](Atmospheric-Flight-Appendix-Video-Reports-13-to-18) |
| 19 | 2011-09-18 | ReshaSkyslider | Space PvP 170911 - Yavin Temple 1 | live (Starsider, description; event 17 Sep MED) | Yavin 4 (Great Massassi Temple) | TIE Interceptor (Imperial Navy) and many others | 10:57 | <https://www.youtube.com/watch?v=ABtW9SnQtTQ> | [report 19](Atmospheric-Flight-Appendix-Video-Reports-19-to-23) |
| 20 | 2011-09-18 | mcbluefire | Atmosphere Flight over Tib, Lok | live (Starsider, description) | Lok (Imperia Tiberius) | unidentified compact fighter | 02:51 | <https://www.youtube.com/watch?v=H219qM2fMqE> | [report 20](Atmospheric-Flight-Appendix-Video-Reports-19-to-23) |
| 21 | 2011-09-19 | LiXerca | Star Wars Galaxies - Atmospheric Flight | live (Starsider, tag; MED) | Tatooine (MED) and others | Scyk (MED) | 03:14 | <https://www.youtube.com/watch?v=MRZYa517StQ> | [report 21](Atmospheric-Flight-Appendix-Video-Reports-19-to-23) |
| 22 | 2011-09-19 | SuperVaderMan | Let's Play Star Wars Galaxies - part 28: Atmospheric Flight | unknown (live-era; MED live) | Tatooine (Jabba's Palace, High Charity) | Scyk Light Fighter (pilot level 23) | 14:08 | <https://www.youtube.com/watch?v=jay7QBFWZF4> | [report 22](Atmospheric-Flight-Appendix-Video-Reports-19-to-23) |
| 23 | 2011-10-01 | tmtigerlily | swg atmospheric flight | unknown (live-era) | Dantooine (MED; mining outpost, Fisherman's Wharf) | TIE type (Aggressor LOW) | 01:00 | <https://www.youtube.com/watch?v=xeL7ihwRfiQ> | [report 23](Atmospheric-Flight-Appendix-Video-Reports-19-to-23) |
| 24 | 2011-10-30 | ReshaSkyslider | Attack on Libria 1 - Atmospheric Battle | live (Starsider roleplay event, 28 Oct, MED) | Corellia (River Haven Freeport, Libria) | YT-2400 "Sugar Rush" | 04:02 | <https://www.youtube.com/watch?v=DIYX_cIARRg> | [report 24](Atmospheric-Flight-Appendix-Video-Reports-24-to-27) |
| 25 | 2011-11-14 | elorfinthendt | Star Wars Galaxies - Still More Space | unknown (live-era) — **space only, no atmospheric footage** | Tansarii Point, Station Gamma, Ord Mantell space | starter training fighter | 10:21 | <https://www.youtube.com/watch?v=opSVRyXc8sU> | [report 25](Atmospheric-Flight-Appendix-Video-Reports-24-to-27) |
| 26 | 2011-12-05 | elorfinthendt | Star Wars Galaxies - Flying in the Rain | unknown (live-era; MED) | Naboo (Mummer bunker → Theed) | starter fighter (Scyk-type LOW) | 07:33 | <https://www.youtube.com/watch?v=CHpQIex-adQ> | [report 26](Atmospheric-Flight-Appendix-Video-Reports-24-to-27) |
| 27 | 2011-12-15 | SirSilverStar | Stories of Star Wars Galaxies - Space | live (shutdown day; galaxy unknown) — **space only, no atmospheric footage** | Endor station, Lok system space | ARC-170 (MED) | 16:30 | <https://www.youtube.com/watch?v=X9hTOnH_EfI> | [report 27](Atmospheric-Flight-Appendix-Video-Reports-24-to-27) |

Notes:
- Three videos are filmed **from the ground by a pedestrian**, so they show what non-occupants saw: `9OvbZsH7xAg`, `pRpFleBLBjc`, `g97RVEp1t6Q`. The Restuss ending of `y_Lrz6HIsqE` (05:52–06:23) is also ground-level.
- Only `CHpQIex-adQ` (5 Dec) shows atmospheric flight after Hotfix 21.6 (10 Nov). Nothing shows atmospheric flight after GU22. No video shows invasion turrets, rats, ground-to-air launchers or bombing.

---

## 3. Cross-reference against the written findings

Every finding in [Timeline](Atmospheric-Flight-Timeline) has a row, including those the videos do not touch. Findings with several parts are split into a/b rows where the verdicts differ. Unnumbered statements in [Timeline](Atmospheric-Flight-Timeline) and [Bugs, NPCs and player accounts](Atmospheric-Flight-Bugs-NPCs-and-Player-Accounts)–3.14 are listed with their section number. "Research rank" quotes the research. "Video conf." is the strongest gpt-6.3-astra confidence behind the verdict. "(TC)" marks verdicts that rest only on Test Center footage.

### 3.1 Timeline ([Timeline](Atmospheric-Flight-Timeline))

| finding | research claim (short) | research rank | video evidence | verdict | video conf. |
|---|---|---|---|---|---|
| [Timeline](Atmospheric-Flight-Timeline) GU21 | Atmospheric flight went live with GU21 on Thu 15 Sep 2011 | primary (index-dated) | Credit card "Recorded on Starsider, on the launch day of Update 21 (atmospheric flight)" (`g97RVEp1t6Q 03:17`). `TYFVMyJcd4Q` uploaded 15 Sep from Chilastra (`00:02`). Uploader reply "Atmospheric flight was added in Game Update 21 (Sep 15, 2011)" (`Zdqxid-oCGU`, comments). One dissenting label: "Game Update 20" (`MRZYa517StQ 00:01`; see section 5 C-V3). | CONFIRMS | HIGH |
| [Timeline](Atmospheric-Flight-Timeline) Aug TC | Test Center had 10 planets, radial launch/land and passengers in August 2011 | press/forum | Login line "Logging In [Sun Aug 28 12:03:24 2011]" and "Welcome to Test Center" (`ihYsL1TJxkE 00:02`). Chat "Aug 26" (`4xNv-cZk72k 00:00`, MED). Seven independent TC uploads dated 26–28 Aug show radial launch and land (`4xNv-cZk72k 00:07`, `02:12`; `FTf6BWcCtFM 00:06`, `01:17`; `PoEm_-cgt_U 06:08`; `ihYsL1TJxkE 00:02`). Passengers not shown. | CONFIRMS (passengers: no evidence) | HIGH |
| [Timeline](Atmospheric-Flight-Timeline) / C2 postmortem | The December release date in the 2011 postmortem is wrong | primary vs retrospective | Live flight on 15–19 Sep on Starsider, Chilastra and Europe-FarStar (`g97RVEp1t6Q 03:17`, `TYFVMyJcd4Q`, `L1Ijx56wqVc`, `ABtW9SnQtTQ`, `H219qM2fMqE`). | CONFIRMS | HIGH |
| [Timeline](Atmospheric-Flight-Timeline) later patches | Dates and content of 21.1–22.3 | primary (to 22.1), index only (22.2, 22.3) | Footage after 22 Sep: `xeL7ihwRfiQ` (1 Oct), `DIYX_cIARRg` (28–30 Oct), `CHpQIex-adQ` (5 Dec). None shows a patch-specific change. | NO EVIDENCE-SEEN | — |

### 3.2 Planets, zones and airspace ([Planets and airspace](Atmospheric-Flight-Planets-and-Airspace))

| finding | research claim (short) | research rank | video evidence | verdict | video conf. |
|---|---|---|---|---|---|
| F-ZONE-1 | Flight on exactly ten planets | primary / high | Flight seen on 8 of the 10: Tatooine (`77eXA6sOc6M 00:10`), Corellia (`4xNv-cZk72k 01:02`), Naboo (`ihYsL1TJxkE 00:31`), Dantooine (`TYFVMyJcd4Q 00:02`), Lok (`L1Ijx56wqVc 03:20`), Yavin 4 (`ABtW9SnQtTQ 00:00`), Endor (`y_Lrz6HIsqE 03:32`), Rori ("Narmle, Rori" card, `y_Lrz6HIsqE 00:10`). Dathomir only in a video description (`y_Lrz6HIsqE`). Talus not seen. No flight on Kashyyyk, Mustafar or other planets, and no attempt seen. | CONFIRMS (8/10 seen; none outside the list) | HIGH |
| F-ZONE-2 | Ten `<planet>_airspace` GCW categories | primary / high (existence) | GCW channel line "GCW score updated for Corellia Airspace - R:49% I:51% -> R:50% I:50%" (`ihYsL1TJxkE 01:56`, TC, 28 Aug). Weights not visible. | CONFIRMS (existence; TC) | HIGH |
| F-ZONE-3 | Planet-map title shows only that planet's airspace score while flying | primary / medium | Planet map opened in flight with a GCW contested-zone toggle and faction overlays (`4xNv-cZk72k 01:04–01:11`; `e-jW2GtEErk 00:58–01:04`). Title text unreadable. | NO EVIDENCE-SEEN | — |
| F-ZONE-4 | Kills score to matching space zone; Enter Space remaps Rori→Naboo, Talus→Corellia | primary / medium; ES-C05 high static | None. | NO EVIDENCE-SEEN | — |
| F-ZONE-5 | Restuss PvP airspace is its own rule area | see [Planets and airspace](Atmospheric-Flight-Planets-and-Airspace) | Footage over Restuss exists (`y_Lrz6HIsqE 05:48–06:23`, TC, ground-observer), but shows no rule. | NO EVIDENCE-SEEN | — |

### 3.3 Entry and exit ([Launching and landing](Atmospheric-Flight-Launching-and-Landing))

| finding | research claim (short) | research rank | video evidence | verdict | video conf. |
|---|---|---|---|---|---|
| F-LAUNCH-1 | Launch from SCD radial "Launch Ship" or toolbar | primary / high | **Radial:** "Launch Ship" on the datapad ship-control-device radial: `FTf6BWcCtFM 00:06` (HIGH), `ihYsL1TJxkE 00:02` ("6) Launch Ship", HIGH, TC), `jay7QBFWZF4 02:00` ("1) Launch Ship", HIGH, live), `4xNv-cZk72k 00:07` (MED), `e-jW2GtEErk 00:06` (MED); radial launch without readable label in `VMKiShBwTsU 00:03`, `W3X9j41EJT0 00:05`. **Toolbar:** launch after a toolbar page change with no radial (`xeL7ihwRfiQ 00:05–00:12`, MED: no button label legible). Item order differs TC vs live (V-LAUNCH-5). | CONFIRMS | HIGH |
| F-LAUNCH-2 | From 29 Sep launch and boarding only while stationary | primary / high | Every launch seen starts from a standing avatar, before and after 29 Sep (`CHpQIex-adQ 05:08–05:13`, `xeL7ihwRfiQ 00:00–00:10`). No refused launch while moving is shown. | NO EVIDENCE-SEEN | — |
| F-LAUNCH-3 | 21.2 "ships appear slightly higher"; random-relocation bug fixed 21.2/21.3 | primary / medium | Ship appears at the avatar's x/z, a few units higher, at speed 0: +62 (`FTf6BWcCtFM 00:08`, MED, TC), +26 (`ihYsL1TJxkE 00:07`, TC), +6 (`jay7QBFWZF4 02:03`, live, before 21.2), +15 (`CHpQIex-adQ 05:14`, live, after 21.2). No relocation to a random location seen in any launch. | REFINES | HIGH |
| F-LAND-1a | Land via radial, toolbar or `/landShip` | primary / high | Airborne radial "Land Ship": `PoEm_-cgt_U 06:08` ("4) Land Ship", TC), `63vdPBLD5Us 04:20` ("1) Land Ship", live), `jay7QBFWZF4 04:58` ("1) Land Ship", live), `4xNv-cZk72k 02:12` (MED), `FTf6BWcCtFM 01:17` (MED), `e-jW2GtEErk 02:26`, `04:46`. Toolbar and `/landShip` not seen. | CONFIRMS (radial) | HIGH |
| F-LAND-1b | Placement of occupants on landing unknown (history synthesis, correction 2) | primary (gap) | Avatar placed on the ground directly beneath the hovering ship, same x and z: `PoEm_-cgt_U 06:04→06:15` (2096, 23, −4934 → 2096, 0, −4933), `63vdPBLD5Us 04:09→04:28` (4574, 74, −5495 → 4574, 61, −5495), `jay7QBFWZF4 04:58→05:05` (−696, 21, −6153 → −696, 12, −6153), `CHpQIex-adQ 05:39→05:43` (−4856, 8, 4161 → −4855, 6, 4162), `FTf6BWcCtFM 01:23` (253, 53, −4372 → 253, 28, −4372, MED). | REFINES (placement directly below the ship) | HIGH |
| F-LAND-1c | Deploy-and-store lifecycle; no proof an unoccupied ship stayed parked | primary + research gap | After landing the ship is gone and no parked hull is visible: `4xNv-cZk72k 02:21`, `PoEm_-cgt_U 06:15`, `63vdPBLD5Us 04:28–04:35`, `jay7QBFWZF4 05:05`, `e-jW2GtEErk 02:35`, `04:55`, `FTf6BWcCtFM 01:23`. | REFINES (store on land) | HIGH |
| F-LAND-2 | Landing during pending `/spacepvp*` broke those commands; fixed 22 Sep | primary / high | `/spacepvpimperial` registration seen in flight (`ABtW9SnQtTQ 02:47`), but no landing during the pending period. | NO EVIDENCE-SEEN | — |
| F-LAND-3 | Land anywhere; overland quest travel | contemporaneous + retrospective | Landings in a wilderness quest camp (`jay7QBFWZF4 05:05`), a Rebel player metropolis (`63vdPBLD5Us 04:28`), an Imperial player city (`PoEm_-cgt_U 06:15`), a Theed plaza (`CHpQIex-adQ 05:43`), starport bays (`4xNv-cZk72k 02:20`, `e-jW2GtEErk 04:55`), grass outside Coronet (`FTf6BWcCtFM 01:24`), Karma (`TYFVMyJcd4Q 01:35`). Ship used for quest travel (`jay7QBFWZF4 02:00–05:05`; `CHpQIex-adQ 05:13–05:46`). | CONFIRMS | HIGH |
| F-LAND-4 | No general landing-height limit outside Restuss (open Q5) | research inference | Landings started from 25 (`FTf6BWcCtFM`), 23 (`PoEm_-cgt_U`), 13 (`63vdPBLD5Us`), 9 (`jay7QBFWZF4`) and 2 (`CHpQIex-adQ`) world-Y units above the eventual ground point all succeeded. No landing tried from greater height. | REFINES | HIGH |

### 3.4 Entering space ([Entering space](Atmospheric-Flight-Entering-Space))

| finding | research claim (short) | research rank | video evidence | verdict | video conf. |
|---|---|---|---|---|---|
| F-SPACE-1a | Above 6000 m an ENTER SPACE button and popup | primary / high | No video reaches 6000. The highest clear reading is 504 (`ihYsL1TJxkE 00:49`). No ENTER SPACE button seen. | NO EVIDENCE-SEEN | — |
| F-SPACE-1b | Not established: forced transfer or hard ceiling | research synthesis | No transfer, prompt, ceiling or loading screen up to middle coordinate 504 (`ihYsL1TJxkE 00:49`, HIGH), 459 (`PoEm_-cgt_U 00:48`, HIGH) and about 2,500 (`ABtW9SnQtTQ 02:47`, MED). Long climbs into haze return to the ground with no transfer (`W3X9j41EJT0 02:08–03:05`; `e-jW2GtEErk 03:00–03:26`). | REFINES (no automatic transfer at least to ~500, MED to ~2,500) | HIGH / MED |
| F-SPACE-2 | 6000 m datum is world Y, not height above terrain | ES-C04 high static | The pilot HUD triplet's middle value behaves as **world Y**. It goes negative under water or ground (−3, −20 at `4xNv-cZk72k 01:20`, `01:26`, MED; −3 at `ihYsL1TJxkE 01:29`). Ground under a hover reads non-zero (hover 74 → ground 61, `63vdPBLD5Us 04:09`, `04:28`). | REFINES (the only altitude the pilot saw was world Y) | HIGH |
| F-SPACE-3 | `AtmoFlightEnterSpace` carries the selected point name | ES-C01–03 high | None. | NO EVIDENCE-SEEN | — |
| F-SPACE-4 | Snow speeder cannot use Enter Space | ES-C06 high | None. | NO EVIDENCE-SEEN | — |
| F-SPACE-5 | Popup filtered by required-command field | ES-C05 | None. | NO EVIDENCE-SEEN | — |
| F-SPACE-6 | Community code hid the Enter Space button | client-data / community code | Not applicable (2011 footage). | NO EVIDENCE-SEEN | — |
| F-SPACE-7 | Droid overload programs survive flight and Enter Space (from 29 Sep) | primary / high | Droid programs run in atmospheric flight. On 18 Sep, before the fix: "Engine power safeties over-ridden: engine power settings now at stage-three overload", then "Droid command completed. Ready for new command." (`H219qM2fMqE 00:04`). The same completion line at `ABtW9SnQtTQ 09:52`, `10:08` (17 Sep) and `DIYX_cIARRg 01:34` (28 Oct). Whether programs were later cleared cannot be seen. | REFINES | HIGH |
| F-SPACE-8 | Longer load-screen invulnerability after ship destruction (22 Sep) | primary / low | Seven ship destructions in atmospheric PvP (`ABtW9SnQtTQ 02:36`, `04:05`, `04:56`, `05:32`, `08:40`, `10:16`, `10:52`), but the respawn and load screen are edited out. | NO EVIDENCE-SEEN | — |

### 3.5 Flight model, speeds, altitudes, collision ([Flight model and speeds](Atmospheric-Flight-Flight-Model-and-Speeds))

| finding | research claim (short) | research rank | video evidence | verdict | video conf. |
|---|---|---|---|---|---|
| F-FLY-1 | Terrain impact damages the ship (mass and speed are dependencies) | primary / high | Terrain strikes reduce **shields only**: 100→91 % (`PoEm_-cgt_U 02:10–02:12`, TC); again 100→91 % (`PoEm_-cgt_U 03:38–03:40`, MED); 100→93 % at contact speed 167 (`jay7QBFWZF4 04:11–04:12`, live); 97→82 % on a faster dive (`jay7QBFWZF4 04:23–04:24`); "dinged my forward shields" (`CHpQIex-adQ 05:35`, MED). Armor, Systems and Chassis stay 100 %. No destruction or forced exit. Narrator: "I'm taking collision damage!" (`jay7QBFWZF4 04:14–04:27`, MED). Larger loss on the faster approach fits speed dependence (LOW). | CONFIRMS | HIGH |
| F-FLY-2 | Terrain collision separate from buildings and objects; lead "little or no object collision" | retrospective lead | Ship flies straight through Jabba's Palace walls and door (`jay7QBFWZF4 10:50–11:12`, live). Hulls sink into the Mos Eisley street and overlap other ships (`g97RVEp1t6Q 00:55–00:59`, `01:05`, `01:20–01:22`, live launch day). But some contacts give a flash or bounce (`L1Ijx56wqVc 02:42`, MED; `FTf6BWcCtFM 00:49`; `e-jW2GtEErk 04:12–04:13`, MED), and one TC building trapped the ship for about 16 s (`PoEm_-cgt_U 05:06–05:22`). | REFINES (mostly pass-through; inconsistent) | HIGH |
| F-FLY-3 | No atmosphere-specific physics (fuel, wind, stall, speed multiplier) | research absence | Hover at 0 speed with no sinking or stall everywhere (V-FLY-1). Indefinite inverted flight (V-FLY-4). The Scyk's atmospheric top speed reads 427 (`jay7QBFWZF4 02:08`), the same as a starter fighter in space (`opSVRyXc8sU 10:16`). Both close on waypoints at about 41–42 m/s (`jay7QBFWZF4 03:20–03:34`; `opSVRyXc8sU 10:16–10:21`, MED). | CONFIRMS (supports flight limits identical to space) | HIGH |
| F-FLY-4 | Occasional rubber-banding (fixed 22 Sep) | primary / medium | Small drift while showing speed 0 (`ihYsL1TJxkE 00:10–00:15`: 3612, 31, −4792 → 3601, 30, −4788). Packet loss up to 10 % on a ground observer (`pRpFleBLBjc 00:20`). No clear rubber-band snap. | NO EVIDENCE-SEEN | — |
| F-FLY-5 | Published numbers: 6000, 500, 150, 250–500, 32 m | primary | None of these thresholds is reached or tested. | NO EVIDENCE-SEEN | — |
| F-FLY-6 | HUD radar shows elevation above terrain (from 10 Nov) | primary, client-only | The only post-10-Nov atmospheric video shows the usual coordinate triplet and "no separate height-above-ground label" (`CHpQIex-adQ 05:21–05:27`, MED; 1280×720 and fog-obscured). | NO EVIDENCE-SEEN | MED |
| F-FLY-7 | GU21 added a Disable Fog option and a Viewing Distance reminder | primary | Graphics Options opened in flight; "Disable Fog" is ticked and terrain and trees appear and vanish with it; "Viewing Distance" and "Field Of View" sliders are visible (`ABtW9SnQtTQ 00:16–00:26`). | CONFIRMS | HIGH |
| F-FLY-8 | No numeric flight speeds survive | primary (absence) | Displayed speeds per ship plus calibration: displayed value ≈ 10 × m/s (V-FLY-5, V-FLY-6). | REFINES | HIGH (readouts) / MED (calibration) |

### 3.6 Ships allowed ([Ships and crew](Atmospheric-Flight-Ships-and-Crew))

| finding | research claim (short) | research rank | video evidence | verdict | video conf. |
|---|---|---|---|---|---|
| F-SHIP-1 | Any datapad ship could launch; POB ships carry passengers, others gunners | primary / high | At least 16 chassis types flown (V-SHIP-1), from starter fighters to the YT-1300, YT-2400 and Luxury Yacht POBs. The pilot walking inside a flying POB is seen (`Zdqxid-oCGU 02:31`). Passengers and gunners from other players are not shown. | CONFIRMS (any ship) | HIGH |
| F-SHIP-2 | Snow speeder excluded from Enter Space | ES-C06 | None. | NO EVIDENCE-SEEN | — |
| F-SHIP-3 | No profession or Master Pilot unlock | research synthesis | Level 23 character flies a Scyk Light Fighter (`jay7QBFWZF4 02:00`). Level 34 character flies "my starter vessel" (`CHpQIex-adQ 06:38`). | CONFIRMS | HIGH |
| F-SHIP-4 | Gunship vs non-gunship mattered to turrets | primary | None (no turrets). | NO EVIDENCE-SEEN | — |
| F-SHIP-5 | Ship size mattered at Restuss | primary | None. | NO EVIDENCE-SEEN | — |

### 3.7 Passengers and crew ([Ships and crew](Atmospheric-Flight-Ships-and-Crew))

| finding | research claim (short) | research rank | video evidence | verdict | video conf. |
|---|---|---|---|---|---|
| F-CREW-1 | `/inviteShip` invites passengers or gunners | primary / high | Only the existing Starship Terminal "Invite" button (`CHpQIex-adQ 06:34`) and narration about multiplayer ships (`CHpQIex-adQ 06:33–06:38`). Two group members fly separate ships (`CHpQIex-adQ 05:15–05:25`). | NO EVIDENCE-SEEN | — |
| F-CREW-2 | Leave by `/escapePod` or hatch | primary / high | "Leave Ship Station" moves the pilot inside the POB, not out of it (`Zdqxid-oCGU 02:30`). An ejection countdown during combat (`ABtW9SnQtTQ 04:04`, MED) has no visible trigger. | NO EVIDENCE-SEEN | — |
| F-CREW-3 | Owners remove crew with `/kickFromShip` | primary / high | None. | NO EVIDENCE-SEEN | — |

### 3.8 Commands, UI and controls ([HUD and UI](Atmospheric-Flight-HUD-and-UI))

| finding | research claim (short) | research rank | video evidence | verdict | video conf. |
|---|---|---|---|---|---|
| F-UI-1 | 38-name client whitelist (27 space, 2 ground, 9 client-only incl. `openCloseWings`, `boosterToggle`, `weaponGroupAssignment`, `waypointAutopilot`, `throttle`, `matchSpeed`) | client-data / high; A | Listed commands seen working in flight: S-foils open and close (`77eXA6sOc6M 00:18–00:20`, `00:30–00:33`); booster ("Booster energy depleted.", `77eXA6sOc6M 00:45`, `PoEm_-cgt_U 00:50`, `ABtW9SnQtTQ 06:12`); weapon groups ("Group 1 activated." `77eXA6sOc6M 00:20` MED; "Group 1 selected." `PoEm_-cgt_U 04:40`); autopilot ("Autopilot Engaged." / "Autopilot Disengaged.", `ihYsL1TJxkE 02:10`, TC); throttle (all). An unlisted command is refused: `/find shuttleport` → "You cannot Find while Piloting a Ship." (`PoEm_-cgt_U 02:28–02:30`, TC). `/wp start here` succeeded (`PoEm_-cgt_U 02:54–02:58`, TC). Client windows also work (V-UI-5). | REFINES | HIGH |
| F-UI-2 | Ground targeting of ships (10 Nov) | primary | None after 10 Nov. | NO EVIDENCE-SEEN | — |
| F-UI-3 | Turrets in TAB/T targeting; Chassis % in target window (13 Oct) | primary; low (client-dependent) | Ship-target window with Shields/Armor/Systems/Chassis in atmosphere (`4xNv-cZk72k 01:42–01:50`, TC) but no turret. | NO EVIDENCE-SEEN | — |
| F-UI-4 | Cockpit offset of previous ship (fixed 29 Sep) | primary, client-only | Cockpit views exist (`VMKiShBwTsU 00:08`; `ihYsL1TJxkE 00:07`; `jCcLKlx4xW8 03:56`), but no ship switch is filmed. | NO EVIDENCE-SEEN | — |
| F-UI-5 | Fire Missile at Ground key (22.2) | secondary + A | None. | NO EVIDENCE-SEEN | — |
| F-UI-6 | Only the shutdown client can do Enter Space / fire-at-ground | A/B | None. | NO EVIDENCE-SEEN | — |

### 3.9 Combat ([Weapons and air-to-ground combat](Atmospheric-Flight-Weapons-and-Air-to-Ground-Combat))

| finding | research claim (short) | research rank | video evidence | verdict | video conf. |
|---|---|---|---|---|---|
| F-CMB-1 | Every ship PvP form works in flight, incl. `/spacepvpimperial` | primary / high | Factional atmospheric PvP on live Starsider, 17 Sep: "Your allegiance with the Imperial Navy has been registered. You can now accelerate freely…" (`ABtW9SnQtTQ 02:47`); "Your PVP Status has been changed to Overt" (`03:00`, MED); missile range and lock messages; seven destructions; GCW points and "Chronicle Relic: PvP Kill" (`09:24`, `10:20`, MED). Air battle in a live roleplay event (`DIYX_cIARRg 00:56–03:22`). Duel, guild war and bounty not seen. | CONFIRMS (factional) | HIGH |
| F-CMB-2 | SF ship grants factional presence; War Terminal listing | primary / medium | "Your Special Forces status will start in 15 seconds." after registering in flight (`ABtW9SnQtTQ 02:47`). Also "Registering the ship's allegiance as Special Forces with the Imperial Navy." (`08:52`, MED). Presence not shown. | REFINES (SF in flight; 15 s delay) | HIGH |
| F-CMB-3 | Factional atmospheric kills score to space zone and (21.6) airspace | primary / medium | "You have been awarded 420 GCW Points for defeating…" (`ABtW9SnQtTQ 09:24`, MED) and "…440 GCW Points…" (`10:20`, MED) after atmospheric kills. Category not shown. | REFINES (GCW points paid; category unknown) | MED |
| F-TUR-1 | Ship guns damage invasion turrets within 500 m | primary / medium | None (no turret footage). | NO EVIDENCE-SEEN | — |
| F-TUR-2 | Turrets fire chaff-able missiles back | primary / high | None. | NO EVIDENCE-SEEN | — |
| F-TUR-3 | Turret missile choice; space bombs vs gunships from 20 Oct | primary / medium | None. | NO EVIDENCE-SEEN | — |
| F-TUR-4 | Turret target preference | primary / low | None. | NO EVIDENCE-SEEN | — |
| F-TUR-5 | Neutrals become PvE helpers | primary / high | None. | NO EVIDENCE-SEEN | — |
| F-RAT-1 | Rats and womp rats as gunnery targets; Ship Gun Mastery | primary / medium | None. | NO EVIDENCE-SEEN | — |
| F-AG-1 | Air↔ground PvP with all rewards (from 10 Nov) | primary / high | Before 21.6, ship fire at the ground was cosmetic. Bolts hit around a ground observer whose counters stay "Total Taken: 0" (`9OvbZsH7xAg 00:22–00:26`, TC). Narrator: "I can shoot. I don't think the shooting does anything. It makes pretty effects." (`jay7QBFWZF4 02:55–03:05`, live). Nothing after 10 Nov. | CONFIRMS (start-date side only: no air-to-ground effect before 21.6) | HIGH |
| F-AG-2 | 500 m range; not into battlefields | primary / high | None. | NO EVIDENCE-SEEN | — |
| F-AG-3 | Ship guns can't target vehicles/mounts/pets, can hit riders | primary / high | None. | NO EVIDENCE-SEEN | — |
| F-AG-4 | Final ship-gun damage to characters (energy, armour, +35 %) | primary / medium | None. | NO EVIDENCE-SEEN | — |
| F-AG-5 | Ship-speed gate on player hits removed 22 Nov | primary / high | None. | NO EVIDENCE-SEEN | — |
| F-LCH-1 | Shoulder-fired launcher, vendors | primary / medium | None. | NO EVIDENCE-SEEN | — |
| F-LCH-2 | Loading missile packs; Commando-only space bombs | primary / high | None. | NO EVIDENCE-SEEN | — |
| F-LCH-3 | Warm-up 2–3 s, cooldowns | primary / high | None. | NO EVIDENCE-SEEN | — |
| F-LCH-4 | ×1.85 overload, combat spam | primary / high | None. | NO EVIDENCE-SEEN | — |
| F-LCH-5 | "personal pack of high yield ordnance" lead | unresolved | None. | NO EVIDENCE-SEEN | — |
| F-BOMB-1 | Pilot fires space bombs at ground (22.2) | secondary / medium | None. "KABOOOM!" at `W3X9j41EJT0 03:10–03:12` (16 Sep) is an editorial caption over a flash, cut before any outcome, and predates 22.2. | NO EVIDENCE-SEEN | — |

### 3.10 Restuss, NPCs, bugs, accounts, community history ([Planets and airspace](Atmospheric-Flight-Planets-and-Airspace), [Bugs, NPCs and player accounts](Atmospheric-Flight-Bugs-NPCs-and-Player-Accounts), [Community history](Atmospheric-Flight-Community-History))

| finding | research claim (short) | research rank | video evidence | verdict | video conf. |
|---|---|---|---|---|---|
| F-RES-1 | 29 Sep minimum altitude in Restuss, size-proportional | primary / medium | Only pre-rule TC footage of a large gunship low over the Restuss ruins (`y_Lrz6HIsqE 05:52–06:23`). | NO EVIDENCE-SEEN | — |
| F-RES-2 | 10 Nov exemptions, 150 m SF landing, no `/spacepvp*` | primary / medium–high | None. | NO EVIDENCE-SEEN | — |
| [Bugs, NPCs and player accounts](Atmospheric-Flight-Bugs-NPCs-and-Player-Accounts) no NPC pilots | No NPC atmospheric pilots or missions documented | research absence | No identified NPC aircraft in 24 atmospheric videos. Capital-ship silhouettes in planetary skies never move independently or engage (V-NPC-1). | CONFIRMS | HIGH |
| [Bugs, NPCs and player accounts](Atmospheric-Flight-Bugs-NPCs-and-Player-Accounts) quest travel | Ships used for ordinary quest travel | contemporaneous | Jabba's Palace quest run (`jay7QBFWZF4 02:00–05:05`). Bunker-to-Theed quest hand-in (`CHpQIex-adQ 05:13–06:03`). | CONFIRMS | HIGH |
| [Bugs, NPCs and player accounts](Atmospheric-Flight-Bugs-NPCs-and-Player-Accounts) Death Star over Endor | Wookieepedia: GU21 added Death Star II to Endor's night sky | secondary, unsourced | Endor night flight shows stars, cloud and a moon; no Death Star identified (`y_Lrz6HIsqE 03:29–03:52`, TC, montage). | NO EVIDENCE-SEEN | MED |
| [Bugs, NPCs and player accounts](Atmospheric-Flight-Bugs-NPCs-and-Player-Accounts) SOE testimony | Shortcuts accepted: travel disruption, access to unintended areas, visual problems seeing terrain from above | community relay, medium | Terrain gaps and cut-off patches seen from above (`CHpQIex-adQ 05:13.68`; `xeL7ihwRfiQ 00:11`, MED). Camera through the plaza reveals water underneath (`H219qM2fMqE 00:41–00:42`). Flight through Jabba's Palace (`jay7QBFWZF4 10:50–11:12`). Flight below the water surface (`4xNv-cZk72k 01:19–01:30`, MED). | CONFIRMS | HIGH |
| Community `atmo` branch: visibility | Ordinary outsiders can't see ground-scene ships: a defect of the community prototype, not an SOE bug | audit of the community branch | In 2011 pedestrians saw ships: `9OvbZsH7xAg 00:07–00:14`, `00:25` (TC); `pRpFleBLBjc 00:19–00:24`, `00:34` (two ships at once, TC); `g97RVEp1t6Q 00:11–02:57` (many ships among pedestrians, live); `y_Lrz6HIsqE 05:52–06:23`. Ground radar tracked the flyby (`pRpFleBLBjc 00:34–00:36`). | CONFIRMS | HIGH |
| Community prototype: player-city objects vanish, buildings disappear | prototype symptoms (community reports) | community | Player-city buildings render normally from the air (`63vdPBLD5Us 00:00–04:05`; `L1Ijx56wqVc 00:00–03:25`; `H219qM2fMqE 01:03–02:51`). Only ordinary late pop-in is seen (V-ENV-3). | CONFIRMS (community-prototype-only) | MED |
| Community prototype: invisible-but-collidable buildings; objects lost after 10–20 s | prototype symptoms (community reports) | community | Not observed. | NO EVIDENCE-SEEN | — |
| Community branch test, Dec 2024: boosters and S-foils unavailable | community report | community | Boosters and S-foils worked in 2011 (`77eXA6sOc6M 00:18–00:45`; `PoEm_-cgt_U 00:46–00:54`; `ABtW9SnQtTQ 06:12`). | CONFIRMS (gap is in the community branch only) | HIGH |
| [Bugs, NPCs and player accounts](Atmospheric-Flight-Bugs-NPCs-and-Player-Accounts) Lianorm Telegraph | Crowds at Mos Eisley | contemporaneous | Launch-day crowd of ships at Mos Eisley (`g97RVEp1t6Q 00:11–02:57`). | CONFIRMS | HIGH |
| [Bugs, NPCs and player accounts](Atmospheric-Flight-Bugs-NPCs-and-Player-Accounts) video g97RVEp1t6Q | "One repeated evidence lead, not two" | lead | Now reviewed. It is an edited compilation of launch-day mishaps on Starsider in Mos Eisley, recorded from the ground; its value is the observer view and the absence of collision. | REFINES | HIGH |
| [Community history](Atmospheric-Flight-Community-History) / C9 custom thresholds | Custom 1000/1500 m transitions, +200 m launch, 5000 m auto entry are not SOE's | research synthesis | No transfer at 504 (HIGH) or about 2,500 (MED). Launch offsets +6 to +62. | CONFIRMS | HIGH / MED |
| [Community history](Atmospheric-Flight-Community-History) / C10 Master Pilot | Custom Master Pilot unlock is not 2011 | research synthesis | Level 23 pilot (`jay7QBFWZF4 02:00`). | CONFIRMS | HIGH |


---
## 4. New video-only findings

These are behaviours that [Timeline](Atmospheric-Flight-Timeline) does not state, or states only as an unknown. They are grouped under the research's topic headings. Each finding has a rank (V-A / V-B / V-C, defined in section 1) and an agreement count. The count is the number of **independent uploaders** whose videos agree. Same-uploader or same-session videos are listed but counted once. "(TC)" marks Test Center-only support. "(live)" marks support from live-era footage.

### 4.1 Planets, zones and airspace ([Planets and airspace](Atmospheric-Flight-Planets-and-Airspace))

| ID | observation | supporting videos (time) | indep. | rank |
|---|---|---|---|---|
| V-ZONE-1 | **City region messages fire in flight, and no city is a no-fly zone.** Flying over a city boundary prints the same "You have entered X (type, specialisation, alignment)." / "You have left X." lines as on foot. Ships flew low over NPC cities (Mos Eisley, Mos Entha, Mos Espa, Coronet, Tyrena, Theed, Argos (TC), Karma) and player cities (Amber Plains/Ridge, High Charity, FIGHT HQ, Fisherman's Wharf, Prometheus, Imperia Tiberius, Libria, River Haven Freeport, Korteriggioni), and landed in several. Nothing refused entry or pushed the ship out. | `77eXA6sOc6M 00:10`, `00:25`, `01:00`; `4xNv-cZk72k 01:02`, `01:51`; `FTf6BWcCtFM 00:22`, `01:02`, `01:16`; `PoEm_-cgt_U 00:46`, `03:11`; `ihYsL1TJxkE 00:31`, `02:10`; `63vdPBLD5Us 04:20` (chat log); `jay7QBFWZF4 03:38`, `03:46`, `10:50`; `xeL7ihwRfiQ 00:30–00:40`; `DIYX_cIARRg 00:20–03:30`; `CHpQIex-adQ 05:28`; `e-jW2GtEErk` (many) | 10 | V-A |
| V-ZONE-2 | **Player-city welcome messages fire for a flying pilot.** Examples: "City(Amber Plains) Message: Welcome to Amber" (`63vdPBLD5Us 04:10`); "Welcome to Prometheus,founded 3rd May 2005. Mayor Ziso" (`L1Ijx56wqVc 03:20`); the Tib welcome (`H219qM2fMqE 00:04`); "Welcome to Libria, the City of the Future!" (`DIYX_cIARRg`); "City(High Charity) Message: Welcome to Fort Orton…" (`jay7QBFWZF4 03:38`, MED); "City(FIGHT HQ) Message: Welcome To FIGHT" (`jay7QBFWZF4 10:50`). | as listed | 5 | V-A |
| V-ZONE-3 | **The planet map and its GCW contested-zone layer open in flight.** The map is in-world, not a separate airspace map. The overlay toggle reads "Show GCW Contested Zones" / "Galactic Civil War Contested Zone". | `4xNv-cZk72k 01:04–01:11` (TC); `e-jW2GtEErk 00:58–01:04` (TC, MED) | 2 (TC) | V-B |
| V-ZONE-4 | **"Corellia Airspace" is a named GCW region in the GCW channel** with a Rebel/Imperial percentage (`R:49% I:51% -> R:50% I:50%`). Region names use the form "<Planet> Airspace". | `ihYsL1TJxkE 01:56` (TC) | 1 | V-B |
| V-ZONE-5 | **Ships flew into PvP-heavy ground areas with no gate**: over the Restuss ruins (TC, before the 29 Sep floor) and around the Great Massassi Temple on Yavin 4 (live, 17 Sep). | `y_Lrz6HIsqE 05:48–06:23`; `ABtW9SnQtTQ 00:00–10:57` | 2 | V-B |

### 4.2 Entry (launch) and exit (landing) ([Launching and landing](Atmospheric-Flight-Launching-and-Landing))

| ID | observation | supporting videos (time) | indep. | rank |
|---|---|---|---|---|
| V-LAUNCH-1 | **Launch is instant, with no load screen.** The avatar is replaced by the airborne ship in 0.2–0.6 s. Contrast space launch from a terminal, which shows a loading screen (`opSVRyXc8sU`, see V-SPACE-2). | `FTf6BWcCtFM 00:08.0→00:08.6`; `TYFVMyJcd4Q 00:12.70→00:12.90`; `W3X9j41EJT0 00:07.5`; `4xNv-cZk72k 00:10`; `jay7QBFWZF4 02:00→02:04`; `CHpQIex-adQ 05:13→05:14.35` | 6 | V-A |
| V-LAUNCH-2 | **The new ship spawns hovering at speed 0, at the avatar's x/z and a few units higher.** Measured offsets in world Y: +62 (`FTf6BWcCtFM 00:08`, 307/20/−5027 → 307/82/−5027, MED, TC); +26 (`ihYsL1TJxkE 00:02→00:07`, 3612/5 → 3612/31/−4792, TC); +6 (`jay7QBFWZF4 02:00→02:04`, −5855/90/−6196 → −5855/96/−6196, live); +15 (`CHpQIex-adQ 05:13→05:14`, −4532/10/3655 → −4532/25/3655, live after 21.2). `TYFVMyJcd4Q 00:13–00:19` shows Y climbing 0 → 13 → 28 → 57 → 69 → 83 as the pilot throttles up (MED). | as listed | 4 | V-A |
| V-LAUNCH-3 | **No starport is needed to launch.** Launches seen from open grassland (`FTf6BWcCtFM 00:00`), the desert outside Jabba's Palace (`jay7QBFWZF4 02:00`), a meadow by the Mummer bunker (`CHpQIex-adQ 05:13`), beside a building in Karma (`TYFVMyJcd4Q 00:12`), a courtyard (`W3X9j41EJT0 00:02`), a mining outpost (`xeL7ihwRfiQ 00:05`) and open terrain (`e-jW2GtEErk 00:02–00:11`). Launches from starports also work: Mos Eisley bay (`ihYsL1TJxkE 00:02`; `PoEm_-cgt_U 00:00`), Coronet bay (`4xNv-cZk72k 00:06`). In TC chat: "and oh yeah, you can launch from the starports" (`pRpFleBLBjc`, HIGH; `9OvbZsH7xAg`, MED). | as listed | 9 | V-A |
| V-LAUNCH-4 | **A ship launched in a starport bay rises vertically out of the pit.** | `VMKiShBwTsU 00:08–00:12` (MED); `ihYsL1TJxkE 00:07–00:15`; `PoEm_-cgt_U 00:00–00:30` | 3 (TC) | V-A |
| V-LAUNCH-5 | **The ship-control-device radial changed between TC and live.** TC order: "View Components, Examine, Destroy, Rename Ship, [Store Ship MED / Deed Ship], Launch Ship". `FTf6BWcCtFM 00:06`: "Store Ship" (MED) before "Launch Ship". `ihYsL1TJxkE 00:02`: "1) View Components 2) Examine 3) Destroy 4) Rename Ship 5) Deed Ship 6) Launch Ship". Live order: "1) Launch Ship 2) View Components 3) Examine 4) Destroy" (`jay7QBFWZF4 02:00`). Airborne radial: TC "1) Examine 2) Destroy 3) Rename Ship 4) Land Ship" (`PoEm_-cgt_U 06:08`); live "1) Land Ship 2) Examine 3) Destroy 4) Rename Ship" (`63vdPBLD5Us 04:20`; `jay7QBFWZF4 04:58`). On live the launch and land action moved to the top. | as listed | 2 TC + 2 live | V-A |
| V-LAUNCH-6 | **Launch from a toolbar button** (toolbar page changed, no radial visible). Button label not legible. | `xeL7ihwRfiQ 00:05–00:12` | 1 | V-C |
| V-LAND-1 | **Landing is a 5-second countdown, one line per step, "Please remain still."** Lines appear for 5, 3, 2, 1 (sometimes 4). At the end the avatar appears on foot and the ship disappears. | `4xNv-cZk72k 02:15–02:20`; `FTf6BWcCtFM 01:18–01:23`; `PoEm_-cgt_U 06:09–06:15`; `63vdPBLD5Us` log 08:42:59–08:43:02; `jay7QBFWZF4 05:00–05:05`; `CHpQIex-adQ` log 16:58:08–16:58:11; `e-jW2GtEErk 02:26–02:36`; `ihYsL1TJxkE 00:31` (chat) | 7 | V-A |
| V-LAND-2 | **The countdown wording changed from "eject" (TC) to "land" (live).** TC: "You will eject in N seconds. Please remain still." (`4xNv-cZk72k 02:15`; `FTf6BWcCtFM 01:18`; `PoEm_-cgt_U 06:09`; `ihYsL1TJxkE 00:31`). Live: "You will land in N seconds. Please remain still." (`63vdPBLD5Us 04:22`; `jay7QBFWZF4 05:00`; `CHpQIex-adQ 05:36`). One live "eject" line came mid-combat a second before the ship was destroyed (`ABtW9SnQtTQ 04:04`, MED), so "eject" may have survived as the wording for a different path (V-LAND-6). | as listed | 4 TC + 3 live | V-A |
| V-LAND-3 | **Live chat logs skip the "4" line and run fast.** `63vdPBLD5Us` in-game clock: 5 at 08:42:59, 3 at 08:43:00, 2 at 08:43:01, 1 at 08:43:02. `CHpQIex-adQ`: 5 at 16:58:08, 3 at 16:58:10, 1 at 16:58:11. `jay7QBFWZF4 05:00–05:04`: 5/3/2/1. The "5…1" span is 3 s by the clock in both stamped logs. TC footage shows a 4 line (`4xNv-cZk72k 02:16`, MED) and about 5–6 s of playback (`FTf6BWcCtFM 01:18–01:23`; `PoEm_-cgt_U 06:09–06:15`). | as listed | 3 | V-A |
| V-LAND-4 | **The avatar is set down directly below the ship (same x/z within 1 unit) on the ground or floor.** Drops in world Y: −23 (`PoEm_-cgt_U 06:04→06:15`), −13 (`63vdPBLD5Us 04:09→04:28`), −9 (`jay7QBFWZF4 04:58→05:05`), −2 (`CHpQIex-adQ 05:39→05:43`), −25 (`FTf6BWcCtFM 01:23`, MED). In a starport the avatar lands on the bay floor; radar reads "Tyrena 128 m" (`4xNv-cZk72k 02:20`). | as listed | 5 | V-A |
| V-LAND-5 | **The ship slows to 0 during the countdown.** Landing was started while hovering in every case. `FTf6BWcCtFM 01:18–01:22`: speed 59 → 0. Hover before landing in `4xNv-cZk72k 02:02`, `jay7QBFWZF4 04:58`, `CHpQIex-adQ 05:35–05:39`, `63vdPBLD5Us 03:57–04:05`. No landing at speed is shown. | as listed | 5 | V-A |
| V-LAND-6 | **An "eject" countdown can start during combat on live.** "You will eject in 5 seconds. Please remain still." appears at 04:04, and the ship is destroyed at 04:05. The trigger is not visible. | `ABtW9SnQtTQ 04:04` (MED) | 1 | V-C |
| V-LAND-7 | **Landing works inside starports and on built-up ground.** The N-1 descended into the round Mos Espa/Eisley-type starport and landed inside it (`e-jW2GtEErk 04:34–04:55`, TC). A landing in the Tyrena bay (`4xNv-cZk72k 02:20`, TC). A landing in a Theed plaza (`CHpQIex-adQ 05:43`, live). A landing in a player metropolis (`63vdPBLD5Us 04:28`, live). | as listed | 4 | V-A |

### 4.3 Entering space ([Entering space](Atmospheric-Flight-Entering-Space))

| ID | observation | supporting videos (time) | indep. | rank |
|---|---|---|---|---|
| V-SPACE-1 | **No automatic transfer, ceiling, warning or prompt was seen in any climb.** Highest clear world-Y readings: 504 (`ihYsL1TJxkE 00:49`, YT-1300), 459 (`PoEm_-cgt_U 00:48`, Adv. X-Wing), 439 (`ABtW9SnQtTQ 02:28`). About 2,500 (`ABtW9SnQtTQ 02:47`, MED) and about 1,800 (`03:40`, MED). Long climbs into haze and back with no transfer: `W3X9j41EJT0 02:08–03:05` ("Going Up…" / "Coming Down…"); `e-jW2GtEErk 03:00–03:26`. | as listed | 4 | V-A |
| V-SPACE-2 | **Comparison: going to space through a terminal used a loading screen, unlike atmospheric launch** (V-LAUNCH-1). Space-side strings: "(You must complete the mission before leaving this sector.)" and the loading tip "You can autopilot to waypoints in your datapad…". These are space-only and are not atmospheric evidence. | `opSVRyXc8sU` (space) | 1 | V-B |
| V-SPACE-3 | **Comparison (space): sublight boundary message.** "You are nearing the effective limitations of your sublight engine. Please navigate closer to the core of the system or engage your hyperdrive." The atmospheric videos show no equivalent edge-of-map warning. | `X9hTOnH_EfI 00:50`, `16:27` (space) | 1 | V-B |

### 4.4 Flight model, speeds, altitudes ([Flight model and speeds](Atmospheric-Flight-Flight-Model-and-Speeds))

| ID | observation | supporting videos (time) | indep. | rank |
|---|---|---|---|---|
| V-FLY-1 | **Ships can hover at speed 0 indefinitely and rotate in place.** There is no stall, sink or gravity. | `_tNybHfEa0I 00:23–00:26` (anomaly); `77eXA6sOc6M 01:12–01:19` (3045/138/2267, rotating); `PoEm_-cgt_U 00:00–00:20`, `01:32`, `06:04`; `4xNv-cZk72k 02:02–02:12`; `ABtW9SnQtTQ 00:16–00:26`, `06:36–06:44` (−2463/483/−3183); `63vdPBLD5Us 03:57–04:05`; `xeL7ihwRfiQ 00:41–00:52` (rotating); `CHpQIex-adQ 05:35–05:39`; `DIYX_cIARRg 03:26–03:36`; `e-jW2GtEErk 00:12–00:22`, `02:22–02:26`; `H219qM2fMqE 00:00–00:39`; `Zdqxid-oCGU 02:20–04:36` | 11 | V-A |
| V-FLY-2 | **Displayed top speeds by ship** (HUD speed number, normal maximum unless marked boost): Scyk Light Fighter **427** (`jay7QBFWZF4 02:08`, `04:23`); starter fighter **475** (`CHpQIex-adQ 05:20`); Eta-2 about **910** (`TYFVMyJcd4Q 00:19`, MED); TIE type about **935** (`xeL7ihwRfiQ 00:30`); YT-1300 **944** (`ihYsL1TJxkE 00:20–00:50`); Advanced X-Wing **839**, boost **1253** (`PoEm_-cgt_U 00:46–00:52`); X-wing **1051**, boost **1209** (`77eXA6sOc6M 00:30`, `00:39–00:42`); A-Wing about **990–1050** (`4xNv-cZk72k 00:59`; `FTf6BWcCtFM 01:00`); YT-2400 about **1190–1225** (`DIYX_cIARRg 00:20–00:50`); TIE Interceptor **1525** (boost; normal about 768–774) (`ABtW9SnQtTQ 00:00–00:10`, `01:40`, `02:28`); Luxury Yacht cruising at **241** (`L1Ijx56wqVc 03:20`). Space comparison: starter fighter **427** in space (`opSVRyXc8sU 10:16`); ARC-170 665 / 1014 / 744 (`X9hTOnH_EfI`). | as listed | 11 | V-A |
| V-FLY-3 | **The HUD speed number is about 10 × metres per second.** Measured by waypoint distance or coordinate change: 427 → about 42 m/s (2853 → 2265 m in 14 s, `jay7QBFWZF4 03:20–03:34`); 475 → about 46 m/s (568 → 383 m in 4 s, `CHpQIex-adQ 05:21–05:25`); 944 → about 91 m/s (912 m in 10 s, `ihYsL1TJxkE 02:10–02:20`, MED); 839 → about 82 m/s (493 units in 6 s, `PoEm_-cgt_U 01:06–01:12`, MED); 1253 → about 129 units/s (`PoEm_-cgt_U 00:46–00:48`, MED); 241 → 23.3 units/s (`L1Ijx56wqVc 03:20–03:25`, MED). In space, 427 → about 41 m/s (`opSVRyXc8sU 10:16–10:21`, MED). The same scale in atmosphere and space supports flight limits identical to space. | as listed | 5 | V-B |
| V-FLY-4 | **Full rolls and sustained inverted flight, with no auto-levelling.** A yacht rolled inverted at speed 0 stayed inverted for over a minute while its pilot walked inside (`Zdqxid-oCGU 04:24–05:54`). | `Zdqxid-oCGU 00:28–00:44`, `04:24–05:54`; `e-jW2GtEErk 01:40–01:50`; `MRZYa517StQ 00:30–00:36`, `01:11–01:30`; `jCcLKlx4xW8 03:20–03:28` (near-vertical bank); `g97RVEp1t6Q 01:11–01:19` (yachts on end) | 4 | V-A |
| V-FLY-5 | **Booster: separate reserve, depletion message, fall back to normal top speed, then recharge.** The reserve gauge (lower left) drains under boost: about 1980 → 0 (`77eXA6sOc6M 00:39–00:45`); 383 → 141 (`PoEm_-cgt_U 00:46–00:50`). Then "Booster energy depleted." appears and speed falls 1253 → 938 → 839 (`PoEm_-cgt_U 00:50–00:54`). The reserve recharges 135 → 497 → 632 (`PoEm_-cgt_U 00:54–01:10`) and to 148 by `77eXA6sOc6M 00:48`. Live: "Booster energy depleted." at `ABtW9SnQtTQ 06:12`, `09:40`, `10:08`, `10:24`. Space comparison: `X9hTOnH_EfI`. | as listed | 3 | V-A |
| V-FLY-6 | **X-wing S-foils open and close in atmosphere.** | `77eXA6sOc6M 00:18–00:20` (open), `00:30–00:33` (fold); ground view of foils open `9OvbZsH7xAg 00:07–00:14`, `pRpFleBLBjc 00:34` | 2 (TC) | V-B |
| V-FLY-7 | **Ships can fly below the ground and water surface.** World Y goes negative: −3 and −20 under water (`4xNv-cZk72k 01:19–01:30`, MED); −3 with terrain cutting through the view (`ihYsL1TJxkE 01:28–01:32`). The camera went under the plaza and showed water beneath (`H219qM2fMqE 00:41–00:42`). The camera was below water level as the transition occurred (`xeL7ihwRfiQ 00:11`, MED). | as listed | 4 | V-B |
| V-FLY-8 | **Ships pass through most buildings, walls, trees and other ships.** Through Jabba's Palace walls (`jay7QBFWZF4 10:50–11:12`: "Apparently Jabba's Palace is an illusion"). Hulls in the Mos Eisley street and overlapping each other with no reaction (`g97RVEp1t6Q 00:55–00:59`, `01:05`, `01:20–01:22`). Through trees (`y_Lrz6HIsqE 03:40–03:44`, `04:08–04:14`, `04:50–04:54`; `ABtW9SnQtTQ 10:38–10:50`; `_tNybHfEa0I 01:09–01:16`). Clipping into grass while inverted (`MRZYa517StQ 01:22`). Viewer comment "sad u can fly threw buildings" and uploader reply "Yea" (`y_Lrz6HIsqE`, comments). | as listed | 5 | V-A |
| V-FLY-9 | **But object contact was inconsistent.** Sparks and an impact sound on a wall without stopping (`FTf6BWcCtFM 00:49–00:50`). A fireball and purple halo at a tower (`e-jW2GtEErk 04:12–04:13`, MED). A jolt and bang on a tower roof (`L1Ijx56wqVc 02:42`, MED). Three impact bursts, a possible rebound (LOW) and alert beeps (`jCcLKlx4xW8 03:32–03:55`). In one TC run the ship was **stuck inside a building for about 16 s**: the display showed 839 → 232 while the position held at 2071/3/−4942, until boost freed it to 2124/94/−4895 (`PoEm_-cgt_U 05:06–05:22`). | as listed | 4 | V-B |
| V-FLY-10 | **Throttling down to 0 takes several seconds.** 604 → 215 → 0 over about 7 s (`77eXA6sOc6M 01:05–01:12`); 400 → 236 → 0 in about 2 s (`4xNv-cZk72k 02:00–02:02`); 200 → 96 → 55 (`ihYsL1TJxkE 02:18–02:20`); 433 → 398 → 0 on contact (`CHpQIex-adQ 05:33–05:35`). Reaching cruise also takes seconds: 0 → 570 → 630 → about 1050 over 00:08–01:00 (`FTf6BWcCtFM`); 0 → 84 → 753 → 910 (`TYFVMyJcd4Q 00:13–00:19`, MED). | as listed | 5 | V-A |
| V-FLY-11 | **Very low flight is possible.** Under the tree canopy at world Y about 9 (`FTf6BWcCtFM 01:04–01:08`). Under the Theed arches at Y 21 (`ihYsL1TJxkE 00:40`; `jCcLKlx4xW8 02:06–02:16`; `y_Lrz6HIsqE 03:13–03:15`). At street level by a fountain (`H219qM2fMqE 00:00–00:39`, −608/15/−3161). Over the street at Y 2–3 (`PoEm_-cgt_U 02:10`). | as listed | 5 | V-A |
| V-FLY-12 | **A POB ship holds its position in the air while the pilot leaves the seat**, for about 2 minutes, with no drift (3464/51/−4881 → 3462/50/−4882). | `Zdqxid-oCGU 02:20–04:36` | 1 | V-B |
| V-FLY-13 | **Turn and roll rates** (estimates): roll about 45°/s for a YT-1300 (`ihYsL1TJxkE`, LOW); yaw about 11°/s for a yacht at 241 (`L1Ijx56wqVc 03:20–03:25`, LOW). | as listed | 2 | V-C |
| V-FLY-14 | **Small drift while speed reads 0** (11 units over 5 s). | `ihYsL1TJxkE 00:10–00:15` (3612/31/−4792 → 3601/30/−4788) | 1 | V-B |

### 4.5 Crashes and damage ([Flight model and speeds](Atmospheric-Flight-Flight-Model-and-Speeds))

| ID | observation | supporting videos (time) | indep. | rank |
|---|---|---|---|---|
| V-DMG-1 | **Terrain collision removes shield points only.** Armor, Systems and Chassis stayed 100 % in every hit. The ship keeps flying; it is not destroyed, stopped or ejected. Shield drops seen: 100→91 % (`PoEm_-cgt_U 02:10–02:12`, at 2185/2/−4249, about 839 displayed); 100→91 % again (`PoEm_-cgt_U 03:38–03:40`, MED); 100→93 % at speed 167 (`jay7QBFWZF4 04:11–04:12`, −720/16/−6201); 97→82 % in a faster dive (`jay7QBFWZF4 04:23–04:24`, −646/28/−6071, then 84 % at 04:28); "dinged my forward shields" (`CHpQIex-adQ 05:35`, MED). | as listed | 3 | V-A |
| V-DMG-2 | **A bigger hit at higher speed** (15 points at about 427 vs 7 points at 167, same Scyk, same session). This fits the published "mass and speed" dependence but is not enough to fit a formula. | `jay7QBFWZF4 04:11–04:24` | 1 | V-C |
| V-DMG-3 | **Shields regenerate after impact**: 97 % → 100 % in about 16 s (`PoEm_-cgt_U 02:28→02:44`); 93 % → 97 % in about 11 s (`jay7QBFWZF4 04:12→04:23`); 82 → 84 % (`jay7QBFWZF4 04:24→04:28`). A TC YT-1300 launched with 57 % shields and regenerated to 73 % over 00:07–00:30 (`ihYsL1TJxkE`), so shield state carries over from the ship's stored state. | as listed | 3 | V-A |
| V-DMG-4 | **The radar's shield arc shows a gap on the hit side** after an impact. | `jay7QBFWZF4 04:24` (rear/side); `CHpQIex-adQ 05:35` (front) | 2 | V-A |
| V-DMG-5 | **Impact visuals: flash or sparks, sometimes a lavender/purple shield sphere, and an impact sound.** | `FTf6BWcCtFM 00:49–00:50`; `e-jW2GtEErk 02:19–02:22`, `04:12–04:13` (MED); `xeL7ihwRfiQ 00:55–00:56` (MED, blue halo by a mast); `H219qM2fMqE 00:52–00:54` (MED); `4xNv-cZk72k 02:01` (MED); `DIYX_cIARRg 01:30` (shield bubble in combat) | 6 (mostly MED) | V-B |
| V-DMG-6 | **Narrated live confirmation**: "Did I just take collision damage?" … "I'm taking collision damage!" | `jay7QBFWZF4 04:14–04:27` (MED audio) | 1 | V-C |

### 4.6 Ships allowed ([Ships and crew](Atmospheric-Flight-Ships-and-Crew))

| ID | observation | supporting videos (time) | indep. | rank |
|---|---|---|---|---|
| V-SHIP-1 | **Chassis seen flying in atmosphere:** A-Wing (`4xNv-cZk72k`; `FTf6BWcCtFM`); X-wing (`77eXA6sOc6M`; `9OvbZsH7xAg`); Advanced X-Wing (`PoEm_-cgt_U`; `63vdPBLD5Us`); YT-1300 (`VMKiShBwTsU`; `ihYsL1TJxkE`); YT-2400 (`DIYX_cIARRg`); YT-2000 (`g97RVEp1t6Q 02:35`); Naboo N-1 (`e-jW2GtEErk`); Eta-2 (`TYFVMyJcd4Q`, MED; `g97RVEp1t6Q`); TIE Interceptor (`ABtW9SnQtTQ`); TIE Advanced and a red TIE (`g97RVEp1t6Q`); a TIE type (`xeL7ihwRfiQ`); Scyk (`jay7QBFWZF4`; `MRZYa517StQ`, MED); Scurrg H-6 "Havoc" (`y_Lrz6HIsqE`); SoroSuub Luxury Yacht (`L1Ijx56wqVc`; `Zdqxid-oCGU`; `jCcLKlx4xW8`; `g97RVEp1t6Q`); a large gunship (`y_Lrz6HIsqE 05:52`); a boxy transport (`pRpFleBLBjc 00:19–00:24`); starter fighters (`CHpQIex-adQ`). | as listed | 14 | V-A |
| V-SHIP-2 | **Players own several ships, and only the launched one appears.** Datapads list several ships and vehicles: Advanced X-Wing, Advanced Tantive IV, Advanced STAP-1 (`63vdPBLD5Us 04:20`); Tranquility (yacht), Advanced Tantive IV, Lava skiff, Sith Speeder, Hover Chair, BARC Speeder (`Zdqxid-oCGU`). Shown capacities: 1 % (3/250) (`ihYsL1TJxkE 00:02`), 2 % (6/250) (`jay7QBFWZF4 02:00`), 8 % (21/250) (`PoEm_-cgt_U 06:08`), 11 % (28/250) (`Zdqxid-oCGU`). | as listed | 4 | V-A |
| V-SHIP-3 | **Big ships are out of scale with buildings.** Comment: "the ship is bigger then the buildings", answered "Yea" (`y_Lrz6HIsqE`, comments). The gunship towered over the Restuss ruins (`y_Lrz6HIsqE 05:52–06:23`, MED). | as listed | 1 | V-C |

### 4.7 Passengers and crew ([Ships and crew](Atmospheric-Flight-Ships-and-Crew))

| ID | observation | supporting videos (time) | indep. | rank |
|---|---|---|---|---|
| V-CREW-1 | **Inside a flying POB, "Leave Ship Station" lets the pilot walk around the interior; the chair radial "1) Examine 2) Pilot Ship" puts them back.** The pilot (Gaen, level 90) walked inside the airborne yacht. The ground radar meanwhile read "Mos Eisley 128 m" at 3463/50/−4880 (`Zdqxid-oCGU 02:30–02:31`, `04:20`). Walking inside while airborne also at `jCcLKlx4xW8 04:37–05:18`. The HUD station label "Pilot's Chair 0m" / "(1m) Pilot's Chair" shows at `L1Ijx56wqVc 03:20–03:25`. "Leave Ship Station" on the YT-1300 HUD appears at `ihYsL1TJxkE 00:07`, `VMKiShBwTsU` (MED) and `DIYX_cIARRg` (MED). | as listed | 4 | V-A |
| V-CREW-2 | **Seen from inside, the ship keeps flying with no one in the seat** (see V-FLY-12). The avatar walks to a window while the yacht hovers (`jCcLKlx4xW8 05:10–05:18`). | as listed | 1 | V-B |
| V-CREW-3 | **Group members flew separate fighters together** rather than crewing one ship. "I usually take my own plane." "You can actually invite other people onto a multiplayer ship…" | `CHpQIex-adQ 05:15–05:25`, `06:33–06:38` (MED audio) | 1 | V-C |
| V-CREW-4 | **The Starship Terminal's SHIP DETAILS window has "Manage", "Invite", "Launch Ship", "Travel"**, with components Chassis, Main Reactor, Engine, Shield, Front Armor, Rear Armor, Capacitor, Booster, Weapon, all 100 %, and "Condition: Pristine". | `CHpQIex-adQ 06:28–06:41` | 1 | V-B |

### 4.8 HUD layout and UI ([HUD and UI](Atmospheric-Flight-HUD-and-UI))

| ID | observation | supporting videos (time) | indep. | rank |
|---|---|---|---|---|
| V-UI-1 | **The atmospheric flight HUD is the JTL space HUD over the ground scene.** It shows: a speed number with a throttle bar; an **x / world-Y / z coordinate triplet** (a middle value that is absolute world Y, see section 3.4 F-SPACE-2); a red/orange **weapon-energy** value at upper right (e.g. 1067 → 1043 `4xNv-cZk72k 02:15`; 1700 → 1474 `PoEm_-cgt_U 04:30–05:06`; 1828 → 1600s `77eXA6sOc6M 00:20`; 500 `jay7QBFWZF4 02:04`; 5786 `DIYX_cIARRg`); a **booster-reserve** value at lower left; a status window "(0m) <pilot>" with **Shields / Armor / Systems / Chassis** percentages; and the circular radar with shield and armour arcs. | `4xNv-cZk72k 00:10–02:15`; `77eXA6sOc6M 00:10–01:24`; `FTf6BWcCtFM 00:08–01:23`; `PoEm_-cgt_U 00:00–06:04`; `ihYsL1TJxkE 00:07–02:20`; `jay7QBFWZF4 02:04–05:00`; `63vdPBLD5Us 04:07–04:10`; `CHpQIex-adQ 05:14–05:40`; `ABtW9SnQtTQ` | 9 | V-A |
| V-UI-2 | **The live status window had a fifth row, Engine 100 %** (Engine, Shields, Armor, Systems, Chassis). TC footage shows four rows. | `63vdPBLD5Us 04:09` | 1 | V-B |
| V-UI-3 | **Radar range is 2048 (sometimes 512), with a "cm1: 0" counter.** Radar range 2048 at `77eXA6sOc6M` and `63vdPBLD5Us 04:07–04:10` ("cm1: 0"); 512 at `H219qM2fMqE 00:04` and `L1Ijx56wqVc 03:20` (512 / 100 / 241 gauges); "512 / 100 / 0" at `Zdqxid-oCGU 02:20`. | as listed | 4 | V-A |
| V-UI-4 | **The game menu opens in flight and gains flight entries "Ship Details" and "Home Port".** `4xNv-cZk72k 02:07`: "Ship Details · GCW · Zone Map · Journal · Inventory · Datapad · Commands · Home Port". `PoEm_-cgt_U 06:04`: full list Ship Details, GCW, Zone Map, Profession, Journal, Expertise, Appearance, Inventory, Datapad, Character, Quest Builder, Mail, Options, Community, Commands, Collections, Card Game, Home Port, Help, Logout. | as listed | 2 (TC) | V-A |
| V-UI-5 | **Ground UI windows work while flying**: datapad (`FTf6BWcCtFM 01:16`; `PoEm_-cgt_U 06:08`; `63vdPBLD5Us 04:20`; `jay7QBFWZF4 04:58`); planet map (`4xNv-cZk72k 01:04`; `e-jW2GtEErk 00:58`); Graphics Options (`ABtW9SnQtTQ 00:16`); chat and tells (all). | as listed | 6 | V-A |
| V-UI-6 | **Command filter: `/find` is refused; `/wp` is accepted.** "/find shuttleport" → "You cannot Find while Piloting a Ship." (`PoEm_-cgt_U 02:28–02:30`). "/wp start here" → `Waypoint: New waypoint "start here" created for location (2868, 53, -4920)` (`PoEm_-cgt_U 02:54–02:58`). The same refusal pattern occurs in space: "You cannot Stand while Piloting a Ship." (`X9hTOnH_EfI`). | as listed | 1 (TC) | V-B |
| V-UI-7 | **Waypoint autopilot works in atmosphere.** "Autopilot Engaged." → it passes "You have entered Korteriggioni (Township, Research Center)." / "You have left Korteriggioni." → "Autopilot Disengaged.", at about 91 m/s and Y 479–496. | `ihYsL1TJxkE 02:10–02:20` (TC) | 1 | V-B |
| V-UI-8 | **Ship targeting works in atmosphere**: target brackets on another airborne ship, with a target window showing Shields/Armor/Systems/Chassis 100 % (`4xNv-cZk72k 01:42–01:50`); brackets (`ihYsL1TJxkE 01:29–01:33`); "You have lost the target, closing interface." (`xeL7ihwRfiQ`, in-game clock 10:23:03); missile lock display (`ABtW9SnQtTQ 07:04–07:20`). | as listed | 4 | V-A |
| V-UI-9 | **Camera modes: cockpit view and chase view toggle in flight.** "Chase Camera Off" (`FTf6BWcCtFM 00:00`). Cockpit → chase (`VMKiShBwTsU 00:20`). Toggles (`TYFVMyJcd4Q 00:30`, `01:19`). Cockpit free-look (`MRZYa517StQ 00:56–01:10`). Cockpit (`y_Lrz6HIsqE 03:54–03:58`; `jCcLKlx4xW8 03:56`). The HUD can be hidden entirely (`PoEm_-cgt_U 00:20–00:26`; most of `63vdPBLD5Us`, `TYFVMyJcd4Q`, `y_Lrz6HIsqE`, `MRZYa517StQ`, `jCcLKlx4xW8`). | as listed | 7 | V-A |
| V-UI-10 | **Weapon-group commands print chat feedback**: "Group 1 activated." (`77eXA6sOc6M 00:20`, MED); "Group 1 selected." (`PoEm_-cgt_U 04:40`). | as listed | 2 (TC) | V-B |
| V-UI-11 | **Performance in flight over cities was poor**: fps 8 (`PoEm_-cgt_U 02:58`), 4–5 (`CHpQIex-adQ 05:33`), 15 (`H219qM2fMqE 00:04`); 58 over a player city (`63vdPBLD5Us 04:09`). | as listed | 4 | V-A |

### 4.9 Combat ([Weapons and air-to-ground combat](Atmospheric-Flight-Weapons-and-Air-to-Ground-Combat))

| ID | observation | supporting videos (time) | indep. | rank |
|---|---|---|---|---|
| V-CMB-1 | **Ship guns fire in atmosphere from the first TC build, with visible bolts and impact effects on buildings and terrain.** Paired green bolts (`4xNv-cZk72k 01:17`, MED; `77eXA6sOc6M 00:20`). Firing over Coronet (`FTf6BWcCtFM 00:21–00:23`, `00:35–00:42`, `01:02–01:04`, MED). Hits on structures and a parked freighter make fragments but no damage (`PoEm_-cgt_U 04:30–04:36`, `05:00–05:06`, `05:44`). Firing while hovering, with impacts on a building (`e-jW2GtEErk 00:12–00:22`, `00:40–00:43`). Red paired bolts on a roof (`jay7QBFWZF4 02:58–03:16`). Bursts on a facade (`W3X9j41EJT0 01:34–01:41`). Firing over Karma (`TYFVMyJcd4Q 00:25–00:27`, MED). | as listed | 7 | V-A |
| V-CMB-2 | **Before 21.6, air-to-ground fire did nothing to players.** A ground observer stayed at "DPS 0" and "Total Taken: 0" while violet volleys landed around him (`9OvbZsH7xAg 00:22–00:25`, `00:37–00:40`, TC). On live: "I don't think the shooting does anything. It makes pretty effects." (`jay7QBFWZF4 02:55–03:05`). | as listed | 2 | V-A |
| V-CMB-3 | **In-flight faction registration message.** "Your allegiance with the Imperial Navy has been registered. You can now accelerate freely. Your Special Forces status will start in 15 seconds." Also "Registering the ship's allegiance as Special Forces with the Imperial Navy." (`08:52`, MED). | `ABtW9SnQtTQ 02:47` | 1 | V-B |
| V-CMB-4 | **Missile messages and warnings work in atmosphere**: "Your target is out of range of your missiles." (`ABtW9SnQtTQ 02:32` and later); "You have not yet acquired your target." (`02:34` and later); "Incoming Missile" (`04:03`, `10:24`, `10:44`); missile lock display (`07:04–07:20`) at about 120 m range (`07:24`). | as listed | 1 | V-B |
| V-CMB-5 | **Droid and capacitor programs run in atmosphere**: "All stored weapon capacitor power has been shunted to shields." (`ABtW9SnQtTQ 03:58`, `09:36`, `10:12`); "Engine power safeties over-ridden: engine power settings now at stage-three overload" (`H219qM2fMqE`, in-game clock 13:55:25); "Droid command completed. Ready for new command." (`H219qM2fMqE` 13:55:27; `ABtW9SnQtTQ 09:52`, `10:08`; `DIYX_cIARRg 01:34`); "Your flight-computer/droid is not programmed to do that action." (`H219qM2fMqE` 13:54:30, twice). | as listed | 3 | V-A |
| V-CMB-6 | **Booster disabled in combat**: "Your booster is disabled." | `ABtW9SnQtTQ 03:56` | 1 | V-B |
| V-CMB-7 | **Atmospheric PvP kills pay GCW points and a relic**: "You have been awarded 420 GCW Points for defeating…" (`ABtW9SnQtTQ 09:24`); "…440…" (`10:20`); "Chronicle Relic: PvP Kill - Rank: Private has been placed in your inventory." (`10:20`). Status changes to Overt: "Your PVP Status has been changed to Overt" (`03:00`, `04:20`, `05:08`, `05:48`). | as listed (all MED) | 1 | V-C |
| V-CMB-8 | **PvP pace on 17 Sep**: seven of the recorder's ship destructions in about 11 minutes (`ABtW9SnQtTQ 02:36`, `04:05`, `04:56`, `05:32`, `08:40`, `10:16`, `10:52`). Relaunch is edited out. | as listed | 1 | V-B |
| V-CMB-9 | **A POB dorsal turret appears to fire in an atmospheric battle**, so gunner stations probably worked in atmosphere. | `DIYX_cIARRg 01:08–01:14` (MED) | 1 | V-C |
| V-CMB-10 | **Ship-to-ship air combat over a city at an RP event** (fighters vs a YT-2400, near-misses, the YT-2400 hovering by a tower while fighters pass). | `DIYX_cIARRg 00:56–01:26`, `03:26–03:36` | 1 | V-B |
| V-CMB-11 | **Shield-hit ripples** on the target in atmospheric PvP. | `ABtW9SnQtTQ 06:24–06:32` | 1 | V-B |

### 4.10 NPCs, environment and weather ([Bugs, NPCs and player accounts](Atmospheric-Flight-Bugs-NPCs-and-Player-Accounts))

| ID | observation | supporting videos (time) | indep. | rank |
|---|---|---|---|---|
| V-NPC-1 | **Capital-ship silhouettes (Star Destroyer wedges) hang in planetary skies over many planets.** They never move toward or engage the player. No NPC fighters were seen in any atmospheric video. | `y_Lrz6HIsqE 01:08`; `TYFVMyJcd4Q 01:19` (three); `W3X9j41EJT0 02:08–03:03` (four); `L1Ijx56wqVc 02:16–02:24` (three); `MRZYa517StQ 00:38–00:54`; `H219qM2fMqE 01:14–01:18`; `g97RVEp1t6Q 00:17–00:25` (night sky) | 7 | V-A |
| V-ENV-1 | **Weather affects visibility in flight.** Rain and thunder reduced visibility nearly to zero ("I can't see crap!", `CHpQIex-adQ 05:21–05:25`). Dense fog (`MRZYa517StQ 01:31–01:44`, MED). Possible snow (`y_Lrz6HIsqE 02:04–02:10`, MED). | as listed | 1 HIGH + 2 MED | V-B |
| V-ENV-2 | **The Disable Fog toggle makes distant trees and terrain appear and disappear immediately in flight.** "Viewing Distance" and "Field Of View" sliders are on the same panel. | `ABtW9SnQtTQ 00:16–00:26` | 1 | V-B |
| V-ENV-3 | **Objects and terrain detail pop in at flight speed.** | `VMKiShBwTsU 00:58`; `4xNv-cZk72k 01:57`; `e-jW2GtEErk 03:24–03:28` | 2 | V-B |
| V-ENV-4 | **Terrain seams and gaps are visible from above**, and the camera can drop below the ground. | `CHpQIex-adQ 05:13.68`; `xeL7ihwRfiQ 00:11` (MED); `H219qM2fMqE 00:41–00:42` | 3 | V-B |
| V-ENV-5 | **Ambient NPC voice lines heard while flying over cities**: "The Rebels are nothing more than a conglomeration of Outer Rim rejects." (`L1Ijx56wqVc 00:42–00:48`, MED); "Should I inform Lord Vader of your arrival?" (`xeL7ihwRfiQ`, MED). | as listed | 2 (MED) | V-B |
| V-ENV-6 | **Day/night cycle visible in flight** (night sky at `77eXA6sOc6M 01:00`; night at Endor `y_Lrz6HIsqE 03:29–03:52`). | as listed | 2 | V-A |

### 4.11 What ground observers see ([Bugs, NPCs and player accounts](Atmospheric-Flight-Bugs-NPCs-and-Player-Accounts))

| ID | observation | supporting videos (time) | indep. | rank |
|---|---|---|---|---|
| V-OBS-1 | **Pedestrians saw flying ships at full detail, and their radar tracked them.** | `9OvbZsH7xAg 00:07–00:14`, `00:24–00:28`, `00:39–00:43`; `pRpFleBLBjc 00:19–00:24`, `00:34–00:36`; `g97RVEp1t6Q 00:11–02:57`; `y_Lrz6HIsqE 05:52–06:23` | 3 | V-A |
| V-OBS-2 | **Many ships could be airborne in one place at once** (two at Argos on TC; a crowd over Mos Eisley on launch day). | `pRpFleBLBjc 00:19–00:24`; `g97RVEp1t6Q 00:11–02:57` | 2 | V-A |
| V-OBS-3 | **Ships hovered among pedestrians at head height, nose-down into plazas, standing on end, and diving into the round starport.** Nothing forced them away from ground players. | `g97RVEp1t6Q 00:11–00:19`, `00:55–00:59`, `01:05`, `01:11–01:19`, `01:23–01:28`, `01:46–02:15`, `02:16–02:21`, `02:35–02:45` | 1 | V-B |
| V-OBS-4 | **Ship weapon effects were visible to the observer** (violet volleys landing around him). | `9OvbZsH7xAg 00:22–00:25`, `00:37–00:40`; `y_Lrz6HIsqE 05:52–06:23` (flashes and debris, MED) | 2 | V-A |

### 4.12 Bugs and anomalies ([Bugs, NPCs and player accounts](Atmospheric-Flight-Bugs-NPCs-and-Player-Accounts))

| ID | observation | supporting videos (time) | indep. | rank |
|---|---|---|---|---|
| V-BUG-1 | **Stuck-in-building trap (TC)**: see V-FLY-9. The speed display kept falling while the ship did not move. | `PoEm_-cgt_U 05:06–05:22` | 1 | V-B |
| V-BUG-2 | **After landing, the ground coordinate readout briefly kept the ship's last position.** | `CHpQIex-adQ 05:42–05:44` | 1 | V-B |
| V-BUG-3 | **A ship can be left inverted at speed 0** and the pilot walks the interior upside down (see V-FLY-4). | `Zdqxid-oCGU 04:24–05:54` | 1 | V-B |
| V-BUG-4 | **The camera can drop below the ground and water surface during launch** (see V-FLY-7, V-ENV-4). | `xeL7ihwRfiQ 00:11` (MED); `H219qM2fMqE 00:41` | 2 | V-B |
| V-ANOM-1 | **The 2006 pre-feature flight (`_tNybHfEa0I`)**: a ship on Endor's ground scene with the JTL HUD; hovering at 0 (00:23–00:26); 500 → 1000 (00:54–00:56); "You have left an outpost." (00:57, 01:39); terrain and tree clipping (01:07–01:38); then an abrupt return to foot (01:38); triplet −943 / 130 / 1512 (00:25). The uploader says it came from loading in from a station while still in the ship. This was **not** the GU21 system. It shows only that the 2006 client could already draw a JTL ship and HUD in a ground scene. | `_tNybHfEa0I` | 1 | V-C |

### 4.13 Verbatim on-screen, system and chat messages

All exact strings recorded in the reports. TC/live is per video (section 2). The time column is playback time; "clk" marks the in-game chat clock. "Conf." is the report's legibility rating. Player chat is included only where it describes the feature. Personal trade adverts are summarised.

| # | verbatim text | video | time | server | conf. |
|---|---|---|---|---|---|
| 1 | You will eject in 5 seconds. Please remain still. | `4xNv-cZk72k` | 02:15 | TC | HIGH |
| 2 | You will eject in 4 seconds. Please remain still. | `4xNv-cZk72k` | 02:16 | TC | MED |
| 3 | You will eject in 1 seconds. Please remain still. | `4xNv-cZk72k` | 02:19 | TC | HIGH |
| 4 | You will eject in 5 / 4 / 2 seconds. Please remain still. | `FTf6BWcCtFM` | 01:18–01:22 | TC | HIGH |
| 5 | You will eject in 5 / 3 / 1 seconds. Please remain still. | `PoEm_-cgt_U` | 06:09–06:12 | TC | HIGH |
| 6 | You will eject in 5 / 3 / 1 seconds. Please remain still. | `ihYsL1TJxkE` | 00:31 (history) | TC | HIGH |
| 7 | You will land in 5 seconds. Please remain still. | `63vdPBLD5Us` | clk 08:42:59 | live-era | HIGH |
| 8 | You will land in 1 seconds. Please remain still. | `63vdPBLD5Us` | clk 08:43:02 | live-era | HIGH |
| 9 | You will land in 5 / 3 / 2 / 1 seconds. Please remain still. | `jay7QBFWZF4` | 05:00–05:04 | live-era | HIGH |
| 10 | You will land in 5 seconds. Please remain still. … You will land in 1 seconds. Please remain still. | `CHpQIex-adQ` | clk 16:58:08–16:58:11 | live-era | HIGH |
| 11 | You will eject in 5 seconds. Please remain still. | `ABtW9SnQtTQ` | 04:04 | live | MED |
| 12 | You cannot Find while Piloting a Ship. | `PoEm_-cgt_U` | 02:30 | TC | HIGH |
| 13 | Waypoint: New waypoint "start here" created for location (2868, 53, -4920) | `PoEm_-cgt_U` | 02:58 | TC | HIGH |
| 14 | Booster energy depleted. | `77eXA6sOc6M` 00:45; `PoEm_-cgt_U` 00:50, 05:30; `ABtW9SnQtTQ` 06:12, 09:40, 10:08, 10:24 | — | TC + live | HIGH |
| 15 | Your booster is disabled. | `ABtW9SnQtTQ` | 03:56 | live | HIGH |
| 16 | Group 1 activated. | `77eXA6sOc6M` | 00:20 | TC | MED |
| 17 | Group 1 selected. | `PoEm_-cgt_U` | 04:40 | TC | HIGH |
| 18 | Autopilot Engaged. / Autopilot Disengaged. | `ihYsL1TJxkE` | 02:10 | TC | HIGH |
| 19 | GCW score updated for Corellia Airspace - R:49% I:51% -> R:50% I:50% | `ihYsL1TJxkE` | 01:56 (clk 13:47:51) | TC | HIGH |
| 20 | Imperial S.F. Detachment Headquarters in GCW region Tatooine Fort Tusken at Tatooine (-6051, 5851) is no longer vulnerable. | `ihYsL1TJxkE` | 01:56 (clk 13:46:09) | TC | HIGH |
| 21 | Logging In [Sun Aug 28 12:03:24 2011] / Welcome to Test Center | `ihYsL1TJxkE` | 00:02 | TC | HIGH |
| 22 | Leave Ship Station | `ihYsL1TJxkE` 00:07; `Zdqxid-oCGU` 02:30; `L1Ijx56wqVc` 03:20; `VMKiShBwTsU`, `DIYX_cIARRg` (MED) | — | TC + live | HIGH |
| 23 | Pilot's Chair 0m / (1m) Pilot's Chair | `L1Ijx56wqVc` | 03:20–03:25 | live | HIGH |
| 24 | 1) Examine 2) Pilot Ship (chair radial) | `Zdqxid-oCGU` | 04:20 | live | HIGH |
| 25 | 1) View Components 2) Examine 3) Destroy 4) Rename Ship 5) Deed Ship 6) Launch Ship | `ihYsL1TJxkE` | 00:02 | TC | HIGH |
| 26 | View Components / Examine / Destroy / Rename Ship / Store Ship / Launch Ship | `FTf6BWcCtFM` | 00:06 | TC | HIGH (Store Ship MED) |
| 27 | View Components / Examine / Destroy / Rename Ship / Launch Ship | `4xNv-cZk72k` | 00:07 | TC | MED |
| 28 | Examine / Destroy / Rename Ship / Land Ship (airborne) | `FTf6BWcCtFM` 01:17 (MED); `4xNv-cZk72k` 02:12 (MED) | — | TC | MED |
| 29 | 1) Examine 2) Destroy 3) Rename Ship 4) Land Ship | `PoEm_-cgt_U` | 06:08 | TC | HIGH |
| 30 | 1) Launch Ship 2) View Components 3) Examine 4) Destroy | `jay7QBFWZF4` | 02:00 | live-era | HIGH |
| 31 | 1) Land Ship 2) Examine 3) Destroy 4) Rename Ship | `63vdPBLD5Us` 04:20; `jay7QBFWZF4` 04:58 | — | live-era | HIGH |
| 32 | A-Wing / Ship Control Device / Standard (datapad tooltip) | `4xNv-cZk72k` | 00:06–00:09 | TC | HIGH |
| 33 | Scyk Light Fighter / No Trade / Standard / 2% (6/250) | `jay7QBFWZF4` | 02:00 | live-era | HIGH |
| 34 | Advanced X-Wing / Capacity 8% (21/250) | `PoEm_-cgt_U` | 06:08 | TC | HIGH |
| 35 | Ship Details · GCW · Zone Map · Journal · Inventory · Datapad · Commands · Home Port | `4xNv-cZk72k` | 02:07 | TC | HIGH |
| 36 | Galactic Civil War Contested Zone / Show GCW Contested Zones | `4xNv-cZk72k` | 01:04–01:11 | TC | HIGH |
| 37 | You must have a ship targeted to … | `4xNv-cZk72k` | 00:00 (history) | TC | MED |
| 38 | You must have a ship targeted to matchSpeed. | `X9hTOnH_EfI` | — | live (space) | HIGH |
| 39 | You have lost the target, closing interface. | `xeL7ihwRfiQ` | clk 10:23:03 | live-era | HIGH |
| 40 | Chase Camera Off | `FTf6BWcCtFM` | 00:00 | TC | HIGH |
| 41 | Your allegiance with the Imperial Navy has been registered. You can now accelerate freely. Your Special Forces status will start in 15 seconds. | `ABtW9SnQtTQ` | 02:47 | live | HIGH |
| 42 | Registering the ship's allegiance as Special Forces with the Imperial Navy. | `ABtW9SnQtTQ` | 08:52 | live | MED |
| 43 | Your PVP Status has been changed to Overt | `ABtW9SnQtTQ` | 03:00, 04:20, 05:08, 05:48 | live | MED |
| 44 | Your target is out of range of your missiles. | `ABtW9SnQtTQ` | 02:32 (repeated) | live | HIGH |
| 45 | You have not yet acquired your target. | `ABtW9SnQtTQ` | 02:34 (repeated) | live | HIGH |
| 46 | Incoming Missile | `ABtW9SnQtTQ` | 04:03, 10:24, 10:44 | live | HIGH |
| 47 | All stored weapon capacitor power has been shunted to shields. | `ABtW9SnQtTQ` | 03:58, 09:36, 10:12 | live | HIGH |
| 48 | Droid command completed. Ready for new command. | `ABtW9SnQtTQ` 09:52, 10:08; `H219qM2fMqE` clk 13:55:27; `DIYX_cIARRg` 01:34 | — | live | HIGH |
| 49 | <Comm> : Engine power safeties over-ridden: engine power settings now at stage-three overload | `H219qM2fMqE` | clk 13:55:25 | live | HIGH |
| 50 | Your flight-computer/droid is not programmed to do that action. | `H219qM2fMqE` | clk 13:54:30 (×2) | live | HIGH |
| 51 | You have been awarded 420 GCW Points for defeating … / … 440 … | `ABtW9SnQtTQ` | 09:24, 10:20 | live | MED |
| 52 | Chronicle Relic: PvP Kill - Rank: Private has been placed in your inventory. | `ABtW9SnQtTQ` | 10:20 | live | MED |
| 53 | You have entered Argos (City, Research Center, Imperial aligned). / You have left Argos. | `PoEm_-cgt_U` | many | TC | HIGH |
| 54 | You have left Mos Eisley. / You have entered Mos Eisley. | `PoEm_-cgt_U` 00:46, 03:11; `Zdqxid-oCGU` clk 16:03:51, 16:04:16 | — | TC + live | HIGH |
| 55 | You have entered Mos Entha. / You have left Mos Entha. / You have entered Mos Espa. | `77eXA6sOc6M` | 00:10, 00:25, 01:00 | TC | HIGH |
| 56 | You have left Constantinople. | `77eXA6sOc6M` | — | TC | MED |
| 57 | You have left Mos Eisley. / You have entered Coronet. | `4xNv-cZk72k` | 00:00 (history) | TC | HIGH |
| 58 | You have left Coronet. / You have entered Tyrena. | `4xNv-cZk72k` | 01:02, 01:51 | TC | HIGH |
| 59 | You have entered Coronet. / You have left Coronet. | `FTf6BWcCtFM` | 00:22, 01:02, 01:16 | TC | HIGH |
| 60 | You have left Mos Espa. / You have entered Theed. / You have left Theed. | `ihYsL1TJxkE` | 00:31 | TC | HIGH |
| 61 | You have entered Korteriggioni (Township, Research Center). / You have left Korteriggioni. | `ihYsL1TJxkE` | 02:10 | TC | HIGH |
| 62 | You have left Amber Plains. (clk 08:41:43) / You have entered Amber Ridge (Metropolis, Research Center, Rebel aligned). (clk 08:42:02) | `63vdPBLD5Us` | 04:20 (log) | live-era | HIGH |
| 63 | City(Amber Plains) Message: Welcome to Amber / Residents' parking only. | `63vdPBLD5Us` | 04:10 | live-era | HIGH / MED |
| 64 | You have entered High Charity (Township, Imperial aligned). / You have left High Charity. | `jay7QBFWZF4` | 03:38, 03:46 | live-era | HIGH |
| 65 | City(High Charity) Message: Welcome to Fort Orton Contact Orton-Jr or whirep to join our wonderfull city and guild | `jay7QBFWZF4` | 03:38 | live-era | MED |
| 66 | You have entered FIGHT HQ (Metropolis, Research Center, Rebel aligned). / City(FIGHT HQ) Message: Welcome To FIGHT / You have left FIGHT HQ. | `jay7QBFWZF4` | 10:50 | live-era | HIGH |
| 67 | You have been awarded 95 points of Jabba faction standing. / You looted 178 credits. | `jay7QBFWZF4` | 10:50 | live-era | HIGH |
| 68 | You have entered a mining outpost. (clk 10:23:03) / You have left a mining outpost. (clk 10:23:53) / You have entered Fisherman's Wharf (Township, Research Center, Imperial aligned). (clk 10:24:21) | `xeL7ihwRfiQ` | 00:10–00:40 | live-era | HIGH |
| 69 | You have entered River Haven Freeport (Metropolis, Encore Performance (Storyteller), Rebel aligned). / You have left River Haven Freeport. | `DIYX_cIARRg` | — | live | MED / HIGH |
| 70 | You have entered Libria (City, Encore Performance (Storyteller), Rebel aligned). / Welcome to Libria, the City of the Future! | `DIYX_cIARRg` | — | live | HIGH |
| 71 | You have entered Theed. | `CHpQIex-adQ` | clk 16:57:57, 16:58:18 | live-era | HIGH |
| 72 | Welcome to Prometheus,founded 3rd May 2005. Mayor Ziso | `L1Ijx56wqVc` | 03:20 | live | HIGH |
| 73 | Welcome to Tib, the Original Imperial Capital of Lok a Black Star City … We will be here until the servers shut down. SWG will be missed. | `H219qM2fMqE` | 00:04 | live | HIGH |
| 74 | You have left an outpost. / You have entered an outpost. | `_tNybHfEa0I` | 00:57, 01:39 | anomaly (2006) | HIGH |
| 75 | [tcpa] laertes: it's a radial option from the datapad / I'm about to do some flybys over argos / and oh yeah, you can launch from the starports | `9OvbZsH7xAg` (MED); `pRpFleBLBjc` (HIGH) | — | TC | MED / HIGH |
| 76 | Connected to voice chat. | `TYFVMyJcd4Q` | — | live | HIGH |
| 77 | SKILL UP! | `Zdqxid-oCGU` | 03:42 | live | HIGH |
| 78 | Recorded on Starsider, on the launch day of Update 21 (atmospheric flight) (uploader card) | `g97RVEp1t6Q` | 03:17 | live | HIGH |
| 79 | Game Update 20 (uploader card) | `MRZYa517StQ` | 00:01 | live | HIGH |
| 80 | You cannot Stand while Piloting a Ship. | `X9hTOnH_EfI` | — | live (space) | HIGH |
| 81 | You are nearing the effective limitations of your sublight engine. Please navigate closer to the core of the system or engage your hyperdrive. | `X9hTOnH_EfI` | 00:50, 16:27 | live (space) | HIGH |
| 82 | Your target for Dock was invalid. | `X9hTOnH_EfI` | — | live (space) | HIGH |
| 83 | Jumping to Hyperspace in 5 | `X9hTOnH_EfI` | — | live (space) | HIGH |
| 84 | (You must complete the mission before leaving this sector.) | `opSVRyXc8sU` | — | live-era (space) | HIGH |
| 85 | Starship Terminal: SELECT SHIP / Condition: Pristine / SHIP DETAILS: Manage · Invite · Launch Ship · Travel | `CHpQIex-adQ` | 06:28–06:41 | live-era | HIGH |

Narration and comment quotes cited in this chapter (player opinion, not system text): "I can shoot. I don't think the shooting does anything. It makes pretty effects." (`jay7QBFWZF4 02:55–03:05`); "Did I just take collision damage?" / "I'm taking collision damage!" (`jay7QBFWZF4 04:14–04:27`); "Apparently Jabba's Palace is an illusion" (`jay7QBFWZF4 ~11:00`); "Bounce" / "Yeah, I dinged my forward shields." / "I can't see crap!" (`CHpQIex-adQ 05:21–05:35`); narrator in space: ships take damage from objects and other ships, unlike ground-game pass-through (`X9hTOnH_EfI 09:48–10:01`).

### 4.14 Numbers index (every concrete readout)

| quantity | values (video time) |
|---|---|
| Launch coordinates (avatar → ship) | 307/20/−5027 → 307/82/−5027 (`FTf6BWcCtFM 00:08`, MED); 3612/5 → 3612/31/−4792 (`ihYsL1TJxkE 00:02–00:07`); −5855/90/−6196 → −5855/96/−6196 (`jay7QBFWZF4 02:00–02:04`); −4532/10/3655 → −4532/25/3655 (`CHpQIex-adQ 05:13–05:14`); Y 0→13→28→57→69→83 (`TYFVMyJcd4Q 00:13–00:19`, MED) |
| Landing coordinates (ship → avatar) | 2096/23/−4934 → 2096/0/−4933 (`PoEm_-cgt_U`); 4574/74/−5495 → 4574/61/−5495 (`63vdPBLD5Us`); −696/21/−6153 → −696/12/−6153 (`jay7QBFWZF4`); −4856/8/4161 → −4855/6/4162 (`CHpQIex-adQ`); 253/53/−4372 → 253/28/−4372 (`FTf6BWcCtFM`, MED); landed outside palace −5967/90/−6328 (`jay7QBFWZF4 11:41`) |
| Hover positions | 3601/12/−4782 (`PoEm_-cgt_U 00:00`); 1716/36/−4975 (`PoEm_-cgt_U 01:32`); 3045/138/2267 (`77eXA6sOc6M 01:12`); −2463/483/−3183 (`ABtW9SnQtTQ 06:36`); −608/15/−3161 (`H219qM2fMqE 00:04`); 3464/51/−4881 (`Zdqxid-oCGU 02:20`); 2500/0/1448 shown with 4574/74/−5495 (`63vdPBLD5Us 04:07`); −943/130/1512 (`_tNybHfEa0I 00:25`, anomaly) |
| Max world Y | 504 at −5530/504/4827 (`ihYsL1TJxkE 00:49`); 459 at 2867/459/−3848 (`PoEm_-cgt_U 00:48`); 439 (`ABtW9SnQtTQ 02:28`); ~2500 (`ABtW9SnQtTQ 02:47`, MED); ~1800 (`03:40`, MED); 285 (`77eXA6sOc6M 00:42`); 339 (`4xNv-cZk72k 01:52`); 479–496 cruise (`ihYsL1TJxkE 02:10–02:20`) |
| Min / negative world Y | −20, −3 (`4xNv-cZk72k 01:20–01:26`, MED); −3 (`ihYsL1TJxkE 01:29`, at −1000/−3/−4143); 2–3 (`PoEm_-cgt_U 02:10`, 05:06); 9 (`FTf6BWcCtFM 01:04`); 8 (`xeL7ihwRfiQ 00:55`); 16 (`77eXA6sOc6M 00:58`) |
| Collision points | 2185/2/−4249 (`PoEm_-cgt_U 02:10`); −720/16/−6201 at speed 167 (`jay7QBFWZF4 04:11`); −646/28/−6071 (`jay7QBFWZF4 04:24`); −4856/8/4161 at 433 (`CHpQIex-adQ 05:33`); stuck at 2071/3/−4942 (`PoEm_-cgt_U 05:06`) |
| Shield values | 100→91 (`PoEm_-cgt_U 02:12`); 91 (`03:40`); 97 (02:28) → 100 (02:44); 100→93→97→82→84 (`jay7QBFWZF4 04:11–04:28`); 57→59→63→65→73 (`ihYsL1TJxkE 00:07–00:30`); teens → 80 (`xeL7ihwRfiQ`, MED) |
| Speeds | see V-FLY-2; plus 485/459 (`77eXA6sOc6M`); 604→215→0 (`77eXA6sOc6M 01:05–01:12`); 324 (`ihYsL1TJxkE 00:19`); 200/96/55 (`ihYsL1TJxkE 02:18–02:20`); 570, 630 (`FTf6BWcCtFM 00:16`, `00:22`); 59 → 0 (`FTf6BWcCtFM 01:18–01:22`); 161 → 475 (`CHpQIex-adQ`); 566 → 1225, 725, 313, 33, 0 (`DIYX_cIARRg`); 839 → 232 while stuck (`PoEm_-cgt_U 05:06–05:22`); 0 → 67 → 358 → 427 in space (`opSVRyXc8sU 10:14–10:16`) |
| Booster reserve | ~1980 → 0 (`77eXA6sOc6M 00:39–00:45`), recovers 148 (`00:48`); 813 → 1400 at rest (`PoEm_-cgt_U 00:00–00:20`); 383 → 141 (`00:46–00:50`); 135 → 497 → 632 (`00:54–01:10`); lower-left 194 → 1706 (`ihYsL1TJxkE`); 1013 → 1500 (`CHpQIex-adQ`) |
| Weapon energy (upper value) | 1067 → 1043 (`4xNv-cZk72k`); 1067 (`FTf6BWcCtFM`); 1828 → 1600s (`77eXA6sOc6M 00:20`); 1700 → 1474 (`PoEm_-cgt_U`); 1238 → 1661 (`ihYsL1TJxkE`); 475 → 500 (`jay7QBFWZF4 02:58–03:16`); 614 (`CHpQIex-adQ`); 972 (`xeL7ihwRfiQ`); 5786 (`DIYX_cIARRg`); 1284 / 2039 (`TYFVMyJcd4Q`); 353 (`H219qM2fMqE 00:04`) |
| Radar range | 2048 (`77eXA6sOc6M`; `63vdPBLD5Us 04:07`); 512 (`H219qM2fMqE 00:04`; `L1Ijx56wqVc 03:20`; `Zdqxid-oCGU 02:20`) |
| Distances / rates | 2853 → 2265 m in 14 s (`jay7QBFWZF4 03:20–03:34`); 568 → 383 m in 4 s (`CHpQIex-adQ`); 912 m in 10 s (`ihYsL1TJxkE 02:10–02:20`); 493 units in 6 s (`PoEm_-cgt_U 01:06–01:12`); 3035/457/−4045 → 2867/459/−3848 in 2 s (`PoEm_-cgt_U 00:46–00:48`); yacht track 2658/58/−103 → 2543/60/−78 (`L1Ijx56wqVc 03:20–03:25`); missile lock at ~120 m (`ABtW9SnQtTQ 07:24`) |
| Ground observer | Scully at 2097/0/−4933 (`9OvbZsH7xAg`); packet loss 0/5/10 % (`pRpFleBLBjc`), 5 % (`9OvbZsH7xAg 00:43`) |
| Performance | fps 8 (`PoEm_-cgt_U 02:58`); 4–5 (`CHpQIex-adQ 05:33`); 15, ping 67 (`H219qM2fMqE`); 58, ping 60 (`63vdPBLD5Us`) |
| Rewards | 420 and 440 GCW points (`ABtW9SnQtTQ 09:24`, `10:20`, MED); 95 Jabba faction, 178 credits (`jay7QBFWZF4 10:50`) |
| Character levels | 23 (`jay7QBFWZF4`); 34 (`CHpQIex-adQ`); 90 (`63vdPBLD5Us`; `Zdqxid-oCGU`) |
| Ship YPR (comment, not on screen) | Havoc 150/150/85 vs Ixiyen 200/200/100 (`y_Lrz6HIsqE`, comments) |

---

## 5. Open questions and contradictions revisited

### 5.1 Contradictions ([Open questions](Atmospheric-Flight-Open-Questions))

| # | topic | what the videos show | status after video |
|---|---|---|---|
| C1 | Live date of 22.2 | No footage of fire-at-ground or bombing. | **Open** |
| C2 | Release month | Live flight on Starsider on 15 Sep, "the launch day of Update 21" (`g97RVEp1t6Q 03:17`). Chilastra on 15 Sep (`TYFVMyJcd4Q`). Europe-FarStar on 17 Sep (`L1Ijx56wqVc`). TC footage dated 26–28 Aug (`ihYsL1TJxkE 00:02`). This rules out December, October and March. New dissent: one uploader labels it "Game Update 20" (`MRZYa517StQ 00:01`), see C-V3. | **Resolved in favour of 15 Sep** (video agrees with the primary source) |
| C3 | What 6000 measures | The pilot's only altitude number is the coordinate triplet's world Y. It goes negative under water (`4xNv-cZk72k 01:20`) and reads non-zero on the ground (`63vdPBLD5Us 04:28`: 61). No height-above-terrain value appears in any pre-10-Nov HUD. 6000 was never reached. | **Narrowed**: consistent with a world-Y gate; server side still unseen |
| C5 | Launcher timing | No launcher footage. | Open (primary still wins) |
| C6 | Launcher cooldown | None. | Open |
| C7 | Planets | Eight of the ten listed planets seen; none outside the list (`y_Lrz6HIsqE` cards; section 3.2). | **Supports primary** |
| C8 | Building and object collision | Most buildings, walls, trees and other ships are passed through (V-FLY-8). Some objects give a flash or bounce, and one TC building trapped the ship (V-FLY-9). Terrain damages shields (V-DMG-1). | **Partly resolved**: the "little or no object collision" lead is largely right for live, but contact was not uniform |
| C9 | Space-transition threshold | No transfer at 504 (HIGH) or about 2,500 (MED). No +200 launch: offsets were +6 to +62. | **Supports primary** against 1000/1500/5000 auto-entry |
| C10 | Unlock requirement | Level 23 and level 34 pilots flew. | **Supports primary** (no unlock) |
| C11 | `/kickFromShip` | Not shown. | Open |
| C12 | Rat speed gate | No rats shown. | **Open** |
| C13 | Commando restriction | None. | Open |
| C17 | Literal whitelist | `/find` refused; `/wp` (waypoint creation) accepted; chat works (V-UI-6). A chat-and-waypoint path existed in 2011 even though `wp` is not obviously on the 38-name list. | **Refined**: suggests the 2011 filter did not refuse every unlisted command |
| C18 | Hotfix 21.7 | None. | Open |
| C19 | Death Star stages | No Death Star in the Endor sky footage (`y_Lrz6HIsqE 03:29–03:52`, TC). | Open |
| C20 | Community chat technical theories | Not applicable. | — |

**New contradictions raised by the videos**

- **C-V1, landing wording.** TC said "You will eject in N seconds"; live said "You will land in N seconds" (V-LAND-2). A reimplementation built from TC footage would show the wrong string.
- **C-V2, launch-placement variation.** Launch offsets differ by ship and site (V-LAUNCH-2), and there is no published rule for this. The 21.2 note "appear slightly higher" cannot yet be checked: `jay7QBFWZF4` (before 21.2, +6) and `CHpQIex-adQ` (after 21.2, +15) are different ships.
- **C-V3, "Game Update 20".** `MRZYa517StQ 00:01` labels the feature GU20. It is outweighed by primary dating and by `g97RVEp1t6Q 03:17`. Record it as an uploader error.
- **C-V4, ship-object collision.** Live footage shows ship-ship overlap with no reaction (`g97RVEp1t6Q 01:20–01:22`). A space narrator says ships take damage from other ships in space (`X9hTOnH_EfI 09:48–10:01`). So atmosphere and space handled ship-to-ship contact differently.

### 5.2 Open questions ([Open questions](Atmospheric-Flight-Open-Questions))

| question | answer from video | status |
|---|---|---|
| Q1 Enter Space routing | No Enter Space use in any video. | Open |
| Q2 22.2/22.3 bodies | None. | Open |
| Q3 Final GCW weights | One airspace score change visible: Corellia Airspace R:49 % I:51 % → R:50 % I:50 % (`ihYsL1TJxkE 01:56`, TC). Kill rewards 420 / 440 GCW points (`ABtW9SnQtTQ 09:24`, `10:20`, MED). Weights not derivable. | Open (data points added) |
| Q4 Turret objects | None. | Open |
| Q5 Landing/ejection height limits outside Restuss | Landings from 2–25 world-Y units above the eventual ground point succeeded in fields, a quest camp, cities and starports (F-LAND-4, V-LAND-4). No attempt from high altitude, and no refusal message seen. | **Partly answered**: low-hover landing put the avatar directly below; the upper limit is still unknown |
| Q6 Snow speeder role | Not seen. | Open |
| Q7 Dec-2011 Restuss footprint | Only pre-rule TC footage (`y_Lrz6HIsqE 05:48–06:23`). | Open |
| Q8 Whitelist load | Not visible; see C17 for runtime behaviour. | Open (answered statically already) |

### 5.3 History synthesis "Remaining questions"

| missing detail | answer from video | status |
|---|---|---|
| Landing/ejection location and heights outside Restuss | Directly below the ship, same x/z, on ground or floor; 5 s countdown, "Please remain still"; wording "land" on live (V-LAND-1–4). Ship stored on landing, none parked. | **Largely answered** for location; maximum height open |
| Invitation distance, combat restrictions, mixed crews, owner logout | Only the terminal's "Invite" button (`CHpQIex-adQ 06:34`) and a pilot walking alone in a flying POB (`Zdqxid-oCGU`). | Open |
| Collision formula and solid-object behaviour | Shields-only damage; data points 7 / 9 / 15 shield points (V-DMG-1, V-DMG-2). Objects mostly pass-through with exceptions (V-FLY-8, V-FLY-9). | **Partly answered**: behaviour described, formula open |
| Transition eligibility, HUD visibility, reverse travel | No transfer up to about 2,500 (MED); no button seen; no space-to-atmosphere footage. | Open |
| Restuss formula and footprint | None after 29 Sep. | Open |
| Turret probabilities and GCW weights | None. | Open |
| Rat-speed rule after 22 Nov | None. | Open |
| GU22.2 wording and 22.3 | None. | Open |
| Community March 2026 visibility/POB fix code | Not applicable, but the 2011 ground-observer view (V-OBS-1) and in-flight POB walking (V-CREW-1) give targets that fixes can be checked against. | Reference behaviour supplied |
| Remaining visual evidence | 27 videos reviewed. The `g97RVEp1t6Q` lead is resolved (section 3.10). The F-FLY-2 lead `4SLmErlaZxY` ([Flight model and speeds](Atmospheric-Flight-Flight-Model-and-Speeds)) was **not among the 27** and is still not reviewed. | Partly done |

### 5.4 Static-client, fire-at-ground and unknown-parameter lists

- **C1-OQ-01…06** (static client): none observable in video. Open.
- **Fire-at-ground unknowns U1–U6**: no fire-at-ground footage. Open.
- **Parameters no published source pins down:**
  - **Launch height:** 2011 offsets +6 to +62 (V-LAUNCH-2). Now evidence-backed per ship.
  - **Collision formula:** three data points (V-DMG-1, V-DMG-2). Still too few to fit a formula.
  - **"About run speed":** not observed.
  - **Post-destruction invulnerability** and **respawn after destruction in flight:** seven destructions in `ABtW9SnQtTQ`, but the respawn is edited out. Open.
  - **Landing placement:** directly below the ship (V-LAND-4). What happens when that point is blocked is open.
  - **Invite range:** open.
  - **Flight limits:** same displayed top speed and m/s in atmosphere and space for 427-class fighters (V-FLY-2, V-FLY-3). Supports flight limits identical to space.
  - **Observer radius:** ground observers saw ships at radar range 2048 or 512 (V-OBS-1, V-UI-3). No radius was measured.
  - **GCW points per kill:** 420 / 440 (MED), probably rank-scaled. Not a constant.
  - All others: no evidence.

---

## 6. Caveats

1. **TC is not live.** Ten videos (26–28 Aug) are Test Center builds. At least two strings and one menu changed before release: "eject" became "land" (V-LAND-2), and the ship radial was reordered, with "Store Ship" / "Deed Ship" no longer shown (V-LAUNCH-5). The status window gained an Engine row (V-UI-2). Every TC-only finding is labelled; do not treat a TC-only result as shipped behaviour without live corroboration.
2. **Live but unnamed.** Six videos have no galaxy identification (`63vdPBLD5Us`, `W3X9j41EJT0`, `jCcLKlx4xW8`, `jay7QBFWZF4`, `xeL7ihwRfiQ`, `CHpQIex-adQ`). They are dated in the live window, show the live-era wording, and none shows SWGEmu signs. Private-server or emulator capture before 2014 is very unlikely for this feature, but it is not ruled out.
3. **Mods and anomalies.** `_tNybHfEa0I` (2006) is a pre-feature anomaly, hack or mod. It is never used to support a 2011 rule (V-ANOM-1). No 2011 video shows UI mods beyond custom chat skins (a red datapad skin in `W3X9j41EJT0 00:02`).
4. **Capture date ≠ upload date.** Most videos give no capture date. In-game chat clocks give times but not dates, except "Aug 26" (`4xNv-cZk72k`), the 28 Aug login (`ihYsL1TJxkE`) and "Sat Oct 29 2011" (`DIYX_cIARRg`). Uploader statements give the rest: launch day (`g97RVEp1t6Q`), the 17 Sep event (`ABtW9SnQtTQ`) and the 28 Oct event (`DIYX_cIARRg`). Footage uploaded after a hotfix may have been captured before it.
5. **Patch coverage is uneven.** 22 of 24 atmospheric videos are from before 1 Oct. Only `CHpQIex-adQ` (5 Dec) is after 21.6. Nothing covers turrets (13/20 Oct), rats (27 Oct), air-to-ground PvP and launchers (10 Nov onward) or 22.2 bombing. Lack of evidence for those topics is a gap in coverage, not a negative.
6. **Resolution and HUD visibility.** Several videos are 640×480 or 426×240 (`W3X9j41EJT0`). Many hide the HUD for most of their length (`63vdPBLD5Us`, `TYFVMyJcd4Q`, `y_Lrz6HIsqE`, `MRZYa517StQ`, `jCcLKlx4xW8`). Middle-value readings marked MED may be off by a digit.
7. **Audio.** Music replaces or covers game audio in `VMKiShBwTsU`, `e-jW2GtEErk` (01:45–02:07), `y_Lrz6HIsqE`, `W3X9j41EJT0`, `g97RVEp1t6Q` (Blue Danube), `MRZYa517StQ` and `L1Ijx56wqVc`. `9OvbZsH7xAg`, `pRpFleBLBjc` and `ABtW9SnQtTQ` are silent. So impact sounds and voice lines are often unassessable, and the audio-based collision calls are MED or LOW.
8. **Edits.** Montages and highlight reels (`y_Lrz6HIsqE`, `g97RVEp1t6Q`, `W3X9j41EJT0`, `ABtW9SnQtTQ`) cut out transitions: relaunches, respawns and load screens. Order and duration across cuts cannot be trusted.
9. **Sampling.** gpt-6.3-astra sampled frames every 1 to 4 seconds. Sub-second events (the moment of a collision, a one-line system message) can fall between samples. The landing-countdown "4" line in particular may have been missed rather than absent. But in-game chat logs (`63vdPBLD5Us`, `CHpQIex-adQ`) list the lines without it, and those logs are not sampling-dependent.
10. **The coordinate scale is the client's.** The speed-to-m/s scale (V-FLY-3) uses waypoint distances and coordinate deltas. Both are in game units, assumed to be metres. Timings come from video playback, which may differ slightly from game time if recording dropped frames, as low fps suggests.
11. **Independence.** Four uploaders contributed 2–4 videos each, and three darevsool videos share one session (section 1). The agreement counts above count uploaders, not videos.
12. **Model observer.** All observations come from one model's viewing. No human re-check was done for this chapter. HIGH means the model read it clearly, not that a second viewer verified it.


