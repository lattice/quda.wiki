In order to use ARPACK library to solve eigen-problems in QUDA, one first needs a working installation of ARPACK, which can be downloaded [here](http://www.caam.rice.edu/software/ARPACK/download.html). If you wish to use multi-GPU QUDA, ensure that both `libparpack.a` and `libarpack.a` are linked to QUDA. One can use the ARPACK eigensolver to compute the eigenmodes of either a user supplied gauge gauge field, or one can have QUDA generate the gauge field for you. The performance critical step of the Mat Vec operation is done on the GPU and the rest of the algorithm is performed on the host.

# arpack_host_test #

Here is an exhaustive list of the relevant options one can pass to the `arpack_host_test` executable. First, the well tested ones:

### Tested ARPACK parameters ###

* `--eig-nEv` is the number of eigenmodes requested from ARPACK.

* `--eig-nKv` is the number *total* number of eigenmodes in the Krylov space. This number should be chosen after some experimentation for optimal convergence time. Typically it is 2 or 3 times nEv.

* `--eig-tol` is the tolerance on the 'worst' eigenmode. For example, if any of the 'smallest' options are requested, this is the tolerance on the smallest eigenvalue.

* `--eig-maxiter` is the maximum iterations of the ARPACK driver.

* `--arpack-spectrum` is the part of the eigenspectrum requested from ARPACK. There are six possible values each comprising two letters. The first letter {S,L} means the *smallest* and *largest* respectively. The second letter {R,I,M} means *real*, *imaginary*, and *modulus* respectively. If one wanted the eigenvalues with the smallest real values, one would pass SR. If one wanted the the largest modulus, one passes LM, etc.

* `--eig-useNormOp` instructs QUDA to use the `MdagM` operator if true is passed, else `M` is passed. If one also passes `--eig-useDagger true`, then the `MMdag` operator is used.

* `--eig-useDagger` instructs QUDA to use the `Mdag` operator if true is passed, else `M` is passed. If one also passes `--eig-useNormOp true` then the `MMdag` operator is used.


### Expermental ARPACK parameters (not guaranteed to give good data) ###

* `--eig-usePolyAcc` specifies using Chebyshev polynomial acceleration.

* `--eig-polyDeg` is the order of the Chebyshev polynomial

* `--eig-amin` is the smallest coefficient of the Chebyshev polynomial.

* `--eig-amax` is the largest coefficient of the Chebyshev polynomial.


# multigrid_invert_test #

We also have some limited testing available for the multigrid inverter. For example, if one is using 24 near null vectors to compute the coarse operator in multigrid, one can compute the lowest 24 eigenmodes and compare how well the coarse operator captures the low eigenspace. To perform this test, ensure that the verification routines are called via `--verify true` and pass the following flags to `multigrid_invert_test`. Naturally, the above parameters should be set accordingly too.

* `--mg-low-mode-check` will check for how well the low modes and the null vectors overlap.

* `--mg-oblique-proj-check` will compare the null vectors and and low eigenmodes in the oblique projection.

* `--mg-use-low-modes` will substitute the low eigenmodes for the null vectors and then run through the inversion with a coarse grid constructed from just the low modes.

# Future Work #

In the near future, a full GPU algorithm will be integrated into QUDA. We will also adjust the way ARPACK is linked so that, when using large machines, OMP parallelism can be employed in ARPACK.

