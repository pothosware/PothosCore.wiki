.. contents:: Build guide table of contents

-------------------------------------------------------------------------
Get the dependencies
-------------------------------------------------------------------------

The main Pothos library really only requires CMake and a compiler.
Additional components require additional dependencies.
If those dependencies are not available, the component does not build.

* CMake
* C++11 compiler
* python development files for python bindings

  * and numpy as a runtime requirement
* jdk for java bindings
* qt5 development files for pothos-gui

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Ubuntu
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Recommended apt-get install instructions for Ubuntu:
::

    sudo apt-get install libnuma-dev cmake g++ libpython-dev python-numpy openjdk-7-jdk qtbase5-dev

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Windows
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

* CMake - http://www.cmake.org/cmake/resources/software.html
* Visual studio 2012 or later
* Python (2.7 and up) - https://www.python.org/downloads/windows/
* Numpy (must match python version) - http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy
* JDK - http://www.oracle.com/technetwork/java/javase/downloads/index.html
* QT5 (must match MSVC version) - http://qt-project.org/downloads

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
OSX
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

* XCode for compiler tools
* Macports for everything else

-------------------------------------------------------------------------
Get the source code
-------------------------------------------------------------------------

::

    git clone https://github.com/pothosware/pothos.git
    cd pothos


    -- UPDATING FROM EXISTING CHECKOUT --

    cd pothos
    git pull origin master

------------------------------------------------------------------------
Build and install
------------------------------------------------------------------------

^^^^^^^^^^^^^^^^^^^^^^^^^
Unix instructions
^^^^^^^^^^^^^^^^^^^^^^^^^

::

    mkdir build
    cd build
    cmake ..
    make -j4
    sudo make install
    sudo ldconfig #needed on debian systems
    PothosUtil --self-tests
    PothosGui

^^^^^^^^^^^^^^^^^^^^^^^^^
Windows instructions
^^^^^^^^^^^^^^^^^^^^^^^^^

After configuring with CMake open a Visual studio development terminal and run:
::

    cmake --build my_build_dir --config Release
    cmake --build my_build_dir --config Release --target install

* add C:\Program Files\Pothos to the %PATH%
* open cmd and run PothosUtil.exe --self-tests
* open cmd and run PothosGui.exe
   
^^^^^^^^^^^^^^^^^^^^^^^^^^
Build with debug symbols
^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    cmake .. -DCMAKE_BUILD_TYPE=Debug


^^^^^^^^^^^^^^^^^^^^^^^^^^
Custom install prefix
^^^^^^^^^^^^^^^^^^^^^^^^^^

::

    cmake .. -DCMAKE_INSTALL_PREFIX=/opt/Pothos
