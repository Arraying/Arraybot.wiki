# Overview

This command clears the amount of messages you inputted. Usually followed by a 'Nobody saw that'.

| Command Info | Clear |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//clear <count>` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | `//purge`, `//pwn` |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Manage Messages |

# Usage

### Count

The command requires a number of messages to clear. This can be any number between two (2) and fifty (50). The message used to execute the command is included in the number, so `//clear 5` would actually clear 6 messages, as shown:

![Example](https://i.imgur.com/D4CkL1M.png)

![Example](https://i.imgur.com/1Osl7aH.png)

### Parameters

Parameters can be used to only clear messages from certain users or from a specific channel. The syntax for using parameters is `//clear <count> [--parameter] [paramvalue]`. Multiple parameters can be used in one command.

**Parameter Contents**

Parameter | <abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command and any subcommands. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | Description
--- | --- | ---
[--user](#--user) | `//clear <count> --user <user mention>` | Clears messages from a user
[--userid](#--userid) | `//clear <count> --userid <user id>` | Clears message from a user
[--bots](#--bots) | `//clear <count> --bots` | Clears messages from bots
[--channel](#--channel) | `//clear <count> --channel <channel mention\|id>` | Clears messages from a channel

***

### --user

This will clear messages from a certain member within the count value.

Eg. <code>//clear 4 --user <b>@Alecadabra</b></code> would produce:

Before:

![Example](https://i.imgur.com/vmYKMmL.png)

After:

![Example](https://i.imgur.com/7pUyuRY.png)

***

### --userid

This is the same as the `--user` parameter but using the user ID instead of mentioning them. You can get the user ID by using the [ID](https://github.com/Wiildanimal/Arraybot/wiki/Id) command.

Eg. `//clear 4 --userid 175851085456474113` would produce:

Before:

![Example](https://i.imgur.com/Uko9IOF.png)

After:

![Example](https://i.imgur.com/kyUI9b7.png)

***

### --bots

This will clear messages from only bots within the count value. This parameter doesn't require a value.

Eg. `//clear 5 --bots` would produce:

Before:

![Example](https://i.imgur.com/eox0XYL.png)

After:

![Example](https://i.imgur.com/5Y7OOP3.png)

***

## --channel

This clears messages from the specified channel. Provide a channel mention or ID.

Eg. <code>//clear 3 --channel <b>#channel-to-clear</b></code> would produce:

Before in `#channel-to-clear`:

![Example](https://i.imgur.com/dzESwfD.png)

Command executed in other channel:

![Example](https://i.imgur.com/U5Yo0GS.png)

After in `#channel-to-clear`:

![Example](https://i.imgur.com/Zc6vvXF.png)