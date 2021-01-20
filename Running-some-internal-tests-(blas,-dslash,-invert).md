# Running Google Tests in General

As mentioned elsewhere QUDA comes with a large number of internal tests. These are often
run as part of CI and the entire test suite can be kicked off via 
```bash
make test
```
after a build is complete. When tracking down bugs, or portability failures, one can also 
run the tests directly via `ctest` using e.g.:
```bash
ctest --output-on-failure
```
which will trigger output for failing tests.

CTest can also be used to zoom in on a failing test. E.g. if tests 5 and 6 fail
one can just get CTest to execute those, with verbosity enabled
```bash
ctest -V -I 5,6
```
 
# BLAS Tests
The BLAS tests test all the BLAS routines including the multi-blas. 
Useful arguments are:
* `--prec` (which can be e.g. `quarter`, `half`, `single` or `double`) depending on the build. 
* `--verbosity` (e.g.  `summarize`, `verbose`, `debug`) which control test verbosity
* `--gtest_list_tests` -- since `blas_test` has many tests, we can list them all in case we want to focus in on some
* `--gtest_filter=<Testname>` -- where `<Testname>` corresponds to a name of the test
* `--sdim <SPATIAL> --tdim <TEMPORAL> --Lsdim <FIFTH>` corresponding to the lattice spatial (X,Y,Z), temporal (T), and 5th dimension (for 5D chiral fermions) respectively

If no arguments are given, `blas_test` will execute all of its tests for all of its compiled precisions. If a precision is not compiled (e.g. quarter) its tests will be skipped, denoted by e.g.:
```bash
[ RUN      ] QUDA/BlasTest.verify/caxpbypzYmbwcDotProductUYNormY_quarter_double
[  SKIPPED ] QUDA/BlasTest.verify/caxpbypzYmbwcDotProductUYNormY_quarter_double (0 ms)
``` 
in the test output.

### Samples:
* To run all the correctness, and performance tests for all enabled precisions
```bash
./blas_test
```

* To run all the correctness, and performance tests for single precision:
```bash
./blas_test --prec single
```

* To run all the the performance tests for half precision:
```bash
./blas_test --prec half --gtest_filter=QUDA/BlasTest.benchmark/*
```

* To run a specific test with full debug output (e.g. of all the tuning and kernel launch parameters) on a lattice of size 32x32x32x64 sites:
```bash
 ./blas_test --gtest_filter=QUDA/BlasTest.verify/cDotProductNormA_single_single --verbosity debug --sdim 32 --tdim 64 --Lsdim 1
```
# Dslash Tests


# Invert Tests
