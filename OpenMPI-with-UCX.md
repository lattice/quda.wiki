Some working notes for the latest version of OpenMPI built on top of UCX.

Grab latest version of UCX from [here](https://github.com/openucx/ucx/releases).
```
./configure --prefix=${UCX_HOME} --disable-cma --with-cuda=${CUDA_HOME} --with-gdrcopy=${GDRCOPY_HOME}
make -j
(sudo) make install
```

Grab OpenMPI [4.0.0](https://www.open-mpi.org/software/ompi/v4.0/)
```
./configure --prefix=${OMPI_HOME} --enable-mpirun-prefix-by-default --with-cuda=${CUDA_HOME} --with-ucx=${UCX_HOME} --with-ucx-libdir=${UCX_HOME}/lib --enable-mpi-fortran=yes --disable-oshmem --with-pmix=internal
make -j
(sudo) make install
```

Options for mpirun
```
-x UCX_TLS=rc,sm,cuda_copy,cuda_ipc,gdr_copy
-x UCX_MEMTYPE_CACHE=n # disable pointer cache
```

At present using UCX with QUDA has a conflict since QUDA will open memory handles on the buffers for IPC, which then fails since UCX will try to create its own handles.  The solution for now is to disable CUDA IPC communication for OpenMPI, ~either through UCX by not including the `cuda_ipc` option to `UCX_TLS`~ or through QUDA (e.g., `QUDA_ENABLE_P2P=7`).

### Compiling and running QUDA's unit test for UCX testing

```
git clone https://github.com/lattice/quda.git
cd quda
git checkout feature/dwf-rewrite
mkdir ../build
cd ../build
cmake ../quda -DQUDA_DIRAC_DOMAIN_WALL=OFF -DQUDA_DIRAC_CLOVER=OFF -DQUDA_DIRAC_TWISTED_MASS=OFF -DQUDA_DIRAC_STAGGERED=OFF -DQUDA_DIRAC_TWISTED_CLOVER=OFF -DQUDA_MPI=ON -DQUDA_BUILD_SHAREDLIB=ON 
make -j # wait a long time to build
```

The main test to use for testing CUDA-aware MPI with QUDA is `dslash_ctest`.  This can be run with something like
```
mpirun -np 3 tests/dslash_ctest --dim 4 6 8 10 --gridsize 1 1 1 3
```
This will run on 3 GPUs, assigning a local volume of 4x6x8x10 per GPU, on a process grid of size 1x1x1x3.  The multiple of the process grid must match the number of processes passes to mpirun.

### What works and what doesn't

**Works but warning**

```
QUDA_ENABLE_GDR=1 QUDA_ENABLE_P2P=0 mpirun -np 3 -x UCX_TLS=sm,cuda_ipc tests/dslash_ctest --gridsize 1 1 1 3 --dim 4 6 8 10
```
`select.c:406  UCX  ERROR no copy across memory types transport to <no debug data>: Unsupported operation`

**Immediate crash and burn on first communication**

```
QUDA_ENABLE_GDR=1 QUDA_ENABLE_P2P=0 mpirun -np 3 -x UCX_TLS=sm,cuda_copy tests/dslash_ctest --gridsize 1 1 1 3 --dim 4 6 8 10
```
[nvsocal2:12651:0:12651] Caught signal 11 (Segmentation fault: invalid permissions for mapped object at address 0x7f813b3a3c40)
