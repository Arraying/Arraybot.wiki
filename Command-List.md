# Commands

### **Utilities**

Command | <abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | Description
--- | --- | ---
[Clear](Clear) | `//clear <2-50>` | Batch clears recent messages
[Commands](Commands) | `//commands <list\|info\|[...]>` | Shows a list of commands
[Convert](Convert) | `//convert <RGB\|hex> [#hex\|R G B]` | Converts between colour formats
[ID](Id) | `//id <entity name>` | Gets the ID of an entity

### **Info**

Command | <abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | Description
--- | --- | ---
[Help](Help) | `//help` | Shows the help message
[Invite](Invite) | `//invite` | Shows invite links
[Ping](Ping) | `//ping` | Returns the approximate WebSocket latency
[Premium](Premium) | `//premium` | Shows information about Arraybot Premium
[Stats](Stats) | `//stats` | Shows statistics about the bot

### **Moderation**

Command | <abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | Description
--- | --- | ---
[Mute](mute) | `//mute <user> [reason]` | Mutes the specified user, permanently
[Tempmute](tempmute) | `//tempmute <user> <duration> [reason]` | Temporarily mutes the specified user
[Unmute](unmute) | `//unmute <user>` | Unmutes the specified user
[Mutesettings](mutesettings) | `//mutesettings <role\|permission> [...]` | Changes the mute settings
[Kick](Kick) | `//kick <user> [reason]` | Kicks the specified user
[Ban](Ban) | `//ban <user> [reason]` | Bans the specified user, permanently
[Tempban](tempban) | `//tempban <user> <duration> [reason]` | Temporarily bans the specified user
[Unban](unban) | `//unban <user>` | Unbans the specified user
[Softban](softban) | `//softban <user> [reason]` | <abbr title="Softban = Bans, clears messages, unbans">Softbans</abbr> the specified user
[History](History) | `//history <user ID>` | Shows punishment history of a user
[Lookup](Lookup) | `//lookup <punishment ID>` | Shows information on a punishment

### **Fun**

Command | <abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | Description
--- | --- | ---
[8ball](8ball) | `//8ball <question>` | Asks the magic 8Ball a question
[Cat](Cat) | `//cat` | Gets a random cat
[Dog](Dog) | `//dog` | Gets a random dog
[Urban](Urban) | `//urban <definition>` | Gets a definition from the Urban Dictionary

### **Customisation**

Command | <abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | Description
--- | --- | ---
[Announcements](Announcements) | `//announcements [...]` | Manages automatic announcements
[Announcer](Announcer) | `//announcer [...]` | Controls join/leave messages
[Autorole](Autorole) | `//autorole <toggle\|show\|set>` | Changes the autorole settings
[Custom](Custom) | `//custom <add\|delete\|[...]>` | Manages custom commands
[Filter](Filter) | `//filter <toggle\|[...]>` | Manages the chat filter
[Language](Language) | `//language [new language]` | Changes the bot's language
[Modlogs](Modlogs) | `//modlogs [new channel]` | Shows or sets the mod logs
[Prefix](Prefix) | `//prefix [new prefix]` | Manages the bot's prefix

### **Developer**

Command | <abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | Description
--- | --- | ---
[Eval](Eval) | `//eval <engine> <code>` | Executes code in given engine
[Override](Override) | `//override` | Ignore permissions of Arraybot developers
[Reload](Reload) | `//reload <s\|l> <input>` | Reload a module of Arraybot
[Script](Script) | `//script <raw link>` | Evaluates a Zeus script link
[Shards](Shards) | `//shards [page no.]` | Shows info on shards