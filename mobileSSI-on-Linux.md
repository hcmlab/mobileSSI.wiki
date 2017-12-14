## Building mobileSSI
In this instruction you can find all steps to build mobileSSI for Linux. **Xubuntu 16.04.1 x64** (LTS) with GCC 5.4, **Xubuntu 16.10 x64** with GCC 6.2.0 and **Manjaro 16.06.1 XFCE x64** with GCC 6.2.1 were tested. Other Linux distributions usually have other names for the required packages.

### 1. Installing required packages
This section is depending on the Linux distribution and version!
#### CORE
##### Xubuntu x64
``` batch
sudo apt-get install build-essential git cmake
```

##### Manjaro 16.06.1 x64
``` batch
sudo pacman -S cmake
```

#### PLUGINS
##### Xubuntu x64
``` batch
sudo apt-get install libcairo-dev libsdl2-dev portaudio19-dev libavcodec-dev libavformat-dev libavdevice-dev libswscale-dev openjdk-8-jdk python3.6-dev
```
For python3.6-dev on Ubuntu 16.04  you will probably need to include a PPA!

##### Manjaro 16.06.1 x64
``` batch
sudo pacman -S portaudio jdk8-openjdk
```

### 2. Getting source from Github
Creating a directory "code/SSI" in your home directory. Git will clone the files of the repository to "code/SSI/mobileSSI".
``` batch
cd ~
mkdir code
cd code
mkdir SSI
cd SSI

git clone https://github.com/hcmlab/mobileSSI.git
```

### 3. Building
Creating a directory "ssi-build" in "code/SSI/" where cmake will put its files and the binaries will be located. The 8 in the last command should be adapted to your CPU count.

You can change which plugins are built by adapting the command "cmake ../mobileSSI/". You can use "-DOPENSSI_BUILD_**PLUGINNAME**=ON" to enable building the plugin **PLUGINNAME** or "-DOPENSSI_BUILD_**PLUGINNAME**=OFF" to disable it. If you want to build the optional MQTT plugin use "cmake ../mobileSSI/ -DOPENSSI_BUILD_MQTT=ON".
``` batch
mkdir ssi-build
cd ssi-build

cmake ../mobileSSI/ -DOPENSSI_BUILD_WEBSOCKET=ON

mkdir ../mobileSSI/bin_cmake/
mkdir ../mobileSSI/bin_cmake/Linux

make -j 8 install
```

### 4. Set system variable
Set the variable **LD_LIBRARY_PATH** to the directory containing the shared libraries. Replace **USERNAME** with your own one.
``` batch
export LD_LIBRARY_PATH="/home/USERNAME/code/SSI/mobileSSI/bin_cmake/Linux/"
```

### 5. Running XML pipeline
An XML pipeline can be started with xmlpipe.
``` batch
cd ../mobileSSI/bin_cmake/Linux
./xmlpipe ../../plugins/websocket/pipes/websocket_empty.pipeline
```
Open [http://localhost:8000](http://localhost:8000) in your browser.

### 6. Running XML pipeline with debugger
``` batch
cd ../trunk/bin_cmake/Linux
gdb xmlpipe ../../plugins/websocket/pipes/websocket_empty.pipeline
(gdb) run
<CTRL+C>
(gdb) quit
```