Below is a list of QUDA specific environment variables. We also include a list of useful CUDA specific variables at the bottom of the page.
| Variable name | Function |
| ----------- | -------- |
| `QUDA_RESOURCE_PATH` | Path where tune cache and profile files will be output |
| `QUDA_PROFILE_OUTPUT_BASE` | Filename prefix for profile output.  Setting this will result in the files `$(QUDA_PROFILE_OUTPUT_BASE).tsv` and `$(QUDA_PROFILE_OUTPUT_BASE_async).tsv` and being written out (default is simply `profile.tsv` and `profile_async.tsv`) |
| `QUDA_ENABLE_P2P` | `QUDA_ENABLE_P2P=0` # disable all p2p transfers<br>`QUDA_ENABLE_P2P=1` # enable only copy engines<br>`QUDA_ENABLE_P2P=2` # enable only remote writing<br>`QUDA_ENABLE_P2P=3` # enable both copy engines and remote writing<br> Default is enabling copy engines and remote writing (3).  Values outside 0-3 are rejected (the former values 4-7 and negative values are no longer supported; see `QUDA_ENABLE_P2P_FORCE`) |
| `QUDA_ENABLE_P2P_FORCE` | Set `QUDA_ENABLE_P2P_FORCE=1` to exclude the non-P2P dslash policies from autotuning wherever eligible peer-to-peer links exist (ordinary MPI is still used where there are none).  Default is `0`.  Requires `QUDA_ENABLE_P2P` to be nonzero.  This replaces adding 4 to `QUDA_ENABLE_P2P` (e.g., `QUDA_ENABLE_P2P=7`), and enabling `QUDA_ENABLE_GDR` no longer implies it |
| `QUDA_ENABLE_P2P_MAX_ACCESS_RANK` | Set limit on which GPUs are peer-to-peer connected (use to disable low-bandwidth connections), e.g., `QUDA_ENABLE_P2P_MAX_ACCESS_RANK=0` would limit to only highest bandwidth connections |
| `QUDA_ENABLE_TUNING` | Enable / disable kernel autotuning.  Default is enabled, disable with `QUDA_ENABLE_TUNING=0` |
| `QUDA_REORDER_LOCATION` | Set where data should be reordered when transferring CPU<->GPU (default is GPU) |
| `QUDA_RANK_VERBOSITY` | Set which global ranks are active in `printfQuda` calls (default is rank 0) |
| `QUDA_ENABLE_DEVICE_MEMORY_POOL` | Enable / disable device memory allocator (default is enabled, disable with `QUDA_ENABLE_DEVICE_MEMORY_POOL=0`|
| `QUDA_ENABLE_PINNED_MEMORY_POOL` | Enable / disable device memory allocator (default is enabled, disable with `QUDA_ENABLE_PINNED_MEMORY_POOL=0`|
| `QUDA_ENABLE_MANAGED_MEMORY` | Enable / disable using managed memory for allocations (default is disabled, enable with `QUDA_ENABLE_MANAGED_MEMORY=1`). Note: managed memory has some limitations for pre-Pascal architectures. |
| `QUDA_ENABLE_MANAGED_PREFETCH` | Enable / disable explicit managed memory prefetching calls (default is disabled, enable with `QUDA_ENABLE_MANAGED_PREFETCH=1`). Does nothing if `QUDA_ENABLE_MANAGED_MEMORY` isn't enabled. |
| `QUDA_MILC_HISQ_RECONSTRUCT` | Set the reconstruct type in the MILC interface used for the long links in the HISQ solver.  Allowed values are 9/13/18 with 18 the default
| `QUDA_MILC_HISQ_RECONSTRUCT_SLOPPY` | Set the sloppy reconstruct type in the MILC interface used for the long links in the HISQ solver.  Allowed values are 9/13/18 with 18 the default
| `QUDA_ENABLE_GDR` | Enable GPU-Direct RDMA.  Default is disabled, enabled with `QUDA_ENABLE_GDR=1`
| `QUDA_ENABLE_ZERO_COPY` | Enable zero-copy policies (can be beneficial on systems without performant GDR).  Default is disabled, enabled with `QUDA_ENABLE_ZERO_COPY=1`
| `QUDA_ENABLE_NVSHMEM` | Enable NVSHMEM communication policies if QUDA is build with NVSHMEM support. Default is enabled, set to `0` to disable.
| `QUDA_TEST_GRID_SIZE` | Set the process geometry for the unit tests.  Overrides the `--gridsize` parameter if set.
| `QUDA_TEST_GRID_PARTITION` | Set the process grid partition geometry for the unit tests (for split grid).  Overrides the `--grid-partition` parameter if set.
| `QUDA_ENABLE_MPS` | Enable support for MPS in QUDA. Generally not recommended except for testing purposes. Default is disabled, enable with `QUDA_ENABLE_MPS=1`
| `QUDA_DEVICE_RESET` | Call `cudaDeviceReset` in `endQuda` - this legacy behavior can be useful for profiling, but destroys the CUDA context of other CUDA libraries outside of QUDA (e.g., GPU-aware MPI).  Default is disabled, enable with `QUDA_DEVICE_RESET=1`
| `QUDA_DETERMINISTIC_REDUCE` | Perform all MPI reductions deterministically: setting this flag means that post-tuning or no tuning, QUDA will run completely deterministically regardless of the rank order.  Default is disabled, enable with `QUDA_DETERMINISTIC_REDUCE=1`
| `QUDA_TUNE_VERSION_CHECK` | Set `QUDA_TUNE_VERSION_CHECK=0` to disable the check that prevents using a tunecache.tsv file from a different QUDA version
| `QUDA_ENABLE_TUNING_SHARED` | Disable shared memory autotuning.  Useful for checking the effect of this. 
| `QUDA_TUNING_RANK` | Set the global default rank for doing kernel autotuning (default is rank 0)
| `QUDA_MAX_MULTI_RHS` | Set the maximum number of RHS per kernel.  Default is 64 with large kernel arguments, and 16 otherwise.
| `QUDA_ENABLE_GDR_BLACKLIST` | Comma-separated list of GPU ordinals that are excluded from using GDR, which then use the non-GDR equivalent dslash policies; an invalid ordinal is an error (see [Multi-GPU Support](https://github.com/lattice/quda/wiki/Multi-GPU-Support)) |
| `QUDA_ENABLE_DSLASH_POLICY` | Comma-separated list of dslash policy numbers to restrict autotuning to (see [Multi-GPU Support](https://github.com/lattice/quda/wiki/Multi-GPU-Support)) |
| `QUDA_ENABLE_DSLASH_COARSE_POLICY` | Comma-separated list of coarse-grid dslash policy numbers to restrict autotuning to: 0 basic, 1 zero-copy pack, 2 zero-copy read, 3 full zero-copy, 4 NVSHMEM, 5 NVSHMEM overlap, 6 GDR send, 7 GDR recv, 8 full GDR, 9 zero-copy pack + GDR recv, 10 GDR send + zero-copy read.  The GDR policies require `QUDA_ENABLE_GDR=1`.  Default is all policies available for the build and settings |
| `QUDA_ENABLE_DSLASH_PACK`, `QUDA_ENABLE_DSLASH_COMMS`, `QUDA_ENABLE_DSLASH_INTERIOR`, `QUDA_ENABLE_DSLASH_EXTERIOR`, `QUDA_ENABLE_DSLASH_COPY` | Set to `0` to disable the packing kernel, communication, interior kernel, exterior kernel or host staging copies of the dslash respectively.  Intended for benchmarking (see [Multi-GPU Support](https://github.com/lattice/quda/wiki/Multi-GPU-Support)).  All default to `1` |
| `QUDA_ENABLE_TUNING_SHARED_CARVE_OUT` | Set `QUDA_ENABLE_TUNING_SHARED_CARVE_OUT=1` to also autotune the shared-memory carve-out of kernels.  Default is disabled |
| `QUDA_TUNING_SHARED_CARVE_OUT_STEP` | Step size, in percent (1-100), between the carve-out values tried when autotuning the carve-out.  Default is 100 |
| `QUDA_ENABLE_TUNING_SHARED_CARVE_OUT_DSLASH` | Set to `0` to disable tuning of the shared-memory carve-out for dslash kernels.  Default is enabled where the device supports it |
| `QUDA_ALLOW_JIT` | By default QUDA aborts if the device's compute capability does not match the architecture it was compiled for.  Set `QUDA_ALLOW_JIT=1` to instead JIT-compile the PTX for the current device (start-up takes longer) |
| `QUDA_DO_NOT_PROFILE` | Set to any value other than `0` to disable QUDA's internal profiling |
| `QUDA_ENABLE_TARGET_PROFILE` | Comma-separated list of QUDA interface calls (counting from 0, in the order the calls start profiling) for which the device profiler is started and stopped, so that an external profiler only captures those calls |
| `QUDA_ENABLE_TRACE` | Enable trace output.  `QUDA_ENABLE_TRACE=1` includes only explicitly posted trace events, `QUDA_ENABLE_TRACE=2` also includes the full kernel trace.  Default is disabled |
| `QUDA_ENABLE_FORCE_MONITOR` | Set `QUDA_ENABLE_FORCE_MONITOR=1` to record force samples (columns `Force`, `L1`, `L2`, `dt`) from rank 0 to `force.tsv` in `QUDA_RESOURCE_PATH`, or to `<QUDA_PROFILE_OUTPUT_BASE>_force.tsv` if `QUDA_PROFILE_OUTPUT_BASE` is set.  Requires `QUDA_RESOURCE_PATH` to be set.  Default is disabled |
| `QUDA_MILC_CLOVER_SOLVER` | Solver used by the MILC interface for single-shift clover solves: `CHRONO_CG_SOLVER` (default, CG with chronological forecasting), `CG_SOLVER` (plain CG) or `BICGSTAB_SOLVER` (two-step BiCGStab) |
| `QUDA_MILC_OVERRIDE_DOUBLE_MULTISHIFT` | The MILC interface always uses double precision as the fine precision for multishift solves.  Set to any value other than `0` to disable this |
| `QUDA_TEST_P2P_ISLANDS` | (Testing only.)  Comma-separated list with one island ID per rank: ranks in different islands never use peer-to-peer communication with each other, which emulates multi-island topologies.  Used by `p2p_islands_test`; see [Testing with P2P Islands](https://github.com/lattice/quda/wiki/Multi-GPU-Support#testing-with-p2p-islands) |
| `QUDA_ENABLE_MONITOR` | Set `QUDA_ENABLE_MONITOR=1` to enable device monitoring during execution.  Monitor log dumped to the `QUDA_RESOURCE_PATH` upon `endQuda` being called.
| `QUDA_ENABLE_MONITOR_PERIOD` | Set the monitor period in microseconds (default is 1000 microseconds = 1 millisecond)

CUDA environment variables
| Variable name | Function |
| ----------- | -------- |
| `CUDA_LAUNCH_BLOCKING` | If set to =0 (default behaviour) this will ensure that all kernels are launched synchronously. If set to =1, kernels are launched asynchronously. This will ensure that that error messages pertain to precisely the last kernel called |