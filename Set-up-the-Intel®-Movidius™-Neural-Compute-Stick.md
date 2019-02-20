Following the instructions for set up the stick:
https://software.intel.com/en-us/movidius-ncs-get-started

* Ubuntu* 16.04 operating system
* Intel® Movidius™ Neural Compute Stick

# Install the SDK

     mkdir -p ~/workspace 
     cd ~/workspace
     git clone https://github.com/movidius/ncsdk.git
     cd ncsdk
     make install

However, I got the errors:

     _-- Generating done_
     _-- Build files have been written to: /opt/movidius/ssd-caffe/build_
     _make[1]: Entering directory '/opt/movidius/ssd-caffe/build'_
_make[2]: Entering directory '/opt/movidius/ssd-caffe/build'_
_make[3]: Entering directory '/opt/movidius/ssd-caffe/build'_
_make[3]: Leaving directory '/opt/movidius/ssd-caffe/build'_
_[  1%] Built target proto_
_make[3]: Entering directory '/opt/movidius/ssd-caffe/build'_
_make[3]: Leaving directory '/opt/movidius/ssd-caffe/build'_
_make[3]: Entering directory '/opt/movidius/ssd-caffe/build'_
_[  2%] Linking CXX shared library ../../lib/libcaffe.so_
_/usr/bin/ld: cannot find -lQt5::Core_
_/usr/bin/ld: cannot find -lQt5::Gui_
_/usr/bin/ld: cannot find -lQt5::Widgets_
_/usr/bin/ld: cannot find -lQt5::Test_
_/usr/bin/ld: cannot find -lQt5::Concurrent_
_/usr/bin/ld: cannot find -lQt5::OpenGL_
_collect2: error: ld returned 1 exit status_
_src/caffe/CMakeFiles/caffe.dir/build.make:1831: recipe for target 'lib/libcaffe.so.1.0.0-rc3' failed_
_make[3]: *** [lib/libcaffe.so.1.0.0-rc3] Error 1_
_make[3]: Leaving directory '/opt/movidius/ssd-caffe/build'_
_CMakeFiles/Makefile2:277: recipe for target 'src/caffe/CMakeFiles/caffe.dir/all' failed_
_make[2]: *** [src/caffe/CMakeFiles/caffe.dir/all] Error 2_
_make[2]: Leaving directory '/opt/movidius/ssd-caffe/build'_
_Makefile:129: recipe for target 'all' failed_
_make[1]: *** [all] Error 2_
_make[1]: Leaving directory '/opt/movidius/ssd-caffe/build'_
_Installing caffe..._
_make[1]: Entering directory '/opt/movidius/ssd-caffe/build'_
_make[2]: Entering directory '/opt/movidius/ssd-caffe/build'_
_make[3]: Entering directory '/opt/movidius/ssd-caffe/build'_
_make[3]: Leaving directory '/opt/movidius/ssd-caffe/build'_
_[  1%] Built target proto_
_make[3]: Entering directory '/opt/movidius/ssd-caffe/build'_
_make[3]: Leaving directory '/opt/movidius/ssd-caffe/build'_
_make[3]: Entering directory '/opt/movidius/ssd-caffe/build'_
_[  2%] Linking CXX shared library ../../lib/libcaffe.so_
_/usr/bin/ld: cannot find -lQt5::Core_
_/usr/bin/ld: cannot find -lQt5::Gui_
_/usr/bin/ld: cannot find -lQt5::Widgets_
_/usr/bin/ld: cannot find -lQt5::Test_
_/usr/bin/ld: cannot find -lQt5::Concurrent_
_/usr/bin/ld: cannot find -lQt5::OpenGL_
_collect2: error: ld returned 1 exit status_
_src/caffe/CMakeFiles/caffe.dir/build.make:1831: recipe for target 'lib/libcaffe.so.1.0.0-rc3' failed_
_make[3]: *** [lib/libcaffe.so.1.0.0-rc3] Error 1_
_make[3]: Leaving directory '/opt/movidius/ssd-caffe/build'_
_CMakeFiles/Makefile2:277: recipe for target 'src/caffe/CMakeFiles/caffe.dir/all' failed_
_make[2]: *** [src/caffe/CMakeFiles/caffe.dir/all] Error 2_
_make[2]: Leaving directory '/opt/movidius/ssd-caffe/build'_
_Makefile:129: recipe for target 'all' failed_
_make[1]: *** [all] Error 2_
_make[1]: Leaving directory '/opt/movidius/ssd-caffe/build'_
_Installation failed. Error on line 499_
