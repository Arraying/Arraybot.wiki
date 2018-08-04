# Overview

The announcer command is used to manage Join and Leave messages.

# Syntax

The syntax of the command is `//announcer [join|leave] [toggle|channel|message]`.

Using no syntax (Just `//announcer`) shows information about the command:

![Example](https://i.imgur.com/fw3bVUm.png)

### Join

This manages a message sent when a new user joins the guild. Doing `//announcer join toggle` would toggle the message on or off.

#### Channel Management #####

You can use `//announcer join channel` to view the currently set message announcement channel or use `//announcer join channel <channel ID>` to set this channel.

#### Message Management ####

You can use `//announcer join message` to view the currently set announcement message or use `//announcer join message <new message>` to set this message.

### Leave

This manages a message sent when a user leaves the guild. Doing `//announcer leave toggle` would toggle the message on or off.

#### Channel Management #####

You can use `//announcer leave channel` to view the currently set message announcement channel or use `//announcer leave channel <channel ID>` to set this channel.

#### Message Management ####

You can use `//announcer leave message` to view the currently set announcement message or use `//announcer leave message <new message>` to set this message.