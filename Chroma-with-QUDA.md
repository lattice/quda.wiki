TODO Include details of setting 
* `<FermAct>` from `CLOVER/SEOPREC_CLOVER`
* `<AsymmetricLinop>` `true/false`

as needed for whether we are doing asymmetric or symmetric preconditioning.


### Using QMP 

With [QMP-2.5.1](https://github.com/usqcd-software/qmp) and above, users can control the logical topology, helping improve inter/intra node layout.  In addition to the regular QMP args (-geom x y z t), one can now also pass two new args, for example:

```bash
chroma -geom/qmp-geom x y z t -qmp-logic-map 3 2 1 0 -qmp-alloc-map 3 2 1 0
```

Where the above invocation would result in the time dimension running fastest with the x dimension running slowest.