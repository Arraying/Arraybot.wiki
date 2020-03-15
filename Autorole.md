# Overview

This command manages automatic role giving. When enabled, autorole assigns a user a role as they join the server.

| Command Info | Autorole |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//autorole <toggle\|show\|set> [role ID]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | `//ar` |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Manage Server |

# Usage

**Sub Command Contents**

Sub Command | <abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | Description
--- | --- | ---
[No Arguments](https://i.imgur.com/AH4PzQk.png) | `//autorole` | Shows sub commands
[Toggle](#toggle) | `//autorole toggle` | Toggles autorole on/off
[Show](#show) | `//autorole show` | Shows the current role
[Set](#set) | `//autorole set <Role>` | Sets the role

***

### No Arguments

Providing no arguments (`//autorole`) displays info about the command, as shown:

![Example](https://i.imgur.com/AH4PzQk.png)

***

### Toggle

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//autorole toggle` | `t`

This toggles the autorole on or off. `//autorole toggle` could produce either of the following:

![Example](https://i.imgur.com/Jg50JNm.png)

***

### Show

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//autorole show` | None

This shows the currently assigned role. Using `//autorole show` would produce:

![Example](https://i.imgur.com/kUj5akX.png)

If no role is assigned, or:

![Example](https://i.imgur.com/iKIfxqz.png)

If an autorole is assigned.

***

### Set

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//autorole set <Role Name\|Role Mention\|Role ID>` | None

This sets the role used for autorole. This subcommand supports a the role's name, a role mention (@RoleName) or a Role ID to select the role, as shown:

![Example](https://i.imgur.com/DGj01kj.png)

Role ID's can be found using [ID](https://github.com/Wiildanimal/Arraybot/wiki/Id).

***

## Further Help

Can't get autorole to work? Here are a few things to check.

* Autorole is enabled (`//autorole toggle`).
* The set role is a valid role. Try setting it to the desired role again.
* Arraybot has the permission to give roles in your server.
* Arraybot's highest role (in Server Settings > Roles) is higher than the role he is trying to give with Autorole.

If you are still stuck, [join the support server](http://guild.arraybot.xyz/) and have one of our staff help you.