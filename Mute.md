# Overview

This command mutes a user by assigning them a role. This role and the permissions required for this command can be customized in [MuteSettings](https://github.com/Arraying/Arraybot/wiki/mutesettings). If you are having trouble getting Mute to work, [see here](https://github.com/Arraying/Arraybot/wiki/mutesettings#further-help).

| Command Info | Mute |
| --- | --- |
| **Syntax** | `//mute <user> [reason]` |
| **Aliases** | None |
| **Permission** | Kick Members (Default, [Can be changed](https://github.com/Arraying/Arraybot/wiki/mutesettings)) |
| **Related Pages** | [Tempmute](https://github.com/Wiildanimal/Arraybot/wiki/tempmute), [Unmute](https://github.com/Wiildanimal/Arraybot/wiki/unmute), [Mutesettings](https://github.com/Wiildanimal/Arraybot/wiki/mutesettings), [Punishment IDs](https://github.com/Arraying/Arraybot/wiki/Punishment-IDs) |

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

Like other moderation commands, Mute will generate a 'Punishment ID' that can be viewed using [Lookup](https://github.com/Wiildanimal/Arraybot/wiki/Lookup).