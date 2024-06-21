## QUDA To do

* add support for passing gauge field without anti periodic factors included and add them in QUDA
* `eigensolveQuda` on smeared config
* `plaqQuda` on smeared config
* kappa normalization for 3-d Laplace is borked
* get tuning working for time slices split across ranks
* a little clean up of parameter checking (checks fail for fields not needed, like inv_type)
* will need an applyLaphPhaseConvention() to the Laph eigenvectors   
         -- the 0th color element for site (0,0,0) on each time slice is rephased to
              be real and positive  (rephasing each ev is tantamount to changing the noise)
