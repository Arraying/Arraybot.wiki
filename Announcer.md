# Overview

The announcer command is used to manage Join and Leave messages. Join and Leave messages also support [Placeholders](https://github.com/Arraying/Arraybot/wiki/Placeholders).

| Command Info | Announcer |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//announcer <join\|leave> <toggle\|channel\|message>` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | None |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Manage Server |
| **Related Pages** | [Placeholders](https://github.com/Arraying/Arraybot/wiki/Placeholders) |

# Usage

### No Arguments

Providing no arguments (Just `//announcer`) shows information about the command:

![Example](https://i.imgur.com/fw3bVUm.png)

### Join

This manages a message sent when a new user joins the guild. Doing `//announcer join toggle` would toggle the message on or off.

* **Channel Management**

You can use `//announcer join channel` to view the currently set message announcement channel or use `//announcer join channel <channel>` to set this channel using a channel mention, name or ID.

* **Message Management**

You can use `//announcer join message` to view the currently set announcement message or use `//announcer join message <new message>` to set this message.

### Leave

This manages a message sent when a user leaves the guild. Doing `//announcer leave toggle` would toggle the message on or off.

 * **Channel Management**

You can use `//announcer leave channel` to view the currently set message announcement channel or use `//announcer leave channel <channel>` to set this channel using a channel mention, name or ID.

 * **Message Management**

You can use `//announcer leave message` to view the currently set announcement message or use `//announcer leave message <new message>` to set this message.