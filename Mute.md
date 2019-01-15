# Overview

This command mutes a user by assigning them a role. This role and the permissions required for this command can be customized in [MuteSettings](https://github.com/Arraying/Arraybot/wiki/mutesettings). If you are having trouble getting Mute to work, [see here](https://github.com/Arraying/Arraybot/wiki/mutesettings#further-help). This command generates a [Punishment ID](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs) when used.

| Command Info | Mute |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//mute <user> [reason]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | None |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Kick Members (Default, [Can be changed](https://github.com/Arraying/Arraybot/wiki/mutesettings)) |
| **Related Pages** | [Tempmute](https://github.com/Wiildanimal/Arraybot/wiki/tempmute), [Unmute](https://github.com/Wiildanimal/Arraybot/wiki/unmute), [Mutesettings](https://github.com/Wiildanimal/Arraybot/wiki/mutesettings), [Punishment IDs](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs) |

# Usage

### User

The command requires a user to give the role to. This command supports a user ID or a Discord Mention (@User#0000) to select the user.

Eg. `//mute 228537642583588864` would produce:

![Example](https://i.imgur.com/Ihtw6jr.png)

### Reason

A reason for the mute can be included. This is optional.

Eg. `//mute 228537642583588864 Spam` would produce:

![Example](https://i.imgur.com/f58ma33.png)