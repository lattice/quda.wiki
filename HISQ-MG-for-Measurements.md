**This page is a WIP.**

At the time of writing, HISQ MG can be used through MILC in `ks_spectrum_hisq` by using the following branches of MILC and QUDA:

* QUDA: `feature/milc-interface-hisq-mg`
* MILC: Repository [https://github.com/weinbe2/milc_qcd/](https://github.com/weinbe2/milc_qcd/), branch `feature/staggMG`

As a top-level remark, HISQ MG tends to break down (i.e., not converge) for beta < 6.5; finer is better. Depending on tuning HISQ MG tends to break even relative to double-half CG around the strange quark mass, with emphasis on "tends to."

## Building QUDA with HISQ MG

Building QUDA with HISQ MG support requires only a small modification from the standard build process. The current process is as follows:

```
QUDA_SRC=$DESIRED_QUDA_SOURCE_LOCATION
QUDA_BUILD=$DESIRED_QUDA_BUILD_LOCATION
USQCD_FLAGS="-DQUDA_DOWNLOAD_USQCD=ON"

pushd .
git clone https://github.com/lattice/quda $QUDA_SRC # clone QUDA to the desired directory
cd $QUDA_SRC
git checkout feature/milc-interface-hisq-mg # To be changed when the PR is merged into develop
cd $QUDA_BUILD
cmake -DQUDA_DIRAC_DEFAULT_OFF=ON -DQUDA_DIRAC_STAGGERED=ON -DQUDA_GPU_ARCH=sm_70 -DQUDA_GAUGE_ALG=ON -DQUDA_GAUGE_TOOLS=ON \
  $USQCD_FLAGS -DQUDA_QIO=ON -DQUDA_QMP=ON -DQUDA_MULTIGRID=ON -DQUDA_BUILD_SHAREDLIB=ON -DQUDA_TEX=OFF $QUDA_SRC
nice make -j
popd
```

Modify `$QUDA_SRC` and `$QUDA_BUILD` as appropriate, as well as `sm_70` depending on your target architecture. A few extra flags of note:

* `-DQUDA_MULTIGRID=ON` is what triggers building MG support. This increases the compile time.
* This build assumes you do _not_ have a local build of QMP and QIO. If you do have an existing compile, modify `$USQCD_FLAGS` to `-DQUDA_QIOHOME=$PATH_TO_QIO_INSTALL -DQUDA_LIMEHOME=$PATH_TO_QIO_INSTALL -DQUDA_QMPHOME=$PATH_TO_QMP_INSTALL`, where `$PATH_TO_QIO_INSTALL` and `$PATH_TO_QMP_INSTALL` are set appropriately.

## Building MILC with HISQ MG

_This section needs to be refined: it currently uses a "just works" `sed` hack to modify the MILC `Makefile`, which is bad._

At the time of writing, the MILC HISQ MG branch does not reside in the official MILC repository. This section reflects that and will be updated when it has been merged in.

```
QUDA_SRC=$DESIRED_QUDA_SOURCE_LOCATION
QUDA_BUILD=$DESIRED_QUDA_BUILD_LOCATION
USQCD_BUILD=${QUDA_BUILD}/usqcd

pushd .
git clone https://github.com/weinbe2/milc_qcd.git
cd milc_qcd
git checkout feature/staggMG
cd ks_spectrum
cp ../Makefile .

MY_CC=mpicc \
MY_CXX=mpicxx \
CUDA_HOME=${PATH_TO_CUDA} \
QUDA_HOME=${QUDA_SRC} \
WANTQUDA=true \
WANT_FN_CG_GPU=true \
WANT_FL_GPU=true \
WANT_GF_GPU=true \
WANT_FF_GPU=true \
WANT_MIXED_PRECISION_GPU=2 \
PRECISION=2 \
MPP=true \
OMP=true \
WANTQIO=true \
WANTQMP=true \
QIOPAR=${USQCD_BUILD} \
QMPPAR=${USQCD_BUILD} \
CGEOM="-DFIX_NODE_GEOM -DFIX_IONODE_GEOM" \
KSCGMULTI="-DKS_MULTICG=HYBRID -DMULTISOURCE -DMULTIGRID" \
make -j 1 ks_spectrum_hisq
```


## Modifying a MILC Measurement Input File for MG

(WIP)

