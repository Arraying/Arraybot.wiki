# Overview

This command is used to temporarily ban a target user for a set amount of time. This command generates a [Punishment ID](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs) when used.

| Command Info | Tempban |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//tempban <user> <duration> [reason]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | None |
| **Permission** | Ban Members |
| **Related Pages** | [Ban](https://github.com/Wiildanimal/Arraybot/wiki/ban), [Unban](https://github.com/Wiildanimal/Arraybot/wiki/unban), [Punishment IDs](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs) |

<sup>[Don't Understand this table?](https://github.com/Arraying/Arraybot/wiki/Wiki-Help)</sup>

# Usage

The command requires both the user to punish and a time duration for the ban. The command supports a Discord Mention (@User#0000) or a user ID to select the user and the duration must be provided in seconds. A reason can also be optionally provided.

Eg. `//tempban @User 60` would produce:

![Example](https://i.imgur.com/PupoObL.png)

and then, after 60 seconds:

![Example](https://i.imgur.com/nMFiWLa.png)