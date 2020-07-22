![Custom Commands](https://i.imgur.com/wOIVmvy.png)

# Overview

Custom commands are an extremely powerful tool that allow you to create your own commands to use with Arraybot.

| Command Info | Custom |
| --- | --- |
| **<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command. Items in angular brackets (<>) show required information, such as one of the command's subcommands. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr>** | `//custom <create\|delete\|info\|settype\|setsyntax\|[...]>` |
| **<abbr title="Alternative syntaxes to use, for example, instead of typing out //commands, you can use the alias //c for the same result.">Aliases</abbr>** | `//customcommand`, `//customcommands`, `//cc` |
| **<abbr title="The Discord permission that you require to use this command.">Permission</abbr>** | Manage Server |
| **Related Pages** | [Placeholders](Placeholders) |

# Usage

**Sub Command Contents**

Sub Command | <abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | Description
--- | --- | ---
[No Arguments](https://i.imgur.com/NJrDWsN.png) | `//custom` | Shows sub commands
[Create](#create) | `//custom create <name>` | Creates a command
[Delete](#delete) | `//custom delete <name>` | Deletes a command
[Info](#info) | `//custom info <name>` | Shows info on a command
[Settype](#settype) | `//custom settype <name> <type>` | Sets a command's type
[Setsyntax](#setsyntax) | `//custom setsyntax <name> <syntax>` | Sets a command's syntax
[Setperm](#setperm) | `//custom setperm <name> <permission>` | Sets a command's permission
[Setdescription](#setdescription) | `//custom setdescription <name> <desc>` | Sets a command's description
[Setvalue](#setvalue) | `//custom setvalue <name> <value>` | Sets a command's value
[List](#list) | `//custom list [page number]` | Lists all custom commands

***

### Create

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//custom create <command name>` | `new`, `c`

This creates a new custom command. The name for the command must be provided here.

Eg. `//custom create example` would produce:

![Example](https://i.imgur.com/W8U3bCh.png)

This command would be triggered with `//example`.

***

### Delete

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//custom delete <command name>` | `remove`, `d`

This deletes an existing custom command. The name of the command must be provided.

Eg. `//custom delete example` would produce:

![Example](https://i.imgur.com/bGPolsH.png)

***

### Info

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//custom info <command name>` | `i`

This shows information on a custom command, detailing it's Name, Type, Syntax, Permission, Description and Value. The example given is for a simple Startswith[<sup><abbr title="Click to go to Setsyntax">\[?\]</abbr></sup>](Custom#setsyntax) command called echo.

Eg. `//custom info echo` would produce:

![Example](https://i.imgur.com/SW6U53s.png)

You can also get custom command info using [Commands Info](https://github.com/Arraying/Arraybot/wiki/Commands#info) for a more concise version.

***

### Settype

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//custom settype <command name> <message\|privatemessage\|addrole\|[...]>` | `st`

Settype determines the type of action that a custom command performs. There are a number of different types, detailed below. 'Message' is active by default.

| Type | Description | Command Value[<sup><abbr title="Click to go to Setvalue">\[?\]</abbr></sup>](#setvalue) |
| --- | --- | --- |
| Message | Sends a message to current text channel | Message to send |
| Privatemessage | Private messages the executing user | Message to send |
| Addrole | Gives a role to the executing user | Role ID |
| Removerole | Removes a role from the executing user | Role ID |
| Togglerole | Adds/removes a role from the executing user | Role ID |
| Script | For complex commands, Currently undocumented | _Undocumented_ |

Addrole, Removerole and Togglerole can also use a 'role action' as their value. See [Setvalue](#setvalue) for more.

To set the type of your custom command, provide the name of the command and the desired type.

Eg. `//custom settype example Privatemessage` would produce:

![Example](https://i.imgur.com/MUMDWTA.png)

Script custom commands are not currently documented in this wiki, but Eta740 has made a pastebin documenting it themselves:

https://pastebin.com/2L9Ju7DK

All credit goes to Eta740 on Pastebin (Proud white theme user#4738 on Discord)

***

### Setsyntax

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//custom setsyntax <command name> <equals\|startswith>` | `ss`

The syntax of a custom command determines if the command accepts arguments. In other words, a command with no arguments is just triggered with `//commandname`, such as the [Cat](Cat) command, while a command that requires arguments is triggered with `//commandname <arguments>`, such as the [8Ball](8ball) command.

The two syntaxes are 'Equals' and 'Startswith'. Equals is the default syntax, and uses no arguments, while Startswith uses arguments.

Arguments given with Startswith commands can be accessed in the command value using `{input}` or <code>{argument_<i>n</i>}</code> (See [Setvalue](#setvalue) for more).

To set the syntax of your custom command, provide the name of the command and the desired syntax.

Eg. `//custom setsyntax example Startswith` would produce:

![Example](https://i.imgur.com/GQhn8bO.png)

***

### Setperm

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//custom setperm <command name> <role\|permission>` | `setpermission`, `sp`

This is used to control which users have access to the Mute command. A permission can be one of two things:

 * A role in your server. To set the role, provide a role mention, name or ID.

 * A Discord permission. To set the permission, give one of the permissions denoted in [this list](https://github.com/Arraying/Arraybot/wiki/Discord-Permissions-List), eg. `KICK_MEMBERS`.

Eg. `//custom setperm example Admin` would produce:

![Example](https://i.imgur.com/rZ53sdY.png)

Eg. `//custom setperm example MANAGE_SERVER` would produce:

![Example](https://i.imgur.com/lXyyg9Y.png)

***

### Setdescription

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//custom setdescription <command name> <description>` | `setdesc`, `sd`

This sets the description that the command shows in `//commands list`, `//commands info`, `//custom info` and `//custom list`.

Eg. `//custom setdescription example Description goes here` would produce:

![Example](https://i.imgur.com/tFV8XXU.png)

***

### Setvalue

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//custom setvalue <command name> <value>` | `sv`, `setmagic`

The value of a custom command is what the command 'is'. 

At the most basic level, for Message/Privatemessage type[<sup><abbr title="Click to go to Settype">\[?\]</abbr></sup>](#settype) commands the value is the message to send, and for role assigning commands, the value is the Role ID to assign.

For example, with a Message type[<sup><abbr title="Click to go to Settype">\[?\]</abbr></sup>](#settype) custom command called 'example', `//custom setvalue example This is the message` would produce:

![Example](https://i.imgur.com/brovCk4.png)

And then `//example` would produce:

![Example](https://i.imgur.com/9f5l3al.png)

Detailed below are extra things that you can add to your command's value to enhance it's features.

* **Placeholders**

    When a placeholder is put in a command value, it is replaced with it's value when the command is executed. For example, the `{date}` placeholder is replaced with the current date and time when the command is executed. There are 22 different placeholders that can be used in every custom command, all detailed in the [Placeholders](placeholders) page.

    For example, `//custom setvalue example My name is {user_name}!` would produce:

    ![Example](https://i.imgur.com/Swvv0aQ.png)

    And then `//example` would produce:

    ![Example](https://i.imgur.com/bv4xCdC.png)


* **Argument Placeholders**

    For Startswith[<sup><abbr title="Click to go to Setsyntax">\[?\]</abbr></sup>](Custom#setsyntax) commands, an argument input is stored when the command is executed. We use Startswith-specific placeholders to place this input in our command value.

    The main one is `{input}`. When the command is executed, `{input}` is replaced by all arguments given. For example, a Startswith command called 'say' with the value `You said "{input}"!` would output `You said "Arraybot is awesome"!` when `//say Arraybot is awesome` is executed.

    The second type of argument placeholder is for commands with arguments that contain multiple words. For this we use <code>{argument_<i>n</i>}</code>, where <code><i>n</i></code> is the argument number. For example, a Startswith command called 'example' with the value `{argument_3} {argument_2} {argument_1}` would output `1 2 3` when `//example 3 2 1` is executed.

    For example, for a Message type, StartsWith syntax custom command called example2, `//custom setvalue example2 You entered {input}` would produce:

    ![Example](https://i.imgur.com/gr4tdZQ.png)

    And then, `//example2 bananas` would produce:

    ![Example](https://i.imgur.com/0OQ9mzL.png)

* **Parameters**

    Parameters perform certain functions when placed in the value of the command, and are removed from the output. There are four different parameters that you can use.

    First of all, `--silent`. This parameter disables the action messages that are sent when the custom command is executed, such as the "I have toggled the role." or "I've sent you a private message, check your inbox." messages.

    The `--delete` parameter deletes the original `//commandname` message used to execute the command once the command is executed.

    The `--random` parameter is used for random selection. Separate parts of your command value with semicolons (;) and use the `--random` parameter to have Arraybot randomly select parts of the value to use as the output. For example, a command with the value `1;2;3;4;5;6 --random` would choose a random number between 1 and 6.

    Finally, the `--toid` parameter changes all mentions contained in the input arguments to their respective IDs. These can be user mentions (@User#000), role mentions (@Role) or text channel mentions (#Channel).

    For example, for a Message type custom command called example, `//custom setvalue example Heads!;Tails! --random` would produce:

    ![Example](https://i.imgur.com/SWoyZsT.png)

    And then, `//example` could produce:

    ![Example](https://i.imgur.com/pdULvij.png)

    Or,

    ![Example](https://i.imgur.com/MLPGH2N.png)

* **Role Actions**

    For role assigning commands (Addrole, Removerole and Togglerole types), the command can do more than just assign a role to the user that executes the command. A role action assigns a chosen role to a chosen user, to do this, the value of the command must be set to `<Role ID>-><User ID>`. So, if you wanted to assign role `001` to user `002`, you would set the command value to `001->002`. Role actions can be very useful when used with placeholders and parameters.

    For example, for an Addrole type, StartsWith syntax custom command called rolegiver, `//custom setvalue rolegiver 685749962616864814->{input} --toid` would produce:

    ![Example](https://i.imgur.com/UlFmOMX.png)

    The `--toid` parameter turns the `{input}` placeholder into the ID of the user so that the role action works. And then, `//rolegiver @Arraybot` would produce:

    ![Example](https://i.imgur.com/ofVNp2W.png)

    Arraybot now has the role.

***

### List

<abbr title="How the command is entered into Discord, first the // is the default prefix for Arraybot, followed by the name of the command, then the name of the sub command. Items in angular brackets (<>) show required information. Items in square brackets ([]) show optional extra information that you can provide.">Syntax</abbr> | <abbr title="Alternative syntaxes to use, for example, instead of typing out //commands list, you can use the alias //c l for the same result.">Aliases</abbr>
--- | ---
`//custom list [page no.]` | `l`, `showmewhatyougot`

This shows a list of all custom commands. A page number can be provided but providing no arguments (Just `//custom list`) shows page one.

Eg. `//custom list` would produce:

![Example](https://i.imgur.com/ZIi1xQ6.png)

***

Custom commands can be a bit daunting if you haven't done anything like them before

If you need help, either [join the support server](http://guild.arraybot.xyz/), or feel free to add me, the guy who wrote this wiki on Discord at Alecadabra#0744 and I might be able to talk you through setting one up. I also made a command called [//who's](https://docs.google.com/document/d/1cxlL6qRs51Zlpv2jDS5V9-ynoO5hu0MVmPdgSrynE-Q/edit?usp=sharing) that's fun to try out.