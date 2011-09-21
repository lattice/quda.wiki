A working list of what we need to work on during CodeFest 3 (PSC, 26th-30th September 2011).

## Objectification of the gauge fields (Ron, Mike and Guochun) ##

This is needed for both multigrid and to go forward with development of kernels that involve the gauge field computations, e.g., fat-link, gauge force terms etc.  The expected / required features of the gauge fields are

- An abstract base class ColorGaugeField with cpuColorGaugeField and cudaColorGaugeField children, similar to the current ColorSpinorField.
- pack and unpack ghost field member functions for use by multi-GPU aware computations

## Designing and implementing the framework for adaptive multigrid (Mike and Ron) ##

Implementing adaptive multigrid requires a lot of development, both in terms of restructuring QUDA and the addition of new kernels.

- Objectify the solvers to allow for nested solvers and preconditioners.  This allows for much easier handling of memory allocation and freeing.
- Kernels required: block orthogonalization, coarse dslash operator, restriction, prolongation.
- Extend the current QIO interface to allow for loading / saving of null space vectors for interoperability with QDP/QOP multigrid.

## Implementation of GPUDirect for the Dirac operators (Guochun?) ##

We currently have GPUDirect support for Infiniband, here we are referring to peer-2-peer copies for multi-GPU hosts.  

- Address how we will deal with multi-GPUs within an MPI process, i.e., whether to use threads or use multiple GPU contexts per thread.  What are the constraints (if any) imposed by Chroma, MILC, QOP, etc.?
- Support both QMP and MPI backends
- How to interact the with the already present MPI/QMP multi-GPU aware implementations?  No changes are required to the kernels, only logic is required.  Perhaps a good first constraint is to only allow one method of parallelisation per lattice dimension, e.g., Z is split between GPUs in a box, and T is split between processes.


## Road map planning ##

- HMC implementation.  How much work is required to achieve full gauge generation for MILC?

## Interface design (Justin and others) ##

- What changes are required to support Asqtad and HISQ seamlessly in MILC?
- What interface changes are immediately necessary, and what can be put on the back burner?