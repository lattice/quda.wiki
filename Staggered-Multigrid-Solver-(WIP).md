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
cmake -DCMAKE_BUILD_TYPE=RELEASE -DQUDA_BUILD_SHAREDLIB=ON -DQUDA_DIRAC_WILSON=ON \
-DQUDA_DIRAC_DOMAIN_WALL=OFF -DQUDA_DIRAC_TWISTED_CLOVER=OFF -DQUDA_DIRAC_TWISTED_MASS=OFF \
-DQUDA_GPU_ARCH=sm_70 -DQUDA_QIO=ON -DQUDA_QMP=ON -DQUDA_DOWNLOAD_USQCD=ON \
-DQUDA_MULTIGRID=ON -DQUDA_LINK_HISQ=ON -DQUDA_MAX_MULTI_BLAS_N=6 ${QUDA_SRC_DIRECTORY}
```

Note that, for now, this doesn't disable Wilson-type fermions, for the sheer virtue that compiling staggered multigrid without Wilson-type fermions enabled just hasn't been tested yet. (The reason why this may make a difference is if something incidentally as a compile guard that shouldn't matter at this point.)

## Compiling with an explicit USQCD install

This command assumes the QMP and QIO install directories are stored in the environment variables `QMP_INSTALL` and `QIO_INSTALL`, respectively.

```
cmake -DCMAKE_BUILD_TYPE=RELEASE -DQUDA_BUILD_SHAREDLIB=ON -DQUDA_DIRAC_WILSON=ON \
-DQUDA_DIRAC_DOMAIN_WALL=OFF -DQUDA_DIRAC_TWISTED_CLOVER=OFF -DQUDA_DIRAC_TWISTED_MASS=OFF \
-DQUDA_GPU_ARCH=sm_70 -DQUDA_QIO=ON -DQUDA_QMP=ON \
-DQUDA_LIMEHOME=${QIO_INSTALL} -DQUDA_QIOHOME=${QIO_INSTALL} -DQUDA_QMPHOME=${QMP_INSTALL} \
-DQUDA_MULTIGRID=ON -DQUDA_LINK_HISQ=ON -DQUDA_MAX_MULTI_BLAS_N=6 ${QUDA_SRC_DIRECTORY}
```

# Running

## Command without deflation on the coarsest level

In practice, there are plenty of values that are best kept fixed. Values that need to be tuned are given environment variables in the command and then discussed below.

```
./staggered_multigrid_invert_test --dim ${LOCAL_DIM} --gridsize ${GRIDSIZE} --verbosity verbose --nsrc 1 \
--dslash-type asqtad --solve-type direct --compute-fat-long true \
--load-gauge ${GAUGE_PATH} --mass ${MASS} --tadpole-coeff ${TADPOLE_COEFF} \
--prec double --prec-sloppy single --prec-precondition half --prec-null half --mg-smoother-halo-prec single \
--recon 13 --recon-sloppy 13 --recon-precondition 9 \
--mg-levels 4 --mg-coarse-solve-type 0 direct \
--mg-block-size 0 2 2 2 2 --mg-nvec 0 24 \
--mg-smoother-solve-type 0 direct --mg-smoother 0 ca-gcr --mg-nu-pre 0 0 --mg-nu-post 0 8 --mg-smoother-tol 0 1e-10  \
--mg-coarse-solve-type 1 direct-pc --mg-coarse-solver-tol 1 5e-2 \
--mg-coarse-solver-maxiter 1 16 --mg-coarse-solver 1 gcr \
--mg-setup-inv 1 cgnr --mg-setup-maxiter 1 1000 --mg-setup-tol 1 1e-5 \
--mg-block-size 1 ${FIRST_AGGREGATE} --mg-nvec 1 64 --mg-n-block-ortho 1 2 \
--mg-smoother-solve-type 1 direct-pc --mg-smoother 1 ca-gcr --mg-nu-pre 1 0 --mg-nu-post 1 2 --mg-smoother-tol 1 1e-10 \
--mg-coarse-solve-type 2 direct-pc --mg-coarse-solver-tol 2 0.25 \
--mg-coarse-solver-maxiter 2 16   --mg-coarse-solver 2 gcr \
--mg-setup-inv 2 cgnr --mg-setup-maxiter 1 1000 --mg-setup-tol 1 1e-5 \
--mg-block-size 2 ${SECOND_AGGREGATE} --mg-nvec 2 96 --mg-n-block-ortho 2 2 \
--mg-smoother-solve-type 2 direct-pc --mg-smoother 2 ca-gcr --mg-nu-pre 2 0 --mg-nu-post 2 2 --mg-smoother-tol 2 1e-10 \
--mg-coarse-solve-type 3 direct-pc --mg-coarse-solver-tol 3 2e-2 \
--mg-coarse-solver-maxiter 3 1024   --mg-coarse-solver 3 cgnr
```