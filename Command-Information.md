This document describes various commands found in the Stumble Standard Extensions Library.

## audio

## audioplayer

## database

## info

<a href="#info" />
##### `info`

* extension: `info`
* usage `info COMMAND_NAME`

The `info` command treats any text passed to it as the name of another command, and attempts to retrieve information about that command. Information about the command will be sent directly to the invoking user.

Passing no text will return information about `info` itself.

The user will be informed in the event that the given text does not match any loaded command, or in the event that the command offers no information.