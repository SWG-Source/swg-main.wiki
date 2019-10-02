![](https://i.imgur.com/93TXAzX.jpg)
![](https://i.imgur.com/1iPY1ot.jpg)
![](https://i.imgur.com/sjzf0fb.jpg)
https://i.imgur.com/P0bpwPq.jpg

===============================================================
Original discussion thread text for search result purposes:

SWGSOURCE
FORUMS
MARK FORUMS READ
SEARCH FORUMS
SUBSCRIBED FORUMS
SUBSCRIBED THREADS
NEW THREADS
SHOWCASESWG FILESMEMBERSCHAT

Forums
SWG NGE Source Server Development
FAQ & Guides
How To Restore Tpfs ( Bases Method)
Discussion in 'FAQ & Guides' started by GreenRegulus, Oct 2, 2017.

Tags: guide restoring tpf tpfs
Subscribe to Thread
GreenRegulus
GreenRegulus
Member
Joined:Jun 28, 2017
Messages:14
Likes Received:6
#1GreenRegulus, Oct 2, 2017
Alright so this was the thing that no one was able to get it right, items bases in the tpf, so I had to do my own research and with the help from Erusman, Elour, Cekis, Iosnowore and Tyrone I was able to do my own method to restore tpf's in the correct way.


The first thing you have to do is open SIE and then open the sku.0 in the last Live game client.



Just open any iff from a item from patches 56 to hotfix 59.



Let's use the wod paintings as an example. object/tangible/painting

upload_2017-10-2_22-12-14.png

Now in the iff editor check it's base

upload_2017-10-2_22-12-31.png

It's not the same as other paintings so you have to find another item that uses the same base in the iff.


After some research checking iffs I've found that in the object/tangible/item there are some objects that use the same base like the publish gift 16.

upload_2017-10-2_22-12-46.png

Now go to the sys.server, find this item's tpf and use it as a template for items that use this base in the iff editor.

upload_2017-10-2_22-31-15.png

It uses those templates just like

upload_2017-10-2_22-32-3.png

Remember to change the item directory in the tpf.

So all you gotta do is find a item that has the iff as close as the other one (it has to have the same base).



This is all kinda simple but it makes the difference, I've tried to use other templates and a single number can make the item be broken (efol bed server crash :p) .


There are other tpfs that need more work and that I wasn't able to restore (script stuff), you can file their location in the rar attached in this guide.
Attached Files:
items that I wasn't able to restore-20171002T212235Z-001.zip
File size:166 KB
Views:0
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