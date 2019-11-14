# Welcome to the QUDA wiki!

## Building QUDA

The following pages give information on QUDA's build system and dependencies
* [[QUDA Quick Start Guide]]
    1. [Installation](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#installation)
    2. [Internal Testing](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#internal-tests)
    3. [Kernel Autotuning](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#kernel-autotuning)
    4. [Debugging](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#debugging)
* [[QUDA Build With CMake]] _(for QUDA >= 0.8)_
    1. [QUDA and CMake](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#debugging)
    2. [Obtaining CMake](https://github.com/lattice/quda/wiki/QUDA-Build-With-CMake#obtaining-cmake)
    3. [Building QUDA using CMake](https://github.com/lattice/quda/wiki/QUDA-Build-With-CMake#building-quda-using-cmake)
    4. [Reducing QUDA build time](https://github.com/lattice/quda/wiki/QUDA-Build-With-CMake#reducing-qudas-build-time)
    5. [QUDA and Intel Compilers](https://github.com/lattice/quda/wiki/QUDA-Build-With-CMake#building-with-intel-compilers)
* [[QUDA (Optional) Dependencies]]
    1. [ARPACK](https://github.com/lattice/quda/wiki/QUDA-%28Optional%29-Dependencies#arpack)
    2. [QIO and QMP](https://github.com/lattice/quda/wiki/QUDA-%28Optional%29-Dependencies#qio-and-qmp)
* [[QUDA Environment Variables]]

## Multi-GPU QUDA

These pages give information on how to build QUDA using MPI
* [[Multi GPU Support]]
    1. [Compiling for Multi-GPU](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#compiling-for-multi-gpu)
    2. [Running](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#running)
    3. [Running QUDA's Tests](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#running-qudas-tests)
    4. [Multi-GPU Emulation](https://github.com/lattice/quda/wiki/Multi-GPU-Support#multi-gpu-emulation)
    5. [Peer-to-peer Communication](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#peer-to-peer-communication)
    6. [GPU Direct RDMA and CUDA-aware MPI](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#gpu-direct-rdma-and-cuda-aware-mpi)
    7. [Maximizing GDR Performance](https://github.com/lattice/quda/wiki/Multi-GPU-Support#maximizing-gdr-performance)
    8. [Dependence on CUDA_DEVICE_MAX_CONNECTIONS](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#dependence-on-cuda_device_max_connections)
    9. [Low-level Details](https://github.com/lattice/quda/wiki/Multi-GPU-Support/low-level-details)
    10. [Dslash Policy Tuning](https://github.com/lattice/quda/wiki/Multi-GPU-Support#dslash-policy-tuning)
    11. [Dslash Component Benchmarking](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#dslash-component-benchmarking)
* [[Installing MVAPICH2 GDR]]
* [[QIO and QMP]]

## QUDA Solver Acceleration Strategies

QUDA has several features one can take advantage of to accelerate operator inversion. We list here some of the algorithms currently available.

* [[EigCG, GMRES-DR, and FGMRES-DR]]
    1. [EigCG](https://github.com/lattice/quda/wiki/EigCG%2C-GMRES-DR%2C-and-FGMRES-DR#eigcg)
    2. [GMRES-DR](https://github.com/lattice/quda/wiki/EigCG%2C-GMRES-DR%2C-and-FGMRES-DR#gmres-dr)
    3. [FGMRES-DR](https://github.com/lattice/quda/wiki/EigCG%2C-GMRES-DR%2C-and-FGMRES-DR#fgmres-dr)
* [[Multigrid Solver]]
    1. [Setting up the Multigrid solver](https://github.com/lattice/quda/wiki/Multigrid-Solver#setting-up-the-multigrid-solver)
    2. [Running the Multigrid solver](https://github.com/lattice/quda/wiki/Multigrid-Solver#running-the-multigrid-solver)
    3. [Example solve using Multigrid](https://github.com/lattice/quda/wiki/Multigrid-Solver#example)
    4. [Tuning the Multigrid solver](https://github.com/lattice/quda/wiki/Multigrid-Solver#tuning-the-multigrid-solver)
    5. [Multigrid with coarse grid deflation](https://github.com/lattice/quda/wiki/Multigrid-Solver#multigrid-inverter--lanczos)
* [[Staggered Multigrid Solver (WIP)]]
    1. [Compiling](https://github.com/lattice/quda/wiki/Staggered-Multigrid-Solver-%28WIP%29#compiling)
    2. [Running without deflation on the coarsest level](https://github.com/lattice/quda/wiki/Staggered-Multigrid-Solver-%28WIP%29#running-wout-deflation-on-the-coarsest-level)
    3. [Running with CG](https://github.com/lattice/quda/wiki/Staggered-Multigrid-Solver-%28WIP%29#running-with-cg)    
* [[Thick Restarted Eigensolver]]
    1. [Chebyshev Acceleration](https://github.com/lattice/quda/wiki/Thick-Restarted-eigensolver#polynomial-acceleration)
    2. [Staggered Eigensolver](https://github.com/lattice/quda/wiki/Thick-Restarted-eigensolver#staggered-eigensolver)
    3. [Initial Guess Deflation](https://github.com/lattice/quda/wiki/Thick-Restarted-eigensolver#initial-guess-deflation)
    4. [ARPACK Interafce](https://github.com/lattice/quda/wiki/Thick-Restarted-eigensolver#arpack-interafce)
    5. [Memory Saving Ritz Rotations](https://github.com/lattice/quda/wiki/Thick-Restarted-eigensolver#memory-saving-ritz-rotations)

QUDA also offers the option to use mixed precision in its solvers
[[Mixed Precision]]

Below we have included some case studies, designed to be guides on how to get the most out of QUDA solvers for different use cases. 

* [[Solver Case Studies]]
    1. [[Wilson multigrid]]
    2. [[Twisted-clover deflated multigrid]]
    3. [[HISQ mixed-precision deflation]]
    4. [[Möbius mixed-precision deflation]] 

Miscellaneous features

* [[Clover]]
* [[Heatbath]]
* [[HISQ Stencil]]

## Using QUDA In Your LQCD applications

* [[MILC with QUDA]]
    1. [Compiling QUDA](https://github.com/lattice/quda/wiki/MILC-with-QUDA#obtaining-and-compiling-quda)
    2. [Compiling MILC](https://github.com/lattice/quda/wiki/MILC-with-QUDA#obtaining-and-compiling-milc)
    3. [Running](https://github.com/lattice/quda/wiki/MILC-with-QUDA#running-milc-with-quda)
    4. [Performance Tuning](https://github.com/lattice/quda/wiki/MILC-with-QUDA#performance-tuning)
    5. [NERSC MILC Benchmarks](https://github.com/lattice/quda/wiki/Running-the-NERSC-MILC-Benchmarks)
* [[Chroma with QUDA]]
* [[QUDA Interface]]
* [[QUDA Parameter Structures]]
* [[QUDA Data Structures And Types]]
* [[Best Practices]]

## QUDA Development

### Hacking QUDA
* [[Updating the QUDA Interface]]
* [[Adding new QUDA features]]
* [[Writing QUDA Kernels]]
* [[Checking that new QUDA features preserve Dslash behavior]]
* [[Adding new Nc to Multigrid]]
* [[Using clang-format for QUDA code]]

### Resources

* [[QUDA Development model]] Some Rules and Best Practices for writing code and use of git
* [[QUDA Release Procedure]]
* [[QUDA Release Testing]]
* [[QUDA Debugging]]
* [[Timing QUDA build]]


### QUDA calls

* [[QUDA calls]]

## CodeFests
*[CodeFest 3](https://github.com/lattice/quda/wiki/CodeFest-3-Agenda)

*[[CodeFest 5]]

*[[CodeFest Jlab January 2018]]

[New Interface Planning](https://github.com/lattice/quda/wiki/New-Interface-Planning)

## Miscellaneous

[Algorithm Ideas](https://github.com/lattice/quda/wiki/Algorithm-Ideas)