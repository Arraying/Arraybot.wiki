# Overview

Announcements are custom messages that send in a specific channel one after an other continuously after a custom interval.

| Command Info | Announcements |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//announcements <toggle\|channel\|interval\|add\|delete\|info\|list>` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | `//announcement` |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Manage Server |

# Usage

**Sub Command Contents**

Sub Command | <abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | Description
--- | --- | ---
[No Arguments](https://i.imgur.com/632sggS.png) | `//announcements` | Shows sub commands
[Toggle](#toggle) | `//announcements toggle` | Toggles announcements
[Channel](#channel) | `//announcements channel <channel>` | Sets the announcements channel
[Interval](#interval) | `//announcements interval <minutes>` | Sets the announcements interval
[Add](#add) | `//announcements add <message>` | Adds an announcement
[Delete](#delete) | `//announcements delete <ID>` | Deletes an announcement
[Info](#info) | `//announcements info <ID>` | Shows info on an announcement
[List](#list) | `//announcements list` | Shows all announcements

***

### Toggle

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//announcements toggle` | `t`

This is used to enable or disable Announcements.

Eg. `//announcements toggle` would produce:

![Example](https://i.imgur.com/GYJtiGn.png)

or

![Example](https://i.imgur.com/U59AX72.png)

***

### Channel

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//announcements channel <channel mention\|channel ID>` | `c`, `ch`

This is used to set the channel that Announcements are sent to. The command supports a '#channelname' or a channel ID to select the channel.

Eg. `//announcements channel #announcements` or `//announcements channel 475565316819386378` would produce:

![Example](https://i.imgur.com/Swn7W4U.png)

Providing no arguments (Just `//announcements channel`) shows the currently set channel.

![Example](https://i.imgur.com/QdNvLVl.png)

***

### Interval

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//announcements interval <minutes>` | `i`

This sets the time interval in minutes between announcements.

Eg. `//announcements interval 30` would produce:

![Example](https://i.imgur.com/7sxTsmO.png)

Providing no arguments (Just `//announcements interval`) shows the currently set interval

![Example](https://i.imgur.com/vHIgMJr.png)

***

### Add

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//announcements add <message>` | `a`, `n`, `new`

This adds a message to the list of announcements. The message must be provided.

Eg. `//announcements add Test` would produce

![Example](https://i.imgur.com/A7qdXj9.png)

***

### Delete

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//announcements delete <announcement ID>` | `d`, `r`, `remove`

This deletes a message from the list of announcements. The Announcement ID of the target message is required, which can be found with [List](https://github.com/Arraying/Arraybot/wiki/Announcements/#List) and [Info](https://github.com/Arraying/Arraybot/wiki/Announcements/#Info).

Eg. `//announcements delete 1` would produce:

![Example](https://i.imgur.com/4ylD98S.png)

Note that this does not shuffle down all announcement IDs after the given ID, all other IDs will be unchanged.

***

### Info

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//announcements info <announcement ID>` | None

This displays the message of an announcement. You must provide the Announcement ID.

Eg. `//announcements info 3` would produce:

![Example](https://i.imgur.com/TaTzU9H.png)

***

### List

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//announcements list` | `l`

This displays a list of all Announcement IDs.

Eg. `//announcements list` would produce:

![Example](https://i.imgur.com/qg63WUa.png)