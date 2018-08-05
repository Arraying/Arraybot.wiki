# Overview

This command mutes a user by assigning them a role. This role and the permissions required for this command can be customized in [MuteSettings](https://github.com/Arraying/Arraybot/wiki/mutesettings). If you are having trouble getting Mute to work, [see here](https://github.com/Arraying/Arraybot/wiki/mutesettings#further-help).

| Command Info | Mute |
| --- | --- |
| **Syntax** | `//mute <user> [reason]` |
| **Aliases** | None |
| **Permission** | Kick Members (Default, Can be changed) |

<sup>[Don't Understand this table?]()</sup>

# Usage

### User

The command requires a user to give the role to. This command supports a user ID or a Discord Mention (@User#0000) to select the user.

Eg. `//mute 228537642583588864` would produce:

![Example](https://i.imgur.com/Ihtw6jr.png)

### Reason

A reason for the mute can be included. This is optional.

Eg. `//mute 228537642583588864 Spam` would produce:

![Example](https://i.imgur.com/f58ma33.png)

## Punishment ID

Like [Softban](https://github.com/Wiildanimal/Arraybot/wiki/softban), [Kick](https://github.com/Arraying/Arraybot/wiki/Kick), [Tempban](https://github.com/Arraying/Arraybot/wiki/tempban) and [Ban](https://github.com/Wiildanimal/Arraybot/wiki/Ban), the command will generate a 'Punishment ID' that can be viewed using [Lookup](https://github.com/Wiildanimal/Arraybot/wiki/Lookup).