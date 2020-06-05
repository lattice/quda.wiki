The [additive Schwarz method](https://en.wikipedia.org/wiki/Additive_Schwarz_method) is a method where the full problem domain is splitted into several smaller ones and boundary conditions are applied at these sub-domains. It is found [[arXiv:1811.08488](https://arxiv.org/abs/1811.08488)] that this method, when used as a preconditioner and with the domains being the processors/GPUs and boundary condition being Dirichlet, speeds up the conjugate gradient (CG) algorithm when the inter-processor/inter-GPU communication bandwidth lags behind the local processor/GPU throughput.

The core of MSPCG is the implementation of The the local even-odd preconditioned `MdagM` operator for (contant, real) MDWF, with zero Dirichlet boundary condition applied at the boundary of each rank. There are 4 hopping terms in the operator so a faithful implementation needs to capture the __snake__ terms that hop out of the boundary and hop back within the allowed 4 steps.

The operator can be tested with
```
tests/dslash_test \
  --matpc even-even \
  --dim 12 12 12 16 \
  --Lsdim 16 \
  --gridsize 1 1 1 1 \
  --dslash-type mobius \
  --b5 1.5 --c5 0.5 \
  --mass 0.01 \
  --prec half \
  --recon 12 \
  --test MatPCDagMatPCLocal
```

The MSPCG inverter can be tested with

```
tests/invert_test \
  --matpc even-even \
  --dim 12 12 12 16 \
  --Lsdim 12 \
  --gridsize 1 1 1 1 \
  --dslash-type mobius \
  --b5 2.5 --c5 1.5 \
  --inv-type pcg \
  --precon-type cg \
  --precon-schwarz-type additive \
  --tol 1e-10 \
  --tol-precondition 1e-6 \
  --niter 860 \
  --maxiter-precondition 6 \
  --mass 0.01 \
  --prec double \
  --prec-sloppy half \
  --prec-precondition half 
```

As a reference for the interface, the solve is invoked when we solve using either PCG or GCR as the outer solver (with PCG being superior), using CG or MR as the inner solver (with CG being superior), as well as explicitly requesting additive schwarz: 
```
inv_param.inv_type = QUDA_PCG_INVERTER;
inv_param.precon_type = QUDA_CG_INVERTER;
inv_param.schwarz_type = QUDA_ADDITIVE_SCHWARZ;
```
 
Currently only half or quarter precisions and the symmetric even-odd preconditioning is supported
```
gauge_param.cuda_prec_precondition = QUDA_HALF_PRECISION;
inv_param.cuda_prec_precondition = QUDA_HALF_PRECISION;
inv_param.matpc_type = QUDA_MATPC_EVEN_EVEN or QUDA_MATPC_ODD_ODD;
```
One needs to use a normal operator solve in order to use preconditioned CG:
```
inv_param.solution_type = QUDA_MATPCDAG_MATPC_SOLUTION;
inv_param.solve_type = QUDA_NORMOP_PC_SOLVE;