

##Management


####Creation

To create a custom command, essentially do: '//createcmd (type) (permission) (name) (message)'. You need the permission ADMINISTRATOR.
Please see the following categories for information about each part.


####Deletion

To delete a custom command, do: '//deletecmd (name)'. You need the permission ADMINISTRATOR.


####Update

To update a custom command, do: '//updatecmd (name) (message)'. You need the permission ADMINISTRATOR. Notice that you cannot change the type when updating custom commands.


##Type

There are two types: equals and startswith. Both of them will be covered here.

####Equals

Equals commands are the standard commands. If the type is set to equals, just doing '//name' will trigger the command, and it does not require any other parameters. Most commands use this.

####StartsWith

StartsWith commands are a little complex. They require the user to supply at least one additional argument. For example, '//name' will display a syntax warning, and only '//name (arg1) [arg2] [arg3]...' will execute this command. This type is usually used for the {message} placeholder.


##Permission

If you don't need permissions, just set this to 11. 11 means MESSAGE_WRITE, and since they automatically have permission to write by creating the command, it won't change anything. For a full list of permissions, please see [this](http://pastebin.com/aMVCLWq0)

##Name

The name is straight forward, it is the string that will trigger the command (without the prefix). If I want my command to be '//guildinfo', I would simply set the name to 'guildinfo'. The prefixes can be both the per guild prefix or the global prefix ('//').


##Message

This part is very simple, it is what you want the custom command to return. If you want to use a random message to reply with, use ';' to separate them. For example, '//createcmd equals 11 hi hello;hey;wassup'. For placeholders, please see the placeholders section.

##Placeholders

| Name | Description | Type  |
| ------------- | ------------- | ----- |
| {user} | The command executor's username | Both |
| {userid} | The command executor's ID | Both |
| {message} | The arguments supplied after the command | StartsWith |
| A user's ID | Replaces the ID with a mention | Both |
| A role's ID | Replaces the ID with a role mention¹ | Both |
| A channel's ID | Replaces the ID with a channel mention | Both |

¹ A role must have mentions enabled.


That's it! It's not very difficult once you get the hang of it.
