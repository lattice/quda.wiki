## Building QUDA

The following pages give information on QUDA's build system and dependencies
* [[QUDA Quick Start Guide]]
    1. [Installation](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#installation)
    2. [Internal Testing](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#internal-tests)
    3. [Kernel Autotuning](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#kernel-autotuning)
    4. [Debugging](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#debugging)
    5. [Manually Running Basic Tests](https://github.com/lattice/quda/wiki/Running-some-internal-tests-(blas,-dslash,-invert))
    
* [[QUDA Build With CMake]]
    1. [QUDA and CMake](https://github.com/lattice/quda/wiki/QUDA-Quick-Start-Guide#debugging)
    2. [Obtaining CMake](https://github.com/lattice/quda/wiki/QUDA-Build-With-CMake#obtaining-cmake)
    3. [Building QUDA using CMake](https://github.com/lattice/quda/wiki/QUDA-Build-With-CMake#building-quda-using-cmake)
    4. [Reducing QUDA build time](https://github.com/lattice/quda/wiki/QUDA-Build-With-CMake#reducing-qudas-build-time)
    5. [Building QUDA with clang-cuda](https://github.com/lattice/quda/wiki/QUDA-Build-With-CMake#building-quda-with-clang-as-cuda-compiler)
    6. [Building QUDA with HIP/ROCm](https://github.com/lattice/quda/wiki/Building-QUDA-With-HIP)
* [[QUDA (Optional) Dependencies]]
    1. [ARPACK](https://github.com/lattice/quda/wiki/QUDA-%28Optional%29-Dependencies#arpack)
    2. [OpenBLAS](https://github.com/lattice/quda/wiki/QUDA-%28Optional%29-Dependencies#openblas)
    3. [QIO and QMP](https://github.com/lattice/quda/wiki/QUDA-%28Optional%29-Dependencies#qio-and-qmp)
* [[QUDA Environment Variables]]

## Multi-GPU QUDA

These pages give information on how to build QUDA using MPI, including some machine-specific instructions
* [[Multi GPU Support]]
    1. [Compiling for Multi-GPU](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#compiling-for-multi-gpu)
    2. [Running](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#running)
    3. [Running QUDA's Tests](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#running-qudas-tests)
    4. [Multi-GPU Emulation](https://github.com/lattice/quda/wiki/Multi-GPU-Support#multi-gpu-emulation)
    5. [Peer-to-peer Communication](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#peer-to-peer-communication)
    6. [Testing with P2P Islands](https://github.com/lattice/quda/wiki/Multi-GPU-Support#testing-with-p2p-islands)
    7. [GPU Direct RDMA and CUDA-aware MPI](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#gpu-direct-rdma-and-cuda-aware-mpi)
    8. [Maximizing GDR Performance](https://github.com/lattice/quda/wiki/Multi-GPU-Support#maximizing-gdr-performance)
    9. [Dependence on CUDA_DEVICE_MAX_CONNECTIONS](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#dependence-on-cuda_device_max_connections)
    10. [Low-level Details](https://github.com/lattice/quda/wiki/Multi-GPU-Support/low-level-details)
    11. [Dslash Policy Tuning](https://github.com/lattice/quda/wiki/Multi-GPU-Support#dslash-policy-tuning)
    12. [Dslash Component Benchmarking](https://github.com/lattice/quda/wiki/Multi-GPU-Support/#dslash-component-benchmarking)
* [[Installing MVAPICH2 GDR]]
* [[QIO and QMP]]
   1. [Loading and Saving Gauge Fields](https://github.com/lattice/quda/wiki/QIO-and-QMP#loading-and-saving-gauge-fields)
   2. [Loading and Saving Vector Fields](https://github.com/lattice/quda/wiki/QIO-and-QMP#loading-and-saving-vector-fields)
   3. [Notes on `PARTFILE`](https://github.com/lattice/quda/wiki/QIO-and-QMP#notes-on-partfile)
   4. [Notes on MG](https://github.com/lattice/quda/wiki/QIO-and-QMP#notes-on-mg)
* [[QUDA on Perlmutter]]
* [[ QUDA on Summit]]
* [QUDA and NVSHMEM](https://github.com/lattice/quda/wiki/Multi-GPU-with-NVSHMEM)
    1. [NVSHMEM on Summit](https://github.com/lattice/quda/wiki/Multi-GPU-with-NVSHMEM#nvshmem-on-summit)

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
* [[Staggered Multigrid Solver]]
    1. [Compiling](https://github.com/lattice/quda/wiki/Staggered-Multigrid-Solver#compiling)
    2. [Running without deflation on the coarsest level](https://github.com/lattice/quda/wiki/Staggered-Multigrid-Solver#running-wout-deflation-on-the-coarsest-level)
    3. [Running with deflation on the coarsest level](https://github.com/lattice/quda/wiki/Staggered-Multigrid-Solver#running-with-deflation-on-the-coarsest-level)
    4. [Running with CG](https://github.com/lattice/quda/wiki/Staggered-Multigrid-Solver#running-with-cg)    
* [[QUDA's eigensolvers]]
    1. [Thick Restarted Lanczos Eigensolver](https://github.com/lattice/quda/wiki/QUDA%27s-eigensolvers#thick-restarted-lanczos-eigensolver)
        + [Chebyshev Acceleration](https://github.com/lattice/quda/wiki/QUDA's-eigensolvers#polynomial-acceleration)
        + [Staggered Eigensolver](https://github.com/lattice/quda/wiki/QUDA's-eigensolvers#staggered-eigensolver)
    2. [Implictly Restarted Arnoldi Eigensolver](https://github.com/lattice/quda/wiki/QUDA%27s-eigensolvers#implicitly-restarted-arnoldi-eigensolver)
    3. [Eigensolver Features](https://github.com/lattice/quda/wiki/QUDA%27s-eigensolvers#eigensolver-features)
        + [Observing Coarse Grid Spectra](https://github.com/lattice/quda/wiki/QUDA's-eigensolvers#observing-complex-coarse-grid-spectra)
        + [Initial Guess Deflation](https://github.com/lattice/quda/wiki/QUDA's-eigensolvers#initial-guess-deflation)
        + [Computing the Gamma5 Hermitian Spectrum](https://github.com/lattice/quda/wiki/QUDA%27s-eigensolvers#computing-the-gamma5-hermitian-spectrum)
        + [Memory Saving Ritz Rotations](https://github.com/lattice/quda/wiki/QUDA's-eigensolvers#memory-saving-ritz-rotations)
        + [ARPACK Interface](https://github.com/lattice/quda/wiki/QUDA's-eigensolvers#arpack-interafce)
    4. [3-d Laplace Thick Restarted Lanczos Eigensolver](https://github.com/lattice/quda/wiki/3d-Laplace-TRLM-Eigensolver)

* [[Eigenspace Tracking]]
    1. [When to use it](https://github.com/lattice/quda/wiki/Eigenspace-Tracking#when-to-use-it)
    2. [How it works](https://github.com/lattice/quda/wiki/Eigenspace-Tracking#how-it-works)
    3. [CLI parameters](https://github.com/lattice/quda/wiki/Eigenspace-Tracking#cli-parameters)
    4. [Example invocation](https://github.com/lattice/quda/wiki/Eigenspace-Tracking#example-invocation)
    5. [Results: 24x48 Wilson HMC at light mass](https://github.com/lattice/quda/wiki/Eigenspace-Tracking#results-24x48-wilson-hmc-at-light-mass)
    6. [Limitations and when it does not help](https://github.com/lattice/quda/wiki/Eigenspace-Tracking#limitations-and-when-it-does-not-help)

* [Preconditioning](https://github.com/lattice/quda/wiki/Preconditioning)

* [Split Grid](https://github.com/lattice/quda/wiki/Split-Grid)

QUDA also offers the option to use mixed precision in its solvers
[[Mixed Precision]]

## QUDA Gauge Algorithms and Utilities

QUDA offers a variety of pure SU(3) gauge algorithms and utilities that are needed for LQCD studies.

* [[Gauge Measurements]]
    1. [Plaquette and Rectangle](https://github.com/lattice/quda/wiki/Gauge-Measurements#plaquette-and-rectangle)
    2. [Clover Energy](https://github.com/lattice/quda/wiki/Gauge-Measurements#clover-energy)
    3. [Topological Charge and Density](https://github.com/lattice/quda/wiki/Gauge-Measurements#topological-charge-and-density)
    4. [Polyakov Loop](https://github.com/lattice/quda/wiki/Gauge-Measurements#polyakov-loop)
    5. [Custom Gauge Loop Traces](https://github.com/lattice/quda/wiki/Gauge-Measurements#custom-gauge-loop-traces)
* [[Gauge Smearing]]
    1. [APE smearing](https://github.com/lattice/quda/wiki/Gauge-Smearing#APE-smearing)
    2. [Stout and Over-Improved Stout smearing](https://github.com/lattice/quda/wiki/Gauge-Smearing#stout-gauge-smearing)
    3. [Wilson and Symanzik Flow](https://github.com/lattice/quda/wiki/Gauge-Smearing#wilson-and-symazik-flow)
* [[Gauge Fixing]]
    1. Over-Improved
    2. Steepest Descent FFT
* [[Heatbath]]
* [[HMC Utilities]] *(development tool — Wilson only, not production-ready; see page for scope)*
    1. [What is provided](https://github.com/lattice/quda/wiki/HMC-Utilities#what-is-provided)
    2. [Test-suite coverage](https://github.com/lattice/quda/wiki/HMC-Utilities#test-suite-coverage)
    3. [CLI parameters](https://github.com/lattice/quda/wiki/HMC-Utilities#cli-parameters)
    4. [Example invocations](https://github.com/lattice/quda/wiki/HMC-Utilities#example-invocations)
    5. [Saved gauges and checkpoints](https://github.com/lattice/quda/wiki/HMC-Utilities#saved-gauges-and-checkpoints)
    6. [What this is *not*](https://github.com/lattice/quda/wiki/HMC-Utilities#what-this-is-not)

## Fermionic Algorithms and Utilities

* [[Fermionic Flow]]

## QUDA Interfaces to cuBLAS
* [Batched GEMMs](https://github.com/lattice/quda/wiki/QUDA's-cuBLAS-interface#blasluinvquda)
* [Batched LU solver](https://github.com/lattice/quda/wiki/QUDA's-cuBLAS-interface#blasgemmquda)

## Using QUDA In Your LQCD applications

* [[Clover Fermions]]
* [[MILC with QUDA]]
    1. [Compiling QUDA](https://github.com/lattice/quda/wiki/MILC-with-QUDA#obtaining-and-compiling-quda)
    2. [Compiling MILC](https://github.com/lattice/quda/wiki/MILC-with-QUDA#obtaining-and-compiling-milc)
    3. [Running](https://github.com/lattice/quda/wiki/MILC-with-QUDA#running-milc-with-quda)
    4. [Performance Tuning](https://github.com/lattice/quda/wiki/MILC-with-QUDA#performance-tuning)
    5. [Compiling MILC with the QUDA 1.0.x Release Branch](https://github.com/lattice/quda/wiki/MILC-with-QUDA#compiling-milc-with-the-quda-10x-release-branch)
    6. [NERSC MILC Benchmarks](https://github.com/lattice/quda/wiki/Running-the-NERSC-MILC-Benchmarks)
    7. [HISQ MG for Measurements](https://github.com/lattice/quda/wiki/HISQ-MG-for-Measurements)
* [[Chroma with QUDA]]
* [[CPS with QUDA]]
* [[OpenQxD with QUDA]]
* [[QUDA Interface]]
* [[QUDA Parameter Structures]]
* [[QUDA Data Structures And Types]]
* [[Best Practices]]

## QUDA Development
### Contributing to QUDA
* [[Updating the QUDA Interface]]
* [[Adding new QUDA features]]
* [[Writing QUDA Kernels]]
* [[Checking that new QUDA features preserve Dslash behavior]]
* [[Adding new Nc to Multigrid]]
* [[Coding Conventions and Style]]
* [[Validating Large Multigrid Changes]]

### Resources
* [[QUDA Development model]] Some Rules and Best Practices for writing code and use of git
* [[Continuous Integration]]
* [[QUDA Release Procedure]]
* [[QUDA Release Testing]]
* [[QUDA Debugging]]
* [[Timing QUDA build]]
* [[External QUDA mods]]

### Projects in development
These projects have branches associated with them, but have not yet made been pulled
into mainline QUDA (develop branch). Some projects are in a useful state, others
are in early stages. We list here some of the more prominent 
* [[Meson/Baryon contractions]]
* [[Color agnostic LQCD]]
* [[Full (R)HMC functionality]]
* [[(Stochastic) Laplace Heaviside (s)LapH spectroscopy]]
* [[Deflation using Split Grid]]
* [[Compressed Thick Restarted Eigensolver]]
* [[Exponentiated Clover Action]]

## Case Studies: Pedagogical Instructions On Using Some of QUDA's Key Features

Below we have included some important case studies, designed to be guides on how to get the most out of QUDA solvers for different use cases in modern LQCD.

* [[Clover HMC evolution with multigrid]]
Here we use the Multigrid solver to accelerate inversions during the HMC evolution. As the HMC algorithm evolves the operator, the Multigrid preconditioner loses coherence with the target. We demonstrate here how to set up a multigrid preconditioner to accelerate solves, show the operator decohereing, and how to tune the parameters to minimise this decoherence.
* [[Twisted clover deflated multigrid]]
Here we recognise that the Twisted-clover operator is pathologically ill conditioned, to the extent that even with an aggressive three level multgrid solve, these low eigenmodes remain on the coarse grid. Previous attempts to avoid these low modes involved artificially adjusting the coarse grid operator to have a large value on mu, known colloquially as `mu scaling`. In this case study we demonstrate that one can avoid `mu scaling` completely by explicitly deflating the offending low modes on the coarse grid, and thence acquire significant speed up over the previous method.
* [[Persistent deflation spaces for multi-mass/flavor problems]]
In this case study we show how one can use the deflated multigrid solver (as expounded on in the [Twisted-clover deflated multigrid](https://github.com/lattice/quda/wiki/Twisted-clover-deflated-multigrid) study) for one mass/flavour of quark, keep the eigenvectors used in deflation, and recompute the eigenvalues for different masses. This gives significant speed-up over recomputing the multigrid preconditioner for each mass/flavor.
* [[HISQ mixed-precision deflation]]

* [[Möbius minimal-memory deflation]] 
Here we show a simple, yet powerful trick to minimise the amount of device memory needed to perform deflation of the Möbius operator when using the [Thick Restarted eigensolver](https://github.com/lattice/quda/wiki/Thick-Restarted-eigensolver). We employ an LU decomposition of the dense rotation matrix used in the Krlyov space compression to break up the rotation into small chunks. This reduction allows for an approximately 50% reduction in the partition size needed for a given problem with very little degradation of performance.

* [The-Exact-One-Flavor-Algorithm (EOFA)](https://github.com/lattice/quda/wiki/The-Exact-One-Flavor-Algorithm-(EOFA))

* [Multi-Splitting Preconditioned CG](https://github.com/lattice/quda/wiki/The-Multi-Splitting-Preconditioned-Conjugate-Gradient-(MSPCG),-an-application-of-the-additive-Schwarz-Method) A proper additive Schwarz preconditioner for Mobius fermions.

### [[Benchmarks]]

### Miscellaneous features

* [[Clover]]
* [[HISQ Stencil]]

### QUDA calls

* [[QUDA calls]]

## CodeFests

*[[CodeFest 5]]

*[[CodeFest Jlab January 2018]]

[New Interface Planning](https://github.com/lattice/quda/wiki/New-Interface-Planning)

## Miscellaneous

* [Algorithm Ideas](https://github.com/lattice/quda/wiki/Algorithm-Ideas)
* [[Tensor Cores]]
* [[KernelOps usage]]
