When using the pre-build libray on ubuntu 16.04, I got the error:

    make[2]: *** No rule to make target '/usr/lib/x86_64-linux-gnu/libproj.so', needed by 'pcl_test'.  Stop.
    CMakeFiles/Makefile2:72: recipe for target 'CMakeFiles/pcl_test.dir/all' failed
    make[1]: *** [CMakeFiles/pcl_test.dir/all] Error 2
    Makefile:129: recipe for target 'all' failed
    make: *** [all] Error 2

Then install the necessary libproj.so

    sudo apt install libproj-dev

But I still got the error:

     [ 50%] Linking CXX executable pcl_test
     /usr/bin/ld: cannot find -lvtkproj4
     collect2: error: ld returned 1 exit status
     CMakeFiles/pcl_test.dir/build.make:352: recipe for target 'pcl_test' failed
     make[2]: *** [pcl_test] Error 1
     CMakeFiles/Makefile2:72: recipe for target 'CMakeFiles/pcl_test.dir/all' failed
     make[1]: *** [CMakeFiles/pcl_test.dir/all] Error 2
     Makefile:129: recipe for target 'all' failed
     make: *** [all] Error 2

Add the following line to the CMakeLists.txt file and fix the issue.

     list(REMOVE_ITEM PCL_LIBRARIES "vtkproj4")
