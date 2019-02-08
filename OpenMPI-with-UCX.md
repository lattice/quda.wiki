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