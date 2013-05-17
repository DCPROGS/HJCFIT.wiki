Compiling DCProgs
-----------------

A couple of desing decisions affect the compilation of DCProgs.

  * [c++11](http://en.wikipedia.org/wiki/C%2B%2B11) is the new standard for the C++ programming
    languages. It is almost fully implemented by modern (2013) compilers. However, access to c++11
    is now always default, and not always straight-forward. However, c++11 introduces a number of
    features that simplifies programming (e.g. [move
    semantics](http://www.cprogramming.com/c++11/rvalue-references-and-move-semantics-in-c++11.html))
    greatly. This is a forward looking solution implying some temporary hassle.
  * [GTest](https://code.google.com/p/googletest/) is the c++ unit-test framework from google. It
    is required when running DCProgs' unit tests only. However,
    [GTest](https://code.google.com/p/googletest/) must be compiled the code it is testing. This
    means it should be shipped with DCProgs, or it should be downloaded automatically by the
    compilation tools. This is the option we have chosen. When compiling tests,
    [CMake](http://www.cmake.org/) will automatically download and compile
    [GTest](https://code.google.com/p/googletest/).
  * The math is done using [eigen3](http://eigen.tuxfamily.org/index.php?title=Main_Page), an
    efficient and widely used C++ numerical library. 

Dependencies
------------

It is expected that a fairly modern compiler is available on the machine. This should mean g++-4.6
or greater on any platform, g++-4.2 on Mountain Lion (it uses CLANG for c++11), intel 13 with gnu
standard libraries from g++ 4.6 (intel provides older gnu standard libraries).

The first step is to obtain a modern version of [CMake](http://www.cmake.org/) (1.8 or greater). On
supercomputers, it will most likely be available as a module. Otherwise, it is available from the
[CMake](http://www.cmake.org/) website itself, or as a package. On window, one could trial
[chocolatey](http://chocolatey.org/).

The second step is to obtain [eigen3](http://eigen.tuxfamily.org/index.php?title=Main_Page). There
are two possibilities.

  1. On Mac/Linux, using the relevant package installer (`brew`, `apt-get`, `yum`).
  1. Directly from the [eigen3](http://eigen.tuxfamily.org/index.php?title=Main_Page) website. Eigen
  does not require any compilation to be installed, so it is a simple process.
  1. If a sufficiently recent version of [CMake](http://www.cmake.org/) was obtained:
 
```Bash 
   > cd /path/to/DCProgs
   > cd external
   > mkdir build
   > cd build
   > cmake .. -DCMAKE_INSTALL_PREFIX=/path/where/to/install/eigen
   > make install
```

If compiling the unit-tests, then [subversion](http://subversion.tigris.org/) is also required, as well as an internet connection. The [gtest](https://code.google.com/p/googletest/) is downloaded the first time the code is compiled, and updated each time. 

Compilation on MAC:
-------------------

For any compiler, do:

```Bash
   > cd /path/to/DCProgs
   > mkdir build
   > cd build
```

Then, using Apple's compiler:

```Bash
   > CXXFLAGS="-std=c++11 -stdlib=libc++ " cmake .. 
   > make
   > make test # Optional
```


Compilation on Legion:
----------------------

For any compiler, do:

```Bash
   > cd /path/to/DCProgs
   > mkdir build
   > cd build
```

Then, if the prefered compiler is g++:

```Bash
   > module swap compilers/intel/11.1/072 compilers/gnu/4.6.3
   > CXX=" g++ std=c++0x " cmake ..
   > make
   > make test 
```

If, however, the prefered compiler is intel, things can get a bit hairy. Intel seems to come with
outdated c++ standard libraries, making its claims to be c++11 compatible somewhat technical. Here
are the technicalities:

  * Modern gnu libraries can be specified with "-cxxlib=/path/to/gccdir"
  * And we need to make sure the libraries are available when running the code

```Bash
  > module swap compilers/intel/11.1/072 compilers/intel/13.0/028 
  > # Do following line only once
  > export LD_LIBRARY_PATH=/shared/ucl/apps/gcc/4.6.3/lib:/shared/ucl/apps/gcc/4.6.3/lib64:$LD_LIBRARY_PATH
  > CXX="icpc -std=c++11 -cxxlib=/shared/ucl/apps/gcc/4.6.3/ " cmake ..
  > make 
  > make test
```


Compiling on Windows with Visual Studio 2012
--------------------------------------------

The simplest approach is to open the Developer Command prompt and navigate to the source of DCProgs. 
Then:

```bash
  > mkdir build
  > cd build
  > cmake .. -DEIGEN3_INCLUDE_DIR=/path/to/eigen
  > cmake --build .
  > ctest .
```

The above will create a build directory, configure the build, build, and run the tests. It is expected that [eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page) and [CMake](http://www.cmake.org/) are installed  before making these calls. 

