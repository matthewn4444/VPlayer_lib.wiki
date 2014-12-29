This page describes how to compile FFmpeg using NDK for Android. This is a more advanced challenge and is not for beginners that are learning NDK.

This is **not a mandatory step** to integrate a basic video player into your application, to integrate **without compiling FFmpeg**, go [here](https://github.com/matthewn4444/VPlayer_lib/wiki/Compiling-VPlayer#building-vplayer-with-ffmpeg-binaries). However if you want to reduce the binary size or limit the codecs etc, this is will be useful.

## Prerequisites

### Tools

**Compiles only on Mac and Linux** (Windows would need work and there is no steps given here).

You need the following tools:

- autoconf
- autoconf-archive
- automake
- pkg-config
- git
- svn (subversion)
- libtool

**Command (Debian/Ubuntu):**

``sudo apt-get install autoconf autoconf-archive automake pkg-config git subversion libtool``

For mac: you have to install xcode and command tools from xcode preferences (tool brew from homebrew project)


**Download [Eclipse](https://developer.android.com/sdk/index.html)** and setup the environment for Android (or [Android Studio](https://developer.android.com/sdk/installing/studio.html), or use Ant if you want).

**Download any version of [NDK](https://developer.android.com/tools/sdk/ndk/index.html)** (can also build with the x64 variant and preferably new versions)

### Cloning the project

Clone the project:

``git clone git@github.com:matthewn4444/VPlayer_lib.git``

## Building Source and FFmpeg

_*Note: If you want to speed up the build process, limit the architectures and/or lessen the codecs.*_

1. Set the path to NDK: ``export NDK=~/<path to NDK>/NDK`` (you can store it in your ~/.bashrc file if you want)

2. Go into the folder **{root}/VPlayer_library/jni** and edit **Application.mk**:
   - Modify **APP_ABI** for which architectures to build for (armeabi, armeabi-v7a, x86, or mips)
   - Modify **APP_PLATFORM** for which platform to build with (if you use a higher number, it will choose the next lower version; e.g you choose _android-10_, it will choose _android-9_ if 10 doesn't exist)

2. Go into the folder **{root]/ffmpeg_build** and run **config_and_build.sh** once. 
   - This will build with the newest toolchain from your NDK folder. If you want to use a specific version, modify it in the _android_android.sh_ file
   - If the build fails, you might want to run this again.
   - If the build succeeds and then if you want to build again, you only need to run **build_android.sh** (you do not need to configure again)

3. The output of the files are in **{root}/VPlayer_library/jni/ffmpeg-build/{arch}/libffmpeg.so**

## Customizing FFmpeg

Edit the file **{root}/ffmpeg_build/build_android.sh** under _function build_ffmpeg_

### Customize Architectures

Go to **{root}/VPlayer_library/jni/Application.mk** and modify which architectures to change. _armeabi-v7a_ will build with neon. All will work too but it might fail later when building the apk because I did not add 64bit support yet. Each build will take a long time so try to reduce your architecture list.

### Customize Codecs

Starting from line 316 lists a bunch of configurations for FFmpeg. After **--disable-everything** you can disable enable certain codecs. [Here](http://ffmpeg.mplayerhq.hu/general.html) is some more information.

### x264

Since I cannot get this to work, you can try building it yourself. The prebuilt libraries do not include these.

## Extra Stuff

This stuff is not needed for building FFmpeg, just extra information.

### What _*config_and_build.sh*_ does

On AndroidFFmpeg's readme, he gives some instructions of how to customize before building. The problem is that some of his instructions are out of date and would not work without extra Googling. This script does all of that so it makes this process easier. This is what it does:

1. ``git submodule update --init --recursive``
   
   Recursively updates all the submodules and downloads the other libraries (such as libass and FFmpeg)

2. ``svn checkout http://libyuv.googlecode.com/svn/trunk/ ../VPlayer_library/jni/libyuv``

   libyuv is the only library submitted via SVN and it checkouts the project to the jni file of the library

3. ``sh ./autogen.sh`` & ``autoreconf -ivf``

   These two are used to configure the environments for freetype2, fribidi, libass, vo-aacenc and vo-amrwbenc

4. ``addAutomakeOpts``

   Adds ``1iAUTOMAKE_OPTIONS=subdir-objects`` to the Makefile.am files inside vo-aacenc and vo-amrwbenc because it needs them to configure successfully.

5. ``source build_android.sh``
   Starts the compilation of FFmpeg.