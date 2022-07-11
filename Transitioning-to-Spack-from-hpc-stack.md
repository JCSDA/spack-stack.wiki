Spack is an open-source HPC package manager that is intended to replace hpc-stack. Spack offers many benefits over hpc-stack and has a large developer community that we can benefit from. Packages are easier to create because they are written in Python, and we can utilize the thousands of packages already available in Spack.

From a user point-of-view transitioning to Spack is just a matter of loading the necessary modules.

## Getting Started on Hera

A test installation of spack-stack is provided on Hera at:

```
module use <>
module load stack-intel/2022.1.2
module load stack-intel-oneapi-mpi/2022.1.2
module load stack-python
```

A more permanent installation will soon be provided.

## Changes

### New Packages

Some notable packages included are:

* MET/METplus for global-workflow
* METIS/ParMETIS for WW3
* JEDI dependencies
* Many Python packages
* And more...

### Meta-Modules

The `hpc-` meta modules are replaced with `stack-` meta-modules for the compiler and Python, and The `hpc` module has been removed.

### Versions

spack-stack is utilizing newer versions of many packages such as NetCDF 4.8.1 and HDF5 1.12.1. We have tested many applications and expect all newer versions to be compatible.

### NetCDF

The NetCDF is now split up into `netcdf-c`, `netcdf-fortran`, and `netcdf-cxx4` modules.

### Bundle Packages

In addition to individual modules we also provide bundle packages to make it easy to load groups of related modules for various models / applications.

The following bundles are provided:

* ufs-weather-model-env
* upp-env
* ufs-utils-env
* ufs-pyenv
* global-workflow-env
* gsi-env
* nceplibs-env

Loading one of these bundles will load all of the individual dependencies [as encoded here](https://github.com/NOAA-EMC/spack/tree/49560d7dcc02b2f27839be9c5c0926f93f1a9141/var/spack/repos/jcsda-emc-bundles/packages).

### Python Support

Spack provides support for Python packages and are treated as regular modules.

A `ufs-pyenv` bundle is provided which encompasses the Python packages used by several UFS-based models including global-workflow, ufs-weather-model, and ufs-srw-app.

See [ufs-pyenv here](https://github.com/NOAA-EMC/spack/blob/49560d7dcc02b2f27839be9c5c0926f93f1a9141/var/spack/repos/jcsda-emc-bundles/packages/ufs-pyenv/package.py)


### Shared libraries

For Spack we prefer to build shared libraries over static. This should make the linking process easier as dependent libraries are automatically linked in.
