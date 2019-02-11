# Table of Contents

* **[Custom Command Bot](#custom-command-bot)**
    - [Bot](#bot)
        - [Raises](#bot-raises)
        - [Parameters](#bot-parameters)
        - [Important Variables](#bot-important-variables)
        - [Important Methods](#bot-important-methods)
    - [ChatCommand](#chatcommand)
        - [Parameters](#chatcommand-parameters)
        - [Variables](#chatcommand-variables)
    - [ChatCommandCooldown](#chatcommandcooldown)
    - [Errors](#errors)
    - [Variable](#variable)

***

# Bot

<code>twitchircpy.extensions.customcommandbot.**Bot**(oauth, nick, prefix, channel, reconnect)</code>

Class used as an additional layer of commands through Twitch chat.\
Used for dynamic chat commands defined through Twitch chat.\
Does not save chat commands on termination, so only recommended to those with a database or knowledge of Python's file I/O.

### Bot Raises
* **TypeError** for incorrect types on the constructor for [twitchircpy.Bot](../../API-Reference#Bot) (`super().__init__`).

### Bot Parameters
Since this inherits [twitchircpy.Bot](../API-Reference#bot) and is simply a subclass, it requires the same [parameters](../API-Reference#bot-parameters).

### Bot Important Variables
As with the [parameters](#bot-parameters), this class has access to all of these [variables](../API-Reference#bot-important-variables).\
Generally, all variables that do not begin with an underscore are deemed important.

* **chat_commands** -> :list\<[ChatCommand](#chatcommand)\>:\
  List of chat commands that can currently be called.
* **variables** -> :list:\<[Variable](#variable)\>:\
  List of variables available to include in chat commands.

### Bot Important Methods
As with the [parameters](#bot-parameters) and [variables](#bot-important-variables), this class has access to all of these [methods](../API-Reference#bot-important-methods).\
Generally, all methods that do not begin with an underscore are deemed important.

***

<a href="#add_variable">¶</a><a name="add_variable"></a>
<code>**add_variable**(name, function)</code>
  * name -> :str:\
    Name of the variable to create.
  * function -> :function:\
    The function to be called when the variable is used within a chat command. This must return a str object.\
    The function should have at minimum two parameters, first being for the [ChatCommand](#chatcommand) that was called, 
    and the second for an [Info](../API-Reference#info) object. I recommend having a third parameter that collects the 
    rest of the arguments since the function will get passed every argument that the user gave while using the chat 
    command. Example: user fires chat command `!hi these are arguments`, function gets passed the `!hi` 
    [ChatCommand](#chatcommand) object, an [Info](../API-Reference#info) object, and three strings ("these", "are", 
    "arguments") as separate arguments. Using `func(command, info, *args)` will catch all the strings in a tuple.

  This method is for adding a custom variable.
  
***

<a href="#remove_variable">¶</a><a name="remove_variable"></a>
<code>**remove_variable**(name)</code>
  * name -> :str:\
    Name of the variable to remove.

  This method is for removing a custom variable via name.
  
***

# ChatCommand

<code>twitchircpy.extensions.customcommandbot.**ChatCommand**(name, channel, cooldown, permission, response, variables, aliases = None, count = None, timeuntil = None, timesince = None)</code>

Class for storing information about a chat command.\
Should not be manually created in most cases.

### ChatCommand Parameters
* **name** -> :str:\
  The name of the chat command.\
  Used for partial identification along with the channel.
* **channel** -> :str:\
  The channel name/handle that the chat command can be used in.\
  Used for partial identification along with the name.
* **cooldown** -> :int:\
  The cooldown for the chat command.\
  Though not shown in the parameters, this will default to 30 seconds when not overwritten upon creating a chat command.
* **permission** -> :str:\
  The permission for the chat command.\
  Used for checking whether a user can use it or not.\
  Note, it has to be one of the following: user, moderator, subscriber, admin, bits, broadcaster, global_mod, staff, turbo 
  or vip.\
  Though not shown in the parameters, this will default to user when not overwritten upon creating a chat command.
* **response** -> :str:\
  The full response for the chat command.\
  This includes unformatted variables.
* **variables** -> :list\<str\>:\
  All of the variables found in the chat command.
* **aliases** -> Optional[:list\<str\>: | :None:]\
  All of the aliases for the chat command.
* **count** -> Optional[:int: | :None:]\
  Amount of times the chat command was used.\
  This will increase upon chat command use.\
  :None: if no count variable found in chat command.
* **timeuntil** -> Optional[:datetime: | :None:]\
  Amount of time until a specified datetime.\
  Can be :None: if no datetime specified.
* **timesince** -> Optional[:datetime: | :None:]\
  Amount of time since a specified datetime.\
  Can be :None: if no datetime specified.

### ChatCommand Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#chatcommand-parameters). 