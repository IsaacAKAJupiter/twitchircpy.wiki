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
* **[Info](#info)**
* **[UserNotice](#usernotice)**
    - [Parameters](#usernotice-parameters)
    - [Variables](#usernotice-variables)
* **[Sub](#sub)**
* **[ReSub](#resub)**
* **[SubGift](#subgift)**
* **[AnonSubGift](#anonsubgift)**
* **[Raid](#raid)**
* **[Ritual](#ritual)**
* **[Charity](#charity)**
* **[SubMysteryGift](#submysterygift)**
* **[UserState](#userstate)**
    - [Parameters](#userstate-parameters)
    - [Variables](#userstate-variables)
* **[GlobalUserState](#globaluserstate)**
    - [Parameters](#globaluserstate-parameters)
    - [Variables](#globaluserstate-variables)
* **[JoinChannel](#joinchannel)**
    - [Parameters](#joinchannel-parameters)
    - [Variables](#joinchannel-variables)
* **[JoinChatRoom](#joinchatroom)**
    - [Parameters](#joinchatroom-parameters)
    - [Variables](#joinchatroom-variables)
* **[RoomState](#roomstate)**
    - [Parameters](#roomstate-parameters)
    - [Variables](#roomstate-variables)
* **[PartChannel](#partchannel)**
    - [Parameters](#partchannel-parameters)
    - [Variables](#partchannel-variables)
* **[Mode](#mode)**
    - [Parameters](#mode-parameters)
    - [Variables](#mode-variables)
* **[Cooldown](#cooldown)**
    - [Parameters](#cooldown-parameters)
    - [Variables](#cooldown-variables)
* **[CommandError](#commanderror)**
    - [Parameters](#commanderror-parameters)
    - [Variables](#commanderror-variables)
* **[CooldownError](#cooldownerror)**
    - [Parameters](#cooldownerror-parameters)
    - [Variables](#cooldownerror-variables)
* **[SilencedError](#silencederror)**
    - [Parameters](#silencederror-parameters)
    - [Variables](#silencederror-variables)
* **[DecoratorError](#decoratorerror)**
    - [Parameters](#decoratorerror-parameters)
    - [Variables](#decoratorerror-variables)
* **[CogError](#cogerror)**
    - [Parameters](#cogerror-parameters)
    - [Variables](#cogerror-variables)
* **[EventError](#eventerror)**
    - [Parameters](#eventerror-parameters)
    - [Variables](#eventerror-variables)
* **[TimedMessageError](#timedmessageerror)**
    - [Parameters](#timedmessageerror-parameters)
    - [Variables](#timedmessageerror-variables)
* **[CommonError](#commonerror)**
    - [Parameters](#commonerror-parameters)
    - [Variables](#commonerror-variables)
* **[ClearMsg](#clearmsg)**
    - [Parameters](#clearmsg-parameters)
    - [Variables](#clearmsg-variables)
* **[ClearChat](#clearchat)**
    - [Parameters](#commanderror-parameters)
    - [Variables](#commanderror-variables)
* **[Ban](#ban)**
* **[Notice](#notice)**
    - [Parameters](#notice-parameters)
    - [Variables](#notice-variables)
* **[HostTarget](#hosttarget)**
    - [Parameters](#hosttarget-parameters)
    - [Variables](#hosttarget-variables)
* **[TimedMessage](#timedmessage)**
    - [Parameters](#timedmessage-parameters)
    - [Variables](#timedmessage-variables)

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
  Example: `broadcaster/1,subscriber/0` would indicate the user was the broadcaster and a subscriber for 0 months.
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

# Info

<code>twitchircpy.**Info**(channel, user, content, params)</code>

This class is the exact same as [Message](#message) except with a different name.\
Created for simpler command usage.\
Should not be manually created in most cases.

***

# UserNotice

<code>twitchircpy.**UserNotice**(params)</code>

Class used for storing information sent from the USERNOTICE command from the IRC.\
Used for notifying for subs, resubs, gifted subs, anonymous gifted subs, mystery gifted subs, raids, rituals and charity events.\
Charity is not in the documentation for Twitch IRC, not sure if it is for every charity event Twitch does.\
Note, the types of the charity variables might be incorrect and same with the description of them in this wiki.\
Worked for charity event occuring from December 12-27, 2018, with #charity cheering.\
Should not be manually created in most cases.

### UserNotice Parameters
* **params** -> :dict\<str, str\>:\
  Holds every parameter that Twitch sends from USERNOTICE.\
  Note, most parameters can be :None:.\
  Also, some of the variables might be sent on more/less `msg_id`, as the Twitch Docs are not fully up to date.
  
### UserNotice Variables
* **badges** -> Optional[:str: | :None:]\
  A comma-separated string of all the user's chat badges and the values.\
  Example: `broadcaster/1,subscriber/0` would indicate the user was the broadcaster and a subscriber for 0 months.
  Valid badges: `user`, `moderator`, `subscriber`, `admin`, `bits`, `broadcaster`, `global_mod`, `staff`, `turbo`, `vip`, 
  `premium`\
  Note, premium is Prime and the value for bits is how many bits was in the message.
* **color** -> Optional[:str: | :None:]\
  The user's chat color in hexadecimal RGB color code.
  Can be :None: if never set.
* **display_name** -> Optional[:str: | :None:]\
  The user's display name.\
  This is different from `user` since it can contain capitals. This is how the user is displayed in chat.\
  Technically can be :None: if it was never set.
* **channel** -> Optional[:str: | :None:]\
  The channel that the USERNOTICE happened on.\
  This is probably never :None:, but this way, it is fail-proof.
* **emotes** -> Optional[:str: | :None:]\
  A `/` separated list of emotes in the message.\
  Syntax: `<emote ID>:<first index>-<last index>,<another first index>-<another last index>/<another emote ID>:<first 
  index>-<last index>` where `emote ID` is the number to replace in this URL: `http://static- 
  cdn.jtvnw.net/emoticons/v1/<emote ID>/:<size>` (`size` can be `1.0`, `2.0` or `3.0`) and `first index`/`last index` are 
  the indexes of where the emotes are in the message.
* **id** -> Optional[:str: | :None:]\
  A unique ID for the message.
* **login** -> Optional[:str: | :None:]\
  The name of the user who sent the USERNOTICE.
* **message** -> Optional[:str: | :None:]\
  The message that got sent with the USERNOTICE.\
  Can be :None: if the user did not enter a message.
* **mod** -> Optional[:int: | :None:]\
  Whether the user is a moderator.\
  1 if they are a moderator, 0 if they are not a moderator.
* **msg_id** -> Optional[:str: | :None:]\
  The type of USERNOTICE, not the same as `id`.\
  Valid IDs: `sub`, `resub`, `subgift`, `anonsubgift`, `raid`, `ritual`, `charity`, `submysterygift`.
* **msg_param_cumulative_months** -> Optional[:int: | :None:]\
  Total number of months the user has subscribed.\
  Same as `msg_param_months`, except for only sent on `sub` and `resub`.
* **msg_param_displayName** -> Optional[:str: | :None:]\
  The display name of the user raiding the channel.\
  Note, only sent on `raid`.
* **msg_param_login** -> Optional[:str: | :None:]\
  The name of the user raiding the channel.\
  Note, only sent on `raid`.
* **msg_param_months** -> Optional[:int: | :None:]\
  Total number of months the user has subscribed.\
  Same as `msg_param_cumulative_months`, except for only sent on `subgift` and `anonsubgift`.
* **msg_param_recipient_display_name** -> Optional[:str: | :None:]\
  The display name of the gifted subscription recipient.\
  Note, only sent on `subgift` and `anonsubgift`.
* **msg_param_recipient_id** -> Optional[:int: | :None:]\
  The ID of the gifted subscription recipient.\
  Note, only sent on `subgift` and `anonsubgift`.
* **msg_param_recipient_user_name** -> Optional[:str: | :None:]\
  The name of the gifted subscription recipient.\
  Note, only sent on `subgift` and `anonsubgift`.
* **msg_param_should_share_streak** -> Optional[:int: | :None:]\
  Whether the user wants their streak shared.\
  1 if they do, 0 if they do not.\
  Note, only sent on `sub` and `resub`.
* **msg_param_streak_months** -> Optional[:int: | :None:]\
  The number of consecutive months the user has subscribed.\
  Will always be 0 if `msg_param_should_share_streak` is 0.\
  Note, only sent on `sub` and `resub`.
* **msg_param_sub_plan** -> Optional[:str: | :None:]\
  The type of the subscription plan being used.\
  Valid plans: `Prime`, `1000`, `2000` and `3000`. 1000, 2000 and 3000 refer to the first, second and third tiers of 
  subscriptions.\
  Note, only sent on `sub`, `resub`, `subgift` and `anonsubgift`.
* **msg_param_sub_plan_name** -> Optional[:str: | :None:]\
  Display name of the subscription plan. This can be the default name or the one created by the broadcaster.\
  Note, only sent on `sub`, `resub`, `subgift` and `anonsubgift`.
* **msg_param_viewerCount** -> Optional[:int: | :None:]\
  The number of viewers that were watching the channel upon raiding.\
  Note, only sent on `raid`.
* **msg_param_ritual_name** -> Optional[:str: | :None:]\
  The name of the ritual this USERNOTICE is for.\
  Valid name: `new_chatter`.\
  Note, only sent on `ritual`.
* **room_id** -> Optional[:int: | :None:]\
  The channel ID.
* **system_msg** -> Optional[:str: | :None:]\
  The message printed in chat along with this USERNOTICE.
* **tmi_sent_ts** -> Optional[:int: | :None:]\
  Timestamp when the message was sent.\
  Note, the timestamp is in Unix time (Epoch time).
* **user_id** -> Optional[:int: | :None:]\
  The user's ID that sent the USERNOTICE.
* **msg_param_charity_days_remaining** -> Optional[:int: | :None:]\
  The amount of days remaining for the current charity event.
* **msg_param_charity_hashtag** -> Optional[:str: | :None:]\
  The hashtag for the current charity event.
* **msg_param_charity_hours_remaining** -> Optional[:int: | :None:]\
  The amount of hours remaining for the current charity event.
* **msg_param_charity_learn_more** -> Optional[:str: | :None:]\
  Displays a way to learn more about the charity.\
  Should be a link.
* **msg_param_charity_name** -> Optional[:str: | :None:]\
  The name of the charity for the current charity event.
* **msg_param_total** -> Optional[:float: | :None:]\
  The total amount currently raised for the charity.

### UserNotice Methods

***

<a href="#get_params">¶</a><a name="get_params"></a>
<code>**get_params**()</code>
  This method returns a dictionary of all the parameters (variables) and their values.\
  Used to simply create sub classes of UserNotice.

***

<a href="#to_sub">¶</a><a name="to_sub"></a>
<code>**to_sub**()</code>
  This method creates a [Sub](#sub) object with the same parameters as the current object.

***

<a href="#to_resub">¶</a><a name="to_resub"></a>
<code>**to_resub**()</code>
  This method creates a [ReSub](#resub) object with the same parameters as the current object.

***

<a href="#to_subgift">¶</a><a name="to_subgift"></a>
<code>**to_subgift**()</code>
  This method creates a [SubGift](#subgift) object with the same parameters as the current object.

***

<a href="#to_anonsubgift">¶</a><a name="to_anonsubgift"></a>
<code>**to_anonsubgift**()</code>
  This method creates a [AnonSubGift](#anonsubgift) object with the same parameters as the current object.

***

<a href="#to_raid">¶</a><a name="to_raid"></a>
<code>**to_raid**()</code>
  This method creates a [Raid](#raid) object with the same parameters as the current object.

***

<a href="#to_ritual">¶</a><a name="to_ritual"></a>
<code>**to_ritual**()</code>
  This method creates a [Ritual](#ritual) object with the same parameters as the current object.

***

<a href="#to_charity">¶</a><a name="to_charity"></a>
<code>**to_charity**()</code>
  This method creates a [Charity](#charity) object with the same parameters as the current object.

***

<a href="#to_submysterygift">¶</a><a name="to_submysterygift"></a>
<code>**to_submysterygift**()</code>
  This method creates a [SubMysteryGift](#submysterygift) object with the same parameters as the current object.

***

# Sub

<code>twitchircpy.**Sub**(params)</code>

This class is the exact same as [UserNotice](#usernotice) except with a different name.\
Created for specific `msg_id` of `sub`.\
Should not be manually created in most cases.

***

# ReSub

<code>twitchircpy.**ReSub**(params)</code>

This class is the exact same as [UserNotice](#usernotice) except with a different name.\
Created for specific `msg_id` of `resub`.\
Should not be manually created in most cases.

***

# SubGift

<code>twitchircpy.**SubGift**(params)</code>

This class is the exact same as [UserNotice](#usernotice) except with a different name.\
Created for specific `msg_id` of `subgift`.\
Should not be manually created in most cases.

***

# AnonSubGift

<code>twitchircpy.**AnonSubGift**(params)</code>

This class is the exact same as [UserNotice](#usernotice) except with a different name.\
Created for specific `msg_id` of `anonsubgift`.\
Should not be manually created in most cases.

***

# Raid

<code>twitchircpy.**Raid**(params)</code>

This class is the exact same as [UserNotice](#usernotice) except with a different name.\
Created for specific `msg_id` of `raid`.\
Should not be manually created in most cases.

***

# Ritual

<code>twitchircpy.**Ritual**(params)</code>

This class is the exact same as [UserNotice](#usernotice) except with a different name.\
Created for specific `msg_id` of `ritual`.\
Should not be manually created in most cases.

***

# Charity

<code>twitchircpy.**Charity**(params)</code>

This class is the exact same as [UserNotice](#usernotice) except with a different name.\
Created for specific `msg_id` of `charity`.\
Should not be manually created in most cases.

***

# SubMysteryGift

<code>twitchircpy.**SubMysteryGift**(params)</code>

This class is the exact same as [UserNotice](#usernotice) except with a different name.\
Created for specific `msg_id` of `submysterygift`.\
Should not be manually created in most cases.

***

# UserState

<code>twitchircpy.**UserState**(params)</code>

Class used for storing information sent from the USERSTATE command from the IRC.\
USERSTATE is the IRC command for when a user joins a channel or sends a message to a channel.\
From testing, it is sporadic for when it sends. Assume it sends once per user.\
Should not be manually created in most cases.

### UserState Parameters
* **params** -> :dict\<str, str\>:\
  A dictionary of parameters sent with the IRC command.\
  Note, most parameters can be :None:.
  
### UserState Variables
* **badges** -> Optional[:str: | :None:]\
  A comma-separated string of all the user's chat badges and the values.\
  Example: `broadcaster/1,subscriber/0` would indicate the user was the broadcaster and a subscriber for 0 months.
  Valid badges: `user`, `moderator`, `subscriber`, `admin`, `bits`, `broadcaster`, `global_mod`, `staff`, `turbo`, `vip`, 
  `premium`.\
  Note, premium is Prime and the value for bits is how many bits was in the message.
* **channel** -> Optional[:str: | :None:]\
  The channel that the user joined/sent a message to.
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
* **mod** -> Optional[:int: | :None:]\
  Whether the user is a moderator.\
  1 if they are a moderator, 0 if they are not a moderator.

***

# GlobalUserState

<code>twitchircpy.**GlobalUserState**(params)</code>

This class is very similar to [UserState](#userstate) except with a few more parameters and sent from the GLOBALUSERSTATE command.\
Subclass of [UserState](#userstate).\
Not completely sure what this is used for, since I never received it during testing. Assume it is for Twitch staff/admins.\
Note, `channel` and `emotes` will always be :None:.\
Should not be manually created in most cases.

### GlobalUserState Parameters
Exact same as [UserState](#userstate).
  
### GlobalUserState Variables
This class has the exact same variables as [UserState](#userstate) except a few extra ones.

* **emote_sets** -> Optional[:str: | :None:]\
  A comma-separated list of emotes, which belong to one or more emote sets.\
  This always contains at least 0.
* **user_id** -> Optional[:int: | :None:]\
  The user's ID for the GLOBALUSERSTATE.

***

# JoinChannel

<code>twitchircpy.**JoinChannel**(user, channel)</code>

Class used for storing information sent from the JOIN command from the IRC.\
Used for when a user joins a channel.\
Note, usually sent in chunks.\
Should not be manually created in most cases.

### JoinChannel Parameters
* **user** -> :str:\
  The user's name that joined the channel.
* **channel** -> :str:\
  The channel that the user joined.
  
### JoinChannel Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#joinchannel-parameters).

***

# JoinChatRoom

<code>twitchircpy.**JoinChatRoom**(user, chatroom, channel_id)</code>

Class used for storing information sent from the JOIN command from the IRC.\
Similar to [JoinChannel](#joinchannel), except with chat rooms.\
Note, usually sent in chunks.\
Should not be manually created in most cases.

### JoinChatRoom Parameters
* **user** -> :str:\
  The user's name that joined the chat room.
* **chatroom** -> :str:\
  The channel's chat room that the user joined.
* **channel_id** -> :int:\
  The channel's ID.
  
### JoinChatRoom Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#joinchatroom-parameters).

***

# RoomState

<code>twitchircpy.**RoomState**(params)</code>

Class used for storing information sent from the ROOMSTATE command from the IRC.\
Used for when a room setting is changed.\
Note, all parameters could be :None: since when testing, Twitch would not send some parameters occasionally.\
Should not be manually created in most cases.

### RoomState Parameters
* **params** -> :dict\<str, str\>:\
  A dictionary including all the parameters sent from the IRC command.
  
### RoomState Variables
* **broadcaster_lang** -> Optional[:str: | :None:]\
  Chat language when `broadcaster language mode` is enabled.\
  Could be :None: if a language is not set.\
  Examples: `en` (English) and `fi` (Finnish).
* **emote_only** -> Optional[:int: | :None:]\
  Whether or not emote-only chat is enabled.\
  Possible values: `0` (disabled) and `1` (enabled).
* **followers_only** -> Optional[:int: | :None:]\
  Whether or not followers-opnly chat is enabled.\
  Possible values: `-1` (disabled) and `0` (any followers).\
  Also could be a non-negative int, meaning users that have been following for at least the specific amount of minutes can 
  chat.
* **r9k** -> Optional[:int: | :None:]\
  Whether or not R9K mode is enabled.\
  Possible values: `0` (disabled) and `1` (enabled).\
  If enabled, messages with more than 9 characters must be unique.
* **slow** -> Optional[:int: | :None:]\
  Number of seconds chatters without moderator privileges have to wait between sending messages.
* **subs_only** -> Optional[:int: | :None:]\ 
  Whether or not subscribers-only chat is enabled.\
  Possible values: `0` (disabled) and `1` (enabled). 

***

# PartChannel

<code>twitchircpy.**PartChannel**(user, channel)</code>

Class used for storing information sent from the PART command from the IRC.\
Used for when a user parts a channel.\
Note, usually sent in chunks.\
Should not be manually created in most cases.

### PartChannel Parameters
* **user** -> :str:\
  The user's name that parted the channel.
* **channel** -> :str:\
  The channel that the user parted.
  
### PartChannel Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#partchannel-parameters).

***

# Mode

<code>twitchircpy.**Mode**(channel, user, gain)</code>

Class used for storing information sent from the MODE command from the IRC.\
Used for when a user gains/loses moderator status in a channel.\
Note, usually sent in chunks and usually users who have been moderators for a while/lost it a while ago.\
Use for real-time moderation gain/loss knowing the above note.\
Should not be manually created in most cases.

### Mode Parameters
* **channel** -> :str:\
  The channel that the user gained/lost moderator status in.
* **user** -> :str:\
  The user's name that gained/lost moderator status.
* **gain** -> :bool:\
  Whether or not the user gained moderator status.\
  True if gained, False if lost.
  
### Mode Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#mode-parameters).

***

# Cooldown

<code>twitchircpy.**Cooldown**(command_id, channel, time)</code>

Class for holding information about a command on cooldown.\
Should not be manually created in most cases.

### Cooldown Parameters
* **command_id** -> :int:\
  This is the internal ID for the command on cooldown.
* **channel** -> :str:\
  The channel that the command entered cooldown in.\
  Used to enable cooldowns per channel for commands.
* **time** -> :int:\
  The current cooldown, in seconds, the command has left.\
  A dynamic variable that gets decreased every second.

  
### Cooldown Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#cooldown-parameters).

***

# CommandError

<code>twitchircpy.**CommandError**(command, user, channel, error)</code>

This is a class used for storing information about errors dealing with commands.\
Should not be manually created in most cases.

### CommandError Parameters
* **command** -> :[Command](#command):\
  This is the actual command object that raised an error.
* **user** -> :str:\
  The user that attempted to use the command when it raised an error.
* **channel** -> :str:\
  The channel that the error occurred in.
* **error** -> :str:\
  This is the actual error message.
  
### CommandError Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#commanderror-parameters).

***

# CooldownError

<code>twitchircpy.**CooldownError**(command, user, channel, error)</code>

This class is the exact same as [CommandError](#commanderror) except with a different name and only fired when the command error is for cooldowns.\
Created for an easier understanding of the error.\
Should not be manually created in most cases.

***

# SilencedError

<code>twitchircpy.**SilencedError**(command, user, channel, error)</code>

This is a class used for storing information about errors dealing with silenced commands.\
Usually occurs upon an attempt to run a command that was silenced.\
Should not be manually created in most cases.

### SilencedError Parameters
* **command** -> :[Command](#command):\
  The command object that was silenced.
* **user** -> :str:\
  The user that attempted to fire the silenced command.
* **channel** -> :str:\
  The channel that the command attempted to fire in.
* **error** -> :str:\
  This is the actual error message.
  
### SilencedError Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#silencederror-parameters).

***

# DecoratorError

<code>twitchircpy.**DecoratorError**(function, error)</code>

This is a class used for storing information about errors dealing with decorators.\
Usually occurs upon using the [check](#check) decorator with custom checks.\
Should not be manually created in most cases.

### DecoratorError Parameters
* **function** -> :function:\
  The function that raised an error.\
  Used to track the error that occurred.
* **error** -> :str:\
  This is the actual error message.
  
### DecoratorError Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#decoratorerror-parameters).

***

# CogError

<code>twitchircpy.**CogError**(cog, error)</code>

This is a class used for storing information about errors dealing with cogs.\
Usually occurs upon creating/adding cogs.\
Should not be manually created in most cases.

### CogError Parameters
* **cog** -> :str:\
  The name of the cog that raised an error.
* **error** -> :str:\
  This is the actual error message.
  
### CogError Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#cogerror-parameters).

***

# EventError

<code>twitchircpy.**EventError**(event, error)</code>

This is a class used for storing information about errors dealing with events.\
Usually occurs upon using an event incorrectly.\
Note, this does not fire upon attempting to use an event that does not exist. Instead, a warning is sent.\
Should not be manually created in most cases.

### EventError Parameters
* **event** -> :str:\
  The name of the event that raised an error.
* **error** -> :str:\
  This is the actual error message.
  
### EventError Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#eventerror-parameters).

***

# TimedMessageError

<code>twitchircpy.**TimedMessageError**(timed_message, error)</code>

This is a class used for storing information about errors dealing with timed messages.\
Usually occurs upon function failure when firing a timed message.\
Should not be manually created in most cases.

### TimedMessageError Parameters
* **timed_message** -> :str: | :None:\
  The name of the timed_message that raised an error.\
  Could be :None: if an error occurred upon creation.
* **error** -> :str:\
  This is the actual error message.
  
### TimedMessageError Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#timedmessageerror-parameters).

***

# CommonError

<code>twitchircpy.**CommonError**(error)</code>

This is a class used for storing information about non-specified errors.\
Usually occurs upon using Twitch chat commands, like [color](#bot-color)\
Should not be manually created in most cases.

### CommonError Parameters
* **error** -> :str:\
  This is the actual error message.
  
### CommonError Variables
No extra variables are created within this class, so all of the variables are exactly the same as the [parameters](#commonerror-parameters).

***

# ClearMsg

<code>twitchircpy.**ClearMsg**(channel, message, params)</code>

Class used for storing information sent from the CLEARMSG command from the IRC.\
CLEARMSG is the IRC command for a single message being removed/cleared.\
Should not be manually created in most cases.

### ClearMsg Parameters
* **channel** -> :str:\
  The channel that CLEARMSG got sent to.
* **message** -> :str:\
  The message that got removed/cleared.
* **params** -> :dict\<str, str\>:\
  A dictionary of parameters send with the command.
  
### ClearMsg Variables
* **login** -> Optional[:str: | :None:]\
  The name of the user who sent the message.
* **target_msg_id** -> Optional[:str: | :None:]\
  UUID of the message.

***

# ClearChat

<code>twitchircpy.**ClearChat**(channel, user = None, params = None)</code>

Class used for storing information sent from the CLEARCHAT command from the IRC.\
CLEARCHAT is the IRC command for someone being banned from a channel or from a chat being cleared.\
Note, Twitch occasionally does not send the ban reason even if it should.\
Should not be manually created in most cases.

### ClearChat Parameters
* **channel** -> :str:\
  The channel that CLEARCHAT got sent to.
* **user** -> Optional[:str: | :None:]\
  The user that got banned.\
  Can be :None: if is was a chat being cleared.
* **params** -> Optional[:dict\<str, str\>: | :None:]\
  
  
### ClearChat Variables
* **ban_duration** -> Optional[:int: | :None:]\
  The length of the ban.
* **ban_reason** -> Optional[:str: | :None:]\
  The reason for the ban.
* **room_id** -> Optional[:int: | :None:]\
  The chat room that got cleared.
* **target_msg_id** -> Optional[:str: | :None:]\
  The message that got deleted when someone got banned.\
  Unsure if this is the real meaning.
* **tmi_sent_ts** -> Optional[:int: | :None:]\
  Unix time (Epoch time) that the chat got cleared.

### ClearChat Methods

***

<a href="#to_ban">¶</a><a name="to_ban"></a>
<code>**to_ban**()</code>

  This method is for converting the current object into a [Ban](#ban) object.

***

# Ban

<code>twitchircpy.**Ban**(channel, user = None, params = None)</code>

This class is the exact same as [ClearChat](#clearchat) except with a different name.\
Created for CLEARCHAT commands which are specifically for bans.\
Should not be manually created in most cases.

***

# Notice

<code>twitchircpy.**Notice**(msg_id, channel, room, message)</code>

Class used for storing information sent from the NOTICE command from the IRC.\
Used for general notices from Twitch.\
Example: A channel's chat goes into slow mode.\
Should not be manually created in most cases.

### Notice Parameters
* **msg_id** -> :str:\
  The message ID string for the notice.\
  All msg_id's can be found [here](https://dev.twitch.tv/docs/irc/msg-id/).
* **channel** -> :str:\
  The channel that NOTICE got sent to.
* **room** -> :str: | :None:\
  The chat room that NOTICE got sent to.\
  Can be :None: if the notice is just for a channel.\
  Find out more information about chat rooms [here](https://dev.twitch.tv/docs/irc/chat-rooms/#overview) (first 
  paragraph).
* **message** -> str:\
  The message sent by Twitch.\
  AKA the full description of the notice.

***

# HostTarget

<code>twitchircpy.**HostTarget**(target, channel, viewers = None)</code>

Class used for storing information sent from the HOSTTARGET command from the IRC.\
Used for when a channel starts or stops host mode.\
Should not be manually created in most cases.

### HostTarget Parameters
* **target** -> :str:\
  The target channel that got hosted/unhosted.
* **channel** -> :str:\
  The channel that started/stopped hosting.
* **viewers** -> Optional[:int: | :None:]\
  The amount of viewers watching the host.\
  Can be :None: if not sent.

***

# TimedMessage

<code>twitchircpy.**TimedMessage**(name, required_chats, channel, time, function)</code>

Class used for storing information about timed messages.\
Used for easily storing many timed messages.\
Should not be manually created in most cases. Instead use [add_timed_message](#add_timed_message).

### TimedMessage Raises
* **TypeError** for incorrect types for `required_chats` and `time` on the constructor (`__init__`).

### TimedMessage Parameters
* **name** -> :str:\
  The name of the timed message.\
  Used for partial identification along with `channel`.
* **required_chats** -> :int:\
  This is the amount of chat messages required to activate.\
  AKA this amount, or more, messages have to pass before the timed message will activate.
* **channel** -> :str:\
  The channel that the timed message houses.\
  Used for partial identification along with `name`.
* **time** -> :int:\
  The time to wait between attempting to activate.\
  This time will reset if `required_chats` not met.
* **function** -> :function:\
  The function that the timed message fires upon activation.

***