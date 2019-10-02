

![](https://i.imgur.com/w7iH2xn.jpg)
![](https://i.imgur.com/M432Qah.jpg)
![](https://i.imgur.com/7SG0fIk.jpg)
![](https://i.imgur.com/gFJnAbl.jpg)
![](https://i.imgur.com/qYT4N4X.jpg)
![](https://i.imgur.com/QlYMPXT.jpg)
![](https://i.imgur.com/CbZM1qH.jpg)

===============================================================
Original discussion thread text for search result purposes:

SWGSOURCE
FORUMS
MARK FORUMS READ
SEARCH FORUMS
SUBSCRIBED FORUMS
SUBSCRIBED THREADS
NEW THREADS
SHOWCASESWG FILESMEMBERSCHAT1 / 13
/


Forums
SWG NGE Source Server Development
Support
HELP Unclaimable Vet Rewards
Discussion in 'Support' started by Tekaoh, Jun 28, 2017.

Subscribe to Thread
Tekaoh
Tekaoh
Active Member
Joined:Apr 20, 2017
Messages:32
Likes Received:6
#1Tekaoh, Jun 28, 2017
Today I tried claiming every single vet reward through the /claim menu on a brand new toon on a brand new account on a brand new server. Most worked, but some didn't. I wonder if we can figure out why and how to fix it.

These are the rewards that I was unable to claim:
screenShot0003.jpg screenShot0004.jpg

And this is the error that I get when I try to claim any of them:
screenShot0005.jpg

Any ideas?
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#2IrishDarkshadow, Jun 28, 2017
The first thing that comes to mind is that none of those are actually "vet rewards". They were email collection rewards and TCG items so that may be something behind it. I can't get to a server to check until tomorrow but I would try to spawn them via alternate means as a check.

Try to use the /object spawn command and the item from the /tangible folder and also try using /qatool lootsearch to see if they are avaialble that way. We may need one of the big brains to weigh in on why /claim doesn't work for these "non-vet rewards" though.
REPORT BOOKMARKLIKE + QUOTE REPLY
chantepierres
chantepierres
Member
Joined:Jan 25, 2017
Messages:17
Likes Received:2
#3chantepierres, Jun 28, 2017
I ha ve modify this for he spawn with cycle 90 days ect...
REPORT BOOKMARKLIKE + QUOTE REPLY
Tekaoh
Tekaoh
Active Member
Joined:Apr 20, 2017
Messages:32
Likes Received:6
#4Tekaoh, Jun 28, 2017
I don't know how the email collection system works. This test is literally the first I've heard of it lol. So I don't know where to start with those.

And I looked up a handful of the other items on swgwiki, and they all seem to be items awarded under unique circumstances, but not TCG. For example, the bobble-head c3po was a facebook milestone award. And the Sarlacc garbage cans were awarded based on account status. Same with the Echo Base Hologram. Seems like all the TCG stuff works. Just a bunch of one-off awards don't.

I'll keep trying to produce any of these awards by other means and I'll post if I get any to work.

As a sidenote, It looks to me kind of like a folder called series2 is missing from /object/tangible/tcg:
Capture.PNG
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#5IrishDarkshadow, Jun 28, 2017
I thought that Sarlaac thing was a TCG loot card but I might be confusing it with the Dianoga item.

The TCG folder that's missing is actually Series 8. The series 2 stuff is in either the series 2 or 3 folder. I did a piece of work a while ago to figure out all those items: https://www.swgsource.com/forums/threads/complete-list-of-tcg-loot-cards.314/

You can add the Light Bending Barc Speeder to your list of items awarded through "unusual" means. It was provided for gaining 4 buddy tokens by having four people subscribe using you as a reference. To obtain it right now in game you have to use /qatool lootsearch barc and it's listed there and can be claimed. Makes me wonder if any of those other items are similar. Can't check until tomorrow morning though.
REPORT BOOKMARKLIKE + QUOTE REPLY
Tekaoh
Tekaoh
Active Member
Joined:Apr 20, 2017
Messages:32
Likes Received:6
#6Tekaoh, Jun 28, 2017
IrishDarkshadow said: ↑
The TCG folder that's missing is actually Series 8. The series 2 stuff is in either the series 2 or 3 folder.
But there is no series2 folder. At least not on my server. Does that mean all the series 2 and series 3 stuff is all in series3 folder, and series8 folder is missing?
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#7IrishDarkshadow, Jun 29, 2017
That was a typo, that's what I get for using my phone to reply to threads, I meant the series 2 items are in the series 1 or 3 folder, only the actual folder for series 2 is absent. The Barn was a series 2 loot card item (structure_deed_barn) and it can be found in the series 1 folder. I'm not sure if that means SOE originally had all of the series 2 items set for release as part of series 1 and then delayed them and called the second release series 2 or if someone who put the dsrc together changed it to make it that way.

TCG series 8 contains things like Yoda's House and the Bespin / Cloud City House. Those houses are not in the current dsrc and neither are any of the other series 8 items. The entire Series 8 folder is missing.

There is something strange with that Bespin house though. It appears that someone attempted to add it into this version of the dsrc at some point but it was only partiallly done and the deed doesn't work. Series 8 was released at a point after the source code leak dates from so it's also possible that the Bespin house was being worked on in this dsrc and as such it's complete in that regard.
REPORT BOOKMARKLIKE + QUOTE REPLY
Tekaoh likes this.
Tekaoh
Tekaoh
Active Member
Joined:Apr 20, 2017
Messages:32
Likes Received:6
#8Tekaoh, Jun 29, 2017
IrishDarkshadow said: ↑
That was a typo, that's what I get for using my phone to reply to threads, I meant the series 2 items are in the series 1 or 3 folder, only the actual folder for series 2 is absent. The Barn was a series 2 loot card item (structure_deed_barn) and it can be found in the series 1 folder. I'm not sure if that means SOE originally had all of the series 2 items set for release as part of series 1 and then delayed them and called the second release series 2 or if someone who put the dsrc together changed it to make it that way.
Ah ok, that makes sense. So TCG doesn't seem to be responsible for any of the broken /claim menu items, at least as far as I can tell. Mostly just email collection items and a few one-off account status items.
REPORT BOOKMARKLIKE + QUOTE REPLY
TyroneSWG
TyroneSWG
Well-Known Member
Joined:Aug 16, 2016
Messages:55
Likes Received:15
#9TyroneSWG, Jun 29, 2017
I can claim these with Erusman's earlier release. Not sure if something got changed from then and now.
REPORT BOOKMARKLIKE + QUOTE REPLY
Tekaoh
Tekaoh
Active Member
Joined:Apr 20, 2017
Messages:32
Likes Received:6
#10Tekaoh, Jun 29, 2017
TyroneSWG said: ↑
I can claim these with Erusman's earlier release. Not sure if something got changed from then and now.
All of them? Like, can you empty the /claim menu? Which version is that?
REPORT BOOKMARKLIKE + QUOTE REPLY
TyroneSWG
TyroneSWG
Well-Known Member
Joined:Aug 16, 2016
Messages:55
Likes Received:15
#11TyroneSWG, Jun 29, 2017
Tekaoh said: ↑
All of them? Like, can you empty the /claim menu? Which version is that?
One of his first win32 releases.
REPORT BOOKMARKLIKE + QUOTE REPLY
Tekaoh
Tekaoh
Active Member
Joined:Apr 20, 2017
Messages:32
Likes Received:6
#12Tekaoh, Jun 29, 2017
TyroneSWG said: ↑
One of his first win32 releases.
1.9 is still available. Maybe I should try that. I don't have anything older unfortunately
REPORT BOOKMARKLIKE + QUOTE REPLY
Tekaoh
Tekaoh
Active Member
Joined:Apr 20, 2017
Messages:32
Likes Received:6
#13Tekaoh, Jul 27, 2017
Update:

I'm trying to claim items with the qatool vet rewards option and most of those options to claim things from qatool are broken. Seems like pretty much any entry that doesn't start with object/tangible/ doesn't work. That includes all the TCG stuff, all the later veteran rewards, and most of the misc stuff.
REPORT BOOKMARKLIKE + QUOTE REPLY
Write your reply...

Write your reply...

  
Users Who Are Viewing This Thread (Users: 1, Guests: 0)
Users Who Have Read This Thread (Total: 0)
Share This Page
 ABOUT US
Community for sharing and guides on how to get a SWG Server up and running. Our goal is to allow people to share information freely and publicly and to preserve that information.

 QUICK JUMP
Home
About
Forums
Downloads
 USEFUL LINKS
Alpha
Delta
Omega
 REGULATIONS
Forum software by XenForo™ ©2010-2017 XenForo Ltd.
 
 
 
SWGSource
Home
Help
Terms and Rules

===============================================================