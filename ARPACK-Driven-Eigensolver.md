In order to use ARPACK library to solve eigen-problems in QUDA, one first needs a working installation of ARPACK, which can be downloaded [here](http://www.caam.rice.edu/software/ARPACK/download.html). If you wish to use multi-GPU QUDA, ensure that both `libparpack.a` and `libarpack.a` are linked to QUDA. One can use the ARPACK eigensolver to compute the eigenmodes of either a user supplied gauge field, or one can have QUDA generate the gauge field for you. The performance critical step of the Mat Vec operation is done on the GPU and the rest of the algorithm is performed on the host.

# arpack_host_test #

Here is an exhaustive list of the relevant options one can pass to the `arpack_host_test` executable:

### Basic ARPACK parameters ###

* `--eig-nEv` is the number of eigenmodes requested from ARPACK.

* `--eig-nKv` is the number *total* number of eigenmodes in the Krylov space. This number should be chosen after some experimentation for optimal convergence time. Typically it is 2 or 3 times nEv.

* `--eig-tol` is the tolerance on the 'worst' eigenmode. For example, if any of the 'smallest' options are requested, this is the tolerance on the smallest eigenvalue.

* `--eig-maxiter` is the maximum iterations of the ARPACK driver.

* `--arpack-spectrum` is the part of the eigenspectrum requested from ARPACK. There are six possible values each comprising two letters. The first letter {S,L} means the *smallest* and *largest* respectively. The second letter {R,I,M} means *real*, *imaginary*, and *modulus* respectively. If one wanted the eigenvalues with the smallest real values, one would pass SR. If one wanted the the largest modulus, one passes LM, etc.

* `--eig-useNormOp` instructs QUDA to use the `MdagM` operator if true is passed, else `M` is used. If one also passes `--eig-useDagger true`, then the `MMdag` operator is used.

* `--eig-useDagger` instructs QUDA to use the `Mdag` operator if true is passed, else `M` is used. If one also passes `--eig-useNormOp true` then the `MMdag` operator is used.

* `--eig-computeSVD` instructs QUDA to use the MdagM operator in the eigensolver, and then construct the SVD of M using:

   `MdagM \nu = \sigma^2 \nu`   (1)

   hence 

   `M\nu =\sigma\mu`  (2)

   Singular values are positive semi-definite, so one can unambiguously take the positive square root of `\sigma^2`. Once the right `\nu` vectors have been calculated by the eigensolver, one can use (2) to extract the left `\mu` singular vectors. The lowest `nEv/2` right and left singular vectors will be placed in the `hostEvecs` array in the following fashion:

   `hostEvecs = {Rsv_0, Lsv_0, Rsv_1, Lsv_1, ..., Rsv_(nEv/2-1), Lsv_(nEv/2-1)}`

   and the singular values as:

   `hostEvals = {(\sigma_0, 0.0), (\sigma_0, 0.0), (\sigma_1, 0.0), (\sigma_1, 0.0), ..., (\sigma_(nEv/2-1), 0.0), (\sigma_(nEv/2-1), 0.0)}` 

### Advanced ARPACK parameters (please read the section on polynomial acceleration) ###

* `--eig-usePolyAcc` specifies using Chebyshev polynomial acceleration.

* `--eig-polyDeg` is the order of the Chebyshev polynomial

* `--eig-amin` is the smallest coefficient of the Chebyshev polynomial.

* `--eig-amax` is the largest coefficient of the Chebyshev polynomial.


# multigrid_invert_test #

We also have some limited testing available for the multigrid inverter. For example, if one is using 24 near null vectors to compute the coarse operator in multigrid, one can compute the lowest 24 eigenmodes and compare how well the coarse operator captures the low eigenspace. To perform this test, ensure that the verification routines are called via `--verify true` and pass the following flags to `multigrid_invert_test`. Naturally, the above parameters should be set accordingly too.

* `--mg-low-mode-check` will check for how well the low modes and the null vectors overlap.

* `--mg-oblique-proj-check` will compare the null vectors and and low eigenmodes in the oblique projection.

* `--mg-use-low-modes` will substitute the low eigenmodes for the null vectors and then run through the inversion with a coarse grid constructed from just the low modes.

# Polynomial Acceleration #

Using Chebyshev polynomials, one can suppress the unwanted part of the requested eigenspectrum, and therefore accelerate convergence of the wanted part. N.B. This only works for symmetric problems in the IRAM solver, so please use the `--eig-useNormOp true` flag when using this option.

The best values one should use for Chebyshev acceleration are the maximum eigenvalue for `--eig-amax` and the smallest *unwanted* eigenvalue for `--eig-amin`. This will suppress the entirety of the *unwanted* spectrum. Naturally, there is no *a priori* way to determine these optimal parameters for Chebyshev acceleration.

Typically, one will have an ensemble of thermalized lattices on which physics is to be done. The spectra of these lattices will not have very large variation in their minima and maxima. Therefore, we recommend the following procedure:

1. Without using poly acc, compute the largest eigenvalue of a typical problem matrix. This value + ~5-10% will serve as the `--eig-amax` value.

2. (a) Without using poly acc, compute the smallest `nKv` eigenvalues explicitly. E.g., if you wish to compute `nEv` eigenvalues to do physics, and you use a Krylov subspace size of `nKv`, compute the smallest `nKv` eigenvalues to discern the size of the smallest *unwanted* eigenvalue. This value + ~5-10% will serve as the `--eig-amin` value.

   (b) Alternatively, one can actually use poly acc when trying to find the optimum `--eig-amin` value. Provided you supply a value that is *larger* that the smallest *unwanted* eigenvalue, the algorithm will converge. Therefore, one can use a conservatively large overestimate for `--eig-amin` and the low spectrum will be calculated. However, if your guess of `--eig-amin` is not large enough, the algorithm will fail to converge. If you supply a non-null value to `--arpack-logfile` then ARPACK will print convergence information every `nEv` iterations after the first `NkV`. As a general rule, the Ritz values should be converging to the complex value of (1.0 , 0.0). If you see large deviations, your `--eig-amin` value is like too small.

    For guaranteed results, use method (a). If you already have a good idea about the problem spectrum, try (b).

3. Once you have discerned the correct values for `--eig-amin` and `--eig-amax`, you should experiment with the degree of the Chebyshev polynomial. A larger degree polynomial will perform more mat-vec operations in the solver. One must find the optimum balance between number of mat-vec operations, and the ARPACK iteration count to convergence.

To test polynomial acceleration on your build, perform the following quick tests. We use twisted mass here only to ensure positive eigenvalues. The routine will work for any of the available actions in QUDA.

1. Calculate the smallest eigenvalues with no poly acc.
`./arpack_host_test --sdim 8 --tdim 8 --eig-nEv 48 --eig-nKv 96 --eig-useNormOp true --eig-tol 1e-6 --dslash-type twisted-mass --mass 0.01 --mu 0.01 --arpack-spectrum SR --solve-type direct`
Notice the eigenvalues are sorted from lowest to largest. Make a note of the largest eigenvalue. Increase it by ~5-10%. This will be your `--eig-amin` value.

2. Calculate the largest eigenvalues with no poly acc.
`./arpack_host_test --sdim 8 --tdim 8 --eig-nEv 48 --eig-nKv 96 --eig-useNormOp true --eig-tol 1e-6 --dslash-type twisted-mass --mass 0.01 --mu 0.01 --arpack-spectrum LR --solve-type direct`
Notice the eigenvalues are sorted from largest to lowest. Make a note of the largest eigenvalue. Increase it by ~5-10%. This will be your `--eig-amax` value.

3. Calculate the smallest eigenvalues with poly acc. 
`./arpack_host_test --sdim 8 --tdim 8 --eig-nEv 24 --eig-nKv 48 --eig-useNormOp true --eig-amin <YOUR VALUE HERE> --eig-amax <YOUR VALUE HERE> --eig-polyDeg <YOUR VALUE HERE> --eig-tol 1e-6 --dslash-type twisted-mass --mass 0.01 --mu 0.01 --arpack-spectrum SR --solve-type direct --eig-usePolyAcc true`
You should see that the low eigenspectrum is the same as you calculated earlier, but convergence was much faster. Experiment with the `--eig-polyDeg <YOUR VALUE HERE>` parameter until you have an optimum convergence time.


# Future Work #

In the near future, a full GPU algorithm will be integrated into QUDA. We will also adjust the way ARPACK is linked so that, when using large machines, OMP parallelism can be employed in ARPACK.