## Compiling Multi-GPU support

To enable multi-GPU support, you need to set either `QUDA_MPI=on` or `QUDA_QMP=on` to enable either the MPI or QMP communications back end.  [QMP](http://usqcd-software.github.io/qmp/) is the USQCD QCD communications layer, that provides compatibility with other USQCD software packages.  To enable QUDA to use QIO directly, you need to enable QMP.  Cmake should detect the MPI compiler and libraries by default, but can be set manually if needed (use ccmake to configure then switch to advanced options using 't' to set all the paths by hand).

## Peer-to-peer communication

QUDA will automatically detect multiple GPUs in the same node and use direct peer-to-peer communication where available.  For GPUs to be peer-to-peer capable, they need to be either on the same PCIe root complex (e.g., connected to the same CPU socket or PCIe switch) or be directly connected with an NVLink connection.  While peer-to-peer communication will lead to much improved performance versus leaving MPI to handle the inter-GPU communication, it can useful for benchmarking and/or debugging to disable it.  This can be done by setting the environment variable `QUDA_ENABLE_P2P=0`.

## GPU-aware MPI and GPU Direct RDMA support

QUDA can be optionally configured to support GPU-aware MPI and GPU Direct RDMA, i.e., where data is passed directly to MPI without first copying it to the host, or conversely data is received directly into GPU memory.  To enable this support the `--enable-gpu-comms` flag should be passed to configure when configuring QUDA.

By default, multi-GPU communication over the T dimension (the slowest running dimension) in the dslash stencil is done through a strided-memory copy from the GPU memory to a contiguous CPU buffer.  Since this initial memory copy is removed with `GPU_COMMS=yes`, MPI must use a MPI_Vector type to handle this strided data buffer directly.  This may or may not work efficiently, since internally the MPI library will likely deploy a CUDA kernel to pack this data into a contiguous GPU buffer prior to commencing the send operation, which could be inefficient for the stride QUDA uses, and it will add to the synchronization latency.  Thus QUDA has an option to do this packing operation prior to handing over to MPI, this can be enabled in the unit tests with the `--kernel-pack-t` flag.

##  Multi-GPU emulation

To aid performance modelling and debugging, it is possible to switch on communication in a given dimension, even if in actuality that dimension is local to a given GPU.  The command line flag `--partition N` facilitates this feature, where N is a 4-bit number, with bits 0,1,2,3 used to switch on/off communication in dimensions x,y,z,t (respectively).  For example:
```
dslash_test --partition 1     ## enable x dimension communication
dslash_test --partition 6     ## enable y and z dimension communication
dslash_test --partition 15    ## enable full communication
```

## Performance dependence on CUDA_DEVICE_MAX_CONNECTIONS

There is an environment variable called CUDA_DEVICE_MAX_CONNECTIONS, this controls how many hardware channels the GPU should use, e.g., how much work can be launched independently from different streams without any false dependencies.  GK110, which is what is in BlueWaters, has 32 such channels, so this variable can be changed from 1 to 32 (default is 8).  Naively you would think that you would want the same number of channels as you have streams (e.g. for 4-d partitioning you have 9 streams, 8 for communication and 1 for kernel launching), however, adding channels actually adds more latency to the launch since the GPU cycles through each channel in round-robin fashion looking to see which channel has work to submit.  In the worst case, this could mean a cycle through CUDA_DEVICE_MAX_CONNECTIONS-1 channels.  On Kepler this additional latency can be significant (the overhead is significantly reduced on Maxwell and subsequent GPUs).

QUDA gets optimum performance at CUDA_DEVICE_MAX_CONNECTIONS=1 since this gives the lower latency and you still get overlap between kernel launches and memory copies in general due to the order in which these are issued.  So in general, the advice is to set this parameter equal to 1 and this will optimal scaling.  The below figure demonstrates this behaviour, taken from running a multi-gpu dslash one GPU with loopback communication.

![](https://github.com/lattice/lattice.github.com/blob/master/results/channels.png)