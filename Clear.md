# Overview

This command clears the amount of messages you inputted. Usually followed by a 'Nobody saw that'.

| Command Info | Clear |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//clear` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | `//purge`, `//pwn` |
| **Permission** | Manage Messages |

<sup>[Don't Understand this table?](https://github.com/Arraying/Arraybot/wiki/Wiki-Help)</sup>


# Usage

The command requires a number of messages to clear. This can be any number between two (2) and fifty (50). The message used to execute the command is included in the number, so `//clear 5` would actually clear 6 messages, as shown:

![Example](https://i.imgur.com/D4CkL1M.png)

![Example](https://i.imgur.com/1Osl7aH.png)

## Parameters

Paramaters can be used to only clear messages from bots or certain members. The syntax for using parameters are `//clear <countvalue> [--parameter] [paramvalue]`. Some parameters don't require a value and you can use multiple parameters in a command.

### --user

This will clear messages from a certain member **within** the count value. Doing `//clear 20 --user @mention` would produce the following:

![Example](https://i.imgur.com/vmYKMmL.png)

![Example](https://i.imgur.com/7pUyuRY.png)

### --userid

This is the same as the `--user` parameter but using the user ID instead of mentioning them. You can get the user ID by using the [ID](https://github.com/Wiildanimal/Arraybot/wiki/Id) command. Doing `//clear 4 --userid 175851085456474113` would produce the following:

![Example](https://i.imgur.com/Uko9IOF.png)

![Example](https://i.imgur.com/kyUI9b7.png)

### --bots

This will clear messages from only bots **within** the count value. This parameter doesn't require a value. Doing `//clear 5 --bots` would produce the following:

![Example](https://i.imgur.com/eox0XYL.png)

![Example](https://i.imgur.com/5Y7OOP3.png)