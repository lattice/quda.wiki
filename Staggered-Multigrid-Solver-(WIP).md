This page is made to be a work-in-progress on how to compile, test, and tune the `staggered_multigrid_invert_test` test routine, which currently resides in the `feature/multigrid-circlestag` branch:

```
git clone https://github.com/lattice/quda
cd quda
git checkout feature/multigrid-circlestag
```

# Compiling

This compile command assumes a machine with Volta GPUs---if you're running on a Pascal, etc, modify the `-DQUDA_GPU_ARCH` flag appropriately. It also assumes you want to take advantage of the automated USQCD software download and compile. (I hit some issues using that with OpenMPI 4.0.1, so I've also provided an alternative script below.)

This command assumes the source directory lives in the environment variable `${QUDA_SRC_DIRECTORY}`. 

```
cmake -DCMAKE_BUILD_TYPE=RELEASE -DQUDA_BUILD_SHAREDLIB=ON -DQUDA_DIRAC_DOMAIN_WALL=OFF \
-DQUDA_DIRAC_TWISTED_CLOVER=OFF -DQUDA_DIRAC_TWISTED_MASS=OFF \
-DQUDA_GPU_ARCH=sm_70 -DQUDA_QIO=ON -DQUDA_QMP=ON -DQUDA_DOWNLOAD_USQCD=ON \
-DQUDA_MULTIGRID=ON -DQUDA_LINK_HISQ=ON -DQUDA_MAX_MULTI_BLAS_N=6 ${QUDA_SRC_DIRECTORY}
```

Note that, for now, this doesn't disable Wilson-type fermions, for the sheer virtue that compiling staggered multigrid without Wilson-type fermions enabled just hasn't been tested yet. (The reason why this may make a difference is if something incidentally as a compile guard that shouldn't matter at this point.)

## Compiling with an explicit USQCD install

This command assumes the QMP and QIO install directories are stored in the environment variables `QMP_INSTALL` and `QIO_INSTALL`, respectively.

```
cmake -DCMAKE_BUILD_TYPE=RELEASE -DQUDA_BUILD_SHAREDLIB=ON -DQUDA_DIRAC_DOMAIN_WALL=OFF \
-DQUDA_DIRAC_TWISTED_CLOVER=OFF -DQUDA_DIRAC_TWISTED_MASS=OFF \
-DQUDA_GPU_ARCH=sm_70 -DQUDA_QIO=ON -DQUDA_QMP=ON \
-DQUDA_LIMEHOME=${QIO_INSTALL} -DQUDA_QIOHOME=${QIO_INSTALL} -DQUDA_QMPHOME=${QMP_INSTALL} \
-DQUDA_MULTIGRID=ON -DQUDA_LINK_HISQ=ON -DQUDA_MAX_MULTI_BLAS_N=6 ${QUDA_SRC_DIRECTORY}
```

