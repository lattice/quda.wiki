This page is made to be a work-in-progress on how to compile, test, and tune the `staggered_multigrid_invert_test` test routine, which currently resides in the `feature/multigrid-circlestag` branch:

```
git clone https://github.com/lattice/quda
cd quda
git checkout feature/multigrid-circlestag
```

The content on this page generally assumes you've read the page on Wilson-type multigrid so you have a familiarity with the vocabulary used here.

# Compiling

This compile command assumes a machine with Volta GPUs---if you're running on a Pascal, etc, modify the `-DQUDA_GPU_ARCH` flag appropriately. It also assumes you want to take advantage of the automated USQCD software download and compile. (I hit some issues using that with OpenMPI 4.0.1, so I've also provided an alternative script below.)

This command assumes the source directory lives in the environment variable `${QUDA_SRC_DIRECTORY}`. 

```
cmake -DCMAKE_BUILD_TYPE=RELEASE -DQUDA_BUILD_SHAREDLIB=OFF \
-DQUDA_DIRAC_WILSON=OFF -DQUDA_DIRAC_CLOVER=OFF -DQUDA_DIRAC_CLOVER_HASENBUSCH=OFF \
-DQUDA_DIRAC_DOMAIN_WALL=OFF -DQUDA_DIRAC_TWISTED_CLOVER=OFF \
-DQUDA_DIRAC_NDEG_TWISTED_MASS=OFF -DQUDA_DIRAC_TWISTED_MASS=OFF \
-DQUDA_GPU_ARCH=sm_70 -DQUDA_QIO=ON -DQUDA_QMP=ON -DQUDA_DOWNLOAD_USQCD=ON \
-DQUDA_MULTIGRID=ON -DQUDA_LINK_HISQ=ON -DQUDA_MAX_MULTI_BLAS_N=8 ${QUDA_SRC_DIRECTORY}
cmake .
```

Please note the second `cmake .` is intentional.

## Compiling with an explicit USQCD install

This command assumes the QMP and QIO install directories are stored in the environment variables `QMP_INSTALL` and `QIO_INSTALL`, respectively.

```
cmake -DCMAKE_BUILD_TYPE=RELEASE -DQUDA_BUILD_SHAREDLIB=OFF \
-DQUDA_DIRAC_WILSON=OFF -DQUDA_DIRAC_CLOVER=OFF -DQUDA_DIRAC_CLOVER_HASENBUSCH=OFF \
-DQUDA_DIRAC_DOMAIN_WALL=OFF -DQUDA_DIRAC_TWISTED_CLOVER=OFF \
-DQUDA_DIRAC_NDEG_TWISTED_MASS=OFF -DQUDA_DIRAC_TWISTED_MASS=OFF \
-DQUDA_GPU_ARCH=sm_70 -DQUDA_QIO=ON -DQUDA_QMP=ON \
-DQUDA_LIMEHOME=${QIO_INSTALL} -DQUDA_QIOHOME=${QIO_INSTALL} -DQUDA_QMPHOME=${QMP_INSTALL} \
-DQUDA_MULTIGRID=ON -DQUDA_LINK_HISQ=ON -DQUDA_MAX_MULTI_BLAS_N=8 ${QUDA_SRC_DIRECTORY}
cmake .
```

# Running w/out deflation on the coarsest level

In practice, there are plenty of values that are best kept fixed. Values that need to be tuned are given environment variables in the command and then discussed below.

