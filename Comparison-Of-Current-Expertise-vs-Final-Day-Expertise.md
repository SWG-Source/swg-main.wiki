This is a truncated version of the original thread which had over 1,100 images in it and detailed every expertise box for every profession. What is included here is just the posts highlighting the actual differences between the expertise in the current codebase and that of the final day version.

![](https://i.imgur.com/L6f4Qrf.jpg)
![](https://i.imgur.com/iU2in4j.jpg)
![](https://i.imgur.com/aZb2x5Z.jpg)
![](https://i.imgur.com/RThJlXP.jpg)
![](https://i.imgur.com/5mZsO6P.jpg)
![](https://i.imgur.com/XXLFHJs.jpg)
![](https://i.imgur.com/Kq6ASHg.jpg)
![](https://i.imgur.com/mYbbmCK.jpg)
![](https://i.imgur.com/puCyxxo.jpg)
![](https://i.imgur.com/ViMpBK4.jpg)
![](https://i.imgur.com/gGGYKoY.jpg)
![](https://i.imgur.com/H8sEEP2.jpg)
![](https://i.imgur.com/UTUMWLa.jpg)
![](https://i.imgur.com/F2d60fO.jpg)
![](https://i.imgur.com/QjBY7Pp.jpg)
![](https://i.imgur.com/32xuy1h.jpg)
![](https://i.imgur.com/r0KjzDf.jpg)
![](https://i.imgur.com/zQXGdOG.jpg)
![](https://i.imgur.com/hwtDz5t.jpg)
![](https://i.imgur.com/rpQlPSO.jpg)


===============================================================
Original discussion thread text for search result purposes:

SWGSOURCE
FORUMS
MARK FORUMS READ
SEARCH FORUMS
SUBSCRIBED FORUMS
SUBSCRIBED THREADS
NEW THREADS
SHOWCASESWG FILESMEMBERSCHAT1 / 43
/


Forums
SWG NGE Source Server Development
FAQ & Guides
Expertise - Full Comparison Of Current To "final Day" Versions
Discussion in 'FAQ & Guides' started by IrishDarkshadow, Jan 26, 2018.

Subscribe to Thread
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#1IrishDarkshadow, Jan 26, 2018 Last edited: Feb 14, 2018
Table Of Contents:

Beast Master_________Current_____Final Day____Differences
Bounty Hunter________Current_____Final Day____Differences
Commando__________Current_____Final Day____Differences
Entertainer___________Current____Final Day____Differences
Jedi________________Current_____Final Day____Differences
Medic_______________Current_____Final Day____Differences
Officer ______________Current_____Final Day____Differences
Smuggler____________Current_____Final Day____Differences
Spy_________________Current_____Final Day____Differences
Trader - Domestics_____Current_____Final Day____Differences
Trader - Engineering____Current_____Final Day____Differences
Trader - Munitions______Current_____Final Day____Differences
Trader - Structures______Current____Final Day____Differences

The initial premise here is quite simple - what is different between the version of expertise that we have in the current source code and the "final day" version from SOE. However, the complexity of that premise rises greatly when we look at the specifics involved in the aftermath of the release of the v3.3 VM.

For the comparison I am going to use the v3.1 and v3.3 VMs. The v3.1 contains a dsrc folder which holds the source code for that I'm going to refer to as our "current" version of expertise. The v3.3 contains that same dsrc folder but also employs a method nicknamed the "VOH method" which uses extracted files from the final day SWG client to overwrite the files in the server that are compiled from the dsrc folder when we run the build script. Essentially, we don't have source code for those files so each time you run the build script they are replaced and you have to copy them over again. The build script in v3.3 includes a segment which asks you if you want to merge them or not which greatly simplifies the process.

The usage of that method was worrisome when it was introduced into the VMs. The primary concern was that it was a break from restoring source code in an attempt to take a shortcut to a restored SWG server. Expertise being in a final day form was the primary temptation. There was suspicion that the method wouldn't truly restore final day expertise but would just make it look like it was restored when viewed in the SWG client.

It's been a couple of months now since the "final day" expertise was released and player testing has started to expose some of the suspected issues. A good example is the Emergency Shield ability for the Officer profession. It is not present in the v3.1 dsrc source code but it is present in the v3.3 VM within the extracted files. When you choose your Officer expertise boxes and select it, you are able to spend the points and it looks like the ability is now yours. When you try to use the ability you will then notice that it doesn't actually do anything. This is because while the server now holds the files for the ability and so does your client, the fact that those files are sync'd between client and server does not make up for the missing server side code that knows how to execute that ability. There are other affected abilities due to the same absent server side code. Grend has written some source code and updated some server side files in order to solve that problem.

This thread will show each expertise box for every profession from both the v3.1 and v3.3 expertise versions. That will allow us to visually compare the differences and inform us on what to expect when testing Grend's code.

Each post following this one will show a specific profession's expertise boxes firstly showing the overview and then going from top left to bottom right in a box by box fashion.
REPORT BOOKMARKLIKE + QUOTE REPLY
Scytale and Grend like this.
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#2IrishDarkshadow, Jan 26, 2018 Last edited: Jan 26, 2018
Beastmaster (current)
[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]

[​IMG]
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#3IrishDarkshadow, Jan 26, 2018 Last edited: Jan 28, 2018
Beastmaster [final day]
KEkREQB.jpg

XvgREbm.jpg

EBsetGU.jpg

AXSgfMW.jpg

uSapb1h.jpg

wJbiRxt.jpg

78VN5Zd.jpg

QBpLhm9.jpg

1TVECVL.jpg

EWAKJT0.jpg

3O9Zu9A.jpg

1h8L1Oh.jpg

D6FvsRC.jpg

d9RkHz4.jpg

dawjCk1.jpg

nSDFOFQ.jpg

IXCkR9B.jpg

jE2TeSr.jpg

XarzOkn.jpg

d6XaTYr.jpg

ojGfBsE.jpg

sdPqvcW.jpg

YMhbjvw.jpg

JmfoAO6.jpg

5fnBLRf.jpg

RAYKmgf.jpg

Jnhv7Su.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#4IrishDarkshadow, Jan 26, 2018 Last edited: Jan 27, 2018
Bounty Hunter [current]
Bounty Hunting Tree​
Lstkatw.jpg

kuPoaVG.jpg

pMWfwHc.jpg

m5YlluD.jpg

mXv797y.jpg

PT7I8dM.jpg

vLd9G52.jpg

waOFupI.jpg

BG5IYrN.jpg

wXtkd6I.jpg

MbF4Kzq.jpg

Dw3xFu2.jpg

2ElHC6p.jpg

vcTjGjP.jpg

J3oNmWy.jpg

pg5kaBJ.jpg

PPEvRbK.jpg

iF9sFQc.jpg

X4t2fTg.jpg

W7esthi.jpg

LM9cKli.jpg

QNvfli4.jpg

POR5uuc.jpg


Specialisation Tree​
LbofmT1.jpg

TzTbuSd.jpg

e1ZTN5G.jpg

G8ZnY1J.jpg

ARvjv5a.jpg

GTLQSzE.jpg

Di5daoi.jpg

GYqxUoD.jpg

uBZ4vSs.jpg

BjYfiXj.jpg

urwzlvE.jpg

7mImD9U.jpg

NxGNVy8.jpg

Mq3Psau.jpg

qHSw2Aw.jpg

bUT9mlT.jpg

OM2VgVM.jpg

t3vT7hZ.jpg

K18t8tB.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#5IrishDarkshadow, Jan 26, 2018 Last edited: Jan 31, 2018
Bounty Hunter [final day]
Bounty Hunting Tree​
KLyXr1P.jpg

4Hp25Ke.jpg

bMtG2np.jpg

ZyQ7Qoz.jpg

7pAUcR7.jpg

Yc4up6i.jpg

6tiXNOs.jpg

JDyacn2.jpg

i3fQctT.jpg

XXYlXxN.jpg

wWZNKKY.jpg​

pDCbhtX.jpg

uPwFKp9.jpg

X34GSn0.jpg

LdjvT5b.jpg

MtYVRg0.jpg

7JGPgUI.jpg

PZTaPsf.jpg

VOt3e1k.jpg

ORyu78u.jpg

A96rxCs.jpg​

PgqP2ge.jpg

v4pfIda.jpg

Specialisation Tree​
rtZckE5.jpg

pgn1ChC.jpg

A8HYUHO.jpg

7IDv6lI.jpg

a8uQ0U4.jpg

7tG5Abk.jpg

l5z995X.jpg

rnOazOk.jpg

T93jMO3.jpg

FZEm4D5.jpg

ddX6R4U.jpg

h0tPrp4.jpg

2v9TDq1.jpg

8foAI47.jpg

s2Vn5Y1.jpg

Fr8CyKx.jpg

nn07F49.jpg

dBQFehL.jpg

lOksu0V.jpg

0Gss61u.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#6IrishDarkshadow, Jan 26, 2018 Last edited: Feb 4, 2018
Commando [current]
Assault Tree​
GLGHkd8.jpg

uWEt6Rm.jpg

uXuBcTZ.jpg

0QD77WG.jpg

TThbPLu.jpg

hX8Fsgz.jpg

Bejc325.jpg

STMsFD6.jpg

TPjzKfk.jpg

E2Q43VP.jpg

p1R3Ydt.jpg

nV43fSC.jpg

GLmqp4R.jpg

IV0abvY.jpg

0n1XnDN.jpg

mB1b49B.jpg

KzSZxoZ.jpg

Hcn90Sc.jpg

uidEmCE.jpg

zHfNhvc.jpg

Qj1AcnF.jpg

oN2uW5O.jpg

Commando Tree​
p3wGvYt.jpg

1G5XhYt.jpg

Z5UfcZQ.jpg

RErvcjs.jpg

LVugVHb.jpg

YvfWKDA.jpg

m8uulSn.jpg

qJQzXBC.jpg

fwaPAXZ.jpg

dgtChks.jpg

OyTIeZD.jpg

g8uGlga.jpg

QyEljDD.jpg

DwLpO7d.jpg

X6WUyvs.jpg

R2SNyPB.jpg

q01llxS.jpg

edtewOq.jpg

JzLCo7G.jpg

kHTNzYw.jpg

VblZJU3.jpg

4N6nG4l.jpg

UbyKXvY.jpg

ceprtBv.jpg

a09O08d.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#7IrishDarkshadow, Jan 26, 2018 Last edited: Feb 5, 2018
Commando [final day]
Assault Tree​
RArUfHu.jpg

FJAlAxd.jpg

aCbsCMM.jpg

3qUP3XB.jpg

akyyUhu.jpg

hvOS1sI.jpg

sISoqKA.jpg

QlzAuLh.jpg

VJ4VE4M.jpg

UvqLCi6.jpg

ibx6LE3.jpg

bjRAJCh.jpg

NYeuEXg.jpg

OLucEeS.jpg

N6fPiyV.jpg

OMYUZht.jpg

LbylNuh.jpg

zyX0kLQ.jpg

2z0SutJ.jpg

y6XSjZC.jpg

jKlgLzQ.jpg

nHABHhm.jpg


Commando Tree​
Uw2pJT7.jpg

nlQgN8T.jpg

Z128IDV.jpg

iBNZjlH.jpg

ulrLRgz.jpg

isvGR5j.jpg

J1DR2fL.jpg

4q2csMi.jpg

y20QMr9.jpg

0uycN6h.jpg

OhUOzUM.jpg

FgDL2jk.jpg

jAaBtbv.jpg

4TZbMzv.jpg

8JxQ9kD.jpg

OxKsnFn.jpg

yujnpLq.jpg

KBuIKQC.jpg

UtDAOSV.jpg

NkKfFIZ.jpg

BJJVV64.jpg

e6uA65f.jpg

Gnuumd6.jpg

YdQ5dbE.jpg

Lt4cxjk.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#8IrishDarkshadow, Jan 26, 2018 Last edited: Feb 6, 2018
Entertainer [current]
Artiste Tree​
qcbH0HC.jpg

Gq0GdWF.jpg

Glmy7MB.jpg

y1pa8cV.jpg

0fQUnip.jpg

ld48Bq9.jpg

bqyf9RM.jpg

hMZqO68.jpg

cDGD5br.jpg

q4UOCzH.jpg

M7tsUVg.jpg

1SagGl8.jpg

6YLrtUb.jpg

8TDqSU0.jpg

Q2Yt9MT.jpg

pksukjs.jpg

9y7JlHH.jpg

MChtk92.jpg


Drama Tree​
YRSO19A.jpg

N3YClNF.jpg

rrqI8BI.jpg

ngdWCzh.jpg

c9o26Vx.jpg

uMYSV09.jpg

yFoaCCe.jpg

cXdrPF5.jpg

huyaH9J.jpg

vS9C6wl.jpg

gxj7Np9.jpg

4ZAHa6z.jpg

fprjbOu.jpg

K3ArCVx.jpg

YrhhovM.jpg

U2TPZPa.jpg

RwaX4WG.jpg

7qrjagz.jpg

2IMmmQc.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#9IrishDarkshadow, Jan 26, 2018 Last edited: Feb 6, 2018
Entertainer [final day]
Artiste Tree​

T5vde2c.jpg

F6oAh08.jpg

96XDs2O.jpg

u5nOLjG.jpg

1UbPYxC.jpg

KPgmhKM.jpg

hgtoJ4c.jpg

V050MUs.jpg

j9STD4f.jpg

cghUYN3.jpg

JZF5k2c.jpg

KYjtysX.jpg

kXZcXtt.jpg

txOlJwW.jpg

0sArCXC.jpg

ZXqaXu5.jpg

SJFup0c.jpg

ztgnAD3.jpg


Drama Tree​

uDilbMT.jpg

N3YClNF.jpg

AQgIPMB.jpg

sl3BUMr.jpg

3hW2T0K.jpg

oaNSDxX.jpg

bu8V6od.jpg

ZyWeVpk.jpg

MMTOX4i.jpg

CsiOPcp.jpg

QyhESK3.jpg

bC8i7tX.jpg

gYg5KrV.jpg

qbh3Gl8.jpg

9xH3pdZ.jpg

O8eDzQ0.jpg

q9vmjsE.jpg

evrVNof.jpg

wh7kN9d.jpg

Lrr2Zcu.jpg

cQFlGHs.jpg

rVlCvXX.jpg

uaQi2E6.jpg

gJZAQxL.jpg

ENpqwI9.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#10IrishDarkshadow, Jan 26, 2018 Last edited: Feb 8, 2018
Jedi [current]
General Tree​

jvxwwyz.jpg

wxWGnRo.jpg

DMXYbF7.jpg

eXc534Z.jpg

wGV1CXJ.jpg

KdePDho.jpg

JfpQooS.jpg

gnvly7a.jpg

ZUtlIdc.jpg

pmgu2ry.jpg

1LNYlRc.jpg

UB6LZtB.jpg

zWxKYCj.jpg

F87Vz9I.jpg

ggH6BfG.jpg

zu5h002.jpg

d7xdSZ5.jpg

75IGdFK.jpg

bRFkdW4.jpg

Path Tree​
YXf54Jc.jpg

qwOh1ri.jpg

HM8GYEU.jpg

AopKQky.jpg

HMCe8jc.jpg

PB8S6J7.jpg

uwYPM44.jpg

GEnOh8Q.jpg

gEeG2u6.jpg

FwBQ0NV.jpg

ALQFr3n.jpg

MxxRqQ0.jpg

zpNnolH.jpg

MQmjBpo.jpg

kEJValT.jpg

r0IRovm.jpg

M6WfxyI.jpg

SfIa4gk.jpg

E5w8OdK.jpg

G3FatdQ.jpg

u56kqDX.jpg

pEhMUCB.jpg

4i4ZGqE.jpg

aHSmfDM.jpg

vHFOI78.jpg

Dlv6gtg.jpg

6Bur9Vk.jpg

mHRivD1.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#11IrishDarkshadow, Jan 26, 2018 Last edited: Feb 8, 2018
Jedi [final day]

General Tree​
0L6c9ZJ.jpg

vMbFs43.jpg

MFf58u8.jpg

0zG8Uxc.jpg

jnixeRx.jpg

CFVb7gp.jpg

6nwz7Z4.jpg

aRpiWDA.jpg

ZbX5zlk.jpg

lQPZrtI.jpg

bt3fSJd.jpg

4Enn87s.jpg

gMnZmx1.jpg

04YrJLD.jpg

EyM2NpO.jpg

dc2bHKQ.jpg

1inV6Lm.jpg

ZyBc01Y.jpg

Wattsa5.jpg

MZCTvuJ.jpg

kNQySRR.jpg


Path Tree​
8VVt3n9.jpg

kyo1nXC.jpg

XMmLEq2.jpg

kr4MkYT.jpg

IlzKQIk.jpg

MnhhhI2.jpg

YsUGUtJ.jpg

qtN1nIz.jpg

KklZtPV.jpg

5yVOU68.jpg

mj7afiY.jpg

HQd0myR.jpg

eRkz0ad.jpg

FoRARCj.jpg

EuWQOwL.jpg

bXuT5Pd.jpg

zpljdHs.jpg

TCLNGcR.jpg

KFrQkjc.jpg

CrbmUKr.jpg

iCuQH78.jpg

4inG03Y.jpg

iFILYff.jpg

6FobS3O.jpg

tkbyjvi.jpg

2wgGjol.jpg

Mk8591p.jpg

Ndp6s1T.jpg

HlzJ3Pp.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#12IrishDarkshadow, Jan 26, 2018 Last edited: Feb 9, 2018
Medic [current]
Specialisation Tree​
jWhD1br.jpg

JV43K7g.jpg

Ve4EZOZ.jpg

9PMqhxD.jpg

7vPWUPF.jpg

6sb8TR8.jpg

jtjvJqp.jpg

4AWv5Fq.jpg

1kE8IQf.jpg

nX7i6TZ.jpg

rR3SOXo.jpg

PD103TM.jpg

SRzmFR2.jpg

QtOaR5m.jpg

wEydAF5.jpg

fvekofS.jpg

FP95KcH.jpg

MU9zV0Q.jpg

R70X8pw.jpg

ICHenc4.jpg

1cuvbB5.jpg

HaF58HM.jpg

ntGSws7.jpg

lUHZw2w.jpg

v1I5T0t.jpg


Survival Tree​
8KhIhca.jpg

KMKXLpP.jpg

CItsLCS.jpg

pu5IiLJ.jpg

Ys8kcwM.jpg

cgHwV2b.jpg

TbUPw10.jpg

8ZYJ88q.jpg

v0m1qGN.jpg

cwV80B6.jpg

qsW6EyF.jpg

hJGNXRy.jpg

63NatY8.jpg

rEq4LqB.jpg


isQLWyI.jpg

n3mXh5a.jpg

ycaCScB.jpg

pqsmLVl.jpg

KEz4AI7.jpg

ImU2EOP.jpg

JlDWIqb.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#13IrishDarkshadow, Jan 26, 2018 Last edited: Feb 9, 2018
Medic [final day]
Specialisation Tree​
dLBXKoO.jpg

cWy2iXB.jpg

jpSg9nU.jpg

ALWJTEi.jpg

INENohH.jpg

Yk73lZz.jpg

aPFgF59.jpg

Fgjonw8.jpg

2fUA1Wq.jpg

lBV4fdW.jpg

UsduGd7.jpg

WaJVcmH.jpg

U4chqKa.jpg

BnQ6fKe.jpg

jWcHe4y.jpg

q7bWASa.jpg

j4cySXn.jpg

EjwlIpE.jpg

TyKnmG3.jpg

2pCgLvI.jpg

4M85Iru.jpg

YVLmWdw.jpg

49w0PBj.jpg

O7ZaEDQ.jpg


Survival Tree​

ZvvQvBR.jpg

jrOTWaX.jpg

PSqRoKs.jpg

BbfqAzf.jpg

b2PEZ1e.jpg

JIvsmpM.jpg

Z2IYenW.jpg

2F3RUAz.jpg

kVOAxVG.jpg

1Q4keq4.jpg

2fWrkxm.jpg

YqNjXKA.jpg

DWkA2Km.jpg

FBa5ymG.jpg

zkLRJWB.jpg

Co0ir6W.jpg

FUlF1rJ.jpg

uy7Vafl.jpg

QKd9qay.jpg

ycDm0v9.jpg

u6dzbGD.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#14IrishDarkshadow, Jan 26, 2018 Last edited: Feb 11, 2018
Officer [current]
Specialisation Tree​
qBOL6xN.jpg

wiwWJ4S.jpg

kv1xdjp.jpg

SPConGI.jpg

Xi6NZdd.jpg

xGKVeiP.jpg

oDYUSa2.jpg

Eb2M36z.jpg

poAhmdp.jpg

RxMOY8q.jpg

XFtTsdC.jpg

sm3zQiE.jpg

Ive3kLN.jpg

TP1xgLd.jpg

SdSKCa9.jpg

SQdXruK.jpg

jojrqEJ.jpg

TNVyQiu.jpg

BQUJ09X.jpg


Squad Tree​
D5VBU1I.jpg

EIylmKo.jpg

s4Edooi.jpg

9gP6x9a.jpg

yKFOdwh.jpg

mFOzYul.jpg

hTljN9D.jpg

vdOIKZW.jpg

Hz98q0D.jpg

VGFzoTb.jpg

YJZ3JGP.jpg

1HvDxPp.jpg

0GvGi7P.jpg

FDCSwNc.jpg

kSBWVTd.jpg

LiNpDnD.jpg

OikwVfy.jpg

vcplLn0.jpg

LKpwlsh.jpg

TPnrVVd.jpg

9teBEK5.jpg

W6zEE69.jpg

U3mGWFm.jpg

dqh1r5S.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#15IrishDarkshadow, Jan 26, 2018 Last edited: Feb 11, 2018
Officer [final day]
Specialisation Tree​
37qlAzA.jpg

Jo83Xkh.jpg

pFKIT3R.jpg

cO9sfdL.jpg

Te8oAkr.jpg

DoGOSxn.jpg

BMDWZan.jpg

a3zsZ3n.jpg

HYC9QdG.jpg

hMzN74G.jpg

6qbSoXf.jpg

pYOX64G.jpg

wBZYYY5.jpg

MghwQH0.jpg

vfI3CTi.jpg

pmJLu5O.jpg

NiCQeLs.jpg

vH7dRlj.jpg

4lUigQw.jpg

pvTFXEJ.jpg

Onl0kbR.jpg


Squad Tree​
qWuE9tX.jpg

Rp6dGPz.jpg

fH327pd.jpg

3iyls3d.jpg

ZjYCWlG.jpg

n1h7xMr.jpg

w3cgyLn.jpg

mBq2Xq5.jpg

fTuLLd9.jpg

Rmk2xsv.jpg

80Lk6LG.jpg

5yR51L3.jpg

R8d1LcH.jpg

dEaFVn6.jpg

UiwAuLY.jpg

iEFupul.jpg

xRv9EzR.jpg

Q8wROkr.jpg

zoJ0Co7.jpg

jjAmlON.jpg

aXbUMQJ.jpg

rwjHs6D.jpg

fBCNFGB.jpg

lLHPx3k.jpg

RuDIzoR.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#16IrishDarkshadow, Jan 26, 2018 Last edited: Feb 11, 2018
Smuggler [current]
Scoundrel Tree​
NyuIYH4.jpg

aJjeJc0.jpg

LOTJ3GD.jpg

sQI9arN.jpg

poUzy0b.jpg

eyOCKbR.jpg

0eFwfip.jpg

vuhvYjd.jpg

DjzcRh3.jpg

PFr6OOm.jpg

G4a6t6C.jpg

PP465Sy.jpg

cxmh4a2.jpg

JXkFXCd.jpg

vrSrGny.jpg

XURfcZL.jpg

hpRD2QO.jpg

hRh7beC.jpg

l57poQm.jpg

TmqTfMy.jpg

A9RJBL4.jpg

jnnYJ4y.jpg

6IE3Hmi.jpg

cRDOM4D.jpg

tcYy6sJ.jpg


Smuggler Tree​

E5U64Vc.jpg

nsojFxY.jpg

HqvXdPO.jpg

553sSL1.jpg

UqZd9Mi.jpg

gr00lsG.jpg

4T2W7Qo.jpg

q9H0Xm1.jpg

Fm2LpJH.jpg

ZS59DyX.jpg

SlK5mhB.jpg

FHhuTCj.jpg

AlGxDnb.jpg

ckSNXgD.jpg

QcPC4uA.jpg

ZKtoHjL.jpg

AW1LI8T.jpg

7yvBe17.jpg

DxoCIZi.jpg

FdFdIRG.jpg

Y9ARjod.jpg

ycqTql8.jpg

ljll4tV.jpg

QRr2Kck.jpg

zCOiRXr.jpg

nNhG5iY.jpg

auJAQsn.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#17IrishDarkshadow, Jan 26, 2018 Last edited: Feb 12, 2018
Smuggler [final day]
Scoundrel Tree​
JRdEB1p.jpg

AyDRUrJ.jpg

KN7L6bg.jpg

Lrr9nv1.jpg

j8eTb6d.jpg

501NPoc.jpg

64Zu7RJ.jpg

2PZtPHn.jpg

xZ2jyof.jpg

1cMfiWW.jpg

RQgdxuj.jpg

ga5ZwZG.jpg

ua1p1LU.jpg

aPZtk1Z.jpg

8yKi90V.jpg

ztQaCwX.jpg

eKCdF12.jpg

2llzQGn.jpg

sCpjoML.jpg

y0Glc7B.jpg

v8wFD8B.jpg

ewODS3r.jpg

lJrRLih.jpg

u9rbDUo.jpg

WqpgSRo.jpg


Smuggler Tree​
ug9vjiQ.jpg

MYdVhx5.jpg

1gJTDjH.jpg

fEAAVRj.jpg

z3aLOaD.jpg

YnYVRYw.jpg

ToyENLP.jpg

cBdUODX.jpg

U6h9rtl.jpg

KlScPYq.jpg

6u67dgT.jpg

Vq6R1YH.jpg

xsPJnQA.jpg

chrt3AT.jpg

0Vs4omq.jpg

R4qOpgn.jpg

6LKRhjy.jpg

1PKkIvB.jpg

UWWFXiR.jpg

O1f1YF0.jpg

kPpY7UV.jpg

PAqPUFP.jpg

AKzIw3R.jpg

YqxwjbD.jpg

3B3WqFI.jpg

IkxrQRm.jpg

QtIhQGN.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#18IrishDarkshadow, Jan 26, 2018 Last edited: Feb 13, 2018
Spy [current]
Operative Tree​
E7sfTUs.jpg

hLfpFia.jpg

QQSUOUH.jpg

x1C33sb.jpg

fqThtGF.jpg

O2yEAIx.jpg

QBbnogB.jpg

HurlNnD.jpg

W6bzpv0.jpg

PJYieiO.jpg

ahu8DhE.jpg

cfQ8Usy.jpg

8AiYWUn.jpg

8gZNcHl.jpg

JaJZxT8.jpg

ztBQP7U.jpg

3FMCVgs.jpg

QSq3tan.jpg

vkVZmYi.jpg

D1qLAA5.jpg

qPZLEDX.jpg

aY1StKO.jpg

isE72V8.jpg


Spy Tree​
f8UWC3L.jpg

kfSZ3y3.jpg

Gs8xUxY.jpg

ruYxzfW.jpg

KhTewQs.jpg

p51XwZn.jpg

QHjgQqD.jpg

VQOemHN.jpg

VlIziJ7.jpg

sNFdi5k.jpg

uKNNHAi.jpg

Mc21Ea3.jpg

SQjSRTn.jpg

6KJjLnO.jpg

YKc9kMV.jpg

lmRiVf6.jpg

z3diRaC.jpg

ArkVrk4.jpg

ACJJbHb.jpg

TBxnTuW.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#19IrishDarkshadow, Jan 26, 2018 Last edited: Feb 13, 2018
Spy [final day]
Covert Tree​
RKRMQKN.jpg

e8NzluI.jpg

2zcNaDn.jpg

ByzqigF.jpg

pSqfDIM.jpg

JViYmjj.jpg

BMtEFjb.jpg

m9tgLdI.jpg

yrC6SNp.jpg

R5BM37O.jpg

cGlO0Ga.jpg

D6lfwZ3.jpg

LLX0zPV.jpg

ZB7KMPC.jpg

pmX77Sc.jpg

rFgMfTF.jpg

2Z64U6j.jpg

obB7AW9.jpg

LPnZya0.jpg

mTpS7EJ.jpg

qnB3R8X.jpg

yX3qQ3N.jpg

etBWmO2.jpg


Spy Tree​
uAUq1kC.jpg

ueBNQEi.jpg

SLLqirT.jpg

O0Ty12q.jpg

AYpjuyd.jpg

G8dwZ9s.jpg

sultHsr.jpg

3YW4oQu.jpg

VUBhWM8.jpg

amIAvIK.jpg

h6YK2vr.jpg

ZaVizlY.jpg

AdUrCUR.jpg

Y7ToIU8.jpg

A8XtoA9.jpg

SeYHaL4.jpg

3xJNMLM.jpg

Ye3zzLg.jpg

nEzivQg.jpg

PdyBRM3.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#20IrishDarkshadow, Jan 26, 2018 Last edited: Feb 13, 2018
Trader - Domestics
Domestics Tree​
8BrUiji.jpg

z3jk5F2.jpg

XyUqS7W.jpg

wN6KEBj.jpg

wq8ebmL.jpg

JWvZQtm.jpg

leAhNKz.jpg

SCyj21t.jpg

oDL3WCV.jpg

zL4bAAU.jpg

Fc9iI1d.jpg

usgTdTD.jpg

ARLAqgm.jpg

zSTYeov.jpg

yWo61hO.jpg

2dbg0gU.jpg

suS2Cc3.jpg

0lkANNw.jpg

4gWImKL.jpg

1eQYJ84.jpg


General Tree​
T609q3g.jpg

oooqQrF.jpg

9dj69W6.jpg

YgpR9lV.jpg

YRtj9mf.jpg

2yovJXY.jpg

uMnbJVL.jpg

WMWx9ZG.jpg

93HZ37T.jpg

zBozTGb.jpg

4wLUJNR.jpg

gtbScFO.jpg

sDzB03i.jpg

NS3pQ3I.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#21IrishDarkshadow, Jan 26, 2018 Last edited: Feb 13, 2018
Trader - Domestics [final day]
Domestic Tree​
fJB4A7f.jpg

ZTQuOVZ.jpg

p1qPaEB.jpg

v93rTNt.jpg

CP0HDpl.jpg

UqY8FJT.jpg

X6INcer.jpg

qR9JuVf.jpg

UqBJptD.jpg

0fSxj4o.jpg

f4HLP2F.jpg

EXTibxW.jpg

O1KX54L.jpg

3YpNJPf.jpg

xlWvngf.jpg

8GGpYgj.jpg

AGmbX80.jpg

z4ldYpX.jpg

rhqWZVh.jpg

xvjmtPH.jpg


General Tree​
MZ4khHH.jpg

Z4Xq9XB.jpg

JuWp0cs.jpg

rjVkK2r.jpg

vhELCrc.jpg

5fh1IfB.jpg

ywfl4SQ.jpg

WUNTuLM.jpg

xB1bSA9.jpg

l6DTcGl.jpg

bAF7oak.jpg

rPkamdS.jpg

E8Yzrxl.jpg

ylkae0b.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#22IrishDarkshadow, Jan 26, 2018 Last edited: Feb 14, 2018
Trader - Engineering [current]
Engineer Tree​
pbbdacO.jpg

LLfgGe7.jpg

qrDlQfG.jpg

8Oq4ShZ.jpg

BNg28Ed.jpg

dHd10Hh.jpg

fOFAbfe.jpg

Yhqe3sC.jpg

pYfMZa3.jpg

YQJqEgP.jpg

igmpNWl.jpg

4fMb8hu.jpg

rvllRc0.jpg

oAHZryc.jpg

GxcjRiH.jpg

ZBh96nO.jpg

op3BGZU.jpg

1cpCHM0.jpg

nB1kE63.jpg

oHJyleh.jpg


General Tree​
cYRVsrF.jpg

4MoKcAX.jpg

vkf2Oiq.jpg

trjUX3w.jpg

OOCxPra.jpg

iPbGGjr.jpg

V7viKWw.jpg

BbULili.jpg

T6CznWg.jpg

ULRhXu8.jpg

DC7LBAx.jpg

iF4oUxZ.jpg

QEgrVx3.jpg

UYRpSaJ.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#23IrishDarkshadow, Jan 26, 2018 Last edited: Feb 14, 2018
Trader - Engineering [final day]
Engineer Tree​
cYRVsrF.jpg

4MoKcAX.jpg

vkf2Oiq.jpg

trjUX3w.jpg

OOCxPra.jpg

iPbGGjr.jpg

V7viKWw.jpg

BbULili.jpg

T6CznWg.jpg

ULRhXu8.jpg

DC7LBAx.jpg

iF4oUxZ.jpg

QEgrVx3.jpg

UYRpSaJ.jpg


General Tree​
5jCgwnn.jpg

jga98Y0.jpg

bVmP1PO.jpg

bjb6wPH.jpg

5ClOL5p.jpg

rAh534R.jpg

KKfg8hk.jpg

VPbdxxn.jpg

VwQPqTG.jpg

b05oUp8.jpg

I5JnNdX.jpg

DcCiu1n.jpg

NfN5CUr.jpg

F1AwWAp.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#24IrishDarkshadow, Jan 26, 2018 Last edited: Feb 14, 2018
Trader - Munitions [current]
Munitions Tree​
nYzBPqX.jpg

xD2m5hc.jpg

GfSd10e.jpg

PrKAz9V.jpg

planOUx.jpg

iapmmQZ.jpg

uVQABcd.jpg

6v6DZHc.jpg

NASz7Ck.jpg

qXCLGYH.jpg

3N3sJoX.jpg

QJ0OETM.jpg

U3qlhfK.jpg

GBrX12w.jpg

4MtkYqs.jpg

POpQR2O.jpg

YHC8Mzc.jpg

fTcIv7N.jpg


General Tree​
UOR9mlk.jpg

OdoSMaw.jpg

ABb2ZZA.jpg

SW6FTDI.jpg

YK3YwnC.jpg

2alYAV4.jpg

WqjoDtT.jpg

1ZaZEVV.jpg

troTaGd.jpg

yFVpqVt.jpg

rNPm011.jpg

CTn5jYw.jpg

dmWWpzv.jpg

8zFQYxE.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#25IrishDarkshadow, Jan 26, 2018 Last edited: Feb 14, 2018
Trader - Munitions [final day]
Munitions Tree​
pk7TMTs.jpg

zj6tqc1.jpg

CllQyqZ.jpg

WW0io8B.jpg

FoMAXid.jpg

I4SjEIm.jpg

DL06h2F.jpg

RobUmM1.jpg

uVqucXh.jpg

qoP9Usu.jpg

xGXOtZy.jpg

AZXKgp8.jpg

F8WvpLX.jpg

NNiElJd.jpg

m7xvbay.jpg

nNR4pyW.jpg

CwLNAhj.jpg

XumS0B6.jpg


General Tree​
gilVpUR.jpg

Y3GtFjz.jpg

R4SLrRx.jpg

r2U1B68.jpg

D7mGkll.jpg

fRfSxz8.jpg

nz274O8.jpg

NURUcle.jpg

cou9xpV.jpg

tXBXKqG.jpg

LaRiCOI.jpg

1gjsX14.jpg

ApgS6tm.jpg

3UoHj4B.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#26IrishDarkshadow, Jan 26, 2018 Last edited: Feb 14, 2018
Trader - Structures [current]
Structure Tree​
YMhNTj9.jpg

j0VpkZx.jpg

YqpX3T5.jpg

1mNIJgv.jpg

JMKVbum.jpg

iZOgVn9.jpg

ns5o3Q6.jpg

WIV9Q8r.jpg

4F5ZWjT.jpg

TYtdeLs.jpg

27se4Qc.jpg

r3n4Ln9.jpg

yZsqu3T.jpg

62EHema.jpg

dxVHHuz.jpg

LPhd1CR.jpg

XE21ygW.jpg

aUImlkb.jpg

ZwnG1kZ.jpg

wWM9lCs.jpg


General Tree​
OPIWe6k.jpg

AAuMRxA.jpg

92itopq.jpg

PYc0JQ4.jpg

ONOmVx9.jpg

NmGJht0.jpg

XoHvXXA.jpg

pL264wZ.jpg

075NdQA.jpg

YpgqpCg.jpg

R3RoAIL.jpg

MYtsHT3.jpg

MG7KSmE.jpg

kZM7Ic4.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#27IrishDarkshadow, Jan 26, 2018 Last edited: Feb 14, 2018
Trader - Structures [final day]
Structure Tree​
GXefULh.jpg

9GO4Lj6.jpg

fNUNbAF.jpg

y22VbHr.jpg

Ry07szc.jpg

yFggkTJ.jpg

wuHMCZ9.jpg

jOEIYPM.jpg

5uqaxBr.jpg

RKk49XO.jpg

BYJy2Ud.jpg

STLUwG5.jpg

SGY6A6T.jpg

Xz5RA1b.jpg

IxJPyLn.jpg

HQ5uXD1.jpg

MciKokG.jpg

oTQjfyv.jpg

Wl1uxV9.jpg

o3l1sz3.jpg


General Tree​
DXeHCab.jpg

L974Dyi.jpg

XS8n6Ev.jpg

F72I0rH.jpg

ttfVr7j.jpg

zk2HPKV.jpg

17NXM2a.jpg

8qdYSpj.jpg

NO9RVEG.jpg

4gfiLXW.jpg

oFl0XHm.jpg

0mxFwEF.jpg

2LOxjtg.jpg

7tAEpXL.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#28IrishDarkshadow, Jan 26, 2018 Last edited: Feb 5, 2018
Beastmaster Differences
The green colouring indicates that the skills / bonuses in that box of the current expertise code is included in a corresponding box of the final day expertise code.

The notes column is used to highight skills / bonuses that only exist in the final day version of expertise.

nLtDmzB.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#29IrishDarkshadow, Feb 5, 2018 Last edited: Feb 5, 2018
Bounty Hunter Differences

Green colouring indicates that the bonus added by that expertise box in the current version is included in a corresponding box in the final day version.

Red colouring indicates that the bonus added by that expertise box in the current version is not present in final day expertise i.e. it has been removed.

The Notes column indicates differences in the final day expertise boxes.

mHrAJUm.jpg

OPOA5km.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#30IrishDarkshadow, Feb 5, 2018 Last edited: Feb 5, 2018
Commando Differences

From everything I can see here the Commando expertise is already at final day in our current source code. I will test this explicitly when I finish up the rest of this thread.

Assault Tree
qWbx41h.jpg

Commando Tree
GKY9E8H.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#31IrishDarkshadow, Feb 5, 2018 Last edited: Feb 6, 2018
Entertainer Differences

Artiste Tree​
0jlCytN.jpg

Drama Tree​
d39bCPt.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#32IrishDarkshadow, Feb 5, 2018 Last edited: Feb 8, 2018
Jedi Differences
General Tree​
udbOdP5.jpg

Path Tree​
gniIu7k.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#33IrishDarkshadow, Feb 5, 2018 Last edited: Feb 9, 2018
Medic Differences
Specialization Tree​
sHAKZJP.jpg

Survival Tree​
6KhHS30.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#34IrishDarkshadow, Feb 5, 2018 Last edited: Feb 11, 2018
Officer Differences
Specialization Tree​
ZUVWVtp.jpg

Squad Tree​
0v7CLsi.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#35IrishDarkshadow, Feb 5, 2018 Last edited: Feb 12, 2018
Smuggler Differences
Scoundrel Tree​
OhXPaUQ.jpg

Smuggler Tree​
wEiFUu0.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#36IrishDarkshadow, Feb 5, 2018 Last edited: Feb 13, 2018
Spy Differences
Operative Tree​
IVBHkvQ.jpg

Spy Tree​
VkGNWJx.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#37IrishDarkshadow, Feb 5, 2018 Last edited: Feb 13, 2018
Trader - Domestics Differences

Domestics Tree​
22FKPsv.jpg
General Tree​
LuhvNGZ.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#38IrishDarkshadow, Feb 5, 2018 Last edited: Feb 14, 2018
Trader - Engineering Differences
Engineering Tree​
hjo7NL9.jpg
General Tree​
LuhvNGZ.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#39IrishDarkshadow, Feb 5, 2018 Last edited: Feb 14, 2018
Trader - Munitions Differences
Munitions Tree​
ZsuILq8.jpg

General Tree​
LuhvNGZ.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#40IrishDarkshadow, Feb 5, 2018 Last edited: Feb 14, 2018
Trader - Structures Differences
Structures Tree​
jpeDSlO.jpg
General Tree​
LuhvNGZ.jpg
REPORT BOOKMARKLIKE + QUOTE REPLY
carnagehunts
carnagehunts
Member
Joined:Jan 4, 2018
Messages:22
Likes Received:3
#41carnagehunts, Feb 22, 2018
Wow amazing man, will this be one of the changes that will be pushed out with 3.4?
REPORT BOOKMARKLIKE + QUOTE REPLY
IrishDarkshadow
IrishDarkshadow
Well-Known Member
Joined:May 18, 2017
Messages:441
Likes Received:131
#42IrishDarkshadow, Feb 22, 2018
carnagehunts said: ↑
Wow amazing man, will this be one of the changes that will be pushed out with 3.4?
I am not sure if the profession changes analysis will be done prior to v3.4 or v1.1 and that's a pre-req for getting all of this stuff into a comprehsive update. The restoration work will be done on it using the v1.1 platform and posted here on the forums so that Erusman could add it to his v3.4 if he wants to.
REPORT BOOKMARKLIKE + QUOTE REPLY
carnagehunts
carnagehunts
Member
Joined:Jan 4, 2018
Messages:22
Likes Received:3
#43carnagehunts, Feb 23, 2018
Cool man, been watching chat seems like everybody is hard at work.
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