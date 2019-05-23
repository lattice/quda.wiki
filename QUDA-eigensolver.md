# Lanczos Eigensolver #

QUDA's Lanczos implementation is located in `lib/eigensolver_quda.cpp` and an example of how to call it from the host is given in `tests/eigensolver_test.cpp`. We display here an exhaustive list of command line variables one can pass to the test executable `eigensolver_test`. 

```
--eig-nEv <n>                             # The size of eigenvector search space in the eigensolver
--eig-nKr <n>                             # The size of the Krylov subspace to use in the eigensolver
--eig-nConv <n>                           # The number of converged eigenvalues requested
--eig-check-interval <n>                  # Perform a convergence check every nth restart/iteration in the IRAM,IRLM/lanczos,arnoldi eigensolver. TRLM checks every iteration.
--eig-max-restarts <n>                    # Perform n iterations of the restart in the eigensolver
--eig-tol <tol>                           # The tolerance to use in the eigensolver
--eig-use-poly-acc <true/false>           # Use Chebyshev polynomial acceleration in the eigensolver
--eig-poly-deg <n>                        # Set the degree of the Chebyshev polynomial acceleration in the eigensolver
--eig-amin <Float>                        # The minimum in the polynomial acceleration
--eig-amax <Float>                        # The maximum in the polynomial acceleration
--eig-use-normop <true/false>             # Solve the MdagM problem instead of M (MMdag if eig-use-dagger == true) (default false)
--eig-use-dagger <true/false>             # Solve the Mdag  problem instead of M (MMdag if eig-use-normop == true) (default false)
--eig-compute-svd <true/false>            # Solve the MdagM problem, use to compute SVD of M (default false)
--eig-spectrum <SR/LR/SM/LM/SI/LI>        # The spectrum part to be calulated. S=smallest L=largest R=real M=modulus I=imaginary
--eig-type <eigensolver>                  # The type of eigensolver to use (lanczos, irlm, arnoldi, iram, trlm,...)
--eig-QUDA-logfile <file_name>            # The filename storing the stdout from the QUDA eigensolver
--eig-arpack-check <true/false>           # Cross check the device data against ARPACK (requires ARPACK, default false)
```

## Polynomial Acceleration ##

