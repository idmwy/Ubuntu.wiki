### First is modify the setting:

Open setting -> Software & Updates, choose the “**Download from**” to “**Main server**”

### Prerequisites 
Important: Running RealSense Depth Cameras on Linux requires patching and inserting modified kernel drivers. Some OEM/Vendors choose to lock the kernel for modifications. Unlocking this capability may requires to modify BIOS settings

    uname -r

You may get the kernel version: 4.15.0-29-generic (for example)

### Make Ubuntu Up-to-date:
Update Ubuntu distribution, including getting the latest stable kernel:

     sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade 

Network Time Setup:

     sudo apt install chrony ntpdate
     sudo ntpdate ntp.ubuntu.com