The `KernelOps` struct is used to keep track of resources (such as shared memory) that may be used by kernels and to allow targets to pass in arguments (that could contain things like shared memory pointers that were allocated at kernel launch) when objects that use them are constructed.

The QUDA operations that are tracked by `KernelOps` are
* `op_blockSync` (currently only in SYCL branch)
* `op_warp_combine` (currently only in SYCL branch)
* `thread_array`
* `ThreadLocalCache`
* `SharedMemoryCache`
* `BlockReduce` (currently only in SYCL branch)

### Introduction and thread_array example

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
which gets passed into the `KernelOpsT` constructor (which is an internal field of `KernelOps` https://github.com/lattice/quda/blob/develop/include/targets/generic/kernel_ops.h#L98).

Instantiating the `thread_array` object now requires passing in the `KernelOps` structure, which is a parent of the `GaugeForce` functor, so
passing in `*this` from inside the `operator()` routine suffices
```C++
    __device__ __host__ void operator()(int x_cb, int parity, int dir)
    {
      ...
      thread_array<int, 4> dx {*this};
```

### ThreadLocalCache examples

Here's an example from https://github.com/lattice/quda/blob/develop/include/kernels/hisq_paths_force.cuh#L308
```C++
    template <typename Param> struct AllThreeAllLepageLinkOps {
      using Link = Matrix<complex<typename Param::Arg::real>, Param::Arg::nColor>;
      using Ops = KernelOps<ThreadLocalCache<Link>>;
    };

    template <typename Param> struct AllThreeAllLepageLink : AllThreeAllLepageLinkOps<Param>::Ops {
      ...
      __device__ __host__ void operator()(int x_cb, int parity)
      {
        ...
        ThreadLocalCache<Link> Uab_cache {*this};
```
For convenience, a helper struct `AllThreeAllLepageLinkOps` is created to define the needed `KernelOps<ThreadLocalCache<Link>>` type that `AllThreeAllLepageLink` will inherit from, defined as `AllThreeAllLepageLinkOps<Param>::Ops`.
Again the instantiation of `ThreadLocalCache<Link>` must pass in the `KernelOps` struct that is contained in the functor `*this`.
In this case `ThreadLocalCache<Link>` has storage for a single `Link` variable per thread.

Another usage in this file is https://github.com/lattice/quda/blob/develop/include/kernels/hisq_paths_force.cuh#L680
```C++
    template <typename Param> struct AllFiveAllSevenLinkOps {
      static constexpr int cache_len = Param::sig_positive ? 3 : 2;
      using Link = Matrix<complex<typename Param::Arg::real>, Param::Arg::nColor>;
      using Ops = KernelOps<ThreadLocalCache<Link, cache_len>>;
    };

    template <typename Param> struct AllFiveAllSevenLink : AllFiveAllSevenLinkOps<Param>::Ops {
      ...
      __device__ __host__ void operator()(int x_cb, int parity)
      {
        ...
        constexpr int cache_len = sig_positive ? 3 : 2;
        ThreadLocalCache<Link, cache_len> Matrix_cache {*this};
```
This is similar to above, except that `ThreadLocalCache<Link, cache_len>` contains an array of either 3 or 2 `Link` elements per thread.

### SharedMemoryCache example

A simple example is from https://github.com/lattice/quda/blob/develop/include/kernels/dslash_clover_helper.cuh#L198
```C++
  template <typename Arg>
  using NdegTwistCloverApplyOps
    = KernelOps<SharedMemoryCache<ColorSpinor<typename Arg::real, Arg::nColor, Arg::nSpin / 2>>>;

  template <typename Arg> struct NdegTwistCloverApply : NdegTwistCloverApplyOps<Arg> {
    ...
    using half_fermion = ColorSpinor<typename Arg::real, Arg::nColor, Arg::nSpin / 2>;
    ...
    __device__ __host__ inline void operator()(int x_cb, int src_flavor, int parity)
    {
      ...
      SharedMemoryCache<half_fermion> cache {*this};
```
This creates a `SharedMemoryCache` with one `half_fermion` per thread (that can be accessed by other threads in the same block).

`SharedMemoryCache` also allows one to specify a cache geometry that is different than the block geometry.
An example is in https://github.com/lattice/quda/blob/develop/include/kernels/block_transpose.cuh#L45
```C++
  template <typename Arg> struct BlockTransposeKernelOps {
    struct CacheDims {
      static constexpr dim3 dims(dim3 block)
      {
        block.x += 1;
        block.z = 1;
        return block;
      }
    };
    using color_spinor_t = ColorSpinor<typename Arg::real, 1, Arg::nSpin>;
    using CacheT = SharedMemoryCache<color_spinor_t, CacheDims>;
    using Ops = KernelOps<CacheT>;
  };

  template <typename Arg> struct BlockTransposeKernel : BlockTransposeKernelOps<Arg>::Ops {
    ...
    __device__ __host__ inline void operator()(int x_cb, int)
    {
      ...
      typename BlockTransposeKernelOps<Arg>::CacheT cache {*this};
```


### Multiple KernelOps types

https://github.com/lattice/quda/blob/develop/include/kernels/gauge_stout.cuh#L118
```C++
template <typename Arg> struct OvrImpSTOUTOps {
    using real = typename Arg::Float;
    using Complex = complex<real>;
    using Link = Matrix<complex<real>, Arg::nColor>;
    using StapCacheT = ThreadLocalCache<Link, 0, computeStapleRectangleOps>; // offset by computeStapleRectangleOps
    using RectCacheT = ThreadLocalCache<Link, 0, StapCacheT>;                // offset by StapCacheT
    using Ops = combineOps<computeStapleRectangleOps, KernelOps<StapCacheT, RectCacheT>>;
  };

  template <typename Arg> struct OvrImpSTOUT : OvrImpSTOUTOps<Arg>::Ops {
    __device__ __host__ inline void operator()(int x_cb, int parity, int dir)
    {
      ...
      typename OvrImpSTOUTOps<Arg>::StapCacheT Stap {*this};
      typename OvrImpSTOUTOps<Arg>::RectCacheT Rect {*this};
```
