Welcome to the VPlayer_lib wiki!

Here you will find ways to integrate FFmpeg into your Android application [without much work](https://github.com/matthewn4444/VPlayer_lib/wiki/Compiling-VPlayer#building-with-binaries-easy-method). Please read instructions carefully.

# Features and Changes
- Able to compile with gcc 4.6+ toolchain (yes that means you can use NDK r10+)
- Updated with FFmpeg v2.5
- Super easy way to compile FFmpeg from scratch without hassles
- Allows video application pausing and resuming when user suspends app (going home or another app)
- Fixes crashing issue when using the same video player for multiple videos (with or without subs)
- Fixes video startup crashes after returning from a video
- Added hardware acceleration to YUV420 videos
- Added a single build file to compile all dependencies without any need of commandline
- Changed the Java library to easily integrate a video into a project
- Added looping functionality

# Documentation
- [Integration into an Activity](https://github.com/matthewn4444/VPlayer_lib/wiki/Integration-Tutorial)
- [VPlayer API](https://github.com/matthewn4444/VPlayer_lib/wiki/VPlayer-API)

# Compile Source
- [Compile FFmpeg](https://github.com/matthewn4444/VPlayer_lib/wiki/Compiling-FFmpeg)
- [Compile VPlayer_lib](https://github.com/matthewn4444/VPlayer_lib/wiki/Compiling-VPlayer)
