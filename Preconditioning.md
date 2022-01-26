Precondition an inversion with a good preconditioner speeds up the inversion.

In QUDA when using preconditioned CG (PCG) for Mobius domain wall fermion there are two options to set when choosing the preconditioner:
1. Schwarz type: additive or none. See [MSPCG](https://github.com/lattice/quda/wiki/The-Multi-Splitting-Preconditioned-Conjugate-Gradient-(MSPCG),-an-application-of-the-additive-Schwarz-Method).
2. Accelerator type: MADWF or none. See [MADWF](https://github.com/lattice/quda/wiki/An-Machine-Learning-Approach-to-Mobius-Accelerated-Domain-Wall-Fermion).

The outer product of these options give 4 different preconditioners:
| Syntax      | MADWF | No accelerator      |
| ----------- | ----------- |-------|
| Additive Schwarz      | The `MdagMLocal` op with MADWF       |The `MdagMLocal` op |
| No Schwarz            | The `MdagM` op with MADWF        | The `MdagM` op |

A test command: (note the options for `--precon-type`, `--precon-schwarz-type` and `--precon-accelerator-type`)

```
 --dim ${LOCALSIZE} --gridsize ${GRIDSIZE} \
 --load-gauge ${GAUGE} \
 --dslash-type mobius --Lsdim 12 --m5 -1.1 --b5 1.5 --c5 0.5 --mass 0.00152 \
 --verbosity verbose --verbosity-precondition summarize \
 --nsrc 6 \
 --solution-type mat --matpc even-even --solve-type normop-pc \
 --prec double --prec-sloppy half --prec-precondition half \
 --recon 12 \
 --reliable-delta 0.1 --alternative-reliable true \
 --inv-type pcg --precon-type cg/ca-cg --precon-schwarz-type additive/invalid --precon-accelerator-type madwf/invalid \
 --tol 1e-10 --tol-precondition 1e-6 --niter 14000 --maxiter-precondition 6 \
 --madwf-diagonal-suppressor 0.850 \
 --madwf-ls 4 \
 --madwf-null-miniter 100 \
 --madwf-null-tol 1e-6 \
 --madwf-train-maxiter 600 \
 --madwf-param-load true \
 --madwf-param-save false \
 --madwf-param-infile ${QUDA_RESOURCE_PATH} \
 --madwf-param-outfile ${QUDA_RESOURCE_PATH}
```
