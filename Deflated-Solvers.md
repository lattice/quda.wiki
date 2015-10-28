(The following will be edited and turned into real instructions on how to use the deflated solvers in QUDA)

First of all, currently we don't have command line args to launch deflation algorithms, that is you need to modify parameters in the source code.

Let's start with eigCG/incremental eigCG (see also Paper1: http://arxiv.org/abs/0707.0131 for notations):
there are 5 parameters in these solvers.
 
1. inv_param.nev specifies how many eigenvectors you want to compute during one eigCG call.
This parameter corresponds to parameter "nev" in Paper1
Remark: eigCG algorithm can compute only a small number of low-eigenvectors, typically not more then 10-16. This means that there is no much freedom here to play with. My choice is to use nev = 8 always. (Bysides, I always prefer power of 2 if possible, but the mixed precision implentation requires currently that 2*nev  % 16 = 0, due to a custom matrix-vector product)

2. inv_param.max_search_dim specifies eigenvector search space. 
This parameter corresponds to parameter "m" in Paper1
Remark: in theory, the bigger the better, e.g. if m = "number of iterations of the CG" we get full Lancosz basis (unrestarted). In practice, we are limited in memory, and I usially use 128 or 144. 
Here is the main quot: "Although it is advisable for computational reasons to keep m large, nev should not be too large because it increases the eigCG cost without providing more than a few
good eigenpair approximations from one linear system."

3. inv_param.deflation_grid specify implicitly  how many eigenvectors one wants to compute using incremntal eigCG. This parameter is used by incremental eigCG, but could be usefull for the mixed precision stand-alone eigCG solver. (see my remark below).
More precicely, the total number of eigenvectors computed during the incremental stage will be inv_param.nev*inv_param.deflation_grid.
Remark: the solver will automatically decide how many physical RHS needed to fill up the deflation grid. In the case of solo precision incrmental eigCG, inv_param.deflation_grid coincides with the number of physical RHS. In the case of mixed precison incremental eigCG, 
the deflation grid gets also contribution from "logical" RHS, which in fact correspond to iterative 
refinement cycles within a given linear system. This is a really nice feature, because number of physical RHS can be significantly smaller (e.g. I observed for cetian HISQ and TM ensembles that mixed precision incremental eigCG used just half of the total number of physical RHS needed for the solo-precision version in the incremental stage). Note here that an end-user may request an arbitrary big number of RHS in the incremental stage, the solver will detect when the deflation grid will be complete and switch to the deflation (initCG) stage.

4. inv_param.tol_restart : this parameter is used in the deflation stage by deflated CG. It specifies at what tolerance to perform the first restart of the CG solver. Now right question is how many restarts to perform, and what is criterio of those restarts. Accoding to Andreas, one should not allow more then three restarts (mostly due to overhead of the restarts). Currently the end-user cannot explicitely control all initCG restarts, but you can do it from the source code. 
Namely, in the file https://github.com/lattice/quda/blob/feature/deflation/lib/inv_eigcg_quda.cpp
line 1445 (const int max_restart_num) specifies how many restarts to perform (set to 3)
line 1449 (const double inc_tol = 1e-2) specifies how much relative residual vector should decrease for the next restart. E.g.: if inv_param.tol = 1e-10 and inv_param.tol_restart = 1e-7, and inc_tol = 1e-2, then the first restart will be when the relative residual drops to 1e-7 during the initial iterations, the second will happen when the relative residual drops to 1e-2 after the first restart and so on.

5. inv_param.cuda_prec_ritz specifies precision of eigenvectors. it was set to cuda_prec_sloppy,
but you may try full precision Ritz vectors as well (even if you choose mixed precision solver).
This is usefull in some rare cases, to see how this effect the algorimth.  

Finally line 421 (const int projection_runs) in the deflation_test.cpp indicates how many RHS one wants to solve in the projection/deflation stage. 

Additional remark: the mixed precision eigCG is based on iterative refinement scheme which can be also tuned. Here the concise description, from file
https://github.com/lattice/quda/blob/feature/deflation/lib/inv_eigcg_quda.cpp

Line 1214 (use_reduced_vector_set) must be set to true if we don't want to use all eigenvectors for the projection in the initCG stage. There are two criterio: 1) based on the  number of eigenvectors, say,  one can set just 100 eigenvectors to be used instead of nev*deflation_grid ("weak" criterio, e.g., usefull when memory does not allow for more eigenvectors) 2) based on the maximum allowed eigenvalue residual norm, e.g., if we want to use for projection only eigenvectors with eigenvalue residual norm less then , say , 1e-1 ("strong" criterio, because it allows to get rid of all those eigenvectors that don't improve deflation).
Note that this parameter is general, and also used by solo precision eigCG.

Line 1218 (eigcg_min_restarts) specifies maximum number refinement cycles  that must be done with low precision eigCG calls (I call them "eigcg_updates"). This is also maximum number of logical RHS within a single linear system. If the  solution requires more refinement cycles the remaining will be using with (projected) low-precison CG calls (I call them "cg_updates"). If you
want just one eigCG call, you may set line 1216 (use_cg_updates) to true, in this case the first iterative refinement cycle will be done with low-precision eigCG, and all remaining cycles with deflated CG. 

Ok, hopefully you reach this point:))

Alexei

P.S.: Part 2 coming very soon..

Hi Kate,
next portion of info, this time it's about GMRESDR solver (and its extension to the system with many  RHS: GMRESDR/GMRESProj)
Important advantage of the GMRESDR is that it can be used for non-symmetric systems , and only for one system. In practice, GMRESDR performs (almost) the same as a full GMRES  but with much less memory restrictions (for the cost of extra projection operations between restarts).  What is really interesting is that information extracted from one GMRESDR call can be used further for other RHS. This version is called GMRES-Proj, indicating that one uses computed (harmonic) Ritz vectors to perform projections between restarts in the regular GMRES solver. As I noted in our Skype call, Wilcox and Morgan observed that this significantly improves performance of GMRES in terms of iterations. Unfortunately I did see the same behavior , So it requires additional investigation. 

In order to run it, you need to adjust the following parameters, however there is one warning message. Namely, here I decided to reuse the same parameter set as for the eigCG, therefore it might be not so obvious for some parameters what they are responsible for. 

1) inv_param.max_search_dim specifies Arnoldi basis dimension. It corresponds to parameter m in the paper by Morgan , "GMRES
 with deflated restarting", SIAM J. Sci. Comput. 24 (2002) p. 20-37

2) inv_param.nev specifies how many harmonic Ritz vectors you want to compute.  This corresponds to the parameter k of the paper by Morgan

Remarks: we have two implementations here solo- and mix precision. For solo precision nev and max_search_dim can be arbitrary (provided nev + 1 < max_search_dim),  but for the mixed precision one has to choose nev such that (nev+1) % 16 = 0 and (max_search_dim + 1) % 16  = 0. The reason for that is a custom matrix vector product, tuned for specific block size (same issue for the eigCG). This restriction will be removed later.

3) inv_param.deflation_grid is the most obscure thing. Originally , I used it in the prototype code to restrict number of restarts, that is, technically that was the maximum number of restarts performed by GMRESDR solver.I believe  I can re-use max_iter parameter that will serve , in fact, for the same purpose. However, currently you should use deflation_grid. If you open source code 
https://github.com/lattice/quda/blob/feature/deflation/lib/inv_gmresdr_quda.cpp

see line 807,  and a while-loop stopping criteria in line 819. I think that it's better to allow GMRESDR to complete a cycle, even when the relative residual drops below desired tolerance. 
