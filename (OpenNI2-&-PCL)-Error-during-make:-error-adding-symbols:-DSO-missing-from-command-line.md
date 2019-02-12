I was trying to compile some code on different platforms (Windows, Virtual Machine(Ubuntu 16.04), Intel Computer Stick (ubuntu16.04) ). The same code was running fine on the first two machines, but I got the following errors when running make on Intel Computer Stick(STK1A32SC), I got the following error:

_/usr/bin/ld: CMakeFiles/openni_grabber.dir/openni_grabber.cpp.o: undefined reference to symbol 'pthread_mutex_trylock@@GLIBC_2.2.5'_
_//lib/x86_64-linux-gnu/libpthread.so.0: error adding symbols: DSO missing from command line_

The solution needs to edit the **CMakeLists.txt** file , add the **pthread** library into the target_link_libraries.
Change

       target_link_libraries(ExcutableFileName ${Existed_LIBRARY})
 to 
  
       target_link_libraries(ExcutableFileName ${Existed_LIBRARY} pthread)