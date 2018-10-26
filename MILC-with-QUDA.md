These instructions are intended to be a quick start guide to getting MILC running with GPUs using the QUDA library.

### Obtaining and configuring QUDA

You can obtain QUDA using the following:
```
git clone https://github.com/lattice/quda.git
```
The current master branch of QUDA is known to work with QUDA, however, at the moment it is recommended that you use the `develop` branch which contains further improvements that have been merged into the master branch.  The current head version of MILC is known to work this.
```
cd quda
git checkout develop 
```

In case you run into any issues with the current `develop` branch try
```
git checkout master
```
to use the latest released version.

QUDA uses configure to set makefile options.  For running the `su3_rhmc_hisq` test that is commonly used in MILC, you should use the following options
```
./configure --with-cuda=PATH_TO_CUDA --enable-gpu-arch=sm_35 --enable-multi-gpu --with-mpi=PATH_TO_MPI CC=mpicc CXX=mpicxx --disable-wilson-dirac --disable-clover-dirac --disable-domain-wall-dirac --disable-twisted-mass-dirac --enable-hisq-fatlink --enable-gauge-force --enable-hisq-force
```
Here we are setting the the GPU architecture to `sm_35` which corresponds to Kepler K20 / K40 / K80.  For Maxwell M6000 / M40 `sm_52` should be used.

Then finally to build QUDA, you should use a parallel build as QUDA can take a long time to build,
```
make -j N,
```
where `N` is the number of cores / threads that the compilation node has.

### Obtaining and compiling MILC

For use with QUDA we recommend the present head version of MILC.  This enables the maximum benefit of QUDA acceleration
```
git clone https://github.com/milc-qcd/milc_qcd.git
```
Compiling MILC to enable QUDA support requires some manual makefile editing.  Assuming that the desired target is the `su3_rhmc_hisq` application, you should copy the Makefile in the root directory into the ks_impr_rhmc directory
```
cd milc_qcd
cp Makefile ks_imp_rhmc
cd ks_imp_rhmc
```
Open up your favourite editor and set the following options (line numbers may change if MILC changes the Makefile):
```
MPP = true # (line 22) this enables multi-process (MPI) support 
CC = mpicc # (line 37) if not using mpicc set to your favourite C99-compliant compiler
WANTQUDA    = true (line 232 enables QUDA acceleration)
WANT_CL_BCG_GPU = #true (line 233 leave this commented out)
WANT_FN_CG_GPU = true # (line 234 offload of linear solver to QUDA) 
WANT_FL_GPU = true # (line 235 offload of fat-link computation to QUDA ** see Debugging below **)
WANT_FF_GPU = true # (line 236 offload of fermion force to QUDA)
WANT_GF_GPU = true # (line 237 offload of gauge force to QUDA)
QUDA_HOME = ${HOME}/quda # (line 241 set to location of QUDA library)
CUDA_HOME = /usr/local/cuda # (line 245 set to location of CUDA toolkit)
LD = mpicxx # (line 289 - since QUDA is a C++ library, the linking should be done with a C++ compiler)
```
With these changes made, compiling MILC should be simply a case of the following to generate the executable.
```
make su3_rhmc_hisq
```
Thankfully MILC takes a lot less time to compile than QUDA :smile: 

### Running MILC with QUDA

Typically, running MILC with QUDA is exactly like running MILC without QUDA.  There is a one-to-one mapping between the number of GPUs and the number of MPI processes in the system.  Typically, the CUDA Multi-Process Service (MPS) should not be enabled as this will only decrease performance.

For guidelines in how to improve strong scaling performance (fixed problem size as the number of GPUs is increased) you can refer to these pages [quick-start](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide) and [multi-gpu](https://github.com/lattice/quda/wiki/QUDA-multi-GPU-Running-Tips).  

In summary though:
* You should not enable GPUDirect support as enabling does not yet improve performance (yet).
* Set the following environment variable: `export CUDA_DEVICE_MAX_CONNECTIONS=1`
* Set a location for QUDA to write out its autotuning cache: e.g., `export QUDA_RESOURCE_PATH=/tmp`.  On the first run QUDA will dump the kernel launch parameters here, for use in later runs.  Thus to get optimum performance you should do first a tuning run, and then do a benchmarking run afterwards.
* Use `nvidia-smi` to increase the GPU clock speed.  
  * For a K40, you should set the application clocks to maximum (`nvidia-smi -ac 3004,875`)
  * On a K80, in general optimum performance is obtained when disabling autoboost (`nvidia-smi --auto-boost-default=DISABLED`), and setting the clock speed to ~750 MHz (`nvidia-smi -ac 2505,745`)

Lastly, by default MILC will attempt to split the problem between processes in order to minimize the surface to volume ration of the local problem size.  This is in general a good thing to do, however, it favours partitioning the fastest running X dimension rather than that slowest running T dimension first.  This is typically bad for running on GPU since it leads to strided memory accesses when doing the X-face halo update.  The process grid topology can be set manually making it easy to override this behaviour.  This optimization is at the level of the final few percent, so should be considered as a final tuning step.  Without it you will get most of the performance.

To do this, use the command-line option
```
-geom MX MY MZ MT
```
to specify a partitioning of the X axis in `MX` equal segments, the Y axis into `MY` segments, etc.  So, for example, with a lattice size 32x32x32x64 and 8 MPI ranks the command
```
mpirun -np 8 ./su3_rhmc_hisq -geom 1 1 2 4 ...(other options)
```
would result in local volumes of 32x32x16x16 on a 1x1x2x4 grid of virtual processors.  Without this additional flag, the process topology would default to local problem size `16x16x32x32` (partitioning in T first since it has length 64, then split from the X dimension upwards) which leads to strided memory accesses.

If you have compiled your code with the SciDAC QMP package, use `-qmp-geom` instead of `-geom`.

### Using QMP 

With [QMP-2.5.1](https://github.com/usqcd-software/qmp) commit `8af923d97149caae8b45c569c3ee1bbb2585afbd` and beyond, users can control the logical topology, helping improve inter/intra node layout.  This is already enabled in Chroma and will be enabled in a patch to MILC coming soon.  In addition to the regular QMP args (-geom x y z t), one can now also pass two new args, for example:

```chroma/milc_su3_rhmc_hisq -geom/qmp-geom x y z t -qmp-logic-map 3 2 1 0 -qmp-alloc-map 3 2 1 0```