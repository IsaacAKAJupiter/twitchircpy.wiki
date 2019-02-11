# Table of Contents

* **[Custom Command Bot](#custom-command-bot)**
    - [Bot](#bot)
        - [Raises](#bot-raises)
        - [Parameters](#bot-parameters)
        - [Important Variables](#bot-important-variables)
        - [Important Methods](#bot-important-methods)
    - [ChatCommand](#chatcommand)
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