When the server has been updated there will sometimes be a requirement for the client to also be updated. In order to do that you will need to configure your Windows PC where the client is located to use Git.

# Initial Git Setup For The SWG Client
If you haven't already, please install Git for Windows https://git-scm.com/download/win

* Now right click on your SWG client folder and choose **Git Bash Here** from the menu

![](https://i.imgur.com/VPzqyTs.png)

* Run this command: **git init**

![](https://i.imgur.com/lmnBQw3.png)

* Run this command: **git remote add -f origin https://github.com/SWG-Source/client-assets.git**

![](https://i.imgur.com/69TrF71.png)

* Run this command: **git checkout master**

![](https://i.imgur.com/r7TOxTb.png)

* Run this command: **git pull**

![](https://i.imgur.com/dpzBc7t.png)

Once that is done you will have downloaded the latest client patches, no further action is required on the client side at this point.

# Updating The Client On An Ongoing Basis
Periodically there will be content restorations performed by SWG Source and those can be downloaded for use in a similar manner.

* Right click on your SWG client folder and choose **Git Bash Here** from the menu
* Run this command: **git pull**

![](https://i.imgur.com/fj5vDzA.png)
