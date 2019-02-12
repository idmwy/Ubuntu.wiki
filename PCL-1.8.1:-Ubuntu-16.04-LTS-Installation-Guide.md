From official PCL website:

### **Ubuntu**
We currently support all Ubuntu via PPA. The installation instructions are: 
   
     sudo add-apt-repository ppa:v-launchpad-jochen-sprickerhof-de/pcl
     sudo apt-get update
     sudo apt-get install libpcl-all

However, I got some errors. 
  
     Reading package lists... Done
     Building dependency tree       
     Reading state information... Done
     E: Unable to locate package libpcl-all

I try the following command, and it works: 

     sudo apt install libpcl-dev

Another way is build it by yourself, continue.

**Setup Prerequisites**

_Install git_

     sudo apt-get update 
     sudo apt-get install git

_Install PCL_
  
Point Cloud Library is obtained by: 

     git clone https://github.com/PointCloudLibrary/pcl.git pcl-trunk 
     ln -s pcl-trunk pcl

However, using git always get the latest version, you may download the 1.8.1 from the following link:
https://github.com/PointCloudLibrary/pcl/releases, please download the source(zip or tar.gz) if you want to build by yourself.

     tar -xzf pcl-pcl-1.8.1.tar.gz

or

     unzip pcl-pcl-1.8.1.zip

     cd pcl-pcl-1.7.2 && mkdir build && cd build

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
     make 
     
or 

      make -j 2
this means you want 2 parallel jobs from make.


Install PCL 1.8

     sudo make install


### VALIDATION

Create a new folder inside pcl release folder:

     mkdir pcl_test
     cd pcl_test

Create a pcl_test.cpp file:


    #include <iostream>
    #include <pcl/common/common_headers.h>
    #include <pcl/io/pcd_io.h>
    #include <pcl/visualization/pcl_visualizer.h>
    #include <pcl/visualization/cloud_viewer.h>
    #include <pcl/console/parse.h>
 
 
    int main(int argc, char **argv) 
    {
       std::cout << "Test PCL !!!" << std::endl;
    
       pcl::PointCloud<pcl::PointXYZRGB>::Ptr point_cloud_ptr (new pcl::PointCloud<pcl::PointXYZRGB>);
       uint8_t r(255), g(15), b(15);
       for (float z(-1.0); z <= 1.0; z += 0.05)
       {
         for (float angle(0.0); angle <= 360.0; angle += 5.0)
         {
	   pcl::PointXYZRGB point;
	   point.x = 0.5 * cosf (pcl::deg2rad(angle));
	   point.y = sinf (pcl::deg2rad(angle));
	   point.z = z;
	   uint32_t rgb = (static_cast<uint32_t>(r) << 16 |
		static_cast<uint32_t>(g) << 8 | static_cast<uint32_t>(b));
	   point.rgb = *reinterpret_cast<float*>(&rgb);
	   point_cloud_ptr->points.push_back (point);
         }
         if (z < 0.0)
         {
	   r -= 12;
	   g += 12;
         }
         else
         {
	   g -= 12;
	   b += 12;
         }
       }
       point_cloud_ptr->width = (int) point_cloud_ptr->points.size ();
       point_cloud_ptr->height = 1;
    
       pcl::visualization::CloudViewer viewer ("test");
       viewer.showCloud(point_cloud_ptr);
       while (!viewer.wasStopped()){ };
       return 0;
   
    }


Create a CMakeLists.txt file:


     cmake_minimum_required(VERSION 2.6)
     project(pcl_test)
 
     find_package(PCL 1.2 REQUIRED)
 
     include_directories(${PCL_INCLUDE_DIRS})
     link_directories(${PCL_LIBRARY_DIRS})
     add_definitions(${PCL_DEFINITIONS})
 
     add_executable(pcl_test pcl_test.cpp)
 
     target_link_libraries (pcl_test ${PCL_LIBRARIES})
 
     install(TARGETS pcl_test RUNTIME DESTINATION bin)

Compile:
     
     mkdir  build
     cd build
     cmake ..
     make

Test: 

     ./pcl_test

You will see a 3d model.      


---------------------------------------------------------------
if install PCL 1.9, then the VTK library need to be > 6.2

       sudo apt-get install libvtk6.2 libvtk6-dev


The result is just testing.