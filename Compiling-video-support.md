Since version 1.1.10, video has been added for games that uses them (such as [secret game](http://tlwiki.org/index.php?title=Secret_Game_-_Killer_Queen-)).

This uses FFmpeg for Android as a base. The library is [here](https://github.com/matthewn4444/VPlayer_lib) which was forked from [AndroidFFmpeg](https://github.com/appunite/AndroidFFmpeg). You can read the enhancements and how to build there.

For ONScripter Plus, I have trimmed the FFmpeg to run only MPEG and AVI files (MPEG1,2,3,4 video and MP2 and MP3 audio). Usually FFmpeg for Android is over 30mb large (packed 3.5mb in the APK), limiting the codecs, this project now compiles binaries to about 1.3mb.

The following will show you how to build the video specifically for ONScripter Plus.

## Adding VPlayer_lib and compiling with it

1. Once you clone/pull ONScripter Plus, you need to initialize the submodules. Type the following in command line _*(do not use recursive or it will download other unwanted libraries as well!)*_

   ```sh
   cd onscripter-plus-android
   git submodule init
   git submodule sync
   git submodule update
   ```
2. You can either build from scratch or download prebuilt libraries I posted to build the video player. To build from prebuilt binaries, you have 2 options: 
   1. [Build VPlayer_lib with prebuilt FFmpeg binaries](#build-vplayer_lib-with-ffmpeg-prebuilt) (**harder**)
   2. [Build ONScripter with prebuilt binaries without building VPlayer_lib](#build-project-without-building-vplayer_lib) (**easier**)

3. Import project to Eclipse and make sure that **ONScripter Plus** project has **VPlayer_lib** as a project

4. Give VPlayer_lib native support (right-click _*VPlayer_lib*_ > Android Tools > Add Native Support) if it does not already have it

4. Build the entire project (or just build **VPlayer_lib**) and you should be good to go.

### Build VPlayer_lib with FFmpeg prebuilt

This way, you have to [compile VPlayer](https://github.com/matthewn4444/VPlayer_lib/wiki/Compiling-VPlayer). You would do this if you need to edit the VPlayer source code. If you just want to compile ONScripter with video support, do the other [one](#build-project-without-building-vplayer_lib).

1. Download the binaries from the release page. (v1.1.10 [here](https://github.com/matthewn4444/onscripter-plus-android/releases/download/v1.1.10/vplayer_lib_ffmpeg_prebuilt_shared_ONScripter.zip))

2. Download VPlayer library dependencies [here](https://github.com/matthewn4444/VPlayer_lib/releases/download/v0.3.0/vplayer_dependency_src.zip). These files are pre-fetched so you do not need to find them or download the source code for FFmpeg.

2. Unzip both of them and go to the root of the ONScripter Plus project and replace files (has the same folder structure).

3. Go to _*VPlayer_library/jni/Application.mk*_ and choose which architecture you would like to compile to.

4. Go to _*VPlayer_library/jni/Android.mk*_ and choose if you want to support **NEON**, make sure that **``MODULE_ENCRYPT:=yes``** is commented out

5. At this point, you should follow the other instructions (importing into Eclipse and building this project).

### Build Project without building VPlayer_lib

This is the easiest method because you do not need to compile VPlayer_lib at all since I provide the prebuilt binaries.

1. Download the prebuilt binaries (v1.1.10 [here](https://github.com/matthewn4444/onscripter-plus-android/releases/download/v1.1.10/vplayer_lib_prebuilt_shared_ONScripter.zip))

2. Unzip and copy them to the root of ONScripter Plus project (the file structure is the same)

3. Now you follow the rest of the instructions (import to Eclipse and compile ONScripter Plus project)
