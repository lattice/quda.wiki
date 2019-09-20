# QUDA and cmake

Starting with version 0.9, QUDA must be built using [cmake](https://cmake.org). To build QUDA with CMake you need to have cmake 3.12 or later. Try
```
cmake --version
```
to make sure you have cmake and your version is recent enough. If you do not have a `CMake` on your system, please follow the following instructions, else skip to the `Building QUDA using CMake` section.

## Obtaining CMake

You are likely going to build QUDA on a remote machine with a module system. Try 
```
module avail cmake
```
to see if the module loader has a `CMake` option. If it does not have a `CMake` module loaded, please ask the system administrator to add the module. In the meantime, you can download the source code [here](https://cmake.org). Once you've gone through the build steps of `CMake`, prepend your `PATH` so that your environment can access the binaries.

## Building QUDA using CMake

It is recommend to build QUDA in a separate folder (_out-of_source_). This has the advantage that you don't need to have different copies of the QUDA source code on your disk to build separate configurations (e.g. for different GPU architectures) or need to trigger a full rebuild in your local QUDA copy to build it for a different architecture. For example, suppose you have a machine with two GPU partitions. One has NVIDIA P100, and the other has NVIDIA V100. One can download one copy of the QUDA source code (typically named `quda`) and then have two build directories (say, `build_p100` and `build_v100`). The advantage here is that when the source code is updated or modified, one need only change the source code once, then update each build as required.

## cmake Vs ccmake
After downloading QUDA from github, create a build directory and cd into it (the name is arbitrary - here we use `build`):
```
mkdir build
cd build
```
There are two methods one can use to build. The first is to use `ccmake`:

### ccmake
```
ccmake ../quda
```
This will bring up a text based GUI for all the QUDA CMake options. If you take this route, please take note that pressing the `t` key in the GIU will bring up extra CMAKE options. This, at first, can seem a little daunting, but the majority of the options you see here are automatically populated. Options are grouped into two main parts: CMAKE options (revealed by hitting `t`) and QUDA options, each prepended accordingly. CMAKE options are more to do with *HOW* to build QUDA, and `QUDA` options are more to do with *WHAT* parts to build.

The CMAKE options `CMAKE_CUDA_HOST_COMPILER`, `CMAKE_CXX_COMPILER` and `CMAKE_C_COMPILER` dictate which host `C++` and `C` and compiler to use. If you want to use a specific compiler, you must set these manually.

The QUDA options, such as `QUDA_DIRAC_CLOVER` instruct `CMake` to build the wilson clover kernels. If you wish to use them, you must set them `ON`. If you do not wish to use a specific part of QUDA, it is strongly recommended that you turn `OFF` that QUDA option. That way QUDA will not compile unwanted parts of the code.

After changing the options to your preferences, press `c` to configure. As this will force CMake to find further tools / libraries (like locate mpi if you build using mpi). New variables may pop up here and may require you to run multiple times. As soon as the 'Press [g] to generate and exit` option is shown at the bottom of the screen you may use it and cmake will generate your configuration. 

### cmake
If using the text GUI is not to your liking, then you can configure QUDA directly using `cmake`. For example,
``` 
cmake ../quda -DQUDA_MPI=ON
```
This will configure QUDA with the default options, except `QUDA_MPI` will be turned `ON`.

### building
In either case, once QUDA has been configured, you can build with
```
make -j N
```
where N is the number of available CPU cores.

## Building with Intel compilers

When using icc or icpc (or some Intel cross compiler such as cray's cc, CC) builds will fail due to recursive includes of some of QUDA's header files. To sidestep this, simply set the CMake variable `CUDA_HOST_COMPILER` to some `g++`. This will eventually get baked into the `CMakeLists.txt` file so it's done automatically, with a warning issued at configuration time.