```
./staggered_multigrid_invert_test --dim ${LOCAL_DIM} --gridsize ${GRIDSIZE} --verbosity verbose --nsrc 1 \
--dslash-type asqtad --solve-type direct --compute-fat-long true \
--load-gauge ${GAUGE_PATH} --mass ${MASS} --tadpole-coeff ${TADPOLE_COEFF} --tol ${TOL} \
--prec double --prec-sloppy single --prec-precondition half --prec-null half --mg-smoother-halo-prec single \
--recon 13 --recon-sloppy 13 --recon-precondition 9 \
--mg-levels 4 --mg-coarse-solve-type 0 direct \
--mg-block-size 0 2 2 2 2 --mg-nvec 0 24 \
--mg-smoother-solve-type 0 direct --mg-smoother 0 ca-gcr --mg-nu-pre 0 0 --mg-nu-post 0 8 --mg-smoother-tol 0 1e-10  \
--mg-coarse-solve-type 1 direct-pc --mg-coarse-solver-tol 1 5e-2 \
--mg-coarse-solver-maxiter 1 16 --mg-coarse-solver 1 gcr \
--mg-setup-inv 1 cgnr --mg-setup-maxiter 1 1000 --mg-setup-tol 1 1e-5 \
--mg-block-size 1 ${FIRST_AGGREGATE} --mg-nvec 1 64 --mg-n-block-ortho 1 2 \
--mg-smoother-solve-type 1 direct-pc --mg-smoother 1 ca-gcr --mg-nu-pre 1 0 --mg-nu-post 1 2 --mg-smoother-tol 1 1e-10 \
--mg-coarse-solve-type 2 direct-pc --mg-coarse-solver-tol 2 0.25 \
--mg-coarse-solver-maxiter 2 16   --mg-coarse-solver 2 gcr \
--mg-setup-inv 2 cgnr --mg-setup-maxiter 2 1000 --mg-setup-tol 2 1e-5 \
--mg-block-size 2 ${SECOND_AGGREGATE} --mg-nvec 2 96 --mg-n-block-ortho 2 2 \
--mg-smoother-solve-type 2 direct-pc --mg-smoother 2 ca-gcr --mg-nu-pre 2 0 --mg-nu-post 2 2 --mg-smoother-tol 2 1e-10 \
--mg-coarse-solve-type 3 direct-pc --mg-coarse-solver-tol 3 2e-2 \
--mg-coarse-solver-maxiter 3 1024   --mg-coarse-solver 3 cgnr
```

This setup takes advantage of recursive preconditioning on each level. In contrast to the 2-d paper, this was found to be ideal. The choice of 8 iterations of post-smoother on the outermost level as opposed to only 2 iterations on coarser levels was intentional: HISQ MG drops the Naik (long link) term on going from the fine to pseudo-fine level, so the additional smoothing is needed to address this perturbative correction. 

## Environment variables:

### `${LOCAL_DIM}` and `${GRIDSIZE}`

_On a 16 GB GPU_, a good goal is to have a local volume of around 24x24x24x24 or 32x32x24x16 (up to permutations). With managed memory support (i.e., `export QUDA_MANAGED_MEMORY="ON"`), we should be able to push this larger, but that's a work in progress.

Due to constraints in implementation and the nature of the staggered MG algorithm, each local dimension must be divisible by 4. Further, when using ASQTAD/HISQ (anything with a long link), the local dimension must be divisible by 8. (QUDA has the requirement that the local dimension for HISQ must be at least 6.)

### `${TOL}`, `${GAUGE_PATH}`, `${MASS}`, `${TADPOLE_COEFF}`

Self explanatory.

### `${FIRST_AGGREGATE}` and `${SECOND_AGGREGATE}`

These two variables inform the aggregation sizes going from level 2 to 3 (pseudo-fine to intermediate) and level 3 to 4 (intermediate to coarsest). As a note, due to the nature of the staggered MG algorithm, the level 1 to level 2 aggregate (fine to pseudo-fine) is fixed to `2 2 2 2`, that is, a 2x2x2x2 aggregate.

Some worked examples (up to permutations):

Fine local volume `24x24x24x24` -> pseudo-fine volume `12x12x12x12`: `FIRST_AGGREGATE="3 3 3 2"`, `SECOND_AGGREGATE="2 2 2 3"`

Fine local volume `16x32x32x24` -> pseudo-fine volume `8x16x16x12`: `FIRST_AGGREGATE="2 4 4 3"`, `SECOND_AGGREGATE="2 2 2 2"`

Fine local volume `48 48 12 12` -> pseudo-fine volume `24x24x6x6`: `FIRST_AGGREGATE="2 4 3 3"`, `SECOND_AGGREGATE="6 3 1 1"`


Some intuition to work with when setting your own:

