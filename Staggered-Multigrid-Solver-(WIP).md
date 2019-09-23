This page is made to be a work-in-progress on how to compile, test, and tune the `staggered_multigrid_invert_test` test routine, which currently resides in the `feature/multigrid-circlestag` branch. 

## Compiling

`cmake -DCMAKE_BUILD_TYPE=RELEASE -DQUDA_BUILD_SHAREDLIB=ON -DQUDA_DIRAC_DOMAIN_WALL=OFF -DQUDA_DIRAC_TWISTED_CLOVER=OFF -DQUDA_DIRAC_TWISTED_MASS=OFF -DQUDA_GPU_ARCH=sm_70 -DQUDA_DOWNLOAD_USQCD=ON -DQUDA_MULTIGRID=ON -DQUDA_LINK_HISQ=ON -DQUDA_MAX_MULTI_BLAS_N=6 ../../src/quda-feature-multigrid-circlestag/quda/`

Note that, for now, this doesn't disable Wilson-type fermions, for the sheer virtue that this just hasn't been tested yet.