# Overview

This command is used to customize Arraybot's prefix (The characters before a command, `//` by default).

| Command Info | Prefix |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//prefix [new prefix]` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | `//trigger` |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Manage Server |

# Usage

### No Arguments

Providing no arguments (`//prefix`) shows the server's current prefix.

![Example](https://i.imgur.com/jXD6WOd.png)

### Prefix

This changes the prefix to the one provided. You can use `{space}` as a [Placeholder](https://github.com/Arraying/Arraybot/wiki/Placeholders) for a space.

Eg. `//prefix Arraybot{space}` would produce the following:

![Example](https://i.imgur.com/5jqt6n8.png)

The default prefix `//` will always work regardless of what the prefix is set to.