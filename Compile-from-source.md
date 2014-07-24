This page details how to install Eclipse and setup the environment to compile ONScripter Plus for Android.

### Download the source
**Git**: `git clone https://github.com/matthewn4444/onscripter-plus-android.git`

**Direct**: [Source zip](https://github.com/matthewn4444/onscripter-plus-android/zipball/master)

### Install Java and Eclipse (Android) SDK
**Java Environment**: https://www.java.com/en/

**Eclipse with Android**: https://developer.android.com/sdk/index.html

**Android NDK**: http://developer.android.com/tools/sdk/ndk/index.html
#### Windows: 

1. Install [Cygwin](http://cygwin.com/install.html)
2. When installing, only install **"DLevel -> make"**
3. Setup Environment variables for cygwin in PATH to point to the bin folder *(C:{path to cywin}/bin;)*

### Configure Eclipse and Android SDK/NDK
1. Run "Android SDK Manager" and install
   * Tools/ (All)
   * Android 2.2 - Api 8 (All)
   * Extras/ [Support Repo, Support Library, Google USB Driver, Google Web Driver]
   * Android 4.0+ (anything newer)

2. To setup NDK, from Eclipse open: **"Window -> Preference -> Android -> NDK"** and browse the location of your NDK installation. *C:{folder to ndk}\android-ndk*

### Import project and configure it
1. Import the projects: *File -> Import... -> Android -> Existing Android Code Into Workspace -> [Then find the repos]*
   - Import the main project, ONScripter (library) and SherlockActionBar project

2. Add native (NDK) support (if it doesn't have it already) to the ONScripter library
   * Right-click the project
   * "Android Tools -> Add Native Support" (if there is no option for this, then it has support already)

3. Add the video submodule, configure and compile it
   - Read how to compile [VPlayer_lib with ONScripter Plus](https://github.com/matthewn4444/onscripter-plus-android/wiki/Compiling-video-support#build-project-without-building-vplayer_lib) for more details
   - Alternatively, you can remove video altogether by deleting lines of code out of the ONScripterGame fragment to not play video

#### Windows [OLD]
TODO Update this

Open the files: "onscripter-plus/jni/freetype/Android.mk" & "onscripter-plus/jni/freetype/Android.mk" 

Change the line 

`APP_SUBDIR := $(firstword $(patsubst $(LOCAL_PATH)/%, %, $(shell C:\Programming\cygwin64\bin\find $(LOCAL_PATH)/onscripter* -type d)))`
 
   And put the correct path (PATH/TO/FIND.EXE) to the cygwin find.exe 

`APP_SUBDIR := $(firstword $(patsubst $(LOCAL_PATH)/%, %, $(shell PATH/TO/FIND.EXE $(LOCAL_PATH)/onscripter* -type d)))`

#### Mac OSX/Linux [OLD, NEED TO UPDATE DOC]

Open the files: "onscripter-plus/jni/freetype/Android.mk" & "onscripter-plus/jni/freetype/Android.mk" 

Change the line 

`APP_SUBDIR := $(firstword $(patsubst $(LOCAL_PATH)/%, %, $(shell C:\Programming\cygwin64\bin\find $(LOCAL_PATH)/onscripter* -type d)))`
 
to

`APP_SUBDIR := $(firstword $(patsubst $(LOCAL_PATH)/%, %, $(shell find $(LOCAL_PATH)/onscripter* -type d)))`

### Build and run
From here you can build the application via Eclipse and run it on your device. If any issues you can email matthewn4444@gmail.com

### If it crashes when running a game
Sometimes after trying to build and run, the application is fine but when running a game it might crash. This is because the native support is not setup correctly. If this happens follow the next few steps:

1. Open .project file in notepad or any editor
2. In the xml section at the bottom, delete the lines inside the `<natures>....<natures>` that has `.cdt` inside.
3. Open Eclipse and right-click the project and then **Android Tools > Add Native Support**
4. Compile (it might take a while) and build it


***

### Updating the ONScripter version
Since this fork does change the ONScripter's engine, it might be hard to update the source code. The current build uses "onscripter-20131223"

1. Download new version of ONScripter (do not use ONScripter-EN) from http://onscripter.sourceforge.jp/onscripter.html

2. Delete the folder "onscripter-plus/jni/application/onscripter-20131223" and place the new version there instead

3. [OLD PATCH] Apply the [patch](https://raw.github.com/wiki/matthewn4444/onscripter-plus-android/patches/onscripter-20131223.diff) (hopefully it will work without too many conflicts). 

   `git apply --ignore-space-change --ignore-whitespace onscripter-20131223.patch`

   Then build a fix merging issues.

   If you would like an up-to-date patch, please email me for one.