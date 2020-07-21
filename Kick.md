# Overview

With this command, you can kick users. You can also optionally specify a reason. When used, this moderation command produces a [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs) and is assigned a unique [Punishment ID](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs).

| Command Info | Kick |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//kick <user> [reason]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | None |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Kick Members |
| **Related Pages** | [Punishment IDs](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs), [Modlogs](https://github.com/Arraying/Arraybot/wiki/Modlogs) |

# Usage

### User

This is the member whom to kick. This command supports a Discord mention (@User#0000) to select the user. Doing <code>//kick <b>@Alec Alt</b></code> would produce the following:

![Example](https://i.imgur.com/oqGybOL.png)

With the following [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs):

![Modlog](https://i.imgur.com/Q05aTRb.png)

### Reason

You can also specify a reason for kicking people. Doing <code>//kick <b>@Alec Alt</b> Test</code> would produce the following:

![Example](https://i.imgur.com/PnPY1PA.png)

With the following [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs):

![Modlog](https://i.imgur.com/DFI0Igx.png)