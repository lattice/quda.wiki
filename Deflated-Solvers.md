First of all, currently we don't have command line args to launch deflation algorithms, that is you need to modify parameters in the source code.

### EigCG ###

Let's start with eigCG/incremental eigCG.  For details on the algorithm see the paper by [Stathopoulos and Orginos \[1\]](http://arxiv.org/abs/0707.0131).  There are 5 parameters in these solvers.
 
* `QudaInvertParam:::nev` specifies how many eigenvectors you want to compute during one eigCG call.
This parameter corresponds to parameter `nev` in [\[1\]](http://arxiv.org/abs/0707.0131).  The eigCG algorithm can compute only a small number of low eigenvectors, typically not more than 10-16. This means that there is little freedom here to play with.  Typically we use `nev = 8` always.  Note the mixed-precision implementation requires currently that `2*nev % 16 = 0`, due to a custom matrix-vector product (see issue [399](https://github.com/lattice/quda/issues/399)).

* `QudaInvertParam::max_search_dim` specifies the eigenvector search space, this corresponds to parameter `m` in [\[1\]](http://arxiv.org/abs/0707.0131).  In theory, the bigger the better, e.g., if `m =` "number of iterations of the CG" we get full Lancosz basis (unrestarted). In practice, we are limited in memory, typical values include 128 or 144.  Although it is advisable for computational reasons to keep `m` large, `nev` should not be too large because it increases the eigCG cost without providing more than a few good eigenpair approximations from one linear system.

* `QudaInvertParam::deflation_grid` specify implicitly how many eigenvectors one wants to compute using incremental eigCG: the total number of eigenvectors computed during the incremental stage will be `nev*deflation_grid`.  The solver will automatically decide how many physical RHS are needed to fill up the deflation grid.
  * In the case of solo-precision incremental eigCG, `deflation_grid` coincides with the number of physical RHS.
  * In the case of mixed-precision incremental eigCG, the deflation grid gets also contribution from "logical" RHS, which in fact corresponds to iterative refinement cycles within a given linear system.  This can reduce the  number of physical RHS to fill the eigenvector space significantly, e.g., a factor of two.

  Note here that an end-user may request an arbitrary big number of RHS in the incremental stage, the solver will detect when the deflation grid will be complete and switch to the deflation (initCG) stage.

* `QudaInvertParam::tol_restart` is used in the deflation stage by deflated CG.  It specifies at what tolerance to perform the first restart of the CG solver.  Typically more than than three restarts are not advised (mostly due to overhead of the restarts). Currently the end-user cannot explicitly control all initCG restarts, but you can do it from the source code.
Namely, in the file https://github.com/lattice/quda/blob/feature/deflation/lib/inv_eigcg_quda.cpp
line 1445 (const int max_restart_num) specifies how many restarts to perform (set to 3)
line 1449 (const double inc_tol = 1e-2) specifies how much relative residual vector should decrease for the next restart. E.g.: if inv_param.tol = 1e-10 and inv_param.tol_restart = 1e-7, and inc_tol = 1e-2, then the first restart will be when the relative residual drops to 1e-7 during the initial iterations, the second will happen when the relative residual drops to 1e-2 after the first restart and so on.

* `QudaInvertParam::cuda_prec_ritz` specifies the precision of eigenvectors, it defaults to `QudaInvertParam::cuda_prec_sloppy`, but you may try full precision Ritz vectors as well (even if you choose mixed-precision solver).

* `QudaInvertParam::use_reduced_vector_set` must be set to true if we don't want to use all eigenvectors for the projection in the initCG stage. There are two criteria: 1) based on the number of eigenvectors, say, one can set just 100 eigenvectors to be used instead of nev*deflation_grid ("weak" criterion, e.g., useful when memory does not allow for more eigenvectors) 2) based on the maximum allowed eigenvalue residual norm, e.g., if we want to use for projection only eigenvectors with eigenvalue residual norm less than, say, 1e-1 ("strong" criterion, because it allows to get rid of all those eigenvectors that don't improve deflation).  Note that this parameter is general, and also used by solo precision eigCG.

Finally line 421 (const int projection_runs) in the deflation_test.cpp indicates how many RHS one wants to solve in the projection/deflation stage. 

Additional remark: the mixed precision eigCG is based on iterative refinement scheme which can be also tuned. Here the concise description, from file
https://github.com/lattice/quda/blob/feature/deflation/lib/inv_eigcg_quda.cpp


Line 1218 (eigcg_min_restarts) specifies maximum number refinement cycles  that must be done with low precision eigCG calls (I call them "eigcg_updates"). This is also maximum number of logical RHS within a single linear system. If the  solution requires more refinement cycles the remaining will be using with (projected) low-precison CG calls (I call them "cg_updates"). If you
want just one eigCG call, you may set line 1216 (use_cg_updates) to true, in this case the first iterative refinement cycle will be done with low-precision eigCG, and all remaining cycles with deflated CG. 

### GMRES-DR ###

The important advantage of the GMRES-DR is that it can be used for non-symmetric systems, and only for one system. In practice, GMRES-DR performs (almost) the same as a full GMRES  but with much less memory restrictions (for the cost of extra projection operations between restarts).  What is really interesting is that information extracted from one GMRES-DR call can be used further for other RHS. This version is called GMRES-Proj, indicating that one uses computed (harmonic) Ritz vectors to perform projections between restarts in the regular GMRES solver.  [Morgan and Wilcox](http://arxiv.org/abs/math-ph/0405053) observed that this significantly improves performance of GMRES in terms of iterations, but this has not yet been observed here and so it requires additional investigation. 

In order to run it, you need to adjust the following parameters, noting that we're overloading the same parameters as are used for eigCG, therefore it might be not so obvious for some parameters what they are responsible for. 

* `QudaInvertParam::max_search_dim` specifies Arnoldi basis dimension. It corresponds to parameter `m` in the paper by [Morgan \[2\]](http://dl.acm.org/citation.cfm?id=587371).

* `QudaInvertParam::nev` specifies how many harmonic Ritz vectors you want to compute.  This corresponds to the parameter `k` in [\[2\]](http://dl.acm.org/citation.cfm?id=587371).

We have two implementations here solo and mixed precision.  For solo precision `nev` and `max_search_dim` can be arbitrary (provided `nev + 1 < max_search_dim`),  but for the mixed precision one has to choose `nev` such that `(nev+1) % 16 = 0` and `(max_search_dim + 1) % 16  = 0` (see issue [399](https://github.com/lattice/quda/issues/399)).

3) `QudaInvertParam::deflation_grid` is obscure: it is the maximum number of restarts performed by GMRES-DR solver.  This functionality may be repurposed elsewhere in the future, e.g., to re-use the `max_iter` parameter.  See [here](https://github.com/lattice/quda/blob/feature/deflation/lib/inv_gmresdr_quda.cpp#L800), line 807 sets `max_cycles` which is used in a while-loop stopping criteria in line 819.  The thought here is that it's better to allow GMRES-DR to complete a cycle, even when the relative residual drops below desired tolerance. 