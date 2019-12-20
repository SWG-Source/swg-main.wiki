This guide is intended to get you from obtaining the software through to logging into the game which is running on your own server. So let's start that process by downloading some essentials.

# Virtualbox
First step is to download from here: https://www.virtualbox.org/wiki/Downloads
The current version as of this guide being written is 6.0.12
You will also need the client extensions from the same page, both are highlighted in this screenshot:
![](https://i.imgur.com/o79rwOI.png)

The next piece of the puzzle is the virtual machine itself which you can get in a couple of ways. This link is to the current version as of the time of this guide being written (https://drive.google.com/open?id=1egpkSIvFo0jqtGmp11CDpCHYVYZKCwHo). To ensure that you have the latest version you should go into the General channel of the SWG Source [Discord server](https://discord.gg/juBRZU7) and use this command: **!vm**

# Pre-configuration Info Gathering
Our next key task is to collect some information about your network so that you can be ready to supply key values when the VM / server needs them during the setup phase. It is very, very easy to get lost in the weeds with this part of the process as networking can be confusing. The primary cause of that confusion is that you first need to know what information you need but then you have to understand it in the context of YOUR network. I'm going to attempt to alleviate some of that by explaining (over explaining?) each piece of information as you gather it.

**Choosing a static IP Address for the VM**

Your home router automatically provides devices with an IP address. It does that by having a setting known as a "DHCP Range" (Dynamic Host Configuration Protocol) and we need to know the first and last address within that range so we can choose a free / empty / vacant address for the VM. The reason we need to do that is so that at some later time if a device connects to your router it does not get assigned the same address as you chose for your VM. So the router will handle that sort of dynamic IP assignment and your VM will instead have a static IP address. The majority of home routers give out addresses in the 192.168.x.x format. You can see the range I have set up on my router in this screenshot:
![](https://i.imgur.com/CPMudm3.jpg)
The DHCP range there goes from 192.168.1.20 to 192.168.1.50 so we know to avoid those addresses. We also have to take into account that the router itself has an IP address and we need to know that too.

![](https://i.imgur.com/gsu16Ek.jpg)

That screenshot gives us two important pieces of information....the router's IP and the subnet mask for the network. Firstly that means that we now know to avoid 192.168.1.254 when choosing the address for the VM. Secondly we need to know why that subnet mask is so crucial. 

![](https://i.imgur.com/haCZi2J.jpg)

To understand the subnet mask, if you look at that screenshot you can see how the four pieces of the IP address are paired up with the four pieces of the subnet mask. As in 192 from the IP address is matched up with the first 255 in the subnet mask. A relatively easy way to think of this IP address / subnet mask combination purpose is like how real world mail / snail mail works. The bare minimum information for a letter to be delivered in a very small town would be the street name and the house number on that street. So the subnet mask is used to split the IP address into the equivalent of a street name and a house number. Any part of the IP address that is paired with a 255 in the subnet mask is part of the "street name" and anything else left behind is the "house number". In this example that means we have 192 paired with a 255, 168 paired with a 255 and 1 paired with 255 leaving 254 paired with a 0. So that gives us the following:

_street name / network address = 192.168.1.0_

_house number / host address = 254_

The subnet mask has now served it's purpose, we can see that hosts are identified on the network by having a different number in that house number / host address slot (host is just another word for a device on the network such as a PC or VM). So....192.168.1 is the street and x.x.x.20 or x.x.x.45 or x.x.x.254 are all different houses on that street. 

Having this information now allows me to choose **192.168.1.100** as the static address for the VM. Using that address will avoid the DHCP range and the router (x.x.x.20 to x.x.x.50 and x.x.x.254 for the router). We can apply that IP address to the VM in multiple ways and we will deal with those later in this guide.

**Assessing Your CPU & RAM**
When we set up the VM later on we will need to know how many cores from the CPU and how much RAM we can / should allocate. We can get to that information in multiple ways but let's go with the quickest.  Right click on any blank / empty spot of your Windows taskbar along the bottom of the screen (unless you've moved it elsewhere). Choose **Task Manager** from the menu. Once it is open, click on the **Performance** tab at the top and you will see a screen like this:

![](https://i.imgur.com/KcTHEQP.jpg)

The first thing to note here is that this CPU has 8 cores and 16 logical processors (threads). So I would recommend that we would allocate 8 or less cores to the VM to avoid assigning logical processors / threads. 

We can also see in that screenshot that this PC has 64GB of RAM. The recommended amount of RAM to allocate to the VM is 16GB. That assumes that you want to run all zones (ground & space) at all times. If you need to allocate less RAM because your computer cannot afford 16GB then you can test that out by cutting down to 14GB or 12GB and seeing what the VM performance is like. The easier way to do that is just assign something like 4GB to the VM and then disable all but one or two zones in the cfg files within the VM (more on that later). For testing purposes I have run the VM with 4GB RAM allocated and just Tatooine (ground & space) active, that allows me to test something and restart the server quite quickly as I'm not trying to reload every zone for each reboot. In other words, there is some personal choice here in order to tailor the performance / experience to your particular setup.



# Importing The OVA File
The OVA (Oracle Virtual Appliance) file that you downloaded earlier needs to be imported into Virtualbox so that we can then get the SWG server up and running. The process is relatively straight forward. First things first, open up Virtualbox then use the option to "Import Appliance":

![](https://i.imgur.com/x1ZcTwt.jpg)

Click the folder icon to open up the menu where you can navigate to where you downloaded the OVA file earlier, it looks like this:

![](https://i.imgur.com/pWr97gj.jpg)

![](https://i.imgur.com/GHQSkbb.jpg)

Click Next and you will be presented with a screen where you can specify what resources are allocated to the VM. This is where the CPU and RAM info we gathered earlier will come into play.

![](https://i.imgur.com/FuO9uFB.jpg)

You can adjust up or down the amount of CPU cores allocated and also the amount of system RAM to suit your personal preference and / or system capabilities. Once you have completed your selections click **Import**. 

![](https://i.imgur.com/C0cB6Aa.jpg)

Wait for the dialog box to show progress has been completed so we can continue on to the next portion of the process.

![](https://i.imgur.com/VmQk90I.jpg)

# Setting Up The Virtual Hardware
This section is all about making final adjustments to the VM before we boot it up. Open up Virtualbox, locate the VM in the list and click on **Settings**.

![](https://i.imgur.com/wHhpz4T.jpg)

![](https://i.imgur.com/C2S8uX0.jpg)

Let's start by setting up the VM to allow us to copy and paste text into and out of it. This isn't a requirement but the functionality of having this feature can come in handy. Click General and then open the **Advanced** tab. Set the "Shared Clipboard" and "Drag 'n' Drop" to **Bidirectional**.

![](https://i.imgur.com/fTu2hHm.jpg)

We now have another opportunity to adjust the RAM allocation, click System and then **Motherboard**:

![](https://i.imgur.com/YkZfRYt.jpg)

Next up is System and then **Processor** where we have another chance to adjust the CPU core allocation:

![](https://i.imgur.com/6a13PoP.jpg)

This next one is critical to get right. Click Network and then **Adapter 1**:

![](https://i.imgur.com/o296aR0.jpg)

The important settings in here are "Attached To" and "Name". 

Having "Attached To" set to use the network card your PC uses to get to the internet is what allows the VM to piggyback on that internet connection in order to access the software repositories and download the components of the SWG Server. 

The "Name" field is where you identify the specific network card that your PC is using to access the internet, not the VM, the actual physical network card in your PC that is connected to your router.

There is one more useful piece of information in this screen that we can use for something advanced later on. Take note of the MAC Address field here. You can copy and paste the value into a text file if you choose to. This can later be used to inform your router that when it sees a request from this MAC Address to be assigned an IP Address that a specific one should be provided, this is known as a DHCP Reservation but that's not needed at this point in the process. 

This next one is optional too, it allows for faster USB transfer rates by allowing the VM to use USB 3.0 which can be helpful when transferring files into and out of the VM using USB devices. Go to USB then select **USB 3.0 (xHCI) Controller**:

![](https://i.imgur.com/1CsoDbD.jpg)

Yet another optional piece comes up next, the ability to have a folder sitting on your PC which shows up inside the VM too. This is the method I typically use when doing dev / restoration work inside the VM and find myself needing to share files back and forth. Go to Shared Folders and you will see this: 

![](https://i.imgur.com/si5fAf4.jpg)

Click the Add Shared Folder icon over on the right side of the window to get this screen:

![](https://i.imgur.com/qcBuC3E.jpg)

Click the drop down arrow on the "Folder Path" dialog box to get this screen:

![](https://i.imgur.com/Qg6L2Ty.jpg)

Click on Other... to see options for where to place the folder on your PC that you want to be accessible from within the VM: 

![](https://i.imgur.com/AY3zVaS.jpg)

I typically use a folder on my desktop called "allusers" as you can see in the screenshot and then click **Select Folder**. You will now see that folder location in the dialog box and you should then select the A**uto-mount** option before clicking **OK**. 

![](https://i.imgur.com/Ftui1SF.jpg)

Once that is complete, it's moment of truth time....boot up the VM. Locate it in the Virtualbox main menu, right click on it, hover over **Start** and then click **Normal Start**.

![](https://i.imgur.com/O9LuNao.jpg)

Once that part is successful you will see this desktop environment:

![](https://i.imgur.com/cAH6hb8.jpg)

If you look at the information along the right side of the desktop you will notice that the IP Address there is something we have been randomly asssigned (dynamically...DHCP) by the router. That will not work for our purposes and so we need to change that to be the static IP address that we settled upon earlier in this guide. The next phase of this process is likely the most common point of failure for people trying to get this VM up and running the SWG Server. Getting this part right will make everything else relatively easy to do.


# Configuring IP Connectivity Inside The VM
(NOTE: This section of the guide will need updated. The addressing information in this section is still good, but the configuration should now be done in YaST instead. You can find YaST in your applications menu.)

The first step here is to locate the applet where we can configure the virtual network card within the VM. To do that follow the 3 highlighted steps in this screenshot:

![](https://i.imgur.com/fDgIqqJ.jpg)

That will bring you to this screen where you can select "Wired Connection 3" and then click the gear icon. If you don't have that connection then choose the one which the screen indicates has been used most recently.

![](https://i.imgur.com/4op2u7H.jpg)

Now click on the "IPv4 Settings" tab and click the indicated drop down arrow: 

![](https://i.imgur.com/fcEMJaA.jpg)
![](https://i.imgur.com/zkXksH4.jpg)

Choose **Manual** from the options in that menu. The next part is where we are going to put some of that information we gathered earlier to use. Click on the **Add** button and then click in the **Address** field to we can enter some values.

![](https://i.imgur.com/oZWrUDr.jpg)

The static IP address that we chose earlier was 192.168.1.100 and so we should put that in the Address field:

![](https://i.imgur.com/bIgT2hE.jpg)

We have a couple of options for the next field. Inside the VM it is called "Netmask" but we saw that earlier as the Subnet Mask when we checked the settings in the router. You can enter the 255.255.255.0 value in the Netmask field. For extra class credit you could also enter 24 in that field as each 255 in the subnet mask counts as 8 bits and we have three 255s in the subnet mask giving a total of 24 bits. Either method will work.

![](https://i.imgur.com/FWLS6AG.jpg)

The next value we need is the **Gateway** address. This is telling our virtual network card within the VM what the IP address is for the device that will give it access to the outside world (internet). We know from earlier that the device needed here is the router and we also know that it's address is **192.168.1.254** so enter that here (or whatever that value was for YOUR router).

![](https://i.imgur.com/P481WAA.jpg)

Our next task is to teach the VM how to resolve names to IP addresses. This is essentially the same as how we deal with our phones these days. Nobody knows anybody's actual phone number, even their own most times. You say to the phone "Hey Shitty, send George a text "I still can't forgive you for replacing Wookiees with Murder Bears in episode 6. How about drinks on Saturday?". The phone takes "George" and checks the address book for a phone number and then sends the message for you. So when we run the server build script inside the VM and it tries to get to Github.com the VM will use the DNS (Domain Naming Service) server addresses to translate that into an IP address. The typical approach I use with the VM is to have two DNS servers....the first one being the router as that knows the devices inside your network and the second one is the primary Google public DNS server which should know the devices on the internet. You enter both addresses with a comma between them and no spaces as in this screenshot:

![](https://i.imgur.com/lupVqNr.jpg)

When you try to save your changes you will be prompted for a password (hint: it's swg). Type it in and click **Authenticate**.

![](https://i.imgur.com/XD4WS9T.jpg)

# Updating the HOSTS File

Just as the DNS servers work to resolve names like github.com to IP addresses you have a file inside the VM which does the exact same job but internally, the **hosts** file. It's basically local network DNS. The Oracle service on the VM that runs the database needs to be able to send and receive data to a host called swg (your VM's default name). The downloaded OVA file that you used to create your VM is configured by default to use the IP address that was originally assigned to the VM when it was created. That address will not match the static IP address you chose for your VM (192.168.1.100) earlier and so we need to update that file. To do this open a terminal window: 

![](https://i.imgur.com/PHOmJSj.jpg)

The first thing to do is elevate our privileges within this terminal (go into admin mode). Type in su root and hit enterto do that.

![](https://i.imgur.com/Ksvtxku.jpg)
![](https://i.imgur.com/3AOuS5e.jpg)

Type in the password (it's swg) and hit enter. You won't see any indication on the screen that you typed any characters in. That's a security feature to ensure that anybody snooping over your shoulder doesn't know who many characters are in your password. You should then see this screen:

![](https://i.imgur.com/MJN6y6a.jpg)

Now we need to begin to edit the hosts file by using this command: **nano /etc/hosts**

![](https://i.imgur.com/dNhORQ9.jpg)

The initial state of this file includes two entries for the swg hostname as shown here:

![](https://i.imgur.com/3498t5t.jpg)

We only need one of these for our purposes so you can remove the first one alter the second one to use static IP address of the VM (192.168.1.100):

![](https://i.imgur.com/5OyiXFh.jpg)

Now press ctrl and o to write out (save) your changes. The bottom of the terminal window will show you the filename it will save your changes to, just hit **enter**.

![](https://i.imgur.com/PQcsWFG.jpg)

You can then see confirmation at the bottom of the window that your changes have been saved / written.

![](https://i.imgur.com/3aJrg3z.jpg)

Before we proceed any further... **REBOOT THE VM**

# Testing IP Connectivity For The VM
This sectional is completely optional but is a solid way to know that your VM is operating as required from a connectivity standpoint. Before doing these tests you need to know that using ctrl+c (press and hold ctrl then press c) will terminate the command being run. This is how you can do one test, stop it and move on to the next one.

Test #1 - **ping localhost** 
This will establish that TCP/IP is working within the VM, if this fails then the VM is fundamentally borked and to save time you should delete it, extract a new one from the OVA file and start all over again.

![](https://i.imgur.com/aZDMYH7.jpg)

Test #2 - **ping 192.168.1.100**
This will establish that the static IP we chose and assigned to the VM is working properly. If this fails then you should revisit the section of this guide about assigning the static IP address and identify where a mistake was made.

![](https://i.imgur.com/lDT6u4U.jpg)

Test #3 - **ping 192.168.1.254**
This will establish that the VM is able to communicate with the router. If this fails then you should check the IP setup and ensure that the gateway value was entered correctly and the netmask also.

![](https://i.imgur.com/4bRiwHZ.jpg)

Test #4 - **ping google 8.8.8.8**
This will establish that the VM can send traffic through the router to the internet. If this fails then you should check that your internet connection is actually working and then check the gateway value in the IP configuration of the VM.

![](https://i.imgur.com/raEU3PR.jpg)

Test #5 - **ping swg**
This verifies that the update to the hosts file was successful. You should see responses coming from the static IP you assigned to the VM. If this fails then you need to check the changes made to the hosts file and correct those where needed.

![](https://i.imgur.com/At9iOez.jpg)

Test #6 - **ping google.com**
This verifies that the VM can use DNS servers on the internet to resolve hostnames. If this fails then you should check that the DNS configuration is correct. You can also swap out the 8.8.8.8 in the configuration for 8.8.4.4 or even 1.1.1.1 just in case the primary google DNS server isn't available for some reason.

![](https://i.imgur.com/rU3lZAw.jpg)

# Creating The First Snapshot
This is a good point at which to make a save point / restore point / snapshot of the current state of the VM so that you can get back to this moment if you ever need to. Open up Virtualbox, locate the VM in the list and click on the icon just to the right of the VM's name.

![](https://i.imgur.com/WSwie2R.jpg)

Click on the **Snapshots** item:

![](https://i.imgur.com/vG8Eiea.jpg)

Click on the **Take** button:

![](https://i.imgur.com/YLx1drd.jpg)

You should then be presented with this screen:

![](https://i.imgur.com/mIPIceQ.jpg)

Name the snapshot something that makes sense to you so that you will understand it's purpose later on:

![](https://i.imgur.com/wQcDGL2.jpg)

You will then see this progress bar:

![](https://i.imgur.com/QrTzTXi.jpg)

You now have a backup of the VM as it currently stands i.e. with full connectivity but no work done on the SWG server yet.

# Building The SWG Server
Now it's time to start compiling the SWG server itself. On the desktop you will find an icon titled "Run This Then ./install.sh" so double click that and it will create a swap file for your VM. At that point run the "./install.sh" script to initiate the build process. Once you see that it is active you are looking at about 60 mins where you have nothing to do but watch progress on the screen. At some points it will look like nothing is happening (e.g. compile_tpf) but wait it out and you will see more updates on the screen before too long. Upon completion the terminal window will close, returning you to the desktop. 

![](https://i.imgur.com/zBQ1J1c.jpg)

The following sequence of screenshots show the process unfolding at various intervals:

![](https://i.imgur.com/HOzVIP3.jpg)
![](https://i.imgur.com/iEmNPar.jpg)
![](https://i.imgur.com/5h76uIy.jpg)
![](https://i.imgur.com/hG0lXKf.jpg)
![](https://i.imgur.com/29VLC77.jpg)
![](https://i.imgur.com/9PiGDM9.jpg)
![](https://i.imgur.com/G4j7HvS.jpg)
![](https://i.imgur.com/BI2lOrL.jpg)
![](https://i.imgur.com/oa0EdHM.jpg)
![](https://i.imgur.com/LFV0E9l.jpg)
![](https://i.imgur.com/OvzqxmC.jpg)
![](https://i.imgur.com/nxOORB8.jpg)
![](https://i.imgur.com/cYD9uoM.jpg)
![](https://i.imgur.com/2mTrqJu.jpg)
![](https://i.imgur.com/KDm8yoy.jpg)
![](https://i.imgur.com/m0fw5HG.jpg)
![](https://i.imgur.com/ymQgrF7.jpg)

Now that the server has compiled, it's time to start it up.

# How To Start The SWG Server
On your desktop you have a shortcut for Terminator and another on the taskbar at the bottom. 

![](https://i.imgur.com/MXlpqoy.jpg)

When you run Terminator you will see the signature quad panel layout. In the lower right pane you need to type **./stationchat** and in the left lower pane you need to type **./startServer.sh** : 

![](https://i.imgur.com/LK7hEwA.jpg)
Run each of those commands and you will see both servers begin their startup sequences. Depending on the resources allocated to the VM and how many ground / space zones you are running the time to completion will vary. On my system it takes about seven minutes for all zones to boot up but I've seen it take up to 15 minutes for lesser systems.

![](https://i.imgur.com/7N7w4rA.jpg)

When the process completes you will see this screen:

![](https://i.imgur.com/k0xX34r.jpg)

# How To Stop The Server
Open up a terminal window and navigate to the swg-main folder by typing **cd swg-main** and then run ant stop to begin the shutdown procedure. It will look like this once complete: 

![](https://i.imgur.com/NW44562.jpg)

# Taking A Second Snapshot
Now that the SWG server is built and operational it's a prudent step to make another backup. So once more open the Virtualbox main menu, click the icon on the right side of the entry for your VM, click the snapshots button and then click on the **Take** icon at the top of the window.

![](https://i.imgur.com/53mwO2Q.jpg)

Name the snapshot something that will remind you that it's for a freshly compiled server.

![](https://i.imgur.com/s8YbPvk.jpg)

Once the progress bar completes you have a backup made that can return you to the moment where your server first worked.

![](https://i.imgur.com/i6M80b6.jpg)

# Connecting The Game Client To Your VM / SWG Server
The first thing you need for this is the game client which you can download by logging onto the SWG Source Discord, going into the #General channel and using the **!client** command to get the link. Once you have the SWG client on your PC open up the main folder and locate the **login.cfg** file.

Open the file in any text editor (notepad / notepad++) depending on your personal preference and then locate the line that starts with _loginServerAddress0=_ and then replace whatever IP address is there with the static IP address of your VM. It should look like this: 

![](https://i.imgur.com/N66Q4NV.jpg)

Save the changes and then launch the client so it can connect to your server.
