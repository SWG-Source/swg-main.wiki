Auth refers to a feature that forces all accounts logging into the SWG Server to have a valid password. By default the VM will allow anything typed into the username dialog box in the SWG Client to create an account and login successfully with passwords having no effect at all. The Auth feature solves that issue.

# How To Enable Auth On The Server
With the SWG Server offline, go into the VM and use a text editor on this file: 

**/home/swg/swg-main/exe/linux/servercommon.cfg**

You will see the following contents: 

![](https://i.imgur.com/6D60StL.jpg)

The two highlighted lines are what we will need to change. Replace them with these lines:

**useExternalAuth=true**

**externalAuthURL=http://127.0.0.1/auth.php**

You can now boot up the server and Auth will be enabled requiring all logins to have registered accounts.


registering accounts (new & old)
client considerations