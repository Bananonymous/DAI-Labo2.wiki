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

This protocol is written in the context of the second *practical work* of the [DAI course](https://github.com/heig-vd-dai-course/heig-vd-dai-course/blob/main/16-practical-work-2/PRESENTATION.md) of HEIG-VD.<br>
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

Once the message has been verified the server will execute the specified COMMAND if found and send an OK-message to the clients or an ERROR-message otherwise.

