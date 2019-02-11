# Table of Contents

* **[Bot](#Bot)**

# Bot

<code>twitchircpy.extensions.customcommandbot.**Bot**(oauth, nick, prefix, channel, reconnect)</code>

Class used as an additional layer of commands through Twitch chat.\
Used for dynamic chat commands defined through Twitch chat.\
Does not save chat commands on termination, so only recommended to those with a database or knowledge of Python's file I/O.\
Since this inherits [twitchircpy.Bot](../../API-Reference#Bot) and is simply a subclass, it requires the same parameters.

### Bot Raises
* **TypeError** for incorrect types on the constructor for [twitchircpy.Bot](../../API-Reference#Bot) (`super().__init__`). 