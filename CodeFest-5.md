# CodeFest V #

Location: FermiLab
Date: June 27th-29th

### Possible Topics ###

Multi-src solvers
 * Between use, we could hammer out a multi-src solver interface, associated dslash operators and hook this into the deflation algorithms.

MILC
 * There is huge scope for large speed ups in MILC HMC.  A factor of 2 over the current implementation is likely achievable by removing unnecessary PCIe traffic and using gauge field compression in the solver. 