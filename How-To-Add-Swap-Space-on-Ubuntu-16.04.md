Swap is a space on a disk that is used when the amount of physical RAM memory is full. When a Linux system runs out of RAM, inactive pages are moved from the RAM to the swap space.

Swap space can take the form of either a dedicated swap partition or a swap file. In most cases when running Ubuntu on a virtual machine a swap partition is not present so the only option is to create a swap file.

check if your Ubuntu installation already has swap enabled by typing:

      sudo swapon --show


If the output is empty, it means that your system does not have swap space enabled.

Otherwise if you get something like below, you already have swap enabled on your machine.

   