It's more instructive to first set the intermediate to coarsest aggregate, then work backwards to find the pseudo-fine to intermediate aggregate. On a 16 GB GPU, the coarsest level should have a local volume of 2x2x2x2 (odd dimensions are not allowed), and the intermediate to coarsest aggregate should be a site thinning of roughly a factor of 16. For this reason, `${SECOND_AGGREGATE}` should be (up to a permutation) something along the lines of `2 2 2 2`, `4 2 2 1`, `2 3 2 2`, etc. 

Once `${SECOND_AGGREGATE}` has been determined, `${FIRST_AGGREGATE}` follows by figuring out what takes you from the pseudo-fine to intermediate level consistent to what the intermediate level local volume should be via the process above.

# Running with CG

As a point of comparison, it's useful to also perform a solve on the staggered operator `{{m, D_eo},{D_oe,m}}` via a CG solve on the Schur preconditioned operator `m^2 - D_eo D_oe` (covered via `--test 1` in the command below). Since the staggered MG algorithm is a solve on the full operator, an MG solve to a relative residual tolerance `${TOL}` needs to be compared to a CG solve to a relative residual tolerance of `${TOL}` times `${MASS}`. In `bash`, this can be computed by `CGTOL=$(echo "$MASS $TOL" | awk ' { print $1*$2; } ')`, which we include below.

```
CGTOL=$(echo "$MASS $TOL" | awk ' { print $1*$2; } ')
./staggered_invert_test --dim ${LOCALSIZE} --gridsize ${GRIDSIZE} --verbosity verbose --nsrc 1 \
--dslash-type asqtad --test 1 --compute-fat-long true \
--load-gauge ${GAUGE_PATH} --mass ${MASS} --tadpole-coeff ${TADPOLE_COEFF} --tol ${CGTOL} \
--prec double --recon 18 --prec-sloppy half --recon-sloppy 13
```

Note above that we could be using `--recon 13 --recon-sloppy 9`, but for particularly ill-conditioned operators it seems to not making much of a time-to-solution difference...

# Running with deflation on the coarsest level

When running with deflation on the coarsest level, most of the command line arguments remain unchanged. The primary difference is the CGNR solve on the lowest level is replaced with an SVD-deflated CA-GCR solve, which is described in more detail below.

```
./staggered_multigrid_invert_test --dim ${LOCAL_DIM} --gridsize ${GRIDSIZE} --verbosity verbose --nsrc 1 \
--dslash-type asqtad --solve-type direct --compute-fat-long true \
--load-gauge ${GAUGE_PATH} --mass ${MASS} --tadpole-coeff ${TADPOLE_COEFF} --tol ${TOL} \
--prec double --prec-sloppy single --prec-precondition half --prec-null half --mg-smoother-halo-prec single \
--recon 13 --recon-sloppy 13 --recon-precondition 9 \
--mg-levels 4 --mg-coarse-solve-type 0 direct \
--mg-block-size 0 2 2 2 2 --mg-nvec 0 24 \
--mg-smoother-solve-type 0 direct --mg-smoother 0 ca-gcr --mg-nu-pre 0 0 --mg-nu-post 0 8 --mg-smoother-tol 0 1e-10  \
--mg-coarse-solve-type 1 direct-pc --mg-coarse-solver-tol 1 5e-2 \
--mg-coarse-solver-maxiter 1 16 --mg-coarse-solver 1 gcr \
--mg-setup-inv 1 cgnr --mg-setup-maxiter 1 1000 --mg-setup-tol 1 1e-5 \
--mg-block-size 1 ${FIRST_AGGREGATE} --mg-nvec 1 64 --mg-n-block-ortho 1 2 \
--mg-smoother-solve-type 1 direct-pc --mg-smoother 1 ca-gcr --mg-nu-pre 1 0 --mg-nu-post 1 2 --mg-smoother-tol 1 1e-10 \
--mg-coarse-solve-type 2 direct-pc --mg-coarse-solver-tol 2 0.25 \
--mg-coarse-solver-maxiter 2 16   --mg-coarse-solver 2 gcr \
--mg-setup-inv 2 cgnr --mg-setup-maxiter 2 1000 --mg-setup-tol 2 1e-5 \
--mg-block-size 2 ${SECOND_AGGREGATE} --mg-nvec 2 96 --mg-n-block-ortho 2 2 \
--mg-smoother-solve-type 2 direct-pc --mg-smoother 2 ca-gcr --mg-nu-pre 2 0 --mg-nu-post 2 2 --mg-smoother-tol 2 1e-10 \
--mg-coarse-solve-type 3 direct-pc --mg-coarse-solver-tol 3 0.25 \
--mg-coarse-solver 3 ca-gcr --mg-coarse-solver-ca-basis-size 3 16 --mg-coarse-solver-maxiter 3 16 \
--mg-eig 3 true --mg-eig-type 3 trlm --mg-eig-use-dagger 3 false --mg-eig-use-normop 3 true \
--mg-nvec 3 ${COARSEST_NVEC} --mg-eig-nEv 3 ${COARSEST_NEV} --mg-eig-nKr 3 ${COARSEST_NKR} --mg-eig-tol 3 1e-4 \ 
--mg-eig-poly-deg 3 ${COARSEST_POLY_DEG} --mg-eig-amin 3 ${COARSEST_AMIN} --mg-eig-amax 3 ${COARSEST_AMAX} \
--mg-eig-max-restarts 3 1000
```

