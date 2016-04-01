# Building, installing, and all that jazz.

Here you will find light instructions on topics regarding getting Stumble all set up. This section is for administrators and the like. If you are looking for help _using_ a Stumble bot that is in your Mumble server, head over to the [User Guide][User-Guide].

This document is a technical affair, and assumes you have some experience setting tools from scratch. Stumble offers no easy, one-click installer, so prepare yourself accordingly.

## Dependencies

Stumble has a chief dependency of [Node][Node], and a sub dependency of [`node-gyp`][node-gyp], which is required to build native bindings for [`mumble`][node-mumble].

The Standard Extension Library has dependencies on [SQLite3][SQLite], and [FFmpeg][FFmpeg], which also require native bindings ([`node-gyp`][node-gyp]).

Keep in mind, the dependency sections will be very brief. If you have any serious issues getting these dependencies up and running then you should seek help via the proper channels.

### Dependency gathering

#### Node

Installing Node is trivial on most systems.

Head over to the [downloads][node-dl] page and pick out the one that matches your machine.

#### Preparing `node-gyp`

To use Stumble, and the major features of the Standard Extension Library, you'll need to satisfy the dependencies required by [`node-gyp`][node-gyp], for building native bindings.

This is where things might start to get frustrating for Windows users. Unix-like systems _should_ be good to go, however, as the dependencies are very standard.

You'll need a C/C++ compiler of some sort, Python (2.x, preferrably 2.7), and `make`. Now is the time to head over to the [installation][node-gyp-install] instructions for [`node-gyp`][node-gyp] and start reading.

#### SQLite3

[SQLite3][SQLite] is required for Standard Extension Library database interactions. You can find the appropriate package for the platform of your choice on the [downloads][sqlite-dl] page.

#### FFmpeg

[FFmpeg][FFmpeg] is required by the Standard Extension Library for audio playback. You can find the appropriate package for the platform of your choice on the [downloads][ffmpeg-dl] page.

[Node]: https://nodejs.org/
[node-dl]: https://nodejs.org/en/download/

[SQLite]: https://www.sqlite.org/
[sqlite-dl]: https://www.sqlite.org/download.html

[FFmpeg]: https://www.ffmpeg.org/
[ffmpeg-dl]: https://www.ffmpeg.org/download.html

[node-gyp]: https://github.com/nodejs/node-gyp
[node-gyp-install]: https://github.com/nodejs/node-gyp#installation

[node-mumble]: https://github.com/Rantanen/node-mumble

[User-Guide]: https://github.com/Okahyphen/stumble/wiki
