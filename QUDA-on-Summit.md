2024-05-02

We've found compiling Quda on Summit with gcc12 has an issue compiling Eigen.  Colin Morningstar found that loading `binutils/2.40` resolved the issue.  The specific module environment we found that compiles Quda is

```
module load DefApps-2023
module load binutils/2.40
module load cuda/12.2.0
module load cmake/3.23.2
module load gcc/12.1.0
```
