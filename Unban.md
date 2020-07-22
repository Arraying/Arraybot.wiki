# Overview

This command revokes bans that are in place on users.

When used, this moderation command produces a [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs) and uses the [Punishment ID](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs) of the original ban.

| Command Info | Unban |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//unban <user>` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | None |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Ban Members. |
| **Related Pages** | [Ban](https://github.com/Wiildanimal/Arraybot/wiki/ban), [Tempban](https://github.com/Wiildanimal/Arraybot/wiki/tempban), [Punishment IDs](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs) |

# Usage

### User

To unban a user, provide a user ID.

Eg. `//unban 239050446214266881` would produce:

![Example](https://i.imgur.com/uC6oPyc.png)

With the following [mod log](Modlogs):

![Modlog](https://i.imgur.com/ZBdJYNi.png)

The command provides the Punishment ID of the original Banning of the user.