This document describes expanded details about commands found in the Stumble Standard Extensions Library.

It is sorted by each extension.

## audio

No commands.

## audioplayer

##### `play`

Usage:

* `play`
* `play KEY_NAME`

The `play` command looks up the given key against the database, and attempts to play the associated audio clip from disk. 

If there is audio playing, and room in the queue, the clip will be place into the queue.


##### `next`

Usage:

* `next`

The `next` command stops any audio playing, and attempts to play the next clip on the queue.

##### `stop`

Usage:

* `stop`

The `stop` command stops any audio playback, and does not involve the queue in any way.

##### `find`

Usage:

* `find`
* `find QUERY`

##### `gain`

Usage:

* `gain`

##### `clear`

Usage:

* `clear`

## audiostream

##### `stream`

Usage:

* `stream AUDIO_URL`

##### `save`

Usage:

* `save KEY_NAME AUDIO_URL`

## database

No commands.

## info

##### `info`

Usage:

* `info`
* `info COMMAND_NAME`

The `info` command treats any text passed to it as the name of another command, and attempts to retrieve information about that command. Information about the command will be sent directly to the invoking user.

Passing nothing, the bot will provide a link to this page.

The user will be informed in the event that the given text does not match any loaded command, or in the event that the command offers no information.

## io

##### `echo`

Usage:

* `echo TEXT`

The `echo` command simply replies to the invoking user with `TEXT`.

##### `feedback`

Usage:

* `feedback`

The `feedback` command causes all audio output to be fed back into the audio input.

This command is ignored if the bot is busy with other audio related tasks.
## log

## movement

##### `leave`

Usage:

* `leave`

The `leave` command causes the bot to exit the current channel, and move up one level in the channel tree.

The bot can not `leave` the root channel. Use `join` or `afk` in that instance.

##### `join`

Usage:

* `join`
* `join NUMERIC_ID`
* `join CHANNEL_NAME`

The `join` command causes the bot to move to the specified channel. Channels can be specified by their numeric IDs, or their names, with the latter taking precedence.

Passed nothing, the bot will join the channel of the user who invoked the command.

##### `afk`

Usage:

* `afk`

The `afk` command sends the bot to the AFK channel specified in the config.

The invoking user will be informed if there is no specified channel, or the specified channel can not be found.

## parser

No commands.

## system

See `usersystem`.

## time

##### `time`

Usage:

* `time`

The `time` command informs the invoking user's _channel_ of the current UTC time.

##### `uptime`

Usage:

* `uptime`

The `uptime` command informs the invoking user's _channel_ of how long the `time` extension has been loaded.

## usersytem

Commands here are prefixed, meaning they are _super serious_.

##### `system::load`

Usage:

* `system::load EXTENSION`

The `system::load` command attempts to load the specified extension from the Standard Extension Library.

It will inform the invoking user about the result of the load.

##### `system::unload`

Usage:

* `system::unload EXTENSION`

The `system::load` command attempts to unload the specified extension from the Standard Extension Library.

It will inform the invoking user about the result of the unload.

Yes, a user _can_ unload the `system` extension.

## util

##### `channel-id`

Usage:

* `channel-id`

The `channel-id` command returns the numeric ID of the invoking user's current channel.