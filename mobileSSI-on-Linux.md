# mobileSSI on Linux

* Tested with clean installation of Xubuntu 16.04.1 x64 (GCC 5.4)
* September 23 2016 by Andreas Seiderer

## Building mobileSSI
In this instruction you can find all steps to build mobileSSI for Linux (embedded) systems. An introduction for Android can be found in an additional readme file.

### 1. Installing required packages
#### CORE
``` batch
sudo apt-get install build-essential git cmake
```

#### PLUGINS
``` batch
sudo apt-get install libcairo-dev libsdl2-dev portaudio19-dev libavcodec-dev libavformat-dev libavdevice-dev libswscale-dev openjdk-8-jdk python3-dev
```

### 2. Getting source from Github
Creating a directory "code\SSI" in your home directory. Git will clone the files of the repository to "code\SSI\mobileSSI".
``` batch
cd ~
mkdir code
cd code
mkdir SSI
cd SSI

git clone https://github.com/hcmlab/mobileSSI.git
```

### 3. Building
Creating a directory "ssi-build" in "code\SSI\" where cmake will put its files and the binaries will be located. The 8 in the last command should be adapted to your CPU count.
``` batch
mkdir ssi-build
cd ssi-build
cmake ../mobileSSI/

mkdir ../mobileSSI/bin_cmake/
mkdir ../mobileSSI/bin_cmake/Linux
make -j 8 install
```

### 4. Running XML pipeline
An XML pipeline can be started with xmlpipe.
``` batch
cd ../mobileSSI/bin_cmake/Linux
./xmlpipe ../../plugins/websocket/pipes/websocket_empty.pipeline
```

### 5. Running XML pipeline with debugger
``` batch
cd ../trunk/bin_cmake/Linux
gdb xmlpipe ../../plugins/websocket/pipes/websocket_empty.pipeline
(gdb) run
<CTRL+C>
(gdb) quit
```