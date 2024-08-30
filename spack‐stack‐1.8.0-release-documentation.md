# WORK IN PROGRESS - THIS PAGE IS A PLACEHOLDER, SPACK-STACK-1.8.0 IS NOT YET AVAILABLE

# Officially supported spack-stack 1.8.0 installations (tier 1)

Ready-to-use spack-stack 1.8.0 installations are available on the following, fully supported platforms. This version supports JEDI-Skylab, various UFS and related applications (UFS Weather Model, EMC Global Workflow, GSI, UFS Short Range Weather Application), and several NEPTUNE applications. Amazon Web Services AMI are available in the US East 1 or 2 regions.

| Organization        | System                | Compilers          | Location                                                              | Maintainers     |
| ------------------- | --------------------- | ------------------ | --------------------------------------------------------------------- | --------------- |
| **HPC platforms**   |                       |                    |                                                                       |                 |
| MSU                 | Hercules              | GCC, Intel         | `/work/noaa/epic/role-epic/spack-stack/hercules/spack-stack-1.8.0`    | EPIC / JCSDA    |
| MSU                 | Orion                 | GCC, Intel         | `/work/noaa/epic/role-epic/spack-stack/orion/spack-stack-1.8.0`       | EPIC / JCSDA    |
| NASA                | Discover SCU16        | GCC, Intel         | `/gpfsm/dswdev/jcsda/spack-stack/scu16/spack-stack-1.8.0`             | JCSDA           |
| NASA                | Discover SCU17        | GCC, Intel         | `/gpfsm/dswdev/jcsda/spack-stack/scu17/spack-stack-1.8.0`             | JCSDA           |
| NCAR-Wyoming        | Derecho               | GCC, Intel         | `/glade/work/epicufsrt/contrib/spack-stack/derecho/spack-stack-1.8.0` | EPIC / JCSDA    |
| NOAA (NCEP)         | Acorn                 | Intel              | `/lfs/h1/emc/nceplibs/noscrub/spack-stack/spack-stack-1.8.0`          | NOAA-EMC        |
| NOAA (RDHPCS)       | Gaea                  | Intel              | `/ncrc/proj/epic/spack-stack/spack-stack-1.8.0`                       | EPIC / NOAA-EMC |
| NOAA (RDHPCS)       | Hera                  | GCC, Intel         | `/scratch1/NCEPDEV/nems/role.epic/spack-stack/spack-stack-1.8.0`      | EPIC / NOAA-EMC |
| NOAA (RDHPCS)       | Jet                   | GCC, Intel         | `/mnt/lfs4/HFIP/hfv3gfs/role.epic/spack-stack/spack-stack-1.8.0`      | EPIC / NOAA-EMC |
| U.S. Navy (HPCMP)   | Narwhal               | GCC, Intel         | `/p/app/projects/NEPTUNE/spack-stack/spack-stack-1.8.0`               | NRL             |
| U.S. Navy (HPCMP)   | Nautilus              | GCC, Intel, oneAPI | `/p/app/projects/NEPTUNE/spack-stack/spack-stack-1.8.0`               | NRL             |
| Univ. of Wisconsin  | S4                    | Intel              | `/data/prod/jedi/spack-stack/spack-stack-1.8.0`                       | JCSDA           |
| **Cloud platforms** |                       |                    |                                                                       |                 |
| Amazon Web Services | AMI Red Hat 8         | GCC                | `/home/ec2-user/spack-stack/spack-stack-1.8.0`                        | JCSDA           |
| Amazon Web Services | Parallelcluster JCSDA | GCC, Intel         | *currently unavailable*                                               | JCSDA           |
| NOAA (RDHPCS)       | RDHPCS Parallel Works | Intel              | `/contrib/spack-stack/spack-stack-1.8.0`                              | EPIC / JCSDA    |

