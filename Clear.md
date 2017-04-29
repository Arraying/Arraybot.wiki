# Overview

This command clears the amount of messages you inputted. Usually followed by a 'Nobody saw that'.

# Syntax

The syntax of the command is `//clear <number of messages>`.

### Number of messages

This is the number of messages you would like to clear (includes the command). Its value has to be between two (2) and fifty (50). Doing `//clear 5` would produce the following:

![Example](http://img.arraying.de/i/i85tb7isix.png)

# Parameters

If you want to clear messages from only certain members or bots. You can use parameters. The format for using parameters are `//clear <countvalue> [--parameter] [paramvalue]`. Some parameters don't require a value and you can use multiple parameters in a command.

<> - Required.

[] - Optional .

### --user

This will clear messages from a certain member **within** the count value. Doing `//clear 20 --user @mention` would produce the following:

![Example](https://vgy.me/CURJL2.png)

### --userid

This is the same as the `--user` parameter but using the user id instead of mentioning them. You can get the user id by using the [id](https://github.com/Wiildanimal/Arraybot/wiki/Id) command. Doing `//clear 20 --userid 00000000000` would produce the following:

![Example](https://vgy.me/m563uR.png)

### --bots

This will clear messages from only bots **within** the count value. This parameter doesn't require a value. Doing `//clear 20 --bots` would produce the following:

![Example](https://vgy.me/jStGxF.png)