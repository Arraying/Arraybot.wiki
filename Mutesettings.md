# Overview

This command is used to customize the [Mute](mute) and [Tempmute](Tempmute) commands.

It can be used to change the role that Mute assigns, as well as the permissions required for a user to use Mute.

| Command Info | MuteSettings |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//mutesettings <role\|permission> [new role\|new permission]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** |  `//ms` |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Manage Server |
| **Related Pages** | [Mute](https://github.com/Arraying/Arraybot/wiki/mute), [Tempmute](https://github.com/Arraying/Arraybot/wiki/tempmute), [Unmute](https://github.com/Arraying/Arraybot/wiki/unmute), [Punishment IDs](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs) |

# Usage

**Sub Command Contents**

Sub Command | <abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | Description
--- | --- | ---
[No Arguments](https://i.imgur.com/JD1Zqx2.png) | `//mutesettings` | Shows sub commands
[Role](#Role) | `//mutesettings role [role]` | Sets the role
[Permission](#Permission) | `//mutesettings permission [permission\|role]` | Sets the announcements channel

---

### Role

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//mutesettings role [role]` | None

This is used to set the role that Mute gives it's target user. When setting this up, there are three main things to note:

 * For Arraybot to be able to give this role, it must be lower than Arraybot's highest role in `Server Settings > Roles`.

 * For the role to effectively mute the user in discord, it's permissions must be set up to do so, for example having `Text Permissions > Send Messages` and `Voice Permissions > Speak` disabled.

 * For the role to override any of the target user's current roles, it must be above the role of the target user in `Server Settings > Roles`.

To set the role, provide a role mention, name or ID.

Eg. `//mutesettings role Muted` would produce:

![Example](https://i.imgur.com/BYelpe0.png)

Providing no arguments here (`//mutesettings role`) displays the currently set role, as shown:

![Example](https://i.imgur.com/HZzRnBh.png)

---

### Permission

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//mutesettings permission [permission\|role]` | `perm`

This is used to control which users have access to the Mute command. A permission can be one of two things:

 * A role in your server. To set the role, provide a role mention, name or ID.

 * A Discord permission. To set the permission, give one of the permissions denoted in [this list](https://github.com/Arraying/Arraybot/wiki/Discord-Permissions-List), eg. `KICK_MEMBERS`.

Eg. `//mutesettings permission KICK_MEMBERS` would produce:

![Example](https://i.imgur.com/VZJiume.png)

Eg. <code>//mutesettings permission <b>@Admin</b></code> would produce:

![Example](https://i.imgur.com/hFf8QuT.png)

Providing no arguments here (`//mutesettings permission`) displays the currently set permission.

![Example](https://i.imgur.com/lqBRQnc.png)

or

![Example](https://i.imgur.com/goKgvyv.png)

---

## Further Help

Can't get Mute to work? Here are a few things to check.

* The  mute role is set to a valid role ID. IDs can be found with the [ID](https://github.com/Arraying/Arraybot/wiki/ID) command.
* Arraybot has the permission to give roles in your server.
* Arraybot's highest role (in Server Settings > Roles) is higher than the role he is trying to give with Mute.

If you are still stuck, [join the support server](http://guild.arraybot.xyz/) and have one of our staff help you.