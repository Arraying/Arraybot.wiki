## This page is outdated as of Arraybot v5. Please [join the support server](http://guild.arraybot.xyz/) for help with custom commands ##

# Overview 

Custom commands are commands that only exist in your guild, and you can make it display the messages that you want, or do other cool things. This page is a little different due to custom commands being extremely complex.

Here is the table of content.
* [Introduction](#introduction)
* [Custom command syntaxes](#custom-command-syntaxes)
    * [Equals](#equals)
    * [Startswith](#startswith)
* [Custom command types](#custom-command-types)
    * [Message](#message)
    * [Privatemessage](#privatemessage)
    * [Addrole](#addrole)
    * [Removerole](#removerole)
    * [Togglerole](#togglerole)
    * [Nickname](#nickname)
    * [Ban](#ban)
    * [Kick](#kick)
* [Custom command permissions](#custom-command-permissions)
* [Custom command values](#custom-command-values)
    * [Parameters](#parameters)
* [Commands command](#commands-command)
    * [Create](#create)
    * [Delete](#delete)
    * [Set type](#set-type)
    * [Set syntax](#set-syntax)
    * [Set permission](#set-permission)
    * [Set value](#set-value)
    * [List](#list)
* [Placeholders](#placeholders)
* [Random](#random)
* [Example](#example)

# Introduction

Custom commands are simple to use once you get the hang of them. Custom commands get triggered by `//<command name>`. There is only one command to manage the custom commands, which gets explained later on. Custom commands have a syntax, a type, a permission and a value. Each of these will get explained in depth.

# Custom command syntaxes

The syntax is how custom commands get executed. As in, do they require any arguments to be executed or not. This may sound confusing now, but it's really straight forward. If you just want simple commands, use the equals placeholder.

### Equals

If you just want your custom command to be triggered by `//<command name>` use this syntax.

### Startswith

This syntax is used if you want user input from the command, in order to use the input placeholder. This requires the command to be triggered alongside with an argument, for example, `//<command name> <argument1> [argument2]` and so on. Everything passed after `//<command name>` is stored in the user input placeholder if this syntax is used. For example: `//<commandname> Hello, world.` would store "Hello, world." in the input placeholder.

# Custom command types

This is basically what the command will do. Will it send a message? Will it send a role? All current custom command types are listed here.

### Message

The simplest type. This sends a message to the current text channel.

Set the value to the message you would like to send.

### Privatemessage

This placeholder sends a private message to the user executing the command.

Set the value to the message you would like to send.

### Addrole 

This will add a role to the user executing the command, or optionally another user. See [values](#custom-command-values).

Set the value to the ID of the role you would like to add.

### Removerole

This will remove a role to the user executing the command, or optionally another user. See [values](#custom-command-values).

Set the value of the ID of the role you would like to remove.

### Togglerole

This will remove a role if the user already has it or add it if the user doesn't have it. See [values](#custom-command-values).

Set the value of the ID of the role you would like to toggle.

### Nickname

This sets the nickname of the user executing the command.

Set the value to the new nickname.

### Ban

This bans a user by ID.

Set the value to the user who you want to ban's ID.

### Kick

This kicks a user by ID.

Set the value to the user who you want to kick's ID.

# Custom command permissions

Permissions are really simple. You can either use one of the [permissions](http://img.arraying.de/i/jwkzbofbzu.png), or you can use the ID of the role that you would like to allow access of the command to.

# Custom command values

Custom command values are essentially what message to send if the type is set to message, what role to add if the type is set to addrole, etc. Please look at the following table if you're unsure what to add.

| Name of type | What to set value to |
| --- | --- |
| Message | The message you'd like to send. |
| Privatemessage | The message you'd like to send. |
| Addrole | The ID of the role you'd like to add. |
| Removerole | The ID of the role you'd like to remove. |
| Togglerole | The ID of the role you'd like to toggle. |
| Nickname | The nickname you'd like to set. |
| Ban | The ID of the user you'd like to ban. |
| Kick | The ID of the user you'd like to kick. |

There are also some advanced options for adding and removing roles. If you would like to add/remove a role to/from another user, set the value to `<role id>-><user id>`. Please note, that if no user with that ID exists, it will add the role to you. For example, setting it to `280010546084970497->115134128717955080` would give me the role "Users" in my guild.

### Parameters

You can also add two parameters to the value. These will be removed in the actual command message. The `--delete` parameter deletes the original command message the user executes. The `--silent` executes custom commands silently, which means that all the action messages (for example: "I have given you the role, enjoy it." or "I have removed that role from you, feelsbad.") do not get sent.

# Commands command

Here is the actual command part, AKA, what command you do to execute what.

### Create

In order to create a command, do: `//commands create <name>`. Doing `//commands create test` would produce the following:

![Example](http://img.arraying.de/i/8pvel828bp.png)

### Delete

In order to delete a command, do: `//commands delete <name>`. Doing `//commands delete test` would produce the following:

![Example](http://img.arraying.de/i/575nm79jwq.png)

### Set type

In order to set the [type](#custom-command-types) of a command, do: `//commands settype <name> <type>`. Doing `//commands settype test message` would produce the following:

![Example](http://img.arraying.de/i/wit9ldq71c.png)

### Set syntax

In order to set the [syntax](#custom-command-syntaxes) of a command, do `//command setsyntax <name> <syntax>`. Doing `//commands setsyntax test equals` would produce the following:

![Example](http://img.arraying.de/i/dfewrosh5z.png)

### Set permission

In order to set the [permission](#custom-command-permissions) of a command, do `//command setperm <name> <permission>`. Doing `//commands setperm test MESSAGE_WRITE` would produce the following:

![Example](http://img.arraying.de/i/gybw1gsatu.png)

### Set value

In order to set the [value](#custom-command-values) of a command, do `//commands setvalue <name> <value>`. Doing `//commands setvalue test Hello, world.` would produce the following:

![Example](http://img.arraying.de/i/4u8vre2ta4.png)

Note: Be careful not to include semicolons (;) in the value unless you want a randomized message. See '[Random](#random)' for more info.

### List

In order to see a list of custom commands in your guild, doing `//commands list` would produce something like the following:

![Example](https://vgy.me/zKfvKe.png)

# Placeholders

There are a number of placeholders you can use in custom commands.

| Placeholder | Syntax Required | Value |
| --- | --- | --- |
| {user} | Either | A user mention of the user. |
| {userid} | Either| The ID of the user. |
| {username} | Either | The username of the user. |
| {userdiscriminator} | Either | The discriminator of the user. |
| {guildcount} | Either | The total member count of the guild. |
| {guildid} | Either | The ID of the guild. |
| {guildname} | Either | The name of the guild. |
| {date} | Either | The current time and date. |
| {input} | Startswith | The input the user inputted. |
| {commandlist} | Either | A list of custom commands the user has permissions for. |

# Random

You can have random values, just separate each value with a semicolon (`;`). Eg. A value of `1;2;3;4;5` would output a random number from 1 to 5.

# Example

### Who's

[Who's](http://bit.ly/2pi3xuA) by Alecadabra#0744. This also requires [Copycat](https://github.com/Wiildanimal/Copycat/wiki).