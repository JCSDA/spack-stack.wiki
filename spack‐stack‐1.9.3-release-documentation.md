# WORK IN PROGRESS

This page is currently being updated. The information below may not be valid or incomplete. Please check back later.

# Preamble

Make sure to check the [Known Issues](https://github.com/JCSDA/spack-stack/wiki/spack%E2%80%90stack%E2%80%901.9.3-release-documentation#known-issues) section at the bottom of this page.

# Officially supported spack-stack 1.9.3 installations (tier 1)

This is the documentation at the time the release was rolled out. For post-release updates, see [here](https://github.com/JCSDA/spack-stack/wiki/Post%E2%80%90release-updates-for-spack%E2%80%90stack%E2%80%901.9.3).

Ready-to-use spack-stack 1.9.3 installations are available on the following, fully supported platforms. This version supports JEDI-Skylab, various UFS and related applications (UFS Weather Model, EMC Global Workflow, GSI, UFS Short Range Weather Application), and several NEPTUNE applications.

In column *Compilers*, GCC refers to combinations of ``gcc/g++/gfortran``, Intel refers to ``icc/icpc/ifort``, oneAPI refers to ``icx/icpx/ifort``, and ``oneAPI-ifx`` refers to ``icx/icpx/ifx``.

| Organization        | System                | Compilers               | Maintainers     |
| ------------------- | --------------------- | ----------------------- | --------------- |
| **HPC platforms**   |                       |                         |                 |
| MSU                 | Hercules              | GCC, oneAPI             | EPIC / JCSDA    |
| MSU                 | Orion                 | oneAPI                  | EPIC / JCSDA    |
| NASA                | Discover SCU17        | GCC, oneAPI             | JCSDA           |
| NASA                | NAS                   | GCC, oneAPI             | GMAO            |
| NCAR-Wyoming        | Derecho               | GCC, oneAPI             | EPIC / JCSDA    |
| NOAA (NCEP)         | Acorn                 | TBD                     | NOAA-EMC        |
| NOAA (RDHPCS)       | Gaea C6               | Intel                   | EPIC / NOAA-EMC |
| NOAA (RDHPCS)       | Hera                  | GCC, oneAPI             | EPIC / NOAA-EMC |
| NOAA (RDHPCS)       | Ursa                  | GCC, oneAPI             | EPIC / NOAA-EMC |
| U.S. Navy (HPCMP)   | Narwhal               | GCC, oneAPI             | NRL             |
| U.S. Navy (HPCMP)   | Nautilus              | GCC, oneAPI             | NRL             |
| Univ. of Wisconsin  | S4                    | TBD                     | JCSDA           |
| **Cloud platforms** |                       |                         |                 |
| Amazon Web Services | AMI Red Hat 8         | TBD                     | JCSDA           |
| Amazon Web Services | Parallelcluster JCSDA | TBD                     | JCSDA           |
| NOAA (RDHPCS)       | RDHPCS Parallel Works | oneAPI                  | EPIC / JCSDA    |

**To use one of the above installations** via the system default environment module system, follow the instructions in the individual sections below.
For questions or problems, please consult the [known issues](https://github.com/JCSDA/spack-stack/wiki/spack%E2%80%90stack%E2%80%901.9.3-release-documentation-(placeholder)#known-issues), the currently open [GitHub issues](https://github.com/jcsda/spack-stack/issues), and the [GitHub discussions](https://github.com/jcsda/spack-stack/discussions) first.

## Supplemental environments
 
The following is a list of supplemental or "add-on" environments that are maintained through spack-stack. These environments are provided on a subset of the tier 1 platforms. To use them, replace `ue-COMPILER-VERSION` in the instructions below with the add-on environment name.

| Environment name | Description                                             | Platforms                   |
| --------------------- | ---------------------------------------------------------- | --------------------------- |
| ce-*                  | Supports CYLC workflow (standalone environment)            | Nautilus, Narwhal           |
| gsi-addon-*           | Supports GSI and related applications                      |                             |
| ne-*                  | Supports NRL's NEPTUNE atmospheric model with xNRL         | Nautilus, Narwhal           |
| ufswm-*               | Supports UFS Weather Model with WCOSS2 package versions    |                             |
| ue-*-crtm-fix-3.1.1.3 | Same as ue-*, but uses crtm-fix@3.1.1.3 instead of 3.1.1.2 | all tier-1 platforms        |

### Install instructions for supplemental environments

For general instructions for installing add-on environments that make use of the installations available on tier-1 platforms, see https://spack-stack.readthedocs.io/en/latest/AddingTestPackages.html.

#### ce-*

The CYLC standalone environment is not a chained environment and is installed independently from the standard unified environment. To install this environment, simply replace `unified-dev` in the `spack stack create env` call with `cylc-dev`, and use `gcc` (this environment will not compile with any other compiler at this time). For example:
```
spack stack create env --name=ce-gcc-13.4.0 --site=nautilus --compiler=gcc --template=cylc-dev
```
There are important differences in using the CYLC environment compared to all the other environments: For this environment, we do not use the spack-stack generated modulefiles, but instead take advantage of a spack environment _view_. This view is generated in `/full/path/to/ce-COMPILER-VERSION/view`. The recommended way of using `cylc` and encapsulate it entirely from any environment loaded in the `cylc` tasks is to generate a `cylc-wrapper` and either call the wrapper directly or alias it with `alias cylc=/path/to/cylc-wrapper`. An example `cylc-wrapper` is provided here, where it is assumed that `CYLC_INSTALL_PREFIX` points to the environment view.
```
#!/bin/bash

[ -z ${CYLC_INSTALL_PREFIX} ] && echo "Environment variable CYLC_INSTALL_PREFIX not set!" && exit 1

PATH=${CYLC_INSTALL_PREFIX}/bin:$PATH
cylc "$@"
```

#### gsi-addon-*

The add-on environment for GSI is maintained under the [gsi-addon-dev](https://github.com/JCSDA/spack-stack/tree/develop/configs/templates/gsi-addon-dev) template.

#### ne-*

The NEPTUNE standalone environment is not a chained environment and is installed independently from the standard unified environment. To install this environment, simply replace `unified-dev` in the `spack stack create env` call with `neptune-dev`, for example:
```
spack stack create env --name=ne-oneapi-2024.2.1 --site=nautilus --compiler=oneapi --template=neptune-dev
```

#### ufswm-*

The [ufs-weather-model-static](https://github.com/JCSDA/spack-stack/tree/develop/configs/templates/ufs-weather-model-static) template is installed on several systems as a standalone (non-chained) environment that attempts to follow the package versions available on WCOSS2.

#### ue-*-crtm-fix-3.1.1.3

These addon (chained environment) inherit from the corresponding ue-* environment for each compiler. The difference to the upstream environment is solely the version of the crtm-fix coefficients used by crtm@3.1.1-build1: 3.1.1.2 is replaced with 3.1.1.3 that contains updated coefficients for the GOES 19 satellite. Other crtm versions point to their own version of the fixed files, but users can manually point their application to the 3.1.1.3 fixed files if necessary.

Installation instructions for this addon environment are provided [here](https://github.com/JCSDA/spack-stack/pull/1778).

## Site-specific documentation

### MSU Orion

The following is required for using spack to build and run software with any of the compilers below.
```
module purge
```
For Intel oneAPI (`icx`, `icpx`, `ifort`):
```
module use /apps/contrib/spack-stack/spack-stack-1.9.2/envs/ue-oneapi-2024.1.0/install/modulefiles/Core
module load stack-oneapi/2024.2.1
module load stack-intel-oneapi-mpi/2021.13
module load stack-python/3.11.7
```

### MSU Hercules

The following is required for using spack to build and run software with any of the compilers below.
```
module purge
```
For GNU:
```
module use /apps/contrib/spack-stack/spack-stack-1.9.2/envs/ue-gcc-13.3.0/install/modulefiles/Core
module load stack-gcc/13.3.0
module load stack-openmpi/4.1.6
module load stack-python/3.11.7
```
For Intel oneAPI (`icx`, `icpx`, `ifort`):
```
module use /apps/contrib/spack-stack/spack-stack-1.9.2/envs/ue-oneapi-2024.1.0/install/modulefiles/Core
module load stack-oneapi/2024.2.1
module load stack-intel-oneapi-mpi/2021.13
module load stack-python/3.11.7
```

### NASA Discover SCU17

The following is required for using spack to build and run software with any of the compilers below.
```
module purge
module use /discover/swdev/gmao_SIteam/modulefiles-SLES15
module use /discover/swdev/jcsda/spack-stack/scu17/modulefiles
```
For GNU:
```
module use /gpfsm/dswdev/jcsda/spack-stack/scu17/spack-stack-1.9.3/envs/ue-gcc-12.3.0/install/modulefiles/Core
module load stack-gcc/12.3.0
module load stack-openmpi/4.1.6
module load stack-python/3.11.7
```
For oneAPI:
```
module use /gpfsm/dswdev/jcsda/spack-stack/scu17/spack-stack-1.9.3/envs/ue-oneapi-2024.2.0/install/modulefiles/Core
module load stack-oneapi/2024.2.0
module load stack-intel-oneapi-mpi/2021.13
module load stack-python/3.11.7
```

### NASA NAS

The following is required for using spack to build and run software with any of the compilers below.
```
module purge
module use /nobackup/gmao_SIteam/modulefiles
```
For GNU:
```
module use /nobackup/gmao_SIteam/spack-stack/spack-stack-1.9.3/envs/ue-gcc-12.3.0/install/modulefiles/Core
module load stack-gcc/12.3.0
module load stack-openmpi/4.1.8
module load stack-python/3.11.7
```
For Intel oneAPI (`icx`, `icpx`, `ifort`):
```
module use /nobackup/gmao_SIteam/spack-stack/spack-stack-1.9.3/envs/ue-oneapi-2024.2.0/install/modulefiles/Core
module load stack-oneapi/2024.2.0
module load stack-mpt/2.30
module load stack-python/3.11.7
```

### NAVY HPCMP Narwhal

The following is required for using spack to build and run software with Intel oneAPI. Don't use ``module purge`` on Narwhal!
```
module unload PrgEnv-cray
module load PrgEnv-intel/8.4.0
module unload intel
module load intel/2024.2
module unload craype-network-ofi
module load craype-network-ucx
module unload cray-mpich
module load cray-mpich-ucx/8.1.26
module load libfabric/1.12.1.2.2.1
module unload cray-libsci
module load cray-libsci/23.05.1.4

prepend-path MODULEPATH /p/app/projects/NEPTUNE/spack-stack/spack-stack-1.9.3/envs/ue-oneapi-2024.2.0/install/modulefiles/Core
module load stack-oneapi/2024.2.0
module load stack-cray-mpich/8.1.26
module load stack-python/3.11.7
```
For the NEPTUNE standalone environment (`ne-oneapi-2024.2.0`), substitute `ue-oneapi-2024.2.0` with `ne-oneapi-2024.2.0`.

The following is required for using spack to build and run software with GNU. Don't use ``module purge`` on Narwhal!
```
module unload PrgEnv-cray
module load PrgEnv-gnu/8.4.0
module unload gcc
module load gcc/10.3.0
module unload craype-network-ofi
module load craype-network-ucx
module unload cray-mpich
module load cray-mpich-ucx/8.1.26
module load libfabric/1.12.1.2.2.1
module unload cray-libsci
module load cray-libsci/23.05.1.4

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-1.9.3/envs/ue-gcc-10.3.0/install/modulefiles/Core
module load stack-gcc/10.3.0
module load stack-cray-mpich/8.1.26
module load stack-python/3.11.7
```
For the NEPTUNE standalone environment (`ne-gcc-10.3.0`), substitute `ue-gcc-10.3.0` with `ne-gcc-10.3.0`.

A CYLC standalone environment is available with `gcc-10.3.0` and can be used as described earlier on this page. The environment view is:
```
/p/app/projects/NEPTUNE/spack-stack/spack-stack-1.9.3/envs/ce-gcc-10.3.0/view
```
 
### NAVY HPCMP Nautilus

The following is required for using spack to build and run software with any of the compilers below.
```
module purge
```
For Intel oneAPI (`icx`, `icpx`, `ifort`):
```
module use /p/app/projects/NEPTUNE/spack-stack/oneapi-2024.2.1/modulefiles
module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-1.9.3/envs/ue-oneapi-2024.2.1/install/modulefiles/Core
module load stack-oneapi/2024.2.1
module load stack-intel-oneapi-mpi/2021.13
module load stack-python/3.11.7
```
For the NEPTUNE standalone environment (`ne-oneapi-2024.2.1`), substitute `ue-oneapi-2024.2.1` with `ne-oneapi-2024.2.1`.

For GNU:
```
module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-1.9.3/envs/ue-gcc-11.2.1/install/modulefiles/Core
module load stack-gcc/11.2.1
module load stack-openmpi/5.0.1
module load stack-python/3.11.7
```
For the NEPTUNE standalone environment (`ne-gcc-11.2.1`), substitute `ue-gcc-11.2.1` with `ne-gcc-11.2.1`.

A CYLC standalone environment is available with `gcc-11.2.1` and can be used as described earlier on this page. The environment view is:
```
/p/app/projects/NEPTUNE/spack-stack/spack-stack-1.9.3/envs/ce-gcc-11.2.1/view
```

### NCAR-Wyoming Derecho

The following is required for using spack to build and run software with any of the compilers below.
```
module purge
```
For Intel LLVM (`icx`, `icpx`, `ifort`):
```
module use /lustre/desc1/scratch/epicufsrt/contrib/modulefiles_extra
module use /glade/work/epicufsrt/contrib/spack-stack/derecho/spack-stack-1.9.3/envs/ue-oneapi-2024.2.1/install/modulefiles/Core
module load stack-oneapi/2024.2.1
module load stack-cray-mpich/8.1.29
module load stack-python/3.11.7
```
For GNU:
```
module use /lustre/desc1/scratch/epicufsrt/contrib/modulefiles_extra
module use /glade/work/epicufsrt/contrib/spack-stack/derecho/spack-stack-1.9.3/envs/ue-gcc-12.4/install/modulefiles/Core
module load stack-gcc/12.4.0
module load stack-cray-mpich/8.1.29
module load stack-python/3.11.7
```

### NOAA Parallel Works (AWS, Azure, Gcloud)

The following is required for using spack to build and run software with the compiler below.
```
module purge
```
For Intel oneAPI (`icx`, `icpx`, `ifort`):
```
module use /contrib/spack-stack-rocky8/spack-stack-1.9.3/envs/ue-oneapi-2024.2.1/install/modulefiles/Core
module load stack-oneapi/2024.2.1
module load stack-intel-oneapi-mpi/2021.13
module load stack-python/3.11.7
```

### NOAA RDHPCS Gaea - C5

Support for spack-stack on Gaea C5 ended February 2025. spack-stack-1.9.3 will not be installed on C5; the most recent version is spack-stack-1.8.0.

### NOAA RDHPCS Gaea - C6

The following is required for using spack to build and run software with the compiler below. Don't use ``module purge`` on Gaea - C6!

For Intel oneAPI (`icx`, `icpx`, `ifort`):
```
module use /ncrc/proj/epic/spack-stack/c6/spack-stack-1.9.3/envs/ue-oneapi-2024.2.1/install/modulefiles/Core
module load stack-oneapi/2024.2.1
module load stack-cray-mpich/8.1.32
module load stack-python/3.11.7
```

### NOAA RDHPCS Hera

Note. spack-stack-1.9.3 is only supported on the regular login nodes (`hfe*`) and the compute nodes, not on the dedicated `hecflow01` node.

The following is required for using spack to build and run software with any of the compilers below.
```
module purge
```
For Intel oneAPI (`icx`, `icpx`, `ifort`):
```
module use /contrib/spack-stack/spack-stack-1.9.3/envs/ue-oneapi-2024.2.1-no-arch/install/modulefiles/Core
module load stack-oneapi/2024.2.1
module load stack-intel-oneapi-mpi/2021.13
module load stack-python/3.11.7
```
For GNU:
```
module use /contrib/spack-stack/installs/gnu/modulefiles
module use /contrib/spack-stack/installs/openmpi/modulefiles
module use /contrib/spack-stack/spack-stack-1.9.3/envs/ue-gcc-13.3.0-no-arch/install/modulefiles/Core
module load stack-gcc/13.3.0
module load stack-openmpi/4.1.6
module load stack-python/3.11.7
```

### NOAA RDHPCS Ursa

The following is required for using spack to build and run software with any of the compilers below.
```
module purge
```
For Intel oneAPI (`icx`, `icpx`, `ifort`):
```
module use /contrib/spack-stack/spack-stack-1.9.3/envs/ue-oneapi-2024.2.1/install/modulefiles/Core
module load stack-oneapi/2024.2.1
module load stack-intel-oneapi-mpi/2021.13
module load stack-python/3.11.7
```
For GNU:
```
module use /contrib/spack-stack/spack-stack-1.9.3/envs/ue-gcc-12.4.0/install/modulefiles/Core
module load stack-gcc/12.4.0
module load stack-openmpi/4.1.6
module load stack-python/3.11.7
```

### NOAA RDHPCS Jet

Support for spack-stack on Jet ended February 2025. spack-stack-1.9.3 will not be installed on Jet; the most recent version is spack-stack-1.8.0.

### NOAA NCEP Acorn

When installing packages with spack-stack, to avoid various issues, avoid the system Python (3.6) and use:
```
module load gcc/10.3.0 python/3.11.7
```
before running setup.sh ($SPACK_PYTHON should point to a Python executable other than the one in /usr/bin).

In the 1.9.3 release, the following installations are available:
 - /lfs/h1/emc/nceplibs/noscrub/spack-stack/spack-stack-1.9.3/envs/ue-oneapi-2024.2.1/install/modulefiles/Core
 - /lfs/h1/emc/nceplibs/noscrub/spack-stack/spack-stack-1.9.3/envs/ue-oneapi-2024.2.1-ifort/install/modulefiles/Core
 - /lfs/h1/emc/nceplibs/noscrub/spack-stack/spack-stack-1.9.3/envs/ue-oneapi-2024.2.1-scotch-oneapi/install/modulefiles/Core
 - /lfs/h1/emc/nceplibs/noscrub/spack-stack/spack-stack-1.9.3/envs/ue-oneapi-2024.2.1-ifort-scotch-oneapi/install/modulefiles/Core
 - /lfs/h1/emc/nceplibs/noscrub/spack-stack/spack-stack-1.9.3/envs/ue-intel-19/install/modulefiles/Core

### UW (Univ. of Wisconsin) S4

**NEEDS UPDATING**

The following is required for using spack to build and run software with any of the compilers below.
For Intel (classic):
```
module purge
module use /data/prod/jedi/spack-stack/spack-stack-1.8.0/envs/ue-intel-2021.10.0/install/modulefiles/Core
module load stack-intel/2021.10.0
module load stack-intel-oneapi-mpi/2021.10.0
module load stack-python/3.11.7
```

### Amazon Web Services Parallelcluster Ubuntu 20.04

**MISSING**

### Amazon Web Services Red Hat 8

**MISSING**

## Known issues

### met@12.0.1 build errors with older versions of gcc

The updated version of `met@12.0.1` doesn't build with older versions of `gcc`, for example `gcc@10.3.0`. The error is:
```
In file included from /opt/cray/pe/gcc/10.3.0/snos/include/g++/cerrno:42,
                 from /opt/cray/pe/gcc/10.3.0/snos/include/g++/ext/string_conversions.h:44,
                 from /opt/cray/pe/gcc/10.3.0/snos/include/g++/bits/basic_string.h:6545,
                 from /opt/cray/pe/gcc/10.3.0/snos/include/g++/string:55,
                 from /opt/cray/pe/gcc/10.3.0/snos/include/g++/bits/locale_classes.h:40,
                 from /opt/cray/pe/gcc/10.3.0/snos/include/g++/bits/ios_base.h:41,
                 from /opt/cray/pe/gcc/10.3.0/snos/include/g++/ios:42,
                 from /opt/cray/pe/gcc/10.3.0/snos/include/g++/ostream:38,
                 from /opt/cray/pe/gcc/10.3.0/snos/include/g++/iostream:39,
                 from temp_file.cc:12:
temp_file.cc: In function 'void remove_temp_file(ConcatString)':
temp_file.cc:68:8: error: local external declaration 'int* __errno_location()' [-fpermissive]
   68 |    int errno;
      |        ^~~~~
/usr/include/errno.h:37:13: note: does not match previous declaration 'int* __errno_location()'
   37 | extern int *__errno_location (void) __THROW __attribute_const__;
      |             ^~~~~~~~~~~~~~~~
make[4]: *** [Makefile:673: libvx_config_a-temp_file.o] Error 1
```
The offending code is already fixed upstream in `met@12.1.0`. To fix this build error, allow spack to install all other packages of the unified environment using the usual commands, then follow this procedure:
```
spack clean -a
spack stage met
# edit cache/build_stage/neptune/spack-stage-met-12.0.1-YOUR-HASH-HERE/spack-src/src/basic/vx_config/temp_file.cc
# and remove the line containing "int errno"
spack install --dont-restage --verbose --no-cache
```

```
```