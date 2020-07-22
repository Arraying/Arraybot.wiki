# Overview

This command is used to temporarily ban a target user for a set amount of time.

When used, this moderation command produces a [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs) and is assigned a unique [Punishment ID](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs).

| Command Info | Tempban |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//tempban <user> <duration> [reason]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | None |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Ban Members |
| **Related Pages** | [Ban](Ban), [Unban](Unban), [Punishment IDs](Punishment-IDs) |

# Usage

### User

To temp mute a user, provide a user mention or ID and a duration in seconds.

Eg. <code>//tempban <b>@Alec Alt</b> 60</code> would produce:

![Example](https://i.imgur.com/AThKRs5.png)

With the following [mod log](Modlogs):

![Modlog](https://i.imgur.com/sSj60wo.png)

And after 60 seconds, the following [modlog](Modlogs):

![Modlog](https://i.imgur.com/79eYZHe.png)

### Reason

You can also optionally specify a reason to be recorded in the modlog.

Eg. <code>//tempban <b>@Alec Alt</b> 60 Test</code> would produce:

![Example](https://i.imgur.com/9zjtiGF.png)

With the following [mod log](Modlogs):

![Modlog](https://i.imgur.com/hyPAiWc.png)

And after 60 seconds, the following [modlog](Modlogs):

![Modlog](https://i.imgur.com/PHS3ipj.png)