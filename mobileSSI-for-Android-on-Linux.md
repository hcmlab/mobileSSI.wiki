## Building mobileSSI for Android
In this instruction you can find all steps to build mobileSSI for Android on Linux. In this case **Xubuntu 16.04.1 x64** and **Manjaro 16.06.1 XFCE x64** were used.

### 1. Installing required packages
This section is depending on the Linux distribution and version!

##### Manjaro 16.06.1 x64
``` batch
sudo pacman -S apache-ant
```

### 2. Getting Android Studio with SDK and NDK
1. Please get the Linux-Version of Android Studio from the official Website: [Link](https://developer.android.com/studio/index.html).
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
Create directory for the toolchain file and copy *android.toolchain.cmake* into it.
``` batch
mkdir android-cross
```