**To use one of the above installations** via the system default environment module system, follow the instructions in the individual sections below.
For questions or problems, please consult the known issues (**MISSING LINK TO KNOWN ISSUES BELOW**), the currently open [GitHub issues](https://github.com/jcsda/spack-stack/issues), and the [GitHub discussions](https://github.com/jcsda/spack-stack/discussions) first.


## Supplemental environments
 
The following is a list of supplemental or "add-on" environments that are maintained through spack-stack. These environments are provided on a subset of the tier 1 platforms.

| Environment name | Description                                             | Platforms                         |
| ---------------- | ------------------------------------------------------- | --------------------------------- |
| gsi-addon-*      | Supports GSI and related applications                   |                                   |
| ufswm-*          | Supports UFS Weather Model with WCOSS2 package versions |                                   |


## Site-specific documentation


### MSU Orion

The following is required for using spack to build and run software with any of the compilers below.
```
module purge
module use /work/noaa/epic/role-epic/spack-stack/orion/modulefiles
```
For Intel:
```
module use /work/noaa/epic/role-epic/spack-stack/orion/spack-stack-1.8.0/envs/ue-intel-2021.9.0/install/modulefiles/Core
module load stack-intel/2021.9.0
module load stack-intel-oneapi-mpi/2021.9.0
module load stack-python/3.11.7
```
For GNU:
```
module use /work/noaa/epic/role-epic/spack-stack/orion/spack-stack-1.7.0/envs/ue-gcc-12.2.0/install/modulefiles/Core
module load stack-gcc/12.2.0
module load stack-openmpi/4.1.6
module load stack-python/3.11.7
```


### MSU Hercules

FILL IN DETAILS AS FOR ORION ABOVE


### NASA Discover SCU16

FILL IN DETAILS AS FOR ORION ABOVE


### NASA Discover SCU17

FILL IN DETAILS AS FOR ORION ABOVE


### NAVY HPCMP Narwhal

The following is required for using spack to build and run software with Intel. Don't use ``module purge`` on Narwhal!
```
umask 0022
module unload PrgEnv-cray
module load PrgEnv-intel/8.3.3
module unload intel
module load intel-classic/2023.2.0
module unload cray-mpich
module unload craype-network-ofi
module load craype-network-ucx
module load cray-mpich-ucx/8.1.21
module load libfabric/1.12.1.2.2.1
module unload cray-libsci
module load cray-libsci/23.05.1.4

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-1.8.0/envs/ue-intel-2021.10.0/install/modulefiles/Core
module load stack-intel/2021.10.0
module load stack-cray-mpich/8.1.21
module load stack-python/3.11.7
```
The following is required for using spack to build and run software with GNU. Don't use ``module purge`` on Narwhal!
```
umask 0022
module unload PrgEnv-cray
module load PrgEnv-gnu/8.3.3
module unload gcc
module load gcc/10.3.0
module unload cray-mpich
module unload craype-network-ofi
module load craype-network-ucx
module load cray-mpich-ucx/8.1.21
module load libfabric/1.12.1.2.2.1
module unload cray-libsci
module load cray-libsci/23.05.1.4

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-1.8.0/envs/ue-gcc-10.3.0/install/modulefiles/Core
module load stack-gcc/10.3.0
module load stack-cray-mpich/8.1.21
module load stack-python/3.11.7
```


### NAVY HPCMP Nautilus

The following is required for using spack to build and run software with any of the compilers below.
```
module purge
```
For Intel classic:
```
module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-1.8.0/envs/ue-intel-2021.5.0/install/modulefiles/Core
module load stack-intel/2021.5.0
module load stack-openmpi/4.1.6
module load stack-python/3.11.7
```
For GNU:
```
**MISSING**
```
For Intel oneAPI (LLVM compilers with `ifort` instead of `ifx`):
```
**MISSING**
```


### NCAR-Wyoming Derecho


### NOAA Acorn (WCOSS2 test system)


### NOAA Parallel Works (AWS, Azure, Gcloud)


### NOAA RDHPCS Gaea


### NOAA RDHPCS Hera


### NOAA RDHPCS Jet


### UW (Univ. of Wisconsin) S4


### Amazon Web Services Parallelcluster Ubuntu 20.04


### Amazon Web Services Red Hat 8


## Known issues