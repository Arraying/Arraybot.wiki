# Overview

This command undoes a previous [Mute](https://github.com/Arraying/Arraybot/wiki/Mute) command by removing the assigned role. To learn more about how Arraybot's Mute works, see the [Mute Page](https://github.com/Arraying/Arraybot/wiki/mute). When used, this moderation command produces a [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs) and uses the [Punishment ID](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs) of the original muting.

| Command Info | Unmute |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//unmute <user>` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | None |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Kick Members (Default, [Can be customized](https://github.com/Arraying/Arraybot/wiki/mutesettings)) |
| **Related Pages** | [Mute](https://github.com/Wiildanimal/Arraybot/wiki/mute), [Tempmute](https://github.com/Wiildanimal/Arraybot/wiki/tempmute), [Mutesettings](https://github.com/Wiildanimal/Arraybot/wiki/mutesettings), [Punishment IDs](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs), [Modlogs](https://github.com/Arraying/Arraybot/wiki/Modlogs) |

# Usage

### User

The command supports a User Mention (User#0000) or a user ID to select the target user.

Eg. <code>//unmute <b>@Alec Alt</b></code> would produce:

![Example](https://i.imgur.com/doqC7KL.png)

With the following [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs):

![Modlog](https://i.imgur.com/AM1eCvX.png)

Note that the mod log provides the Punishment ID of the original Muting of the user.