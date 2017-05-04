# Overview

The command is used for setting Arraybot's channels for join messages, leave messages mcstatus messages or modlogs.

# Syntax

The syntax of the command is `//channel [message type] [channel id]`.

Channel IDs can be found with [ID](https://github.com/Wiildanimal/Arraybot/wiki/Id), see below for message types.

### No arguments

This will display the sub commands.

![Example](http://i.imgur.com/dijld1X.png)

### Join Messages

If enabled, Arraybot will send a message to the chosen channel whenever a new user joins the guild.

### Leave Messages

If enabled, Arraybot will send a message to the chosen channel whenever a user leaves the guild.

### Status Messages

If enabled, Arraybot will send a message to the chosen channel whenever there is a new Minecraft Status Update.

The messages will look something like this:

![Example](http://i.imgur.com/bthZ9JP.png)

### Modlog Messages

If enabled, Arraybot will send a message to the chosen channel whenever a moderator of the server uses [ban](https://github.com/Wiildanimal/Arraybot/wiki/Ban), [kick](https://github.com/Wiildanimal/Arraybot/wiki/Kick) or [softban](https://github.com/Wiildanimal/Arraybot/wiki/softban).

The messages will look something like this: 

![Example](http://i.imgur.com/yCYpPLS.png)

## Enabling Messages

Set channels will only have their designated messages sent to them if the messages are enabled using [Announcer](https://github.com/Wiildanimal/Arraybot/wiki/Announcer)