Source: http://mattwalton12.github.io/CSC/

#Introduction

This is an addon I created for garry's mod due to the massive demand for an addon that makes it possible to communicate across many servers.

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