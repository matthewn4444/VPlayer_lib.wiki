# Compilation Methods

There are two ways to compile the VPlayer library, This is the order of increasing difficulty. 

1. **[NDK Knowledge] [Download FFmpeg binaries](#building-vplayer-with-ffmpeg-binaries) (and compile VPlayer NDK and Java code)**

   This way allows you to edit the VPlayer NDK code without touching FFmpeg.

2. **[NDK Knowledge | Harder] [Compile FFmpeg from scratch](#building-from-scratch-hard-method) (then build VPlayer NDK, finally Java)**

   This way allows you to change FFmpeg codecs and binary size as well as the VPlayer NDK code.

# Building VPlayer

## Building VPlayer with FFmpeg binaries

1. Download the binaries [here (v0.3.2)](https://github.com/matthewn4444/VPlayer_lib/releases/download/v0.3.2/ffmpeg_binaries.zip) **or** without subtitles [here](https://github.com/matthewn4444/VPlayer_lib/releases/download/v0.3.2/ffmpeg_binaries_without_subs.zip)
3. Get the dependencies: tropicssl, ffmpeg (headers only) and libyuv (DO ONE of the following):
   1. **Unzip and extract** the [dependencies](https://github.com/matthewn4444/VPlayer_lib/releases/download/v0.3.2/vplayer_dependency_src.zip) from root folder (this should add folders to VPlayer_library/jni/)
   2. **OR** Run the script **/{root}/VPlayer_lib/VPlayer_library/jni/setup.sh**.

   Your folder structure should look like this under /jni

   ```
   jni/
    |- android-ndk-profiler-3.1/
    |- application/
    |- ffmpeg/
    |- ffmpeg-build/
    |- libyuv/
    |- tropicssl/
    |- Android.mk
    |- Android-tropicssl.mk
    |- Application.mk
    |- setup.sh
   ```

3. [Optional] Edit the **Application.mk** to change architectures

4. [Optional] Edit the **Android.mk**:
   - _FEATURE_NEON_: if you comment this, you need to remove _NativeTester_ code in _VPlayerController.java@LINE292_
   - _SUBTITLES_: remove if you do not want subtitle support; **if you download the binaries without subtitles you must comment this out**
   - _MODULE_ENCRYPT_: remove if you do not want encryption for networking
   - _LIBRARY_PROFILER_: remove if you do not want the profiler

5. Import this project into Eclipse.

6. Compile the native application with NDK (DO ONE of the following):
   1. Go to **/{root}/VPlayer_library/jni** and run ```ndk-build```
   2. **OR** Add Native Support to _VPlayer_library_ in Eclipse and build it

7. [Optional] You can also build the _VPlayerExample_ project to run videos on your phone

## Building from scratch (Hard method)

Building from scratch allows you to customize FFmpeg for the price of time. You can reduce the file size of the shared library of libFFmpeg.so or add more codecs for the videos.

1. [Build and configure FFmpeg](https://github.com/matthewn4444/VPlayer_lib/wiki/Compiling-FFmpeg). Once finished the shared libraries would be in jni/ffmpeg-build

2. Follow the instructions from [Building VPlayer with FFmpeg binaries](#building-vplayer-with-ffmpeg-binaries) starting from step 2.

