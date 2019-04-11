# Overview

This command provides information about Arraybot's commands as well as functionality to enable or disable any of these commands. This is not to be confused with [Custom Commands](https://github.com/Wiildanimal/Arraybot/wiki/Custom).

| Command Info | Commands |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//commands <list\|info\|enable\|disable> [page number\|command name]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | `//commandlist`, `//c` |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Send Messages |

# Usage

**Sub Command Contents**

Sub Command | <abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | Description
--- | --- | ---
[No Arguments](#no-arguments) | `//commands` | Shows sub commands
[List](#list) | `//commands list [page no.]` | Lists available commands
[Info](#info) | `//commands info <command name>` | Gives info on a command
[Enable](#enable--disable) | `//commands enable <command name>` | Enables a disabled command
[Disable](#enable--disable) | `//commands disable <command name>` | Disables an enabled command

***

### No Arguments

Providing no arguments (Just `//commands`) displays info about the command.

![Example](https://i.imgur.com/TcfoSYm.png)

***

### List

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c i for the same result.">Aliases</abbr>
--- | ---
`//commands list [page no.]` | `l`

This displays a list of all of Arraybot's available commands as well as any created custom commands. `//commands list` will show page one of the list or ``//commands list [page no.]` can be used to choose a specific page.

For example, `//commands list 4` would produce:

![Example](https://i.imgur.com/aFMfWwQ.png)

***

### Info

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c i for the same result.">Aliases</abbr>
--- | ---
`//commands info <command name>` | `i`

This is used to find information about a specific command, including it's Name, Aliases, Category, Permission, Description, Syntax and a Help link to the command's wiki page.

Doing `//commands info help` would produce:

![Example](https://i.imgur.com/tHlu94M.png)

***

### Enable / Disable

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c i for the same result.">Aliases</abbr>
--- | ---
`//commands info <enable\|disable> <command name>` | `e`, `d`

This is used to enable or disable the use of a specific command.

For example, `//commands disable help` would produce:

![Example](https://i.imgur.com/dHYSVNh.png)

And `//commands enable help` would produce:

![Example](https://i.imgur.com/G26LShU.png)

***

### Custom

Custom is used to create fully customized commands specific to your server, you can find out more about them [here](https://github.com/Arraying/Arraybot/wiki/Custom).