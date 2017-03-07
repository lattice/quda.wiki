# Building QUDA using cmake

Starting with version 0.8 QUDA can also be build using [cmake](https://cmake.org). For future version this will be the only supported way to build QUDA so we encourage you to give it a try.

## Obtaining cmake

To build quda with cmake you need to have cmake 3.1 or later.
Try
```
cmake --version
```
to make sure you have cmake and your version is recent enough.

If you don't have cmake or your version is too old:
* On many systems using the module system (like Titan at ORNL, BlueWaters, ...) you can get a recent enough module for cmake.
* Ask your admin to install cmake on your preferred machine (**prefered**)
* Get cmake from <https://cmake.org/download/>. The site offers precompiled binaries or you can build cmake from the source.

## Steps to build QUDA with cmake using the default configuration

It is recommend to build QUDA in a separate folder (_out-of_source_). This has the advantage that you don't need to have different copies of QUDA on your disk to build separate configurations (e.g. for different GPU architectures) or need to trigger a full rebuild in your local QUDA copy to build it for a different GPU.

After downloading QUDA from github create a build directory (name is arbitrary - here we use `build`):
```
mkdir build
```
Then call cmake in that directory and tell cmake where to find the QUDA sources
```
cd build;
# replace ../quda with the path to your QUDA sources in the line below
cmake ../quda 
```

That will configure QUDA with the default options. In the (unlikely) case that you are happy with them you can build quda by just calling 
```
make # use the -j option to build in parallel
```

## Specifying your desired configuration


cmake provides various ways to change your configuration. None of them is preferred and you may choose your preferred way. 
However the first two methods allow a convenient way to explore options. All options specific to QUDA are prefixed with 'QUDA_'. 

2.    Change the options using the text mode interface by calling `ccmake` in your build directory. This will bring up an text mode interface that allows you to explore the build options and change them. After changing option press `c` to configure. As this will force cmake to find further tools / libraries (like locate mpi if you build using mpi) new variables may pop up here and may require you to run multiple times. As soon as the 'Press [g] to generate and exit` option is shown at the bottom of the screen you may use it and cmake will create your configuration. 

3. In the unlikely case that you are on a local machine you may also have a GUI for cmake. This behaves similar to `ccmake`

1. Define the value of variables when calling cmake, e.g.:
    ``` cmake ../quda -DQUDA_MPI=ON```
    This is way is useful if you are scripting your build as you only need to call a single command.

4. cmake creates a file called `CMakeCache.txt` in your build directory and you can edit it using your preferred editor. 

After you configured QUDA just call make to build it in your build directory. In case cmake needs to figure out additional tools / libraries for you configuration it will rerun automatically when you call make, configure everything and then continue with the build.
The source directory remains unchanged. This allows you to build different configurations using only once checkout and if you want to start fresh just delete your build directory. 


## Notes for specific systems

### Titan

```
# Example cmake script for building QUDA for MILC running on Titan
# required modules: PrgEnv-gnu, cmake, cudatoolkit 
CMAKE=cmake
QUDASRC=..
mkdir build
cd build
${CMAKE} ${QUDASRC} -DQUDA_GPU_ARCH=sm_35 -DQUDA_DIRAC_WILSON=OFF -DQUDA_DIRAC_TWISTED_MASS=OFF -DQUDA_DIRACR_DOMAIN_WALL=OFF -DQUDA_HISQ_LINK=ON -DQUDA_GAUGE_FORCE=ON -DQUDA_HISQ_FORCE=ON -DQUDA_MPI=ON
```

### Blue Waters

### JLab

### FNAL

## Building with Intel compilers

When using icc or icpc (or some Intel cross compiler such as cray's cc, CC) builds will fail due to recursive includes of some of QUDA's header files. To sidestep this, simply set the CMake variable `CUDA_HOST_COMPILER` to some `g++`. This will eventually get baked into the `CMakeLists.txt` file so it's done automatically, with a warning issued at configuration time.