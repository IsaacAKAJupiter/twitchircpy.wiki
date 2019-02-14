# Table of Contents

* **[Bot](#bot)**
    - [Raises](#bot-raises)
    - [Parameters](#bot-parameters)
    - [Important Variables](#bot-important-variables)
    - [Important Methods](#bot-important-methods)
* **[Command](#command)**
    - [Parameters](#command-parameters)
    - [Variables](#command-variables)
* **[Event](#event)**
    - [Parameters](#event-parameters)
    - [Variables](#event-variables)
* **[Message](#message)**
    - [Parameters](#message-parameters)
    - [Variables](#message-variables)

***

# Bot
<code>twitchircpy.**Bot**(oauth, nick, prefix, channel, reconnect)</code>

Main class used for interaction with the Twitch IRC.\
Used to interact with Twitch Chat with commands, events and timed messages.\
Responsible for sending and receiving IRC commands from/to Twitch.

### Bot Raises
* **TypeError** for incorrect types on constructor (`__init__`).
* **ValueError** for incorrect types within the channel list on method `_join_room`.
* **AttributeError** on rare occurrences of the socket not existing on method `_connect`.

### Bot Parameters
* **oauth** -> :str:\
  The OAuth token for the Twitch account being used.\
  Format: oauth:asdasd234asd234ad234asds23\
  Note, the above example is not an actual OAuth token.
* **nick** -> :str:\
  The nickname (nick) must be the Twitch account username/handle.
* **prefix** -> :str:\
  The prefix is used for commands.\
  Mandatory since there is no default prefix.
* **channel** -> :str: | :list\<str\>:\
  Channel is the username(s) of the Twitch channel(s) to join.\
  :str: for a single channel.\
  :list/<str/>: for multiple channels.
* **reconnect** -> :bool:\
  Reconnect is for responding to Twitch's IRC Ping.\
  Also for responding to Twitch's IRC Reconnect.\
  This should be True on most occasions.\
  Could be False if using temporarily.

### Bot Important Variables
Generally, all variables that do not begin with an underscore are deemed important.

* **prefix** -> :str:\
  Returns the prefix. Is a property which also has a setter.
* **channels** -> :list\<str\>:\
  List of channels currently joined.
* **cogs** -> :list\<module\>:\
  List of cog modules imported.\
  To see the name of a cog, use `__name__` on the module object.
* **commands** -> :list\<[Command](#command)\>:\
  List of commands that can be called.
* **events** -> :list\<[Event](#event)\>:\
  List of all available events.
* **cooldowns** -> :list\<[Cooldown](#cooldown)\>:\
  List of all the current commands on cooldown.
* **timed_messages** -> :list\<[TimedMessage](#timedmessage)\>:\
  List of all the timed messages that are currently running.
* **silenced_commands** -> :list\<int\>:\
  List of all the silenced commands by ID.

### Bot Important Methods
Generally, all methods that do not begin with an underscore are deemed important.

***

<a href="#join_channel">¶</a><a name="join_channel"></a>
<code>**join_channel**(channel)</code>
  * channel -> :str:\
    Name of the channel to join.

  This method is used to dynamically join a channel whilst running.
  
***


<a href="#part_channel">¶</a><a name="part_channel"></a>
<code>**part_channel**(channel)</code>
  * channel -> :str:\
    Name of the channel to join.

  This method is used to dynamically part a channel whilst running.

***

<a href="#start">¶</a><a name="start"></a>
<code>**start**()</code>\
  &nbsp;\
  This method is used to start the connection to the Twitch IRC.\
  Only use this after defining all of events, timed messages and commands.

***

<a href="#start_timed_messages">¶</a><a name="start_timed_messages"></a>
<code>**start_timed_messages**()</code>\
  &nbsp;\
  This method is used to allow timed messages.\
  Use this before [add_timed_message](#add_timed_message) else it will error.
  To stop using timed messages, use [stop_timed_messages](#stop_timed_messages).

***

<a href="#stop">¶</a><a name="stop"></a>
<code>**stop**()</code>\
  &nbsp;\
  This method is used to stop the connection to the Twitch IRC.

***

<a href="#stop_timed_messages">¶</a><a name="stop_timed_messages"></a>
<code>**stop_timed_messages**()</code>\
  &nbsp;\
  This method is used to stop timed messages.\
  To start using timed messages again, use [start_timed_messages](#start_timed_messages).\
  This will not remove the timed messages created with [add_timed_message](#add_timed_message).

***

<a href="#add_timed_message">¶</a><a name="add_timed_message"></a>
<code>**add_timed_message**(name, required_chats, channel, time, function)</code>
  * name -> :str:\
    Name of the timed message to create.
  * required_chats -> :int:\
    The minimum amount of Twitch chat messages that have to pass before the timed message can fire.
  * channel -> :str:\
    The name of the channel to add the timed message to.
  * time -> :int:\
    Time (in seconds) that the timed message will attempt to fire.\
    Note, if required_chats fails, the time will reset but required_chats will not.
  * function -> :function: | :method:\
    The function for the timed message to call upon firing.

  This method is used to add a timed message to a channel.

***

<a href="#remove_timed_message">¶</a><a name="remove_timed_message"></a>
<code>**remove_timed_message**(name, channel)</code>
  * name -> :str:\
    The name of the timed message to remove.
  * channel -> :str:\
    Name of the channel of the timed message to remove.

  This method is used remove a timed message from a channel.

***

<a href="#bot-event">¶</a><a name="bot-event"></a>
<code>**event**(func)</code>
  * func -> :function:\
    The function for the event.

  This method is used to access an event.\
  Should be used as a decorator but can be used as a method with the event function as the parameter.\
  Note, the function name must match one of the events and the amount of parameters must match that event's amount of 
  parameters.

***

<a href="#send_message">¶</a><a name="send_message"></a>
<code>**send_message**(channel, message)</code>
  * channel -> :str:\
    Name of the channel to send a message to.
  * message -> :str:\
    The message to send to the channel.

  This method is used to send a message to a channel.

***

<a href="#get_cog">¶</a><a name="get_cog"></a>
<code>**get_cog**(cog_name)</code>
  * cog_name -> :str:\
    Name of the cog to get.

  This method is used to get a loaded cog.

  On success, when a cog is found, a module is returned. On failure, when a cog is not found, None is 
  returned.

***

<a href="#add_cog">¶</a><a name="add_cog"></a>
<code>**add_cog**(cog)</code>
  * cog -> :str:\
    Name of the cog to add. Should not include `.py`.\
    Note, for cogs in a child directory, use the format `folder.name`.\
    Example: with a folder named `cogs` and a cog name of `general` use `add_cog("cogs.general")`.

  This method is used to add a cog.

***

<a href="#add_cogs">¶</a><a name="add_cogs"></a>
<code>**add_cogs**(cogs)</code>
  * cogs -> :list\<str\>:\
    List of names of cogs to add.

  This method is used to add multiple cogs.

***

<a href="#remove_cog">¶</a><a name="remove_cog"></a>
<code>**remove_cog**(cog)</code>
  * cog -> :str:\
    Name of the cog to remove. As with adding a cog, this should not include `.py`.

  This method is used to remove a cog.

***

<a href="#remove_cogs">¶</a><a name="remove_cogs"></a>
<code>**remove_cogs**(cogs)</code>
  * cogs -> :list\<str\>:\
    List of names of cogs to remove.

  This method is used to remove multiple cogs.

***

<a href="#reload_cog">¶</a><a name="reload_cog"></a>
<code>**reload_cog**(cog)</code>
  * cog -> :str:\
    Name of the cog to reload. As with adding and removing a cog, this should not include `.py`.

  This method is used to reload a cog.\
  Same as using [remove_cog](#remove_cog) followed by [add_cog](#add_cog).\
  Can be used to change some of the commands in a cog without fully restarting your program.

***

<a href="#reload_cogs">¶</a><a name="reload_cogs"></a>
<code>**reload_cogs**(cogs)</code>
  * cogs -> :list\<str\>:\
    List of names of cogs to reload.

  This method is used to reload multiple cogs.

***

<a href="#add_commands">¶</a><a name="add_commands"></a>
<code>**add_commands**(cclass)</code>
  * cclass -> :class:\
    Class within the cog with commands.

  This method is to be used in the `setup` function within a cog.\
  For more information on cogs, click [here](#cogs).

***

<a href="#get_command">¶</a><a name="get_command"></a>
<code>**get_command**(command)</code>
  * command -> :str:\
    Name of the command to get.

  This method is used to get a command via a name.

  On success, when a command is found, a [Command](#command) object is returned. On failure, when a command is not found, 
  None is returned.

***

<a href="#check_command">¶</a><a name="check_command"></a>
<code>**check_command**(command)</code>
  * command -> :str:\
    Name of the command to check.

  This method is used to check if a command exists via a name.

  On success, when a command is found, True is returned. On failure, when a command is not found, False is returned.

***

<a href="#silence_command">¶</a><a name="silence_command"></a>
<code>**silence_command**(command)</code>
  * command -> :str:\
    Name of the command to silence.

  This method is used to silence a command, stopping it from firing.

***

<a href="#unsilence_command">¶</a><a name="unsilence_command"></a>
<code>**unsilence_command**(command)</code>
  * command -> :str:\
    Name of the command to remove the silence from.

  This method is used to remove the silence from a command, allowing it to fire.

***

<a href="#Bot.ban">¶</a><a name="Bot.ban"></a>
<code>**ban**(channel, user, reason = None)</code>
  * channel -> :str:\
    Name of the channel to ban the user on.
  * user -> :str:\
    Name of the user to ban.
  * reason -> :None: | :str:\
    Reason to ban the user.\
    Defaults to None, therefore no reason would be specified.

  This method is the built-in Twitch chat command for banning a user.

  Equivalent to `send_message(channel, f".ban {user} {reason}")` or `send_message(channel, f".ban {user}")`.

***

<a href="#Bot.unban">¶</a><a name="Bot.unban"></a>
<code>**unban**(channel, user)</code>
  * channel -> :str:\
    Name of the channel to remove a ban for a user.
  * user -> :str:\
    Name of the user to remove the ban.

  This method is the built-in Twitch chat command for removing a ban on a user.

  Equivalent to `send_message(channel, f".unban {user}")`.

***

<a href="#Bot.whisper">¶</a><a name="Bot.whisper"></a>
<code>**whisper**(channel, user, message)</code>
  * channel -> :str:\
    Name of the channel to whisper the user on.
  * user -> :str:\
    Name of the user to whisper.
  * message -> :str:\
    Message to send to the user.

  This method is the built-in Twitch chat command for whispering a user.

  Equivalent to `send_message(channel, f".whisper {user} {message}")`.

***

<a href="#Bot.w">¶</a><a name="Bot.w"></a>
<code>**w**(channel, user, message)</code>\
  &nbsp;\
  Exact same as [whisper](#Bot.whisper).

***

<a href="#Bot.me">¶</a><a name="Bot.me"></a>
<code>**me**(channel, message)</code>
  * channel -> :str:\
    Name of the channel to send the `/me` message.
  * message -> :str:\
    Message to send.

  This method is the built-in Twitch chat command for `/me`.

  Equivalent to `send_message(channel, f".me {message}")`.

***

<a href="#Bot.color">¶</a><a name="Bot.color"></a>
<code>**color**(channel, color)</code>
  * channel -> :str:\
    Name of the channel to send the message to.\
    Note, this changes the color for all channels.
  * color -> :str:\
    Color to change it to.\
    Has to in HEX format, or one of the predefined colors by Twitch.

  This method is the built-in Twitch chat command for changing the color of a Twitch account's name in chat.\
  Note, if you are having issues with this command, try writing `/help color` in a Twitch chat.

  Equivalent to `send_message(channel, f".color {color}")`.

***

<a href="#Bot.commercial">¶</a><a name="Bot.commercial"></a>
<code>**commercial**(channel, length = None)</code>
  * channel -> :str:\
    Name of the channel to run a commercial on.
  * length -> :int:\
    Length of the commercial.

  This method is the built-in Twitch chat command for running a commercial.

  Equivalent to `send_message(channel, f".commercial {length}")` or `send_message(channel, f".commercial")`.

***

<a href="#Bot.timeout">¶</a><a name="Bot.timeout"></a>
<code>**timeout**(channel, user, length = 600, reason = None)</code>
  * channel -> :str:\
    Name of the channel to timeout the user on.
  * user -> :str:\
    Name of the user to timeout.
  * length -> Optional[:int:]\
    Length to timeout the user in seconds.\
    Defaults to 600, therefore the user would be timed out for 10 minutes.
  * reason -> Optional[:str:]\
    Reason to timeout the user.\
    Defaults to None, therefore no reason would be specified.

  This method is the built-in Twitch chat command for timing out a user.

  Equivalent to `send_message(channel, f".timeout {user} {length} {reason}")` or `send_message(channel, f".timeout {user} 
  {length}")`.

***

<a href="#Bot.untimeout">¶</a><a name="Bot.untimeout"></a>
<code>**untimeout**(channel, user)</code>
  * channel -> :str:\
    Name of the channel to remove a timeout on a user.
  * user -> :str:\
    Name of the user to remove the timeout.

  This method is the built-in Twitch chat command for removing a timeout on a user.

  Equivalent to `send_message(channel, f".untimeout {user}")`.

***

<a href="#Bot.slow">¶</a><a name="Bot.slow"></a>
<code>**slow**(channel, amount = None)</code>
  * channel -> :str:\
    Name of the channel to enable slow mode.
  * amount -> Optional[:int:]\
    Amount of time for the slow mode in seconds.
    Defaults to None, therefore amount would be 120 seconds.

  This method is the built-in Twitch chat command for enabling slow mode for a channel.

  Equivalent to `send_message(channel, f".slow {amount}")` or `send_message(channel, ".slow")`.

***

<a href="#Bot.slowoff">¶</a><a name="Bot.slowoff"></a>
<code>**slowoff**(channel)</code>
  * channel -> :str:\
    Name of the channel to disable slow mode.

  This method is the built-in Twitch chat command for disabling slow mode for a channel.

  Equivalent to `send_message(channel, ".slowoff")`.

***

<a href="#Bot.r9kbeta">¶</a><a name="Bot.r9kbeta"></a>
<code>**r9kbeta**(channel)</code>
  * channel -> :str:\
    Name of the channel to enable R9K mode.

  This method is the built-in Twitch chat command for enabling R9K mode for a channel.

  Equivalent to `send_message(channel, ".r9kbeta")`.

***

<a href="#Bot.r9kbetaoff">¶</a><a name="Bot.r9kbetaoff"></a>
<code>**r9kbetaoff**(channel)</code>
  * channel -> :str:\
    Name of the channel to disable R9K mode.

  This method is the built-in Twitch chat command for disabling R9K mode for a channel.

  Equivalent to `send_message(channel, ".r9kbetaoff")`.

***

<a href="#Bot.emoteonly">¶</a><a name="Bot.emoteonly"></a>
<code>**emoteonly**(channel)</code>
  * channel -> :str:\
    Name of the channel to enable emote-only mode.

  This method is the built-in Twitch chat command for enabling emote-only mode for a channel.

  Equivalent to `send_message(channel, ".emoteonly")`.

***

<a href="#Bot.emoteonlyoff">¶</a><a name="Bot.emoteonlyoff"></a>
<code>**emoteonlyoff**(channel)</code>
  * channel -> :str:\
    Name of the channel to disable emote-only mode.

  This method is the built-in Twitch chat command for disabling emote-only mode for a channel.

  Equivalent to `send_message(channel, ".emoteonlyoff")`.

***

<a href="#Bot.clear">¶</a><a name="Bot.clear"></a>
<code>**clear**(channel)</code>
  * channel -> :str:\
    Name of the channel to clear chat in.

  This method is the built-in Twitch chat command for clearing chat in a channel.

  Equivalent to `send_message(channel, ".clear")`.

***

<a href="#Bot.subscribers">¶</a><a name="Bot.subscribers"></a>
<code>**subscribers**(channel)</code>
  * channel -> :str:\
    Name of the channel to enable subscribers-only mode.

  This method is the built-in Twitch chat command for enabling subscribers-only mode for a channel.

  Equivalent to `send_message(channel, ".subscribers")`.

***

<a href="#Bot.subscribersoff">¶</a><a name="Bot.subscribersoff"></a>
<code>**subscribersoff**(channel)</code>
  * channel -> :str:\
    Name of the channel to disable subscribers-only mode.

  This method is the built-in Twitch chat command for disabling subscribers-only mode for a channel.

  Equivalent to `send_message(channel, ".subscribersoff")`.

***

<a href="#Bot.followers">¶</a><a name="Bot.followers"></a>
<code>**followers**(channel, duration = None)</code>
  * channel -> :str:\
    Name of the channel to enable followers-only mode.
  * duration -> Optional[:int:]\
    Duration the user has to be followed to chat.\
    Defaults to None, therefore all followers would be allowed to chat.

  This method is the built-in Twitch chat command for enabling followers-only mode for a channel.

  Equivalent to `send_message(channel, f".followers {duration}")` or `send_message(channel, ".followers")`.

***

<a href="#Bot.followersoff">¶</a><a name="Bot.followersoff"></a>
<code>**followersoff**(channel)</code>
  * channel -> :str:\
    Name of the channel to disable followers-only mode.

  This method is the built-in Twitch chat command for disabling follower-only mode for a channel.

  Equivalent to `send_message(channel, ".followersoff")`.

***

<a href="#Bot.delete">¶</a><a name="Bot.delete"></a>
<code>**delete**(channel, message_id)</code>
  * channel -> :str:\
    Name of the channel to delete the message in.
  * message_id -> :int:\
    ID of the message to delete.\
    Note, an easy way to get the ID is by accessing the `id` variable on a [Message](#message) or [Info](#info) object.

  This is an IRC command for removing a single message from chat.

  Equivalent to `send_message(channel, f".delete {message_id}")`.

***

# Command

<code>twitchircpy.**Command**(command_id, name, cog, function, cooldown, aliases=None)</code>

Class used for storing information about a command.\
Should not be manually created in most cases.

### Command Parameters
* **command_id** -> :int:\
  The internal ID of the command.
* **name** -> :str:\
  The name of the command.\
  AKA the name of the function of the command.
* **cog** -> :class:\
  The actual class of the cog containing the command.
* **function** -> :function:\
  The function object of the command.\
  Used for calling the command.
* **cooldown** -> :int: | :None:\
  The cooldown amount for the command in seconds.\
  Can be :None: if there is no cooldown.
* **aliases** -> Optional[:list\<str\>: | :None:]\
  List of aliases for the command.\
  Can be :None: if there are no aliases.

### Command Variables
* **description** -> :str:\
  Returns the [docstring](https://www.python.org/dev/peps/pep-0257/) of the command function.
  
***

# Event

<code>twitchircpy.**Event**(id, name, args)</code>

This class is used for storing information about events.\
Used internally to bundle events efficiently.\
Should not be manually created in most cases.

### Event Parameters
* **id** -> :int:\
  The internal ID of the event.
* **name** -> :str:\
  The name of the event.\
  Used for easy event firing.
* **args** -> :int:\
  Amount of arguments the event takes.\
  Used to ensure the user is using the event correctly.

### Event Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#event-parameters).
  
***

# Message

<code>twitchircpy.**Message**(channel, user, content, params)</code>

Class used for storing information sent from the PRIVMSG command from the IRC.\
Created for ease of use for the user.\
Should not be manually created in most cases.

### Message Parameters
* **channel** -> :str:\
  The channel that the message got sent to.
* **user** -> :str:\
  The user's name that sent the message.
* **content** -> :str:\
  The content of the message that got sent.\
  AKA what the user sent to the channel.
* **params** -> :dict\<str, str\>:\
  A dictionary of parameters sent with the IRC command.\
  Note, key: `has_me` indicates if the user used /me.
  
### Message Variables
* **badges** -> Optional[:str: | :None:]\
  A comma-separated string of all the user's chat badges and the values.\
  Example: `broadcaster/1,subscriber/0` would indicate the user was the broadcaster and not a subscriber. Even though the 
  broadcaster has to be subscribed to their own channel.\
  Valid badges: `user`, `moderator`, `subscriber`, `admin`, `bits`, `broadcaster`, `global_mod`, `staff`, `turbo`, `vip`, 
  `premium`.\
  Note, premium is Prime and the value for bits is how many bits was in the message.
* **bits** -> Optional[:int: | :None:]\
  Amount of bits in the message.\
  Can be :None: if there were no bits in the message.
* **color** -> Optional[:str: | :None:]\
  The user's chat color in hexadecimal RGB color code.
  Can be :None: if never set.
* **display_name** -> Optional[:str: | :None:]\
  The user's display name.\
  This is different from `user` since it can contain capitals. This is how the user is displayed in chat.\
  Technically can be :None: if it was never set.
* **emotes** -> Optional[:str: | :None:]\
  A `/` separated list of emotes in the message.\
  Syntax: `<emote ID>:<first index>-<last index>,<another first index>-<another last index>/<another emote ID>:<first 
  index>-<last index>` where `emote ID` is the number to replace in this URL: `http://static- 
  cdn.jtvnw.net/emoticons/v1/<emote ID>/:<size>` (`size` can be `1.0`, `2.0` or `3.0`) and `first index`/`last index` are 
  the indexes of where the emotes are in the message.
* **id** -> Optional[:str: | :None:]\
  A unique ID for the message.
* **mod** -> Optional[:int: | :None:]\
  Whether the user is a moderator.\
  1 if they are a moderator, 0 if they are not a moderator.
* **room_id** -> Optional[:int: | :None:]\
  The channel's ID that the message was sent to.
* **tmi_sent_ts** -> Optional[:int: | :None:]\
  Timestamp when the message was sent.\
  Note, the timestamp is in Unix time (Epoch time).
* **user_id** -> Optional[:int: | :None:]\
  The user's ID that sent the message.
* **has_me** -> :bool:\
  Whether the message sent includes `/me`.
  True if it includes, False if not.
  
***