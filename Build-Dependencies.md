# Building the dependencies

In order to compile the BDSim components, the dependencies must be available on the system.
It is recommended to install the dependencies into the default search path of your compiler. There are installation instructions for every library on the corresponding homepage.

## Adapting CMakeLists.txt

If the library can not be placed into the compiler's default search path, you can tell CMake to look in another directory:

```
include_directories([AFTER|BEFORE] [SYSTEM] incDir1 [incDir2 ...])
link_directories(libDir1 libDir2 ...)
```
where *incDir1*, *incDir2*, ... are the directories of the libraries' header folders and *libDir1*, *libDir2*, ... are the directories of the libraries' object code files. The  *AFTER* or *BEFORE* option can be used to select between appending and prepending the path to the default search path. The *SYSTEM* option tells the compiler that the directories are meant as system include directories on some platforms.

There are numerous modules to aid finding various well-known libraries and packages. To get the list of supported modules type into terminal:

```
cmake --help-module-list
```

This can be used, too, if you want more options on handling the library.

```
find_package (LIBName)
if (LIBName_FOUND)
  include_directories(${LIBName_INCLUDE_DIRS})
  target_link_libraries(TargetName ${LIBName_LIBRARIES})
endif (LIBName_FOUND)
```

## Installation of the libraries

Some shortened instructions on installing the libraries manually into the default location are given here. It is assumed the [CMake](https://cmake.org/) is already available on the sysem as well as the build automation tool [Make](https://www.gnu.org/software/make/) and a C++11 compliant compiler. The steps stated below can be autoamtically executed using the *install.sh* script provided in the supplemetary materials' folder. It must be executed with root privileges and needs the Voro++2D directory as a subfolder. The boost library is assumed to be already installed in any case.

### Voro++2D

```
cd Voro++2D
make
sudo mv src/libvoro++_2d.a /usr/local/lib/
sudo mkdir /usr/local/include/Voro++2D
sudo cp src/*.hh /usr/local/include/Voro++2D/
```

### Boost.SIMD

```
git clone https://github.com/NumScale/boost.simd.git
cd boost.simd
mkdir build && cd build
cmake ..
make update.boost.dispatch
sudo make install
```

If your boost version is not up to date, set the USE_SELF_BOOST variable empty:

```
cmake .. -DUSE_SELF_BOOST=
```

### iGraph

```
get http://igraph.org/nightly/get/c/igraph-0.7.1.tar.gz
gunzip igraph-0.7.1.tar.gz
tar -xf igraph-0.7.1.tar
cd igraph-0.7.1
./configure
make
sudo make install
```

### GSL

```
wget ftp://ftp.gnu.org/gnu/gsl/gsl-2.1.tar.gz
gunzip gsl-2.1.tar.gz
tar -xf gsl-2.1.tar
cd gsl-2.1
./configure
make
sudo make install
```

### STXXL

```
wget http://sourceforge.net/projects/stxxl/files/stxxl/1.4.1/stxxl-1.4.1.tar.gz
gunzip stxxl-1.4.1.tar.gz
tar -xf stxxl-1.4.1.tar
cd stxxl-1.4.1
mkdir build && cd build
cmake ..
make
sudo make install
```

### OpenCV

```
wget https://github.com/Itseez/opencv/archive/3.1.0.zip
unzip opencv-3.1.0.zip
cd opencv-3.1.0
mkdir build && cd build
cmake ..
make
sudo make install
```
