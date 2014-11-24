# Compilation Methods

There are three ways to compile the VPlayer library, This is the order of increasing difficulty. 

1. **[Easiest]: [Download the VPlayer lib binaries](#building-with-binaries-easy-method) (and build only Java code)**

   This way allows you to build the project without editing any Java or NDK code for this project.

2. **[NDK Knowledge] [Download FFmpeg binaries](#building-vplayer-with-ffmpeg-binaries) (and compile VPlayer NDK and Java code)**

   This way allows you to edit the VPlayer NDK code without touching FFmpeg.

3. **[NDK Knowledge | Harder] [Compile FFmpeg from scratch](#building-from-scratch), then build VPlayer NDK, finally Java**

   This way allows you to change FFmpeg codecs and binary size as well as the VPlayer NDK code.

# Building VPlayer

## Building with Binaries (Easy Method)

This requires no NDK knowledge, you will be using the prebuilt libraries that I will be providing. You can customize the architecture in _*/<root>/VPlayer_library/jni/Application.mk*_. Do not add native support because it will delete the binary files upon clean.

1. Download the binaries [here (v0.3.0)](https://github.com/matthewn4444/VPlayer_lib/releases/download/v0.3.0/ffmpeg_binaries.zip).

2. Unzip and extract from root folder (should add files to /libs)

3. Import this project into Eclipse (if not done so)

4. Attach this project to your Android application project and it should work.

## Building VPlayer with FFmpeg binaries

This requires some knowledge of NDK but you should be fine if you follow the instructions.

1. Download the binaries [here (v0.3.0)](https://github.com/matthewn4444/VPlayer_lib/releases/download/v0.3.0/vplayer_lib_binaries.zip).

2. Download the dependencies [here](https://github.com/matthewn4444/VPlayer_lib/releases/download/v0.3.0/vplayer_dependency_src.zip), which include tropicssl, ffmpeg (headers only) and libyuv.

2. Unzip and extract both from root folder (this should add folders to VPlayer_library/jni/)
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

3. Run the script **/<root>/VPlayer_lib/VPlayer_library/jni/setup.sh**. Unfortunately, it will have to download all the submodules. It will download all submodules, then copy all headers from FFmpeg to the jni folder as well as download libyuv.

4. Import this project into Eclipse.

5. Add Native Support to this project (Right click project > Android Tools > Add Native Support). If there is no option, then it already has native support. Delete the generated file _*VPlayer_lib.cpp*_ (if exists).

6. [Optional] Edit the Application.mk and Android.mk to reduce architecture and/or remove Neon

7. Add VPlayer_lib project to your Android project.

8. Build VPlayer_lib project and it should compile all the architectures you specified in Android.mk.

9. If it does not compile because of a subtitle issue, open player.c and comment out the subtitle definition and try to rebuild again.

    ```// #define SUBTITLES```

## Building from scratch (Hardest method)

Building from scratch allows you to customize FFmpeg for the price of time. You can reduce the file size of the shared library of libFFmpeg.so or add more codecs for the videos.

1. Build and configure [FFmpeg](https://github.com/matthewn4444/VPlayer_lib/wiki/Compiling-FFmpeg). Once finished the shared libraries would be in jni/ffmpeg-build

2. Follow the instructions from [Building VPlayer with FFmpeg binaries](#building-vplayer-with-ffmpeg-binaries) starting from step 3.

