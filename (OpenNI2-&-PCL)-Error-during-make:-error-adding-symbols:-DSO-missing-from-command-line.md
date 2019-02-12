When I was getting the following errors after running make, I got the following error:

_/usr/bin/ld: CMakeFiles/openni_grabber.dir/openni_grabber.cpp.o: undefined reference to symbol 'pthread_mutex_trylock@@GLIBC_2.2.5'_
_//lib/x86_64-linux-gnu/libpthread.so.0: error adding symbols: DSO missing from command line_

The solution is editing the **CMakeLists.txt** file , add the **pthread** library into the target_link_libraries

       target_link_libraries(ExcutableFileName ${Existed_LIBRARY})
 to 
  
       target_link_libraries(ExcutableFileName ${Existed_LIBRARY} **pthread**)