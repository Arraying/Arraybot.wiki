> # This page is a work in progress
> <sup>**[Join the Support Server](http://guild.arraybot.xyz/)**</sup>

# Overview

This command is used to manage Arraybot's chat filter system. The filter removes messages matching either exact phrases or regular expressions.

| Command Info | Filter |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//filter [toggle\|message\|add\|remove\|...]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | `//f`, `//chatpwner` |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Manage Server |

# Usage

**Sub Command Contents**

Sub Command | <abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | Description
--- | --- | ---
[No Arguments](https://i.imgur.com/63BDfVz.png) | `//filter` | Shows sub commands
[Toggle](#toggle) | `//filter toggle` | Toggles the filter on or off
[Message](#message) | `//filter message [new message]` | Manages the filter message
[Add](#add) | `//filter add <phrase/regex>` | Adds a new phrase/regex to the filter
[Remove](#remove) | `//filter remove <phrase/regex>` | Removes a phrase/regex from the filter
[Silent](#silent) | `//filter silent` | Toggles the filter message on or off
[Regex](#regex) | `//filter regex` | Toggles the use of regular expressions
[List](#list) | `//filter list [page no.]` | Lists all phrases/regexes
[Bypassadd](#bypassadd) | `//filter bypassadd <type> <value>` | Adds a new filter bypass
[Bypassremove](#bypassremove) | `//filter bypassremove <bypass ID>` | Removes a filter bypass
[Bypassinfo](#bypassinfo) | `//filter bypassinfo <bypass ID>` | Shows info on a filter bypass
[Bypasslist](#bypassinfo) | `//filter bypasslist [page no.]` | Shows a list of bypass IDs

***

### No Arguments

Providing no arguments (`//filter`) displays info about the command with a list of subcommands.

![Example](https://i.imgur.com/63BDfVz.png)

***

### Toggle

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c i for the same result.">Aliases</abbr>
--- | ---
`//filter toggle` | `t`

This enables or disables the filter, as shown.

![Example](https://i.imgur.com/rqa9GtJ.png)

***

### Message

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c i for the same result.">Aliases</abbr>
--- | ---
`//filter message [message]` | `m`

This is used to set or view the message sent when a message is deleted by the filter. This message can be toggled on or off with the [Silent](https://github.com/Arraying/Arraybot/wiki/Filter/#silent) sub command.

To view the filter message, provide no arguments with the message subcommand. Eg. `//filter message` would produce:

![Example](https://i.imgur.com/ER7LcE6.png)

To set the message, provide the desired message after the subcommand. Eg. `//filter message Your message was deleted because it contained a filtered phrase.` would produce:

![Example](https://i.imgur.com/6buJudk.png)

***

### Add

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c i for the same result.">Aliases</abbr>
--- | ---
`//filter add <phrase>` | `a`

This will add a phrase to the filter list. You must provide the phrase or regular expression.

Eg. `//filter add Test` would produce:

![Example](https://i.imgur.com/ABsS8qZ.png)

***

### Remove

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c i for the same result.">Aliases</abbr>
--- | ---
`//filter remove <phrase>` | None

This will remove a phrase from the filter list.

Eg. `//filter remove Test` would produce:

![Example](https://i.imgur.com/N0Bx9h9.png)

***

### Silent

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c i for the same result.">Aliases</abbr>
--- | ---
`//filter silent` | `s`

This enables or disables the filter messages that are sent when a message is deleted by the filter. This message can be set with the [Message](https://github.com/Arraying/Arraybot/wiki/Filter/#message) sub command.

The command toggles the messages on or off, as shown

![Example](https://i.imgur.com/aYtKWac.png)

***

### Regex

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c i for the same result.">Aliases</abbr>
--- | ---
`//filter regex` | `r`

This toggles the use of regular expressions in filters. By default, the filter will look for the exact text of the filter, but with this toggled on, it will follow the regular expression syntax.

The command toggles regular expressions on or off, as shown

![Example](https://i.imgur.com/nVWLYK4.png)

***

### List

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c i for the same result.">Aliases</abbr>
--- | ---
`//filter list [page number]` | `l`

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