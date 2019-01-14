# Overview

This command is used to temporarily ban a target user for a set amount of time.

| Command Info | Tempban |
| --- | --- |
| **Syntax** | `//tempban <user> <duration> [reason]` |
| **Aliases** | None |
| **Permission** | Ban Members |
| **Related Pages** | [Ban](https://github.com/Wiildanimal/Arraybot/wiki/ban), [Unban](https://github.com/Wiildanimal/Arraybot/wiki/unban), [Punishment IDs](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs) |

<sup>[Don't Understand this table?](https://github.com/Arraying/Arraybot/wiki/Wiki-Help)</sup>

# Usage

The command requires both the user to punish and a time duration for the ban. The command supports a Discord Mention (@User#0000) or a user ID to select the user and the duration must be provided in seconds. A reason can also be optionally provided.

Eg. `//tempban @User 60` would produce:

![Example](https://i.imgur.com/PupoObL.png)

and then, after 60 seconds:

![Example](https://i.imgur.com/nMFiWLa.png)

## Punishment IDs


Like other moderation commands, Tempban will generate a 'Punishment ID' that can be viewed using [Lookup](https://github.com/Wiildanimal/Arraybot/wiki/Lookup).