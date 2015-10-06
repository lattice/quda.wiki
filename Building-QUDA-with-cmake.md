# Building QUDA using cmake

Starting with version 0.8 QUDA can also be build using [cmake](https://cmake.org). For future version this will be the only supported way to build QUDA so we encourage you to give it a try.

## Obtaining cmake

To build quda with cmake you need to have cmake 2.8.0 or later.
Try
```
cmake --version
```
to make sure you have cmake and your version is recent enough.

If you don't have cmake or your version is too old:
* On many systems using the module system (like Titan at ORNL, BlueWaters, ...) you can get a recent enough module for cmake.
* Ask your admin to install cmake on your preferred machine (**prefered**)
* Get cmake from <https://cmake.org/download/>. The site offers precompiled binaries or you can build cmake from the source.

## Steps to build QUDA with cmake

It is recommend to build QUDA in a separate folder (_out-of_source_). This has the advantage that you don't need to have different copies of QUDA on your disk to build separate configurations (e.g. for different GPU architectures) or need to trigger a full rebuild in your local QUDA copy to build it for a different GPU.

After downloading QUDA from github create a build directory (name is arbitrary - here we use build):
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

_to be continued_

