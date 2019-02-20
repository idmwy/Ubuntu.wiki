Following the instructions for set up the stick:
https://software.intel.com/en-us/movidius-ncs-get-started

* Ubuntu* 16.04 operating system (64-bit)
* Intel Computer Stick(STK1A32SC)
* Intel® Movidius™ Neural Compute Stick

# Install the SDK

     mkdir -p ~/workspace 
     cd ~/workspace
     git clone https://github.com/movidius/ncsdk.git
     cd ncsdk
     make install

However, I got the errors:

     -- Generating done
     -- Build files have been written to: /opt/movidius/ssd-caffe/build
     make[1]: Entering directory '/opt/movidius/ssd-caffe/build
     make[2]: Entering directory '/opt/movidius/ssd-caffe/build
     make[3]: Entering directory '/opt/movidius/ssd-caffe/build
     make[3]: Leaving directory '/opt/movidius/ssd-caffe/build
     [  1%] Built target proto
     make[3]: Entering directory '/opt/movidius/ssd-caffe/build
     make[3]: Leaving directory '/opt/movidius/ssd-caffe/build
     make[3]: Entering directory '/opt/movidius/ssd-caffe/build
     [  2%] Linking CXX shared library ../../lib/libcaffe.so
     /usr/bin/ld: cannot find -lQt5::Core
     /usr/bin/ld: cannot find -lQt5::Gui
     /usr/bin/ld: cannot find -lQt5::Widgets
     /usr/bin/ld: cannot find -lQt5::Test
     /usr/bin/ld: cannot find -lQt5::Concurrent
     /usr/bin/ld: cannot find -lQt5::OpenGL
     collect2: error: ld returned 1 exit status
     src/caffe/CMakeFiles/caffe.dir/build.make:1831: recipe for target 'lib/libcaffe.so.1.0.0-rc3' failed
     make[3]: *** [lib/libcaffe.so.1.0.0-rc3] Error 1
     make[3]: Leaving directory '/opt/movidius/ssd-caffe/build
     CMakeFiles/Makefile2:277: recipe for target 'src/caffe/CMakeFiles/caffe.dir/all' failed
     make[2]: *** [src/caffe/CMakeFiles/caffe.dir/all] Error 2
     make[2]: Leaving directory '/opt/movidius/ssd-caffe/build
     Makefile:129: recipe for target 'all' failed
     make[1]: *** [all] Error 2
     make[1]: Leaving directory '/opt/movidius/ssd-caffe/build
     Installing caffe...
     make[1]: Entering directory '/opt/movidius/ssd-caffe/build
     make[2]: Entering directory '/opt/movidius/ssd-caffe/build
     make[3]: Entering directory '/opt/movidius/ssd-caffe/build
     make[3]: Leaving directory '/opt/movidius/ssd-caffe/build
     [  1%] Built target proto
     make[3]: Entering directory '/opt/movidius/ssd-caffe/build
     make[3]: Leaving directory '/opt/movidius/ssd-caffe/build
     make[3]: Entering directory '/opt/movidius/ssd-caffe/build
     [  2%] Linking CXX shared library ../../lib/libcaffe.so
     /usr/bin/ld: cannot find -lQt5::Core
     /usr/bin/ld: cannot find -lQt5::Gui
     /usr/bin/ld: cannot find -lQt5::Widgets
     /usr/bin/ld: cannot find -lQt5::Test
     /usr/bin/ld: cannot find -lQt5::Concurrent
     /usr/bin/ld: cannot find -lQt5::OpenGL
     collect2: error: ld returned 1 exit status
     src/caffe/CMakeFiles/caffe.dir/build.make:1831: recipe for target 'lib/libcaffe.so.1.0.0-rc3' failed
     make[3]: *** [lib/libcaffe.so.1.0.0-rc3] Error 1
     make[3]: Leaving directory '/opt/movidius/ssd-caffe/build
     CMakeFiles/Makefile2:277: recipe for target 'src/caffe/CMakeFiles/caffe.dir/all' failed
     make[2]: *** [src/caffe/CMakeFiles/caffe.dir/all] Error 2
     make[2]: Leaving directory '/opt/movidius/ssd-caffe/build
     Makefile:129: recipe for target 'all' failed
     make[1]: *** [all] Error 2
     make[1]: Leaving directory '/opt/movidius/ssd-caffe/build
     Installation failed. Error on line 499

Because the command for "make install" which will download the files from github, the new download files will over-write the older files every time. I have to find the download code in the "install.sh" file and  command it, and add these line into CMakeLists.txt, then will fix the errors:

    find_package(Qt5Gui)
    find_package(Qt5Core)
    find_package(Qt5Widgets)
    find_package(Qt5Test)
    find_package(Qt5Concurrent)
    find_package(Qt5OpenGL)

in "/opt/movidius/NCSDK/install.ncsdk.sh" command the following codes which download the caffe from github

     #download_caffe

and

     #eval git reset --hard HEAD $STDOUT_QUIET
     #eval git checkout $GIT_QUIET $CAFFE_BRANCH $STDOUT_QUIET
     #eval git branch -D fathom_branch &>/dev/null || true
     #eval git pull $STDOUT_QUIET

Try 

    make install

    source ~/.bashrc
    echo $PYTHONPATH

the following line will show:
   
    :opt/movidius/caffe/python


# Test the Installation

    cd ~/workspace/ncsdk
    make help
    make examples

This will take several minutes.
