The `KernelOps` struct is used to keep track of resources (such as shared memory) that may be used by kernels and to allow targets to pass in arguments (that could contain things like shared memory pointers that were allocated at kernel launch) when objects that use them are constructed.

The QUDA operations that are tracked by `KernelOps` are
* `op_blockSync` (currently only in SYCL branch)
* `op_warp_combine` (currently only in SYCL branch)
* `thread_array`
* `ThreadLocalCache`
* `SharedMemoryCache`
* `BlockReduce` (currently only in SYCL branch)

Kernels using these operations need to inherit from the corresponding `KernelOps` type.
For example
(from https://github.com/lattice/quda/blob/develop/include/kernels/gauge_force.cuh#L47)
```C++
template <typename Arg> struct GaugeForce : KernelOps<thread_array<int, 4>> {
    const Arg &arg;
    template <typename... OpsArgs>
    constexpr GaugeForce(const Arg &arg, const OpsArgs &...ops) : KernelOpsT(ops...), arg(arg)
    {
    }
```
`GaugeForce` uses `thread_array<int,4>`.  Also note that the constructor now allows an additional optional argument `const OpsArgs &...ops`
which gets passed into the `KernelOpsT` constructor (which is an internal field of `KernelOps` https://github.com/lattice/quda/blob/develop/include/targets/generic/kernel_ops.h#L98)
Instantiating the `thread_array` object now requires passing in the `KernelOps` structure, which is a parent of the `GaugeForce` functor, so
passing in `*this` from inside the `operator()` routine suffices
```C++
    __device__ __host__ void operator()(int x_cb, int parity, int dir)
    {
      ...
      thread_array<int, 4> dx {*this};
```

### ThreadLocalCache example

### SharedMemoryCache example

### Combining KernelOps structs
