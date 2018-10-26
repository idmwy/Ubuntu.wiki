Note: Due to the USB 3.0 translation layer between native hardware and virtual machine, the librealsense team does not support installation in a VM. If you do choose to try it, we recommend using VMware Workstation Player, and not Oracle VirtualBox for proper emulation of the USB3 controller. 

### **Prerequisites**

**Important**: Running RealSense Depth Cameras on Linux requires patching and inserting modified kernel drivers. Some OEM/Vendors choose to lock the kernel for modifications. Unlocking this capability may requires to modify BIOS settings

    uname -r


**Make Ubuntu Up-to-date:**

Update Ubuntu distribution, including getting the latest stable kernel: 

    sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade 