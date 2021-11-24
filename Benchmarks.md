Here we give (hopefully) up-to date performance data from using QUDA (through a host application).  Given the nature of performance optimization and algorithmic innovation, this is an evolving document.  One has to take benchmarks between different machines that are significantly separated in time with a large pinch of salt.  E.g., the multigrid algorithm we were running in 2016 is not the same as the one running in 2021.

Feel free to suggest any particular benchmark that we can add to this page.


# Gauge Generation

## Chroma ECP
The Chroma ECP HMC benchmark concerns running a 2+1 flavor Stout-improved clover fermion simulation.  All solves are offloaded from Chroma and run in QUDA, with everything else run on GPUs using qdpjit.

### Monte Carlo Algorithm Details
* The two-flavor determinant contribution is preconditioned using three levels of Hasenbusch mass preconditioning
* The one-flavor determinant contribution is evaluated using RHMC
* A two-level time integration is used, with a fourth-order force-gradient integrator deployed`*`.  The pure-gauge contribution and heaviest two-flavor fermionic contributions are on the fine timescale, with all fermionic contributions on the coarse timescale. 

`*` The original Titan-baseline and Summit-baseline results used a minimum-norm Omelyan second-order integrator.

### Solver Details

* The two-flavor solves all utilize QUDA's adaptive multigrid algorithm`**`, where the null-space is computed using the light mass and applied to all heavier solves.  The outer solver is single-precision GCR, with double-precision defect correction employed.  The multigrid preconditioner is mostly run in half precision, with strategic use of fixed-point int32 precision to ensure determinism.  On architectures that support it, tensor-core acceleration is applied in the multigrid setup phase.
* The one-flavor solve utilizes a mixed-precision multi-shift CG algorithm, where the multi-shift solver is run in double-single precision, with per-shift refinement applied in double-half precision.

`**` The original Titan-baseline and Summit-baseline results used an additive Schwarz preconditioner instead of adaptive multigrid.

### Results

| Machine | algorithm |	GPU               | #GPU | Time (s) |
| --------|-----------|-------------------|------|----------|
| Titan   | baseline  |	NVIDIA Tesla K20X | 1024 |     4006 |
| Titan   | MG + FG   | NVIDIA Tesla K20X | 512  |      974 |
| Summit  | baseline  | NVIDIA Tesla V100 | 128	 |     2878 |
| Summit  | MG + FG   | NVIDIA Tesla V100 | 128	 |      329 |
| Juelich booster | MG + FG | NVIDIA A100 SXM  | 64   |	285 |
| Juelich booster | MG + FG | NVIDIA A100 SXM  | 128  |	166 |
| Selene  | MG + FG   | NVIDIA A100 SXM	  | 64   |      241 |
| Selene  | MG + FG   | NVIDIA A100 SXM	  | 128  |      150 |
| Spock   | MG + FG   | AMD MI100	  | 64   |     640  |
| Spock   | MG + FG   | AMD MI100	  | 128  |     485  |
| Borg    | MG + FG   | AMD MI250	  | 64 (128x GCD) | 386 |

![](https://github.com/lattice/lattice.github.com/blob/master/results/chroma_ecp.png)


Credits
* Chroma-QUDA multigrid HMC developed jointly by Kate Clark (NVIDIA) and Bálint Joó (ORNL)  
* Titan, Summit, Spock and Borg results: Bálint Joó (ORNL)
* Juelich Booster and Selene results: Mathias Wagner (NVIDIA)
* qdpjit: Frank Winter (Jlab)
* Chroma: Robert Edwards (Jlab) and Bálint Joó (ORNL)
* Chroma's force-gradient integrator implemented by Boram Yoon (Los Alamos)

Spock and Borg results computed from speedup numbers [here](https://www.youtube.com/watch?v=Jj7o9iiy9qw&t=4s) relative to Titan baseline, accounting for reduction in numbers of GPUs.  For example, the Borg number is computed as (4006/166)*(1024/64) = 386 seconds.



## MILC

The MILC NERSC RHMC benchmark concerning running a 2+1+1 flavor HISQ-improved staggered fermion simulation.  There are four benchmarks, small, medium, large and x-large, with each subsequent benchmark 16x larger than the prior.  We can thus strong scale by running the same benchmark on different process counts or weak scale by running the different benchmarks with the same local volume per process, e.g., running the large benchmark on 16x more GPUs than the medium benchmark.

| Benchmark | Volume      |
| --------- | ----------- |
| Small     |   18^3 x 36 |
| Medium    |   36^3 x 72 |
| Large     |  72^3 x 144 |
| X-Large   | 144^3 x 288 |

# Medium

The medium benchmark is suitable for scaling up to 16 GPUs.

| Machine  | Nodes | MPI processes |	GPU         | #GPU | Time (s) |
| ---------|-------| --------------|----------------|------|----------|
| Selene   |   1   |        1      | NVIDIA A100-80 |   1  |     2260 |
| Selene   |   1   |        2      | NVIDIA A100-80 |   2  |     1319 |
| Selene   |   1   |        4      | NVIDIA A100-80 |   4  |      700 |
| Selene   |   1   |        8      | NVIDIA A100-80 |   8  |      394 |

# Large

The large benchmark is suitable for scaling up to 512 GPUs.

| Machine  | Nodes | MPI processes |	GPU         | #GPU | Time (s) |
| ---------|-------|---------------|----------------|------|----------|
| Selene   |   4   |      32       | NVIDIA A100-80 |  32  |     1913 |
| Selene   |   8   |      64       | NVIDIA A100-80 |  64  |     1015 |
| Selene   |  16   |     128       | NVIDIA A100-80 | 128  |      651 |
| Selene   |  32   |     256       | NVIDIA A100-80 | 256  |      433 |
| Selene   |  64   |     512       | NVIDIA A100-80 | 512  |      320 |

# Analysis

## Chroma
## MILC