# Known Issues

### MPICH does not build mpi_f08 bindings on macOS when using Clang+gfortran

MPICH tests for Fortran 2008 support using `ISO_Fortran_Binding.h`, but this header is unavailable to Clang. When using this compiler combination OpenMPI should be used instead.

### FMS does not build with MPICH built with GCC-10/11

There is a bug in GCC 10.x, 11.x when used with MPICH. It is fixed with GCC 11.2.0. When using MPICH, GCC 11.2+ or 9.x should be used.

### Numpy does not support Python 3.10

Python 3.10 does not work with Numpy 1.20. An older version of Python should be used (3.7, 3.8, 3.9) instead.