Without getting into the gritty details, e.g. [Sorensen and Yang](https://pdfs.semanticscholar.org/9e49/933bd4772af7e692ebc5c7f165e3351a57b9.pdf) or [Saad et al.](http://evecharynski.com/edf.papers/XiLiVeYangSaad_SISC_2016_spectr_slicing.pdf) the Chebyshev polynomial is used to suppress the unwanted components of the starting vector by projecting them to zero, and project the wanted part of the spectrum to the interval [0,1]. In an ideal sense, where the degree of the polynomial tends to infinity, the smallest eigenvalue will be mapped to just less than 1, and subsequent eigenvalues are mapped to values which become increasingly less than one. We show here, for clarity, typical output from a problem using Chebyshev acceleration. It is from a 16^3 * 64 anisotropic(2.38) wilson lattice of bare mass -0.4083:

```
RitzValue[0000]: (+9.9972832202911377e-01, +0.0000000000000000e+00) residual 3.1605766707798466e-05
RitzValue[0001]: (+9.9958580732345581e-01, +0.0000000000000000e+00) residual 2.0094249339308590e-04
RitzValue[0002]: (+9.9901866912841797e-01, +0.0000000000000000e+00) residual 5.6352277169935405e-05
RitzValue[0003]: (+9.9836647510528564e-01, +0.0000000000000000e+00) residual 5.1965605234727263e-04
RitzValue[0004]: (+9.9829232692718506e-01, +0.0000000000000000e+00) residual 1.5537920990027487e-04
RitzValue[0005]: (+9.9735695123672485e-01, +0.0000000000000000e+00) residual 3.2478163484483957e-04
RitzValue[0006]: (+9.9749773740768433e-01, +0.0000000000000000e+00) residual 3.2569846371188760e-04
RitzValue[0007]: (+9.9716216325759888e-01, +0.0000000000000000e+00) residual 2.5043883942998946e-04
RitzValue[0008]: (+9.9619883298873901e-01, +0.0000000000000000e+00) residual 8.3959067706018686e-04
RitzValue[0009]: (+9.9668407440185547e-01, +0.0000000000000000e+00) residual 2.1174944413360208e-04
RitzValue[0010]: (+9.9492019414901733e-01, +0.0000000000000000e+00) residual 1.1761279165511951e-04
RitzValue[0011]: (+9.9444347620010376e-01, +0.0000000000000000e+00) residual 2.4872852372936904e-04
RitzValue[0012]: (+9.9441063404083252e-01, +0.0000000000000000e+00) residual 1.1501581320771948e-04
RitzValue[0013]: (+9.9277526140213013e-01, +0.0000000000000000e+00) residual 1.7359634512104094e-04
RitzValue[0014]: (+9.9197441339492798e-01, +0.0000000000000000e+00) residual 5.5310265452135354e-05
RitzValue[0015]: (+9.9104154109954834e-01, +0.0000000000000000e+00) residual 4.6948611270636320e-05
RitzValue[0016]: (+9.9117732048034668e-01, +0.0000000000000000e+00) residual 2.2287280444288626e-05
RitzValue[0017]: (+9.8939478397369385e-01, +0.0000000000000000e+00) residual 1.4243196346797049e-04
RitzValue[0018]: (+9.8869597911834717e-01, +0.0000000000000000e+00) residual 5.7452856708550826e-05
RitzValue[0019]: (+9.8847001791000366e-01, +0.0000000000000000e+00) residual 3.8555528590222821e-05
RitzValue[0020]: (+9.8708879947662354e-01, +0.0000000000000000e+00) residual 5.3698193369200453e-05
RitzValue[0021]: (+9.8707050085067749e-01, +0.0000000000000000e+00) residual 1.8155218276660889e-04
RitzValue[0022]: (+9.8647540807723999e-01, +0.0000000000000000e+00) residual 6.3825000324868597e-06
RitzValue[0023]: (+9.8499268293380737e-01, +0.0000000000000000e+00) residual 2.8260240014787996e-06
EigValue[0000]: (+5.8665948191173413e-05, -9.7787320798929240e-14) residual 2.6585898922348861e-06
EigValue[0001]: (+5.3048188648382042e-05, -3.7522475982113617e-13) residual 1.0272436838931753e-06
EigValue[0002]: (+5.0591878513172599e-05, -3.8294328262414887e-14) residual 9.9061492164764786e-07
EigValue[0003]: (+5.0165841520283739e-05, -5.4687054368902595e-15) residual 1.0198635891356389e-06
EigValue[0004]: (+4.5083095304827671e-05, -1.1975237326611779e-13) residual 9.4613312739966204e-07
EigValue[0005]: (+4.4194353478463463e-05, +5.1124821610349177e-14) residual 9.5671668987051817e-07
EigValue[0006]: (+4.1298225830736364e-05, -1.4549534396403399e-13) residual 8.8610005377631751e-07
EigValue[0007]: (+3.5031547172718082e-05, +5.1144499575396692e-14) residual 9.7692600320442580e-07
EigValue[0008]: (+3.4374891371186802e-05, -2.3588335690513686e-13) residual 8.7738942511350615e-07
EigValue[0009]: (+3.1444132453230166e-05, +1.6659880566817665e-13) residual 9.6951055184035795e-07
EigValue[0010]: (+2.8076446118621838e-05, +3.0161444946074933e-13) residual 9.1210210939607350e-07
EigValue[0011]: (+2.2725920794555377e-05, -7.3138044052788593e-14) residual 9.4517548632211401e-07
EigValue[0012]: (+2.0862047144768000e-05, -2.8598314005820170e-13) residual 8.8274771314900136e-07
EigValue[0013]: (+1.9806635854017933e-05, -8.0396183208300365e-14) residual 9.5918073839129647e-07
EigValue[0014]: (+1.7295770148667583e-05, -2.9442324505256452e-14) residual 9.9019746357953409e-07
EigValue[0015]: (+1.2190263018742501e-05, +3.1244004825356804e-14) residual 9.7811835075845011e-07
EigValue[0016]: (+1.0912924172349022e-05, +2.0094914684970965e-13) residual 9.4419738161377609e-07
EigValue[0017]: (+1.0137079996516918e-05, +5.1747163338553289e-14) residual 8.8925912677950691e-07
EigValue[0018]: (+8.6395046842409958e-06, -1.3791511884154658e-13) residual 9.7570136858848855e-07
EigValue[0019]: (+8.1884400907224808e-06, -5.5533948323545103e-14) residual 9.3171115622681100e-07
EigValue[0020]: (+4.5215041065618726e-06, +3.8041330642200254e-14) residual 9.5015946044441080e-07
EigValue[0021]: (+4.0359849110594490e-06, +1.6142714165863333e-14) residual 9.9929286534461426e-07
EigValue[0022]: (+1.4269838528372897e-06, -7.2583627441699820e-14) residual 1.0032989621322486e-06
EigValue[0023]: (+1.0424518999431268e-06, +1.5489829374121987e-14) residual 1.0020094123319723e-06
```

Notice that The Ritz values are all ~1.0 and the largest Ritz value was found first. This is typical of an iterative solver such as Lanczos where the larger extreme of the spectrum appears soonest in the Krylov search space. The Chebyshev polynomial filter projected the smallest eigenvalue (1.042e-6) to the largest Ritz value (~0.997) and was therefore found first, and MUCH more quickly than if no filtering were applied.

### Using Chebyshev in your computations ###

The values one should use for Chebyshev polynomial acceleration are dependent on the problem. You will have to perform some degree of tuning on a typical problem, such as a thermalized configuration in your ensemble. The maximum eigenvalue will correspond to `--eig-amax`. You should find this value (or estimate it) and set `--eig-amax` to ~110% of its value. I.e., if your maximum eigenvalue is 4.0, set `--eig-amax 4.4` just to be safe. It is possible your ensemble could have larger eigenvalues than 4.0, and you must ensure `--eig-amax` can cover it.

The value of `--eig-amin` is slightly trickier. It needs to be small enough to suppress the part of the eigenspecturm you don't want (which is most of it) but not so small that it suppresses any part you wish to find. The author has seen from experience that it pays to be very loose with this value and not attempt to make it too small too soon. You should set `--eig-amin` to be around 1e0, perform a compuation, and lower `--eig-amin` as you see fit. Keep lowering `--eig-amin` and you will find that it converges faster and faster. Eventually, you will see that the eigensolver fails to converge at all, which means you have lowered `--eig-amin` too far. Again, from experience, the author has seen that when the largest eigenvalue in the Krylov space is say ~1e-5, a value of `--eig-amin 1e-4` (one order of magnitude larger) typically solves the problem the fastest.

We give here a procedure with a worked example to illustrate the above in a more algorithmic fashion.

1. Without using poly acc, compute the largest eigenvalue of a typical problem matrix. Increase his value by ~5-10%. It will serve as the `--eig-amax` value.


2. Use a conservatively large overestimate for `--eig-amin` and the low spectrum will be calculated. Decrease `--eig-amin` making note of the wall clock time to convergence. If your guess of `--eig-amin` is too small, the algorithm will fail to converge and no new eigenvectors will be locked. 

3. Once you have discerned the correct values for `--eig-amin` and `--eig-amax`, you should experiment with the degree of the Chebyshev polynomial. A larger degree polynomial will perform more mat-vec operations in the solver. One must find the optimum balance between number of mat-vec operations, and the IRLM iteration count to convergence.

### Chebyshev acceleration: a worked example ###

To test polynomial acceleration on your build, perform the following quick tests. We use twisted mass here only to ensure positive eigenvalues. The routine will work for any of the available actions in QUDA. Execute the following:

`./eigensolve_test --sdim 16 --tdim 16 --eig-nConv 24 --eig-nEv 24 --eig-nKr 32 --eig-use-normop true --eig-amin 1.0e-0 --eig-amax 5.0 --eig-poly-deg 80 --eig-tol 1e-6 --dslash-type twisted-mass --mass 0.01 --mu 0.01 --eig-spectrum SR --solve-type direct --eig-use-poly-acc true --eig-check-interval 10`

Notice that the solver gets stuck at around 19 locked (converged) eigenvectors. We need to adjust something to make the solver converge. Try the following:

1. Increase the minimum polynomial value to `--eig-amin 1.5`. You will see that again the eigensolver is stuck.
2. Increase the polynomial degree to `--eig-poly-deg 120`, keeping `--eig-amin 1.5`. You will see that this time the solver converged in around 60 restart iterations.
3. The above indicates that the problem was not an ill sized `--eig-amin 1.5`, but too small a polynomial degree. confirm this by using the original `--eig-amin 1.0` with the larger value `--eig-poly-deg 120`.

When you have done that, experiment further with `--eig-poly-deg` and `--eig-amin`. You may need to use a larger lattice to see significant changes in convergence time with this parameter. As a general rule, if you feel that `--eig-amin` is a reasonable size, but you still fail to see the solver converge, this typically means you need a larger polynomial degree.

Experiment with the `nKr`,`nEv` and `nConv` parameters. The author has noted that for physical QCD problems, an optimal value for `nKr` tends to be around a factor of 1.25 - 1.50 times `nEv`. 

As a final caveat, please be aware that the random lattices used in these tests are near degenerate and do not represent physical problems one will encounter. To be sure of your eigensolver tuning, please use a real example.

## Multigrid inverter + Lanczos

We have some experimental routines that use the eigenvectors of the normal operator `MdagM` as the null vectors for the prolongation and restriction of multigrid levels. To enable this, pass the parameter

```
--mg-use-low-modes <true/false>           # Use the low eigenmodes as the null vector subspace (default false)
```

to the multigrid invert test routine. At the moment, the eigensolver will detect the size of your null space (N) on th each level, make the Krylov space 1.5*N, and run until N eigenvectors have converged. An example command is given:

```
./multigrid_invert_test --sdim 16 --tdim 64 \
			--mass -0.425 \
			--solve-type direct \
			--prec single --prec-sloppy single \
			--prec-precondition single --prec-null single \
			--mg-levels 2 \
			--mg-block-size 0 2 2 2 8 \
			--mg-setup-inv 0 cg \
			--mg-setup-inv 1 cg \
			--verify false \
			--mg-nvec 0 24 \
			--mg-smoother 0 gcr \
			--mg-smoother 1 gcr \
			--mg-coarse-solver 1 gcr \
			--ngcrkrylov 25 \
			--niter 300 \
			--mg-nu-pre 0 0 \
			--mg-nu-post 0 20 \
                        --eig-max-restarts 1000 \
			--eig-check-interval 5 \
			--eig-spectrum SR \
			--eig-use-poly-acc true --eig-amin 7e-4 --eig-amax 5.5 \
			--eig-poly-deg 80 \
			--eig-tol 5e-5 --eig-use-normop true \
			--eig-arpack-check false \
			--eig-compute-svd false \
			--mg-use-low-modes true \
```

Some further experimental code can be used to deflate the coarsest grid with either low eigenmodes of the `MdagM` operator, or the low singular vectors of the `M` operator. To enable this on, for example, a 2-level solve using eigenmodes, use the following extra flags:

```
--mg-deflate-coarsest true
--mg-nvec 1 24 
--mg-coarse-solver 1 cg
```


Notice that we specify a number of coarse grid null vectors. We also force the coarsest grid to use `cg` as the so the eigenmodes of the normal operators have an effect. For the SVD, use,

```
--eig-compute-svd true
--mg-deflate-coarsest true
--mg-nvec 1 24 
--mg-coarse-solver 1 <choice>
```

## ARPACK interafce ##

In order to use the ARPACK library to solve eigen problems in QUDA, one first needs a working installation of ARPACK, which can be downloaded [here](http://www.caam.rice.edu/software/ARPACK/download.html). If you wish to use multi-GPU QUDA, ensure that both `libparpack.a` and `libarpack.a` are linked to QUDA. This will be requested of you in the `CMake` configuration screen. You must also set the fortran compiler to either gfortran/mpifort for single/multi GPU respectively (This may require a make reconfiguration.) Naturally, your ARPACK build should have used these compilers too. The performance critical step of the mat-vec operation is done on the GPU and the rest of the algorithm is performed on the host. The MPI partitioning of the host arrays is taken care of by ARPACK, and the native structures in QUDA do the same device side.

The ARPACK routines work in exactly the same way as the QUDA eigensolver routines, and as such accepts the same command line flags and QUDA parameters in the `QudaEigParam` structure. The parameters to note here are:

```
--eig-type <eigensolver>                  # The type of eigensolver to use (lanczos, irlm, arnoldi, iram, trlm,...)
--eig-arpack-check <true/false>           # Cross check the device data against ARPACK (requires ARPACK, default false)
```

In ARPACK, the `--eig-type` is always Arnoldi, hence the name ARnoldiPACKage. If you want to see how QUDA's eigensolver compares to ARPACK, set `--eig-arpack-check true`. However, be warned... ARPACK will take some time to converge... 

## Future Work ##

We are working on a full Arnoldi implementation for non-symmetric matrices. We will also implement block-solvers which utilise multiple starting guesses (and therefore multiple, mutually orthogonal Krylov search spaces) and exploit GPU parallelism even further.