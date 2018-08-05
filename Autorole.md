# Overview

This command manages automatic role giving. If autorole is enabled, a user will receive the specified role as they join the guild. Depending on the amount of arguments given.

| Command Info | Autorole |
| --- | --- |
| **Syntax** | `//autorole <toggle\|show\|set> [role ID]` |
| **Aliases** | `//ar` |
| **Permission** | Manage Server |

<sup>[Don't Understand this table?](https://github.com/Arraying/Arraybot/wiki/Wiki-Help)</sup>

# Usage

**Sub Command Contents**

* [No Arguments](https://github.com/Arraying/Arraybot/wiki/Autorole#no-arguments)
* [Toggle](https://github.com/Arraying/Arraybot/wiki/Autorole#toggle)
* [Show](https://github.com/Arraying/Arraybot/wiki/Autorole#show)
* [Set](https://github.com/Arraying/Arraybot/wiki/Autorole#set)

### No Arguments

Providing no arguments (Just `//autorole`) displays info about the command, as shown:

![Example](https://i.imgur.com/AH4PzQk.png)

### Toggle

This toggles the autorole on or off. `//autorole toggle` could produce either of the following:

![Example](https://i.imgur.com/LiLYrjk.png)

![Example](https://i.imgur.com/nOH3UM1.png)

### Show

This shows the role currently assigned for autorole. Using `//autorole show` would produce:

![Example](https://i.imgur.com/kUj5akX.png)

If no role is assigned, or:

![Example](https://i.imgur.com/iKIfxqz.png)

If an autorole is assigned.

### Set

This sets the role used for autorole. For this you will need the Role ID, which can be found using [ID](https://github.com/Wiildanimal/Arraybot/wiki/Id). Using `//autorole set [role id]` would produce something like the following:

![Example](https://i.imgur.com/6wxR508.png)

## Further Help

Can't get autorole to work? Here are a few things to check.

* Autorole is enabled (`//autorole toggle`).
* The role is set to a valid role ID. IDs can be found with the [ID](https://github.com/Arraying/Arraybot/wiki/ID) command.
* Arraybot has the permission to give roles in your server.
* Arraybot's highest role (in Server Settings > Roles) is higher than the role he is trying to give with Autorole.

If you are still stuck, [join the support server](http://guild.arraybot.xyz/) and have one of our staff help you.