## Environment variables:

### `${COARSEST_NVEC}`, `${COARSEST_NEV}`, `${COARSEST_NKR}`, `${COARSEST_POLY_DEG}`, `${COARSEST_AMIN}`, `${COARSEST_AMAX}`

Before digging into the details of coarsest level deflation, I've found that a good goal is to deflate enough singular vectors such that CA-GCR hits a residual tolerance of 0.25 in one pass, i.e., a single hit of CA-GCR(16). This can ultimately be verified by changing `--mg-coarse-solver-maxiter 3 16` to `--mg-coarse-solver-maxiter 3 1024` and confirming the coarsest solve generally converges in one pass.

From there, assuming severe ill-conditioning, I've found that a good heuristic for determining the number of eigenvectors to deflate is using `COARSEST_NVEC=128` for a 48^3 x 96 volume, and taking advantage of naive density of states scaling to modify that number of other volumes (i.e., scale by the volume: use roughly `COARSEST_NVEC=384` for a 64^3 x 128 volume, etc). Your mileage may vary, though, especially if the operator isn't painfully ill-conditioned.

Once you've determined `COARSEST_NVEC`, setting `COARSEST_NEV` to `COARSEST_NVEC+2` and `COARSEST_NKR` to `1.5*COARSEST_NVEC` tends to work empirically.

The last step is determining parameters for Chebyshev polynomial acceleration. Pending the merge of #933, a good way to determine `COARSEST_AMAX` is performing a non-accelerated Lanczos, looking for the largest singular value, then rescaling that by a factor of 1.1 to be safe. This constitutes replacing the bottom 3 lines of the command above with `--mg-nvec 3 64 --mg-eig-nEv 3 66 --mg-eig-nKr 3 198 --mg-eig-tol 3 1e-4 --mg-eig-use-poly-acc 3 false --mg-eig-max-restarts 3 1000 --mg-eig-spectrum 3 LR`. 

A good value for `COARSEST_AMIN` depends on the number of eigenvalues you intend to deflate. The eigensolver will not converge if the largest of the `COARSEST_NVEC` smallest singular values of the operator in question is larger than `COARSEST_AMIN`. In general, `COARSEST_AMIN=1e-1` is a good conservative estimate, though 1e-2 is a bit more ideal.

The last step is setting the order of the Chebyshev polynomial via `COARSEST_POLY_DEG`. This parameter has two effects: first, it reduces the number of restarts in the TRLM (at the expense of increasing the number of linear operator applications per restart). Second, it increases the ability of the TRLM to resolve near-degenerate eigenvalues. As a rough heuristic, a TRLM will struggle to resolve two eigenvalues of the polynomial accelerated operator which differ by less than the target residual of the eigensolve. The larger the order of the polynomial, the more near-degenerate eigenvalues get "pulled apart". This has an implication with the volume dependence of the eigensolver: due to an increase of the density of states, larger volumes generally require a higher order polynomial.

A further indicator that you should increase the order of your Chebyshev polynomial is monitoring the rate of convergence of the TRLM. If the number of converged eigenvalues monotonically increases per restart, your Chebyshev polynomial is high enough order. If it stalls, or does not increase monotonically, you should increase the order of the polynomial.

