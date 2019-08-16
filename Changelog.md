# Changelog

## v1.0.1
- Created a working project since I messed up original PyPI upload.
- This is technically the first release.

## v1.0.2
- Added `delete` method for `class:Bot:`.
- Added event `command_fired`.
- Added property `description` of `class:Command:`.
- Added event `on_submysterygift` which is also used in event `on_usernotice` as new `msg_id`.
- Reworked `USERNOTICE` IRC command handling to not throw an exception when given unexpected `msg_id`.
- Reworked `dynamic_prefix` event to only send 1 parameter, `info`.
- Reworked cog importing to throw warning instead of `on_error` event whilst `class:Bot` not running.
- Reworked `chatcommand_edited` event to include both old and new command objects.
- Fixed an issue with `editcommand` command of `class:CustomCommandBot:` firing `chatcommand_removed`.
- Fixed an issue that allowed you to remove variables that you shouldn't be able to remove.

## v1.0.3
- Added aliases to commands.
  - Added `aliases` decorator.
  - Added `aliases` parameter to `class:Command:`.
- Added aliases to chat commands.
  - Added `aliases` parameter to `class:ChatCommand:`.
- Added the ability to silence commands. This does not remove the command, but stops it from executing.
  - Added `silence_command` method for `class:Bot`.
  - Added `unsilence_command` method for `class:Bot`.
  - Added `class:SilencedError:`.
- Added decorator `isvip`.
- Added decorator `ispremium`. Premium is Twitch Prime.
- Added a fix for `CTRL + C` causing errors (signal).
- Updated parameters sent from `USERNOTICE` command from the IRC.
- Updated chat command permissions.
- Reworded most documentation within the code (docstrings).
- Renamed `disable_timed_messages` to `stop_timed_messages` in `class:Bot:`.
- Renamed `class:CustomCommandBot` in extension `CustomCommandBot` to `class:Bot` which will be referred to as 
  `class:CustomCommandBot.Bot` in the future.
- Reworked some variables within classes to start with an underscore.
- Reworked some private methods in `class:Bot:`.
- Reworked the socket to have a timeout to reduce thread blocking.
- Reworked inner functions for joining channels to remove duplicate code.
- Fixed an issue where the decorator `issubscriber` would not work.
- Fixed imports for main `__init__`.
- Fixed imports for extension `CustomCommandBot` in main `__init__`.
- Fixed an issue with cool downs that could not allow them to get removed in a cycle.
- Fixed an issue where clearing chat would cause an error. This includes adding more parameters to `class:ClearChat`.
- Fixed an issue where built-in commands would not be put in cool down.
- Fixed many type issues for objects receiving Twitch IRC commands.
- Fixed an issue for built-in chat command variables where it would error with any extra user input.
- Fixed an issue where the `class:CustomCommandBot.Bot` would error when trying to add, remove or edit a command without 
  any arguments.
- Cleaned up nested if statements to help with future updates.
- Removed unnecessary comments.

## v1.0.4
- Fixed an issue with events that would not allow them to work inside other classes.

## v1.0.5
- Changed all line endings to LF.
- Changed format for all files to follow pep8.
- Fixed issue where putting caps for any channel or the bot nickname would not allow it to connect.