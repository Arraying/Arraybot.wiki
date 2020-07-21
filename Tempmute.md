# Overview

This command is used to temporarily mute a target user for a set amount of time. To learn more about how Arraybot's Mute works, see [Mute](https://github.com/Arraying/Arraybot/wiki/mute). When used, this moderation command produces a [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs) and is assigned a unique [Punishment ID](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs).

| Command Info | Tempmute |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//tempmute <user> <duration> [reason]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | None |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Kick Members (Default, [Can be customized](https://github.com/Arraying/Arraybot/wiki/mutesettings)). |
| **Related Pages** | [Mute](https://github.com/Arraying/Arraybot/wiki/mute), [Mutesettings](https://github.com/Arraying/Arraybot/wiki/mutesettings), [Punishment IDs](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs), [Modlogs](https://github.com/Arraying/Arraybot/wiki/Modlogs) |

# Usage

### User & Duration

The command requires both the user to punish and a time duration for the mute. The command supports a User Mention (@User#0000) or a user ID to select the user. The duration must be provided in seconds.

Eg. <code>//tempmute <b>@Alec Alt</b> 60</code> would produce:

![Example](https://i.imgur.com/lWZJGLI.png)

With the following [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs):

![Modlog](https://i.imgur.com/4dbtMml.png)

And after 60 seconds, the following modlog:

![Example](https://i.imgur.com/x5G3vE3.png)

### Reason

A reason for the temp mute can optionally be included.

Eg. <code>//tempmute <b>@Alec Alt</b> 60 Spam</code> would produce:

![Example](https://i.imgur.com/kmUlwWg.png)

With the following [mod log](https://github.com/Arraying/Arraybot/wiki/Modlogs):

![Modlog](https://i.imgur.com/Ogv3QnS.png)

And after 60 seconds, the following modlog:

![Example](https://i.imgur.com/qE5aHhX.png)

## Further Help

Can't get Mute to work? Here are a few things to check.

* The  mute role is set to a valid role ID. IDs can be found with the [ID](https://github.com/Arraying/Arraybot/wiki/ID) command.
* Arraybot has the permission to give roles in your server.
* Arraybot's highest role (in Server Settings > Roles) is higher than the role he is trying to give with Mute.

If you are still stuck, [join the support server](http://guild.arraybot.xyz/) and have one of our staff help you.