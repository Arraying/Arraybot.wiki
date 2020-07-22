# Overview

This command is used to ban people from the guild. You can also optionally specify a reason.

When used, this moderation command produces a [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs) and is assigned a unique [Punishment ID](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs).

| Command Info | Ban |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//ban <user> [reason]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | None |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Ban Members |
| **Related Pages** | [Tempban](https://github.com/Wiildanimal/Arraybot/wiki/tempban), [Unban](https://github.com/Wiildanimal/Arraybot/wiki/unban), [Punishment IDs](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs) |

# Usage

### User

To ban a user, provide a user mention or ID.

Eg. <code>//ban <b>@Alec Alt</b></code> would produce:

![Example](https://i.imgur.com/RzB8SZr.png)

With the following [mod log](Modlogs):

![Modlog](https://i.imgur.com/rGfTTnH.png)

### Reason

You can also optionally specify a reason to be recorded in the modlog.

Eg. <code>//ban <b>@Alec Alt</b> Test</code> would produce:

![Example](https://i.imgur.com/iWomwLI.png)

With the following [mod log](Modlogs):

![Modlog](https://i.imgur.com/1OTbPsu.png)