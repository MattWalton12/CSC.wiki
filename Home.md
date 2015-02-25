Source: http://mattwalton12.github.io/CSC/

#Introduction

This is an addon I created for garry's mod due to the massive demand for an addon that makes it possible to communicate across many servers.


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


#Developing with CSC

I decided to make a PHP class so that people can integrate CSC with their community website easily.

The class file can be found [here](https://github.com/MattWalton12/CSC/blob/master/misc/csc.class.php).

####Basic example

`require_once("csc.class.php");` You first need to include the class file so we can use its functionality in our script.

`$chat = new CSC("127.0.0.1", 13375, "abc123", "WEB");` Create a new CSC object.

####Parameters:

1. Host/IP of the remote server you wish to communicate with.
2. The CSC port of the remote server.
3. The password of the remote server.
4. The ID that will show up in the chat , use "" to not use an ID.

`$chat->send("Matt", "Hello world!");` - Sends the message Hello world! with the player name of Matt into the chat on the remote server, you can also specify "" as the first parameter to get rid of the name.

`$chat->get(5);` - Gets the last 5 messages on the server, return type is object.

####Chat Get Object:

The structure of the object returned from the get function is as follows

Message
  name (Name of player who sent message)
  server (ID of server which sent message)
  time (Time message was received)
  message (Message text)

####Additional functions

I added some additional functions to make it easy to communicate with multiple servers without creating multiple php objects.

**$chat->setHost($HOST)** - Update the host/IP of the remote server.

**$chat->setPort($PORT)** - Update the port of the remote server.

**$chat->setPassword($PASSWORD)** - Update the password of the remote server.

**$chat->setID($ID)** - Update the ID