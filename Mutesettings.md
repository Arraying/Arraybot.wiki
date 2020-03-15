# Overview

This command is used to customise the [Mute](mute) and [Tempmute](Tempmute) commands.

It can be used to change the role that Mute assigns, as well as the permissions required for a user to use Mute.

| Command Info | MuteSettings |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//mutesettings <role\|permission> [new role\|new permission]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** |  `//ms` |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Manage Server |
| **Related Pages** | [Mute](https://github.com/Wiildanimal/Arraybot/wiki/mute), [Tempmute](https://github.com/Wiildanimal/Arraybot/wiki/tempmute), [Unmute](https://github.com/Wiildanimal/Arraybot/wiki/unmute), [Punishment IDs](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs) |

# Usage

### No Arguments

Providing no arguments (`//mutesettings`) will show an info screen about the usage of the command.

![Example](https://i.imgur.com/gqiVVhq.png)

### Role

This is used to set the role that Mute gives it's target user.

For this role to be effective, it must be above the role of the target user in Server Settings > Roles, and must have Text Permissions > Send Messages and Voice Permissions > Speak disabled. It cannot be above Arraybot's highest role, otherwise Discord will not allow Arraybot to assign a member to it.

The command uses a Role ID to set the role. Role ID's can be found using the [ID](https://github.com/Arraying/Arraybot/wiki/id) command.

Eg. `//mutesettings role 249076345437552640` would produce: 

![Example](https://i.imgur.com/NlJTLZ4.png)

Providing no arguments here (`//mutesettings role`) displays the currently set role.

![Example](https://i.imgur.com/TB6Ck5G.png)


### Permission

This is used to control which users have access to the Mute command. This can either be a Discord Permission (Eg. `BAN_MEMBERS`) or a Role in your server. There is a list of all Discord Permissions in [this Discord developer portal page](https://discordapp.com/developers/docs/topics/permissions#permissions-bitwise-permission-flags). (Subcommand alias: `perm`).

Eg. `//mutesettings permission BAN_MEMBERS` would produce:

![Example](https://i.imgur.com/EY70TpY.png)

If you are getting a "The permission provided it invalid." message here, please join the [support server](http://guild.arraybot.xyz/) for help.

To set the permission as a role, you can use either a role ID or the name of the role.

Eg. `//mutesettings permission Admin` would produce:

![Example](https://i.imgur.com/jOmmnlb.png)

Providing no arguments here (`//mutesettings permission`) displays the currently set permission.

![Example](https://i.imgur.com/x4YGCz8.png)

## Further Help

Can't get Mute to work? Here are a few things to check.

* The  mute role is set to a valid role ID. IDs can be found with the [ID](https://github.com/Arraying/Arraybot/wiki/ID) command.
* Arraybot has the permission to give roles in your server.
* Arraybot's highest role (in Server Settings > Roles) is higher than the role he is trying to give with Mute.

If you are still stuck, [join the support server](http://guild.arraybot.xyz/) and have one of our staff help you.