## Building mobileSSI with Docker
We provide Dockerfiles that allow automatic building of mobilessi on your target platform. For Raspberry pi the _make_ command is limited to one cpu core due to ram limitations to prevent any swapping making the system inresponsive.

### on Linux

#### Installing Docker
Please refer to the Docker documentation.

#### Build image
get the source code of mobileSSI where the Dockerfiles are located in the root directory

`sudo docker build -f Dockerfile -t hcmlab/mobilessi:latest .`

### on Raspberry with Raspbian

#### Installing Docker
`curl -sSL https://get.docker.com | sh`

Add "cgroup_enable=memory cgroup_memory=1" in /boot/cmdline.txt and reboot.

#### Build image
get the source code of mobileSSI where the Dockerfiles are located in the root directory


* For Raspberry Pi 1 / Zero:

`sudo docker build -f Dockerfile.pi1 -t hcmlab/mobilessi:latest .`

* For Raspberry Pi 2 / 3:

`sudo docker build -f Dockerfile.pi -t hcmlab/mobilessi:latest .`
