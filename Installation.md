#Installation

This addon **REQUIRES** [gmsv_glsock2](http://facepunch.com/showthread.php?t=1234005)

1. Download and place [gmsv_glsock2_win32.dll (windows)](https://mattmodules.googlecode.com/svn/trunk/gm_glsock/Release/gmsv_glsock2_win32.dll) or [gmsv_glsock2_linux.dll (linux)](https://github.com/MattWalton12/CSC/raw/master/misc/gmsv_glsock2_linux.dll)into _garrysmod/lua/bin_ in the servers you wish to run this addon on.

2. Download the CSC zip file , extract _addons/csc_ and place the csc folder the addons folders on the servers you wish to run this addon on.


#Configuration

In CSC there are two configuration files, they are both located in csc/lua/csc/ in your addons folder.

####Configuring sv_csc_config.lua

**csc.config.port** - This is the port that the chat server runs on, this can be unique on each server as long as you use the port you defined when it comes to adding the servers. You cannot use the same port and IP as another CSC server. This port also CANNOT be the same port as your game server.

**csc.config.password** - This must be the same on all servers, this password is required so people cannot remotely spam your chat. I also recommend you use a strong password.

**csc.config.id** - This must be unique on each server, this is for the script to identify each server and also shows up in the chat.

**csc.config.alltext** - When set to true, all chat typed on the server will be broadcast across all servers

**csc.config.chatcmd** - When the above is set to false, CSC uses a chat command to use global chat, configure what chat command you want yo use here.

**csc.config.faillimit** - The amount of times a server can use a bad password before getting IP banned.

**csc.config.cooldown** - When using a chat command, you have the option to have a cooldown. This is the amount of seconds that cooldown lasts for (set to 0 to disable).

####Adding servers

Adding servers in CSC is simple, all it requires is for that server to be running the CSC addon.

Add the following code to the bottom of _sv_csc_config.lua_ **csc.addServer("IP", PORT)**

Replace IP with the IP or hostname of the server you wish to add, be sure to keep the quotation marks. Replace PORT with the port you defined in **csc.config.port** on the server you wish to add.

Continue this process for each server you wish to add, there are no limits for the amounts of servers in CSC.

####Configuring cl_csc_config.lua

_cl_csc_config.lua_ contains settings for the aesthetics of CSC.

You can get the RGB Color codes required from [colorspire](http://www.colorspire.com/rgb-color-wheel/)

**csc.config.idcolor** - Sets the color of the ID chat tag.

**csc.config.namecolor** - Sets the color of the name chat tag.

Source: [http://mattwalton12.github.io/CSC/](http://mattwalton12.github.io/CSC/)