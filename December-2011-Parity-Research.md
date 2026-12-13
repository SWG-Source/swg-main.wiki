# December 2011 Parity Research

How Star Wars Galaxies worked on the live servers in its final year (Game Updates 16 through 23, March 2010 to the shutdown on 15 December 2011), and how SWG-Source `master` compares.

Every page here is built from archived SOE patch notes (via the Wayback Machine), the official December 2011 client data, pre-2014 gameplay videos, community wikis and reports, and a static reading of the SWG-Source repositories. Each finding carries a confidence grade and its sources, so you can check it yourself.

## Systems

- [Atmospheric Flight](Atmospheric-Flight): launching and landing, flight model, air-to-ground combat, PvP rules, HUD, with evidence from 27 gameplay videos
- [Witches of Dathomir](Witches-of-Dathomir): clans and trust, the storyline, vendors and rewards, creatures, collections

## Game Updates

| Update | Released | Pages |
|---|---|---|
| Game Update 16 and hotfixes, including the Bug Bash | Mar to Jun 2010 | [Game Update 16](Game-Update-16) |
| Game Update 17 and hotfixes | Jun to Oct 2010 | [Game Update 17](Game-Update-17) |
| Game Update 18 and hotfixes, including the Witches of Dathomir prologue | Oct to Nov 2010 | [Game Update 18](Game-Update-18) |
| Game Update 19 and hotfixes, including the Officer and Entertainer expertise changes | Dec 2010 to Aug 2011 | [Game Update 19](Game-Update-19) |
| Game Update 20 and hotfixes | Aug to Sep 2011 | [Game Update 20](Game-Update-20) |
| Game Update 21 (atmospheric flight) and hotfixes | Sep to Nov 2011 | [Game Update 21](Game-Update-21) |
| Game Updates 22 and 23 and the final-day notice | Nov to Dec 2011 | [Game Updates 22 and 23](Game-Updates-22-23) |

Each Game Update page has:
- the key findings
- a summary of where SWG-Source `master` matches live, lacks something, or differs
- a page for every requirement, grouped by system, with SWG-Source status, file and line evidence, and the matching qa-testing issues
- patch-note pages with a plain-English summary of every line

## Reading the patch-note tables

Each patch-note line has a plain-English summary and a link to the archived SOE page it came from. The **SOE text (fill in)** column holds a placeholder such as `{{SOE:21.0:L8}}`, meaning line 8 of the 21.0 notes. It is left blank on purpose, so the original wording can be added from the archived pages.

## Status labels

- **PRESENT**: SWG-Source `master` implements it as live had it.
- **PARTIAL**: some of it is there, or it differs in detail.
- **ABSENT**: no implementation found.
- **UNKNOWN**: not checked, usually because it is client-only.

All SWG-Source statuses come from reading the code and data. Nothing was run on a server, so treat these as leads to test, not verdicts.
