# Overview 

This command Softbans a user. This bans the user, clears all of their messages from the past 24 hours and then unbans them.

When used, this moderation command produces a [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs) and is assigned a unique [Punishment ID](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs).

| Command Info | Softban |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//softban <user> [reason]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | None |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Ban Members |
| **Related Pages** | [Punishment IDs](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs) |

# Usage

### User

To softban a user, provide a user mention or ID.

Eg. <code>//softban <b>@Alec Alt</b></code> would produce:

![Example](https://i.imgur.com/8gg0TkR.png)

With the following [mod log](Modlogs):

![Modlog](https://i.imgur.com/QdPPKGZ.png)

### Reason

You can also optionally specify a reason to be recorded in the modlog.

Eg. <code>//softban <b>@Alec Alt</b> Spam</code> would produce:

![Example](https://i.imgur.com/Bny5cS3.png)

With the following [mod log](Modlogs):

![Modlog](https://i.imgur.com/RLxjsAk.png)