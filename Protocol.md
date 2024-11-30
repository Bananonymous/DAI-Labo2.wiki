---
title: Yet Another Simple Messaging Application<br>
abbrev: YASMA<br>
lang: en
# date: 2024-11-29
author:
- role: editor<br>
  ins: Bananonymous<br>
  name: Léon Surbeck<br>
  org: HEIG-VD<br>
  country: CH<br>
  url: https://github.com/Bananonymous
- role: editor<br>
  ins: Syseria<br>
  name: Nicolas Carbonara<br>
  org: HEIG-VD<br>
  country: CH<br>
  url: https://github.com/Syseria

# Introduction

This protocol is written in the context of the second *Practical Work* of the [DAI course](https://github.com/heig-vd-dai-course/heig-vd-dai-course/blob/main/16-practical-work-2/PRESENTATION.md) of HEIG-VD.<br>
With this document we will describe how our application works and communicate over the internet.

## Section 1 - Overview

The Yet Another Simple Messaging Application (YASMA) protocol is a communication protocol that allows the sending of text messages between users using a server as intermediary.

## Section 2 - Transport protocol

The YASMA protocol is a text message transport protocol. It must use the TCP (Transmission Control Protocol) to ensure the reliability of data transmission between a client and the server and must also use port 4242.<br>
The YASMA protocol must also use the UDP (User Datagram Protocol) to ensure the sending and receiving of global messages from the server to the clients and must use port 4343.

Every message must be encoded in UTF-8 and delimited by a newline character (\n). The messages are treated as text messages.

The initial connection must be established by the client.

Once the connection is established, the client is prompted by the server to enter a username (the username isn't required to be unique).

After the client has provided a username, it can starts sending messages to the server indicating the COMMAND to run and its arguments.

On the reception of a message the server will verify the content of the messages sent over by the clients to ensure that they are valid.<br>
<COMMAND> <content>

Once the message has been verified the server will execute the specified COMMAND if found and send an OK-message to the requester (client) or an ERROR-message otherwise.

Once a client has disconnected, the server must close the connection and remove the client from the list of connected clients and from the rooms its associated with.

## Section 3 - Messages
### Sending a message
The client sends a message to the current room if it is in any, to the global chat otherwise.
##### Request
```terminal
MSG <message>
```
- `message`: the message to be sent
##### Response
- `OK`: the message has been received correctly
- `ERROR <code>`: an error occured while receiving the message. The error is an integer between 1 and 1 inclusive. The error codes are as follow:
  - 1: the received message is empty

#### Creating a room
The server creates a room with the specified name and adds the requesting cient to it instantly.
##### Request
```terminal
CREATE_ROOM <name>
```
- `name`: the name of the room to be created
##### Response
- `OK`: the server created the room and added the client to it
- `ERROR <code>`: an error occured while creating the room. The error is an integer between 1 and 2 inclusive. The error codes are as follow:
  - 1: the name is empty
  - 2: the specified name is already used

#### Joining a room
The server adds the requesting client to the specified room.
##### Request
```terminal
JOIN_ROOM <name>
```
- `name`: the name of the room
##### Response
- `OK`: the server  adds the client to the specified room
- `ERROR <code>`: an error occured while joing the room. The error is an integer between 1 and 2 inclusive. The error codes are as follow:
  - 1: the name is empty
  - 2: the specified name was not found

#### Leaving a room
The server removes the requesting client from the current room it is in.
##### Request
```terminal
LEAVE_ROOM
```
##### Response
- `OK`: the server removed the client from the current room
- `ERROR <code>`: an error occured while leaving the room. The error is an integer between 1 and 1 inclusive. The error codes are as follow:
  - 1: the client is not currently in a room (global chat)

#### Changing nickname
The server changes the nickname of the requesting client to the specified nickname and announces the change to the global chat.
##### Request
```terminal
NICK <nickname>
```
- `nickname`: the new nickname of the client
##### Response
- `OK`: the server changes the client's nickname and announces the change
- `ERROR <code>`: an error occured while changing the nickname. The error is an integer between 1 and 1 inclusive. The error codes are as follow:
  - 1: the nickname is empty

#### HELP
The server prints the help menu to the requesting client, showing all the available commands and their usage.
##### Request
```terminal
HELP
```
##### Response
- In terminal
```
Usage:
  MSG <msg> - Send message to the current room if any, to global chat otherwise.
  CREATE_ROOM <room name> - Creates the specified room.
  JOIN_ROOM <room name> - Joins the specified room.
  LEAVE_ROOM - Leaves the current room.
  NICK - Allows you to change your nickname
  HELP - Display this help message.
  QUIT - Close the connection to the server.
```

#### QUIT
The server closes the connection to the client.
##### Request
```terminal
QUIT
```
##### Response
- `OK`: the server closes the connection

## Section 4 - Examples