![](https://i.imgur.com/57tHCpC.jpg)
![](https://i.imgur.com/Z8gau89.jpg)
![](https://i.imgur.com/vGUbv1V.jpg)
![](https://i.imgur.com/pC2W5vZ.jpg)
![](https://i.imgur.com/owsXUbn.jpg)
![](https://i.imgur.com/btpnDLP.jpg)
![](https://i.imgur.com/lPlsucR.jpg)
![](https://i.imgur.com/jgCWZta.jpg)
![](https://i.imgur.com/CZd601b.jpg)
![](https://i.imgur.com/K47kwGz.jpg)
![](https://i.imgur.com/ndVdmFY.jpg)
![](https://i.imgur.com/jVjk1YW.jpg)
![](https://i.imgur.com/Ma8whfO.jpg)
![](https://i.imgur.com/ddVFDwu.jpg)
![](https://i.imgur.com/OPzEV6p.jpg)
![](https://i.imgur.com/MsHHhDY.jpg)
![](https://i.imgur.com/xODURnH.jpg)
![](https://i.imgur.com/dUm3doX.jpg)
![](https://i.imgur.com/AkuF2on.jpg)
![](https://i.imgur.com/C1Zjk3z.jpg)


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
FAQ & Guides
Nge For Dummies - Identify Missing Files
Discussion in 'FAQ & Guides' started by GreenRegulus, Aug 2, 2017.

Subscribe to Thread
GreenRegulus
GreenRegulus
Member
Joined:Jun 28, 2017
Messages:14
Likes Received:6
#1GreenRegulus, Aug 2, 2017
Do you want to identify which files from live are missing in the server but you think it is too boring and it takes a lot of time and you have to check each file one by one?

NOT ANYMORE! With this guide you will learn an easy and effective way to identify missing files or items in our client/server that exist in the live client files.

For this simple task you will need :
(- Time)
- The NGE client from live, which can be be found here - 


View: https://drive.google.com/file/d/0B7azK5MlNIA-ejNoYXF1SzVKLWM/view

- Erusman's last client file, which can be found in this
thread - https://www.swgsource.com/forums/threads/swg-nge-server-vm-debian-64-prebuilt-by-erusman.87/
- SIE - http://www.modthegalaxy.com/forums/thread-sie-3-7?pid=10067
- A program that can compare files from different folders and tell you
which ones are duplicates and which ones are missing. In this guide I will use UltraCompare
( use the trial version ) - https://www.ultraedit.com/downloads/ultracompare-download/

Now let's get to work:

1- Start by creating these 6 folders:
[​IMG]

2- Extract SIE to each one of the SIE folders.

3- Put each client file in their respective folders.

4- Let's start by opening the "SIE Live" folder. Now open SIE:
[​IMG]

5- Set this SIE's SWG directory to the folder of your Live client.
[​IMG]
[​IMG]

6- Now click in the "Open tree(s)" button:
[​IMG]

7- Scroll down until you find a file which name "sku0_client.toc" and open it:
[​IMG]

8- Now this is the part where my guide starts, in this guide we will be comparing some furniture items as an example.

9- Go to "object", "tangible", "furniture", "all". Use the " + " button on the left of the names.
[​IMG]
[​IMG]
[​IMG]
[​IMG]

10- Select all the files (select the first file, click SHIFT, don't release the key and click on the final file) , the number should be 233:

11- Now click in the "Extract directory" and select the "Files Live" folder:
[​IMG]
[​IMG]

12- After this close SIE.

14- Now open your "SIE Client" folder and do the same you did in here, but for the Erusman Client (set this SIE's SWG directory to your Erusman Client). Extract this files to the "Files Erusman" folder.

15- As you can see the number of files in the Erusman client is only 202, so there are 31 items missing items. You could check them one by one but it would be unnecessary and a waste of time.
[​IMG]

16- Now open UltraCompare and click here:
[​IMG]

17- Select the "all" folder that's inside the "Files Live" folder. "Files Live\object\tangible\furniture\all"
[​IMG]

18- Now do the same for the "all" folder inside the "Files Erusman" folder. "Files Erusman\object\tangible\furniture\all"
[​IMG]
[​IMG]

19-Now click this button.
[​IMG]

20- Now you can see which files are missing.
[​IMG]

Now you can do lists of what is missing in the NGE servers

Happy testing!
Attached Files:
1.png
1.png
File size:8.9 KB
Views:53
2.png
2.png
File size:27.7 KB
Views:53
3.png
3.png
File size:29.3 KB
Views:53
4.png
4.png
File size:30.1 KB
Views:53
5.png
5.png
File size:211.3 KB
Views:53
6.png
6.png
File size:31.3 KB
Views:53
7.png
7.png
File size:10.1 KB
Views:53
8.png
8.png
File size:11.3 KB
Views:53
9.png
9.png
File size:10.8 KB
Views:53
91.png
91.png
File size:169.1 KB
Views:53
93.png
93.png
File size:136.8 KB
Views:53
94.png
94.png
File size:181.1 KB
Views:53
95.png
95.png
File size:64.7 KB
Views:53
96.png
96.png
File size:59.9 KB
Views:53
97.png
97.png
File size:54.9 KB
Views:54
98.png
98.png
File size:52.3 KB
Views:53
99.png
99.png
File size:66.7 KB
Views:53
991.png
991.png
File size:54.1 KB
Views:53
992.png
992.png
File size:84.6 KB
Views:53
REPORT BOOKMARKLIKE + QUOTE REPLY
Kosh, bandit, Yubin and 2 others like this.
Yubin
Yubin
Active Member
Joined:Jun 29, 2017
Messages:25
Likes Received:3
#2Yubin, Aug 2, 2017
Well done!
REPORT BOOKMARKLIKE + QUOTE REPLY
GreenRegulus likes this.
Iosnowore
Iosnowore
Well-Known Member
Joined:Sep 26, 2016
Messages:60
Likes Received:6
#3Iosnowore, Aug 2, 2017
Awesome guide GreenRegulus. :)
SWG Vision of Hope
REPORT BOOKMARKLIKE + QUOTE REPLY
GreenRegulus likes this.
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