## Building mobileSSI for Android
In this instruction you can find all steps to build mobileSSI for Android on Linux. In this case **Xubuntu 16.04.1 x64** and **Manjaro 16.06.1 XFCE x64** were used.
Note that android-cmake is not tested for NDK r11 and newer.
Update is in progress.

### 1. Installing required packages
This section is depending on the Linux distribution and version!

##### Xubuntu 16.04.1 x64
``` batch
sudo apt-get install ant
```

##### Manjaro 16.06.1 x64
``` batch
sudo pacman -S apache-ant
```

### 2. Getting Android Studio with SDK and NDK
Android Studio is used to download the Android SDK, NDK and install an Android target. The files are usually installed to "~/Android/Sdk" if you don't change the path.

1. Please get the Linux version of Android Studio from the official website: [Link](https://developer.android.com/studio/index.html).
2. On the first start install the Android SDK for API-Version 21. In the SDK Manager install the NDK and CMake.

### 3. Getting source from Github
Creating a directory "code/SSI" in your home directory. Git will clone the files of the repository to "code/SSI/mobileSSI".
``` batch
cd ~
mkdir code
cd code
mkdir SSI
cd SSI

git clone https://github.com/hcmlab/mobileSSI.git
```

### 4. Toolchain
Create directory for the toolchain file and copy *android.toolchain.cmake* into it. Note that *3.6.3155560* could change.
``` batch
mkdir android-cross
cp ~/Android/Sdk/cmake/3.6.3155560/android.toolchain.cmake android-cross
```

### 5. Building
Creating a directory "build" in "code/SSI/" where cmake will put its files and the binaries will be located. The system path for the Android SDK and NDK are set. The 8 in the last command should be adapted to your CPU count.

You can change which plugins are built by adapting the command "cmake ../mobileSSI/". You can use "-DOPENSSI_BUILD_**PLUGINNAME**=ON" to enable building the plugin **PLUGINNAME** or "-DOPENSSI_BUILD_**PLUGINNAME**=OFF" to disable it.
``` batch
mkdir build
cd build

export ANDROID_HOME=~/Android/Sdk
export PATH=$ANDROID_HOME/tools:$PATH
export PATH=$ANDROID_HOME/platform-tools:$PATH

export ANDROID_NDK=~/Android/Sdk/ndk-bundle

export ANDROID_ABI=armeabi-v7a
export ANDROID_NATIVE_API_LEVEL=android-21

cmake ../mobileSSI/ -DCMAKE_TOOLCHAIN_FILE=../android-cross/android.toolchain.cmake -DANDROID_ABI=armeabi-v7a -DANDROID_PLATFORM=android-21

make -j 8 install
########################## ndk r13 work around ############################
# for ndk r13 libs are not copied automatically to the according folder.
# we have to do so manually
mkdir /libs/armeabi-v7a/
cp ../mobileSSI/bin_cmake/Android/* /libs/armeabi-v7a/
make -f plugins/androidSensors/tools/Makefile

#and rebuild to generate .apk

make -j8 install
```