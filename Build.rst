.. contents:: Build guide table of contents

-------------------------------------------------------------------------
Get the dependencies
-------------------------------------------------------------------------

* CMake
* C++ compiler
* python development files for python bindings
* jdk for java bindings
* qt5 development files for pothos-gui

apt-get install instructions for Ubuntu:
::

    sudo apt-get install libnuma-dev cmake g++ libpython-dev openjdk-7-jdk qtbase5-dev

-------------------------------------------------------------------------
Get the source code
-------------------------------------------------------------------------

::

    git clone https://github.com/pothosware/pothos.git
    cd pothos
    git submodule init
    git submodule update


    -- UPDATING FROM EXISTING CHECKOUT --

    cd pothos
    git pull origin master
    git submodule sync
    git submodule update


------------------------------------------------------------------------
Build and install
------------------------------------------------------------------------

::

    mkdir build
    cd build
    cmake ..
    make -j4
    sudo make install
    PothosUtil --self-tests
