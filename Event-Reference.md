# Table of Contents

* **[Explanation](#explanation)**
* **[How To](#how-to)**
* **[Events](#events)**
  - [on_message](#on_message)
  - [on_usernotice](#on_usernotice)
  - [on_userstate](#on_userstate)
  - [on_connect](#on_connect)
  - [on_roomstate](#on_roomstate)
  - [dynamic_prefix](#dynamic_prefix)
  - [chatroom_join](#chatroom_join)
  - [channel_join](#channel_join)
  - [on_part](#on_part)
  - [on_mode](#on_mode)
  - [on_error](#on_error)
  - [on_cheer](#on_cheer)
  - [on_clearchat](#on_clearchat)
  - [on_ban](#on_ban)
  - [on_clearmsg](#on_clearmsg)
  - [on_globaluserstate](#on_globaluserstate)
  - [on_notice](#on_notice)
  - [on_hosttarget](#on_hosttarget)
  - [on_host](#on_host)
  - [on_sub](#on_sub)
  - [on_resub](#on_resub)
  - [on_subgift](#on_subgift)
  - [on_anonsubgift](#on_anonsubgift)
  - [on_raid](#on_raid)
  - [on_ritual](#on_ritual)
  - [on_charity](#on_charity)
  - [on_submysterygift](#on_submysterygift)
  - [command_fired](#command_fired)
* **[CustomCommandBot Events](#customcommandbot-events)**
  - [chatcommand_created](#chatcommand_created)
  - [chatcommand_edited](#chatcommand_edited)
  - [chatcommand_removed](#chatcommand_removed)
  - [chatcommand_fired](#chatcommand_fired)

***

# Explanation

Events are the main way to get information from the IRC. These events will gather information from the IRC and pass it along to all the callbacks you have initialized. The information gathered ranges from someone subscribing to a channel to a channel entering slow mode. Each instance of [Bot](API-Reference#bot) will include all of the normal [events](#events) while each instance of [CustomCommandBot.Bot](Extensions#bot) will include all of the normal [events](#events) along with all of the [CustomCommandBot events](#customcommandbot-events).

***

# How To

To start using events, create an instance of [Bot](API-Reference#bot) or [CustomCommandBot.Bot](Extensions#bot).

```py
import twitchircpy

my_bot = twitchircpy.Bot("oauth", "nick", "!", "jups", True)
```

Once you have created an instance of one of the classes, you are going to want to create a function with the same name as the event you want to connect to. To connect it to the event, either add the [event](API-Reference#event) method as a decorator or as a function with the created function as the parameter. Below, both ways will be shown, so be sure to only use one way in your own program.

```py
@mybot.event
def on_connect():
    print("Connected")

# Use the one above or below.

def on_connect():
    print("Connected")

my_bot.event(on_connect)
```

Now once your instance connects, it will call the function and print `Connected` into the console. If you were to use an event that fires multiple times, like [on_message](#on_message), it would just call the function every time with the parameter being the new message.

***

# Events

These are all the standard events that come with both Bot classes.

***

### on_message

`on_message` is the event sent when a user sends a message to a channel.

There is only one parameter for this event, which is a [Message](API-Reference#message) object.

```py
def on_message(message):
```

***

### on_usernotice

`on_usernotice` is the general event for subs, resubs, gifted subs, anonymous gifted subs, mystery gifted subs, raids, rituals and charity events.

There is only one parameter for this event, which is a [UserNotice](API-Reference#usernotice) object.

```py
def on_usernotice(usernotice):
```

***

### on_userstate

`on_userstate` is the event for when a user joins a channel or sends a message to a channel (usually just joining a channel, use [on_message](#on_message) for sent messages).

There is only one parameter for this event, which is a [UserState](API-Reference#userstate) object.

```py
def on_userstate(userstate):
```