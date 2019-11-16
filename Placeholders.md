> # This page is a work in progress
> <sup>**[Join the Support Server](http://guild.arraybot.xyz/)**</sup>

Placeholders are tools used to fetch information, generally for Custom Commands.

When a Placeholder is used, it is replaced with it's respective information. For example, when the `{user}` Placeholder is used in a Custom Command value, when the command is executed, `{user}` is replaced with a mention of the user that executed the command.

Placeholders can be used in [Custom Command](https://github.com/Arraying/Arraybot/wiki/Custom) values, [Filter](https://github.com/Arraying/Arraybot/wiki/Filter) activation messages, Join/Leave messages with [Announcer](https://github.com/Arraying/Arraybot/wiki/Announcer) and in [Prefixes](https://github.com/Arraying/Arraybot/wiki/Prefix). Each Placeholder has specific commands that it works with, documented in the table below.

## Placeholders

**[How does this table work?](https://github.com/Arraying/Arraybot/wiki/Placeholders#how-does-this-table-work)**

Placeholder | Description | Compatibility<sup>[<abbr title="Click to go table explaining this sytem">\[?\]</abbr> ](https://github.com/Arraying/Arraybot/wiki/Placeholders#how-does-this-table-work)</sup>
--- | --- | ---
{user} | Mention of user | [ES](https://i.imgur.com/ClOaWY5.png)[F](https://i.imgur.com/3LqLOJf.png)A
{user_id} | User ID of user | [ES](https://i.imgur.com/l96kKg2.png)[F](https://i.imgur.com/S2C2jbW.png)A
{user_avatar} | URL of user's profile picture | [ES](https://i.imgur.com/0jIjHrP.png)[F](https://i.imgur.com/HYej558.png)A
{user_name} | Name of user | [ES](https://i.imgur.com/qJY3h0o.png)[F](https://i.imgur.com/wwTUB2N.png)A
{user_discriminator} | Discriminator (@User#**0000**) of user | [ES](https://i.imgur.com/bhHhRdj.png)[F](https://i.imgur.com/MMT5Jvi.png)A
{user_nickname} | Nickname of user in current server| [ES](https://i.imgur.com/OewgRSE.png)[F](https://i.imgur.com/CcbssFZ.png)A
{guild_id} | ID of current server | ESFA
{guild_icon} | URL of current server's icon picture | ESFA
{guild_members} | The number of users in current server | ESFA
{guild_name} | Name of the current server | ESFA 
{guild_owner} | Mention of current server's owner | ESFA
{guild_owner_name} | Name of current server's owner | ESFA
{guild_owner_discriminator} | Discriminator (@User#**0000**) of current server's owner | ESFA
{guild_owner_nickname} | Nickname of current server's owner | ESFA
{guild_region} | Region of current server | [ES](https://i.imgur.com/rTaHFr6.png)FA
{date} | Current Date and Time | [ES](https://i.imgur.com/dSSzw2w.png)[F](https://i.imgur.com/qAb2dl5.png)A
{channel} | Mention of current channel | ESF
{channel_name} | Name of current channel | ESF
{channel_topic} | Channel's topic/description | ESF
{channel_nsfw} | Channel's NSFW status (True/False) | [ES](https://i.imgur.com/L5QlvB3.png)[F](https://i.imgur.com/MF3GTbv.png)
{message_id} | ID of executing message | [ES](https://i.imgur.com/lmP6Fr5.png)F
{message_time} | Time/Date of executing message | [ES](https://i.imgur.com/MmPDaUs.png)[F](https://i.imgur.com/OivbWVN.png)
{input} | Arguments given in executing message | [S](https://i.imgur.com/QuMrTuy.png)
{argument_n} | Replace `n` with `1` for the first argument given in executing message, `2` for second argument etc. | [S](https://i.imgur.com/Z7m2pJf.png)
{space} | A space (` `) | [P](https://i.imgur.com/5jqt6n8.png)

## How does this table work

Under 'Compatibility' there are letters corresponding to different commands that each Placeholder works with.

Code | Command
--- | ---
E | Equals syntax [Custom Commands](https://github.com/Arraying/Arraybot/wiki/Custom)
S | Startswith syntax [Custom Commands](https://github.com/Arraying/Arraybot/wiki/Custom)
F | [Filter](https://github.com/Arraying/Arraybot/wiki/Filter) activation messages
A | [Announcer](https://github.com/Arraying/Arraybot/wiki/Announcer) join/leave messages
P | [Prefixes](https://github.com/Arraying/Arraybot/wiki/Prefix)

For example, the '{user}' Placeholder (ESFA) works with Equals and StartsWith Custom commands, Filters and Announcer messages.

For examples of the Placeholders in action, some of the letters in the compatibility column have links to images of the Placeholders working with that command.

___

Placeholders in Arraybot's code if you're more into that:

https://github.com/Arraying/Arraybot/blob/master/src/main/java/de/arraying/arraybot/util/UPlaceholder.java