Note: Due to the USB 3.0 translation layer between native hardware and virtual machine, the librealsense team does not support installation in a VM. If you do choose to try it, we recommend using VMware Workstation Player, and not Oracle VirtualBox for proper emulation of the USB3 controller. 

### **Prerequisites**

**Important**: Running RealSense Depth Cameras on Linux requires patching and inserting modified kernel drivers. Some OEM/Vendors choose to lock the kernel for modifications. Unlocking this capability may requires to modify BIOS settings

    uname -r

You may get the kernel version: 4.4.0-138-generic (for example)

**Make Ubuntu Up-to-date:**

Update Ubuntu distribution, including getting the latest stable kernel: 

    sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade 

It is recommended to upgrade the distribution with:

    sudo apt-get install --install-recommends linux-generic-lts-xenial xserver-xorg-core-lts-xenial xserver-xorg-lts-xenial xserver-xorg-video-all-lts-xenial xserver-xorg-input-all-lts-xenial libwayland-egl1-mesa-lts-xenial

Update OS Boot and reboot to enforce the correct kernel selection with

    sudo update-grub && sudo reboot

Install libusb-1.0 and pkg-config via apt-get

    sudo apt-get install libusb-1.0-0-dev pkg-config

glfw3 is not available in apt-get on Ubuntu 14.04. Download the files from "legcy" branches,(https://github.com/IntelRealSense/librealsense.git) unzip and go to the folder '~/Downloads/librealsense-legacy/'
 Use included installer script:

    ./scripts/install_glfw3.sh

**Download/Clone librealsense github repository:**
1. Navigate to librealsense root directory to run the following scripts.
Unplug any connected Intel RealSense camera.

**Prepare Linux Backend and the Dev. Environment:**

Navigate to librealsense root directory to run the following scripts.
 
Unplug any connected Intel RealSense camera.

Install the core packages required to build librealsense binaries and the affected kernel modules:

     sudo apt-get install git libssl-dev libusb-1.0-0-dev pkg-config libgtk-3-dev

Install Intel Realsense permission scripts located in librealsense source directory:

      sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/
      sudo udevadm control --reload-rules && udevadm trigger

Install Intel Realsense permission scripts located in librealsense source directory:

      sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/
      sudo udevadm control --reload-rules && udevadm trigger

Build and apply patched kernel modules for:

* Ubuntu 14/16/18 with LTS kernel script will download, patch and build realsense-affected kernel modules (drivers).
Then it will attempt to insert the patched module instead of the active one. If failed the original uvc modules will be restored.

      ./scripts/patch-realsense-ubuntu-lts.sh


**Building librealsense2 SDK**

On Ubuntu 14.04, update your build toolchain to gcc-5:

     sudo add-apt-repository ppa:ubuntu-toolchain-r/test
     sudo apt-get update
     sudo apt-get install gcc-5 g++-5
     sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 60 --slave /usr/bin/g++ g++ /usr/bin/g++-5
     sudo update-alternatives --set gcc "/usr/bin/gcc-5"

You can check the gcc version by typing: gcc -v If everything went fine you should see gcc 5.0.0.

**Install OpenCV3.1**

      git clone https://github.com/Itseez/opencv.git
      cd opencv
      git checkout 3.1.0

      cd ~
      git clone https://github.com/Itseez/opencv_contrib.git
      cd opencv_contrib
      git checkout 3.1.0
     
      cd ~/opencv
      mkdir build
     cd build
     cmake -D CMAKE_BUILD_TYPE=RELEASE \ -D CMAKE_INSTALL_PREFIX=/usr/local \ -D INSTALL_C_EXAMPLES=OFF \ -D INSTALL_PYTHON_EXAMPLES=ON \ -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules \ -D BUILD_EXAMPLES=ON ..
     sudo make install

Navigate to librealsense root directory and run _mkdir build && cd build_


(Note: this is unfinish)