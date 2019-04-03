> # This page is a work in progress
> <sup>**[Join the Support Server](http://guild.arraybot.xyz/)**</sup>

# Overview

This command is used to manage Arraybot's chat filter system.

| Command Info | Filter |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//filter [toggle\|message\|add\|remove\|...]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | `//f`, `//chatpwner` |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Manage Server |

# Usage

**Sub Command Contents**

- [x]  [No Arguments](https://github.com/Arraying/Arraybot/wiki/Filter#no-arguments)
- [x]  [Toggle](https://github.com/Arraying/Arraybot/wiki/Filter#toggle)
- [x]  [Message](https://github.com/Arraying/Arraybot/wiki/Filter#message)
- [x]  [Add](https://github.com/Arraying/Arraybot/wiki/Filter#add)
- [x]  [Remove](https://github.com/Arraying/Arraybot/wiki/Filter#remove)
- [x]  [Silent](https://github.com/Arraying/Arraybot/wiki/Filter#silent)
- [ ]  [Regex](https://github.com/Arraying/Arraybot/wiki/Filter#regex)
- [x]  [List](https://github.com/Arraying/Arraybot/wiki/Filter#list)
- [ ]  [Bypassadd](https://github.com/Arraying/Arraybot/wiki/Filter#bypassadd)
- [ ]  [Bypassremove](https://github.com/Arraying/Arraybot/wiki/Filter#bypassremove)
- [ ]  [Bypassinfo](https://github.com/Arraying/Arraybot/wiki/Filter#bypassinfo)
- [ ]  [Bypasslist](https://github.com/Arraying/Arraybot/wiki/Filter#bypassinfo)

##### Ticked things are documented, to a point

***

### No Arguments

Providing no arguments (`//filter`) displays info about the command with a list of subcommands.

![Example](https://i.imgur.com/63BDfVz.png)

***

### Toggle

**Syntax:** `//filter toggle`

This enables or disables the filter, as shown.

![Example](https://i.imgur.com/rqa9GtJ.png)

***

### Message

**Syntax:** `//filter message [message]`

This is used to set or view the message sent when a message is deleted by the filter. This message can be toggled on or off with the [Silent](https://github.com/Arraying/Arraybot/wiki/Filter/#silent) sub command.

To view the filter message, provide no arguments with the message subcommand. Eg. `//filter message` would produce:

![Example](https://i.imgur.com/ER7LcE6.png)

To set the message, provide the desired message after the subcommand. Eg. `//filter message Your message was deleted because it contained a filtered phrase.` would produce:

![Example](https://i.imgur.com/6buJudk.png)

***

### Add

**Syntax:** `//filter add <phrase>`

This will add a phrase to the filter list.

Eg. `//filter add Test` would produce:

![Example](https://i.imgur.com/ABsS8qZ.png)

***

### Remove

**Syntax:** `//filter remove <phrase>`

This will remove a phrase from the filter list.

Eg. `//filter remove Test` would produce:

![Example](https://i.imgur.com/N0Bx9h9.png)

***

### Silent

**Syntax:** `//filter silent`

This enables or disables the filter messages that are sent when a message is deleted by the filter. This message can be set with the [Message](https://github.com/Arraying/Arraybot/wiki/Filter/#message) sub command.

The command toggles the messages on or off, as shown

![Example](https://i.imgur.com/aYtKWac.png)

***

### Regex

No documentation

***

### List

**Syntax:** `//filter list [page number]`

This will show a list of the filtered phrases. A page number can also be provided.

Eg. `//filter list` would produce something like:

![Example](https://i.imgur.com/Hk4wga0.png)

***

### Bypassadd

No documentation

***

### Bypassremove

No documentation

***

### Bypassinfo

No documentation

***

### Bypasslist

No documentation