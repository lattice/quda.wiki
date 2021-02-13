# Chroma with QUDA support

Chroma can use GPUs with QUDA in two different flavors. 

1. **Chroma with QDP++** and QUDA offload for inversions 
2. **Chroma with QDPJIT** for full GPU offload and QUDA for inversions

Which version is optimal depends on the workload. For HMC workloads the QDPJIT version is usually preferable as otherwise the parts remaining on the CPU cause a significant slowdown.


# Building Chroma with QUDA

Both version have a few dependencies required for building in common and differ in other parts. In any case we assume that you have

* MPI
* CMake (You can get a recent version from https://cmake.org/download/. The _.tar.gz_ binary distribution unpacks in your home on linux and does not require you to build anything)
* CUDA
* autotools

available on your system.

In addition to above packages you will need

* Chroma https://github.com/JeffersonLab/chroma
* QUDA https://github.com/lattice/quda/
* QMP https://github.com/usqcd-software/qmp
* libxml2 https://github.com/GNOME/libxml2 

Note that not all versions are compatible, so please check the versions specified later.

## Manual build

For the **QDP++ version** you will also need 

* QDP++ https://github.com/usqcd-software/qdpxx

and for the **QDPJIT version** you will need
* LLVM https://llvm.org and https://github.com/llvm/llvm-project/ **(You need to compile this yourself, a pre-built binary is not sufficient)** 
* QDPJIT https://github.com/JeffersonLab/qdp-jit

You can get the dependencies (using shallow git clones to save bandwidth) like:

```sh
# common
git clone --branch devel https://github.com/JeffersonLab/chroma.git
git clone --branch develop https://github.com/lattice/quda.git
git clone --branch qmp2-5-2  https://github.com/usqcd-software/qmp.git
git clone --depth 1 --branch master https://github.com/GNOME/libxml2.git

# for QDP++ version
git clone --branch qdp1-46-0 https://github.com/usqcd-software/qdpxx.git
https://github.com/JeffersonLab/chroma.git

# for QDPJIT version
git clone --depth 1 --branch llvmorg-11.0.0 https://github.com/llvm/llvm-project.git
git clone --branch devel https://github.com/JeffersonLab/qdp-jit.git

```

Note that for QUDA, Chroma and QDPJIT this will check out the latest develop branch. This might occasionally not be a stable combination. The following git commits have provided a working build with the tags already given above for the other packages:
```
Chroma:   b65cb0ee475eb93b918b6c1f797bc819e6b4ebf2
QUDA:     aa7cad2101efd66c7506faf7d26fe8ae080eccac
QDPJIT:   52960068547f88cc9aaad99a5a19262f9e7d2cc4
```

You can check these out by using (in the corresponding src directory)
```
git checkout <commit-id>
```

## Experimental automated build with cmake

To simplify the build process there is an _experimental_ CMake script that automates getting the source and building Chroma for the QDPJIT as well as the QDPXX version.

**NOTE that CMake 3.19+ is required** Get it from https://cmake.org/download/. There is no need to build it yourself, you can just place unpack the _tar.gz_ binary package in your home directory and make sure it is included in your `PATH`.

To use it download the [CMakeLists.txt](https://gist.github.com/mathiaswagner/b3a9f411354036044add7545a86e45b6) and place it in a clean directory.

Then simply call
```
cmake -DCHROMABUILD_QDPJIT=ON -DCHROMABUILD_QUDA_GPU_ARCH=sm_70.
```
in that directory.

The two most important options as included above are:
* `CHROMABUILD_QDPJIT` whether to build the QDPJIT (`ON`) or QDPXX (`OFF`) version of Chroma
* `CHROMABUILD_QUDA_GPU_ARCH` the gpu architecture you are building for (`sm_60`, `sm_70` or `sm_80` for Pascal, Volta or Ampere, respectively.)

Note that you can also change these options using `ccmake` later.

The CXX, CUDACXX, CC and MPI compilers and directories are selected by standard cmake logics. By default cmake will select whatever is in your PATH first. To specify non-default versions and flags please set the [environment variables](https://cmake.org/cmake/help/latest/manual/cmake-env-variables.7.html#id4)
* `CC` / `CFLAGS`
* `CXX` / `CXXFLAGS`
* `CUDACXX` 
**before** the initial cmake run. 

Note that you can also change flags later using `ccmake` and modifying the corresponding [cmake variables](https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_FLAGS.html). 

For MPI please refer to the documentation of [FindMPI](https://cmake.org/cmake/help/latest/module/FindMPI.html)

Once cmake finished you can build the selected Chroma version by running
```
make -j <N>
```
where `N` should be roughly 1-1.5x the number of cores in your system. Note that building Chroma and all dependencies will take a significant amount of time, in particular for the QDPJIT version.

The build versions of Chroma can then be found in the directories
* `QDPJIT_sm_<xy>/bin` for the QDPJIT version and
* `QDP_sm_<xy>/bin` for the QDPXX version.

In both cases the `sm_<xy>` corresponds to the gpu architecture selected using `CHROMABUILD_QUDA_GPU_ARCH`.
Installing the binaries in a different location is currently not supported and recommended.

**NOTE** You can build both, the QDPJIT and QDPXX versions, in the same directory. After completing the first build just run `cmake` again selecting the other option or toggle `CHROMABUILD_QDPJIT` using ccmake and build again.




***
OLD stuff
***

TODO Include details of setting 
* `<FermAct>` from `CLOVER/SEOPREC_CLOVER`
* `<AsymmetricLinop>` `true/false`

as needed for whether we are doing asymmetric or symmetric preconditioning.


### Using QMP 

With [QMP-2.5.1](https://github.com/usqcd-software/qmp) and above, users can control the logical topology, helping improve inter/intra node layout.  In addition to the regular QMP args (-geom x y z t), one can now also pass two new args, for example:

```bash
chroma -geom/qmp-geom x y z t -qmp-logic-map 3 2 1 0 -qmp-alloc-map 3 2 1 0
```

Where the above invocation would result in the time dimension running fastest with the x dimension running slowest.