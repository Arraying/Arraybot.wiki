Placeholders are tools used to fetch information, generally for Custom Commands.

When a Placeholder is used, it is replaced with it's respective information. For example, when the `{user}` Placeholder is used in a Custom Command value, when the command is executed, `{user}` is replaced with a mention of the user that executed the command.

Placeholders can be used in [Custom Command](https://github.com/Arraying/Arraybot/wiki/Custom) values, [Filter](https://github.com/Arraying/Arraybot/wiki/Filter) activation messages, Join/Leave messages with [Announcer](https://github.com/Arraying/Arraybot/wiki/Announcer) and in [Prefixes](https://github.com/Arraying/Arraybot/wiki/Prefix). Each Placeholder has specific commands that it works with, documented in the table below.

## Placeholders

The E, S, F and A columns show compatibility of a placeholder with Equals syntax [custom commands](Custom) (E), StartsWith syntax [custom commands](Custom) (S), [Filter](Filter) activation messages (F), and [Announcer](Announcer) join/leave messages (A).

Some ticks are also links to examples of the placeholder in action.

Placeholder | Description | <abbr title="Works in Equals syntax custom commands">E</abbr> | <abbr title="Works in StartsWith syntax custom commands">S</abbr> | <abbr title="Works in filter activation messages">F</abbr> | <abbr title="Works in Announcer join/leave messages">A</abbr>
--- | --- | --- | --- | --- | ---
`{user}` | Mention of user | [✓](https://i.imgur.com/ClOaWY5.png) | [✓](https://i.imgur.com/ClOaWY5.png) | [✓](https://i.imgur.com/3LqLOJf.png) | ✓
`{user_id}` | User ID of user | [✓](https://i.imgur.com/l96kKg2.png) | [✓](https://i.imgur.com/l96kKg2.png) | [✓](https://i.imgur.com/S2C2jbW.png) | ✓
`{user_avatar}` | URL of user's profile picture | [✓](https://i.imgur.com/0jIjHrP.png) | [✓](https://i.imgur.com/0jIjHrP.png) | [✓](https://i.imgur.com/HYej558.png) | ✓
`{user_name}` | Name of user | [✓](https://i.imgur.com/qJY3h0o.png) | [✓](https://i.imgur.com/qJY3h0o.png) | [✓](https://i.imgur.com/wwTUB2N.png) | ✓
`{user_discriminator}` | Discriminator (@User#**0000**) of user | [✓](https://i.imgur.com/bhHhRdj.png) | [✓](https://i.imgur.com/bhHhRdj.png) | [✓](https://i.imgur.com/MMT5Jvi.png) | ✓
`{user_nickname}` | Nickname of user in current server| [✓](https://i.imgur.com/OewgRSE.png) | [✓](https://i.imgur.com/OewgRSE.png) | [✓](https://i.imgur.com/CcbssFZ.png) | ✓
`{guild_id}` | ID of current server | ✓ | ✓ | ✓ | ✓
`{guild_icon}` | URL of current server's icon picture | ✓ | ✓ | ✓ | ✓
`{guild_members}` | The number of users in current server | ✓ | ✓ | ✓ | ✓
`{guild_name}` | Name of the current server | ✓ | ✓ | ✓ | ✓
`{guild_owner}` | Mention of current server's owner | ✓ | ✓ | ✓ | ✓
`{guild_owner_name}` | Name of current server's owner | ✓ | ✓ | ✓ | ✓
`{guild_owner_discriminator}` | Discriminator (@User#**0000**) of current server's owner | ✓ | ✓ | ✓ | ✓
`{guild_owner_nickname}` | Nickname of current server's owner | ✓ | ✓ | ✓ | ✓
`{guild_region}` | Region of current server | [✓](https://i.imgur.com/rTaHFr6.png) | [✓](https://i.imgur.com/rTaHFr6.png) | ✓ | ✓
`{date}` | Current Date and Time | [✓](https://i.imgur.com/dSSzw2w.png) | [✓](https://i.imgur.com/dSSzw2w.png) | [✓](https://i.imgur.com/qAb2dl5.png) | ✓
`{channel}` | Mention of current channel | ✓ | ✓ | ✓ |
`{channel_name}` | Name of current channel | ✓ | ✓ | ✓ |
`{channel_topic}` | Channel's topic/description | ✓ | ✓ | ✓ |
`{channel_nsfw}` | Channel's NSFW status (true/false) | [✓](https://i.imgur.com/L5QlvB3.png) | [✓](https://i.imgur.com/L5QlvB3.png) | [✓](https://i.imgur.com/MF3GTbv.png) | 
`{message_id}` | ID of executing message | [✓](https://i.imgur.com/lmP6Fr5.png) | [✓](https://i.imgur.com/lmP6Fr5.png) | ✓ |
`{message_time}` | Time/Date of executing message | [✓](https://i.imgur.com/MmPDaUs.png) | [✓](https://i.imgur.com/MmPDaUs.png) | [✓](https://i.imgur.com/OivbWVN.png) |
`{input}` | Arguments given in executing message | | [✓](https://i.imgur.com/QuMrTuy.png) | |
<code>{argument_<i>n</i>}</code> | Replace <code><i>n</i></code> with `1` for the first argument given in executing message, `2` for second argument etc. | | [✓](https://i.imgur.com/Z7m2pJf.png) | |

## Prefix `{space}`

The [Prefix](Prefix) command accepts the `{space}` placeholder to represent a space (` `) in a prefix, as shown:

![Example](https://i.imgur.com/LMBjuUm.png)

Note that without the `{space}` in the prefix, the command would be called with `arraybotping` rather than `arraybot ping`.