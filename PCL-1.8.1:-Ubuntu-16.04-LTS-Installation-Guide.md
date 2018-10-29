From official PCL website:

### **Ubuntu**
We currently support all Ubuntu via PPA. The installation instructions are: 
   
     sudo add-apt-repository ppa:v-launchpad-jochen-sprickerhof-de/pcl
     sudo apt-get update
     sudo apt-get install libpcl-all

However, I got some errors. I'd like to try build it by myself, continue.

**Setup Prerequisites**

_Install git_

     sudo apt-get update 
     sudo apt-get install git

_Install PCL_
  
Point Cloud Library is obtained by: 

     git clone https://github.com/PointCloudLibrary/pcl.git pcl-trunk 
     ln -s pcl-trunk pcl

To prepare the software development on Ubuntu we need setup some prerequisite tools:

     sudo apt-get update
     sudo apt-get install git build-essential linux-libc-dev
     sudo apt-get install cmake cmake-gui 
     sudo apt-get install libusb-1.0-0-dev libusb-dev libudev-dev
     sudo apt-get install mpi-default-dev openmpi-bin openmpi-common  
     sudo apt-get install libflann1.8 libflann-dev
     sudo apt-get install libeigen3-dev
     sudo apt-get install libboost-all-dev
     sudo apt-get install libvtk5.10-qt4 libvtk5.10 libvtk5-dev
     sudo apt-get install libqhull* libgtest-dev
     sudo apt-get install freeglut3-dev pkg-config
     sudo apt-get install libxmu-dev libxi-dev 
     sudo apt-get install qt-sdk openjdk-8-jdk openjdk-8-jre
     sudo apt-get install mono-complete


 **Compile and Install PCL**

Change to pcl source directory

     cd pcl 
     mkdir release 
     cd release 
     cmake -DCMAKE_BUILD_TYPE=None -DCMAKE_INSTALL_PREFIX=/usr \
           -DBUILD_GPU=ON -DBUILD_apps=ON -DBUILD_examples=ON \
           -DCMAKE_INSTALL_PREFIX=/usr ..
     make -j2

Install PCL 1.8

     sudo make install