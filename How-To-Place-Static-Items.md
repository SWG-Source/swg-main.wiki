
![](https://i.imgur.com/SkdywBT.jpg)



===============================================================
Original discussion thread text for search result purposes:

SWGSOURCE
FORUMS
MARK FORUMS READ
SEARCH FORUMS
SUBSCRIBED FORUMS
SUBSCRIBED THREADS
NEW THREADS
SHOWCASESWG FILESMEMBERSCHAT1 / 3
/


Forums
SWG NGE Source Server Development
Support
HELP How To Place Static Items.
Discussion in 'Support' started by Ehess, Aug 20, 2017.

Subscribe to Thread
Ehess
Ehess
Member
Joined:Oct 28, 2016
Messages:23
Likes Received:10
#1Ehess, Aug 20, 2017
Howdy folks, I had a quick question for placing a static item in the game - so that it becomes a permanent fixture even upon server reload.

What I have in mind is to place a static sign outside my house and would like it to stay.

In core3 this can be done in the .ws, can I do that here as well?

Or is it as simple and spawning the item in godmode and dropping it on the ground?
REPORT BOOKMARKLIKE + QUOTE REPLY
Vita
Vita
Member
Joined:Sep 24, 2016
Messages:10
Likes Received:8
#2Vita, Aug 20, 2017
You can persist it to the database manually, just spawn the item manually and type /object persist "object's oid", no qoutes, where "object's oid" is the number displayed under the object's name. This will put it into the server's oracle database so it will be there on server restart.
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow and Tekaoh like this.
Ehess
Ehess
Member
Joined:Oct 28, 2016
Messages:23
Likes Received:10
#3Ehess, Aug 20, 2017
Thank you Vita! That is a perfect description of how to do it!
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