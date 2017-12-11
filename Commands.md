# Overview

This command provides information about Arraybot's commands as well as functionality to enable or disable any of these commands.

# Syntax

The syntax of the command is `//command [list|info|enable|disable]`

The command can also be triggered with it's aliases; `//commandlist` and `//c`.

Providing no arguments (Just `//commands`) displays info about the command.

![Example](https://i.imgur.com/TcfoSYm.png)

## List

This displays a list of all of Arraybot's available commands as well as any created custom commands. `//commands list` will show page one of the list or ``//commands list [page no.]` can be used to choose a specific page.

For example, `//commands list 4` would produce:

![Example](https://i.imgur.com/aFMfWwQ.png)

## Info

This is used to find information about a specific command, including it's Name, Aliases, Category, Permission, Description, Syntax and a Help link to the command's wiki page.

Doing `//commands info help` would produce:

![Example](https://i.imgur.com/tHlu94M.png)

## Enable / Disable

This is used to enable or disable the use of a specific command. The usage is `//commands <enable|disable> <command name>`.

For example, `//commands disable help` would produce:

![Example](https://i.imgur.com/dHYSVNh.png)

And `//commands enable help` would produce:

![Example](https://i.imgur.com/G26LShU.png)

## Custom

Custom is used to create fully customized commands specific to your server, you can find out more about them [here](https://github.com/Arraying/Arraybot/wiki/Custom)