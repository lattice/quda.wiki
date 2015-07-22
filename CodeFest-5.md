# CodeFest V #

Location: FermiLab
Date: June 27th-29th

## Possible Topics ##

### QUDA 0.8 branch merging
 * There are a number of outstanding branches that need to be merged into develop for the 0.8 release.  Ensuring these are done should be a high-priority task for the meeting.
 * Once this is done, we should target getting 0.8 out the door, and merge the multigrid branch into develop.

### Multi-src solvers ###
 * Between use, we could hammer out a multi-src solver interface, associated dslash operators and hook this into the deflation algorithms.

### MILC ###
 * There is huge scope for large speed ups in MILC HMC.  A factor of 2 over the current implementation is likely achievable by removing unnecessary PCIe traffic and using gauge field compression in the solver.

### Automated testing ###
* using google test for all tests
* setting up a build server (Jenkins ?)

### Build system ###
* switch to cmake
* add a build dir option
* use auto-generated dependencies
* other ways to improve build time
* device-linking ?

### QUDA development model ###
* feedback on the current model
* QUDA calls
