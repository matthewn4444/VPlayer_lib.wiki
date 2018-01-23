# Include in Project as Module

1. First clone this project in the root of your project `https://github.com/matthewn4444/VPlayer_lib.git`

2. Edit your project's **settings.gradle** and add these two lines at the bottom
   ```
   include ':VPlayer_library'
   project(':VPlayer_library').projectDir = new File(settingsDir, 'VPlayer_lib/VPlayer_library')
   ```
   *Note that the settingsDir should point relative path to VPlayer_library folder*

3. Edit your application's *build.gradle* file to add the dependency by adding this:

   ```
   dependencies {
       ...
       compile project(':VPlayer_library')
       ...
   }
   ```
4. After synchronizing your project, follow the below instructions to resolve the errors related to this project in Android Studio

# Compilation Methods

There are two ways to compile the VPlayer library, This is the order of increasing difficulty. 

1. **[NDK Knowledge] [Download FFmpeg binaries](#building-vplayer-with-ffmpeg-binaries) (and compile VPlayer NDK and Java code)**

   This way allows you to edit the VPlayer NDK code without touching FFmpeg.

2. **[NDK Knowledge | Harder] [Compile FFmpeg from scratch](#building-from-scratch-hard-method) (then build VPlayer NDK, finally Java)**

   This way allows you to change FFmpeg codecs and binary size as well as the VPlayer NDK code.

# Building VPlayer

## Building VPlayer with FFmpeg binaries

**Note that current state of the build below binaries will not work.**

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

5. Import this project into Android Studio.

6. Once imported, it will ask you to locate NDK folder, you must do that

7. Wait for it to build or start the build yourself from the menu and it will build VPlayerExample.apk

## Building from scratch (Hard method)

Building from scratch allows you to customize FFmpeg for the price of time. You can reduce the file size of the shared library of libFFmpeg.so or add more codecs for the videos.

1. [Build and configure FFmpeg](https://github.com/matthewn4444/VPlayer_lib/wiki/Compiling-FFmpeg). Once finished the shared libraries would be in jni/ffmpeg-build

2. Follow the instructions from [Building VPlayer with FFmpeg binaries](#building-vplayer-with-ffmpeg-binaries) starting from step 2.
