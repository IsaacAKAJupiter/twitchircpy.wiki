# Changelog

## v1.0.1
- Created a working project since I messed up original PyPI upload.
- This is technically the first release.

## v1.0.2
- Added `delete` method for `class:Bot:`
- Added event `command_fired`
- Added property `description` of `class:Command:`
- Added event `on_submysterygift` which is also used in event `on_usernotice` as new `msg_id`
- Reworked `USERNOTICE` IRC command handling to not throw an exception when given unexpected `msg_id`
- Reworked `dynamic_prefix` event to only send 1 parameter, `info`
- Reworked cog importing to throw warning instead of `on_error` event whilst `class:Bot` not running
- Reworked `chatcommand_edited` event to include both old and new command objects
- Fixed an issue with `editcommand` command of `class:CustomCommandBot:` firing `chatcommand_removed`
- Fixed an issue that allowed you to remove variables that you shouldn't be able to remove.