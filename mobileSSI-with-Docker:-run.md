## Installing Docker
### For Raspberry Pi (armhf):
Install Docker:

`curl -sSL https://get.docker.com | sh`

Add "cgroup_enable=memory cgroup_memory=1" in /boot/cmdline.txt and reboot.

### For other Systems
Please refer to the Docker documentation for installing Docker.

## Running mobileSSI with Docker

### Prebuilt container from Docker hub

#### For Raspberry Pi 1 / Zero (armv6):

`sudo docker run -it -p 80:8000 andysei/mobilessi-linux:pi1`

#### For Raspberry Pi 2 / 3 (armv7):

`sudo docker run -it -p 80:8000 andysei/mobilessi-linux:pi`

#### For x86_64 Linux:

`sudo docker run -it -p 80:8000 andysei/mobilessi-linux:x86_64`


### Own built container image
You first have to build the image like it is described [here](mobileSSI-with-Docker%3A-build).
If you built your own image with the Dockerfile you can start it with

`sudo docker run -it -p 80:8000 hcmlab/mobilessi:latest`

Replace _hcmlab/mobilessi:latest_ with the tag you used during the build process of the image.

### Running a pipeline
In this case port 80 of your host system is redirected to port 8000 of your Docker container so that you can access it from your LAN. Port 8000 is for example used by default for the websocket plugin.

You can run a test pipeline with the websocket plugin after entering following commands after the startup of the container:

`export LD_LIBRARY_PATH="/root/code/SSI/mobileSSI/bin_cmake/Linux/"`

`cd /root/code/SSI/mobileSSI/bin_cmake/Linux/`

`./xmlpipe ../../plugins/websocket/pipes/websocket_empty_linux.pipeline`
