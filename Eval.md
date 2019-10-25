# Overview

This is a Developer command used to execute code using the bot. This helps with troubleshooting. Normal users do not have access to this command.

| Command Info | Eval |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//eval <engine> <code>` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | `//evaluate`, `//exec`, `//execute`, `//e`, `//breakbot` |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Send Messages |

# Usage

The command executes code using the given engine. Below is Arraying, Arraybot's developer, using eval to run the following code in JavaScript:

```js
function x() {
    return 1
}
return x()
```

![Example](https://i.imgur.com/QxXnBKp.png)




