# Overview

This command mutes a user by assigning them a role. This role and the permissions required for this command can be customized in [MuteSettings](https://github.com/Arraying/Arraybot/wiki/mutesettings). When used, this moderation command produces a [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs) and is assigned a unique [Punishment ID](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs).

| Command Info | Mute |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//mute <user> [reason]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | None |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Kick Members (Default, [Can be changed](https://github.com/Arraying/Arraybot/wiki/mutesettings)) |
| **Related Pages** | [Tempmute](https://github.com/Wiildanimal/Arraybot/wiki/tempmute), [Unmute](https://github.com/Wiildanimal/Arraybot/wiki/unmute), [Mutesettings](https://github.com/Wiildanimal/Arraybot/wiki/mutesettings), [Punishment IDs](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs), [Modlogs](https://github.com/Arraying/Arraybot/wiki/Modlogs) |

# Usage

### User

The command requires a user to give the role to. This command supports a user ID or a User Mention (@User#0000) to select the user.

Eg. <code>//mute <b>@Alec Alt</b></code> would produce:

![Example](https://i.imgur.com/wuHV7YI.png)

With the following [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs):

![Modlog](https://i.imgur.com/suZ4P4D.png)

### Reason

A reason for the mute can optionally be included.

Eg. <code>//mute <b>@Alec Alt</b> Spam</code> would produce:

![Example](https://i.imgur.com/TYSOFAo.png)

With the following [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs):

![Modlog](https://i.imgur.com/0kDouKw.png)

## Further Help

Can't get Mute to work? Here are a few things to check.

* The  mute role is set to a valid role ID. IDs can be found with the [ID](https://github.com/Arraying/Arraybot/wiki/ID) command.
* Arraybot has the permission to give roles in your server.
* Arraybot's highest role (in Server Settings > Roles) is higher than the role he is trying to give with Mute.

If you are still stuck, [join the support server](http://guild.arraybot.xyz/) and have one of our staff help you.