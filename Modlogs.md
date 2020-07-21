# Overview

This command is used to set the channel that moderation logs are sent to. Modlogs are sent every time a punishment is enacted or revoked on a user.

| Command Info | Modlogs |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//modlogs [new channel]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | `//moderatorlogs`, `//modchannel`, `//modchan` |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Manage Server |

# Usage

### No Arguments

Providing no arguments (Just `//modlogs`) shows the currently set modlog channel.

![Example](https://i.imgur.com/T43lpZG.png)

### Channel

To set the modlogs channel, you can provide the channel's name, channel ID or channel mention (#channelname).

Eg. <code>//modlogs <mark>#modlogs</mark></code> would produce:

![Example](https://i.imgur.com/cifaasd.png)