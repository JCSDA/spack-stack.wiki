# WORK IN PROGRESS

**This page is actively being worked on. The spack-stack-2.2.0 release is planned for October 30, 2026. The information below may be in anticipation of the release and therefore may not be valid until this notice is removed.**

## Overview

This page provides end user documentation for spack-stack-2.2.0 of 2026/10/30. The purpose of this document is mainly to provide information on using spack-stack environments on fully supported tier 1 platforms; certain additional information is included (e.g. known issues) that likely differs between releases of spack-stack. For all other information not covered here, refer to the [Developer and advanced user docs](Developer-Corner).

* [Preconfigured (tier-1) sites](Release-2.2.0#preconfigured-sites)
* [Post-release updates](Release-2.2.0#post-release-updates)
* [Special environments](Release-2.2.0#special-environments)
* [Versions](Release-2.2.0#versions)
* [Known Issues](Release-2.2.0#known-issues)

### Preconfigured sites

Fully supported sites for this release are listed in the order of deployment. The spack-stack-2.2.0 release is deployed in subdirectory `spack-stack-2.2.0` under the top-level spack-stack directory in the table on each of the systems.

| Organization        | System                | Compilers          | Location of top-level spack-stack directory          | Maintainers     | updated for 2.2.0 |
| ------------------- | --------------------- | ------------------ | ---------------------------------------------------- | --------------- | ----------------- |
| **HPC systems**     |
| NASA                | Discover              | GCC, oneAPI        | `/discover/nobackup/projects/gmao/SIteam/spack-stack` | NASA GMAO      | x                 
|                     | NAS                   | GCC, oneAPI        | `/nobackup/gmao_SIteam/spack-stack`                  | NASA GMAO       | x                 
| U.S. Navy (NRL)     | Atlantis              | GCC, oneAPI, LLVM  | `/gpfs/neptune/spack-stack`                          | NRL             | x                 
| U.S. Navy (HPCMP)   | Blueback              | GCC, oneAPI        | `/p/app/projects/NEPTUNE/spack-stack`                | NRL             | x                 
|                     | Narwhal               | GCC, oneAPI        | `/p/app/projects/NEPTUNE/spack-stack`                | NRL             | x                 
|                     | Nautilus              | GCC, oneAPI        | `/p/app/projects/NEPTUNE/spack-stack`                | NRL             | x                 
| NCAR                | [Derecho](#ncar-mmm-derecho)| GCC, oneAPI        | `/glade/work/spk_stk_adm/contrib/spack-stack/derecho`  | NCAR MMM | x       |                   
| NOAA                | Gaea-C6               | oneAPI             | `/ncrc/proj/epic/spack-stack/c6`                     | EPIC            | x       |                   
|                     | Gaea-C7               | oneAPI             | `/ncrc/proj/epic/spack-stack/c7`                     | EPIC            | x       |                   
|                     | Hercules              | GCC, oneAPI        | `/apps/contrib/spack-stack`                          | EPIC            | x       |                   
|                     | Orion                 | oneAPI             | `/apps/contrib/spack-stack`                          | EPIC            | x       |                   
|                     | Ursa                  | GCC, oneAPI        | `/contrib/spack-stack`                               | EPIC            | x       |                   
|                     | Acorn                 | Intel Classic, oneAPI | `/lfs/h1/emc/nceplibs/noscrub/spack-stack/`       | NOAA EMC        |                   
| **Cloud platforms** |
| NOAA                | Parallel Works AWS    | GCC, oneAPI        | `/contrib/spack-stack-rocky9/`                       | EPIC            | x       |                   
| NOAA                | Parallel Works Azure  | GCC, oneAPI        | `/contrib/spack-stack-rocky9/`                       | EPIC            | x       |                   
| NOAA                | Parallel Works Gcloud | GCC, oneAPI        | `/contrib/spack-stack-rocky9/`                       | EPIC            | x       |                  
| U.S. Navy (HPCMP)   | HPCMP Parallel Works  |                    | not yet supported                                    | NRL             | -                 

The following subsections describe the necessary commands to use spack-stack-2.2.0 environments on the respective platforms.

#### NASA Discover

The following is required for using spack to build and run software with any of the compilers below. 

GCC
```
module purge

module use /discover/swdev/gmao_SIteam/modulefiles-SLES15
module use /discover/nobackup/projects/gmao/SIteam/spack-stack/spack-stack-2.2.0/envs/ue-gcc-15.2.0/modules/Core

module load stack-gcc/15.2.0
module load stack-openmpi/5.0.10
```

Intel oneAPI 2024.2 (`ifort`)
```
module purge

module use /discover/swdev/gmao_SIteam/modulefiles-SLES15
module use /discover/nobackup/projects/gmao/SIteam/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2024.2.0/modules/Core

module load stack-intel-oneapi-compilers/2024.2.0
module load stack-intel-oneapi-mpi/2021.13
```

Intel oneAPI 2025.3 (`ifx`)
```
module purge

module use /discover/swdev/gmao_SIteam/modulefiles-SLES15
module use /discover/nobackup/projects/gmao/SIteam/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2025.3.0/modules/Core

module load stack-intel-oneapi-compilers/2025.3.0
module load stack-intel-oneapi-mpi/2021.17
```

#### NASA NAS - TOSS4

The instructions below are for the [NASA NAS facility](https://www.nas.nasa.gov/hecc/index.html) for use on the Electra and Aitken machines. NOTE: These modules will *NOT* work on the new TOSS5-based Athena platform (aka the AMD Turin nodes) due to the different operating system and compiler environment.

GCC
```
module purge

module use /nobackup/gmao_SIteam/modulefiles
module use /nobackup/gmao_SIteam/spack-stack/spack-stack-2.2.0/envs/toss4/ue-gcc-15.2.0/modules/Core

module load stack-gcc/15.2.0
module load stack-openmpi/4.1.8
```

Intel oneAPI 2024.2 (`ifort`)
```
module purge

module use /nobackup/gmao_SIteam/modulefiles
module use /nobackup/gmao_SIteam/spack-stack/spack-stack-2.2.0/envs/toss4/ue-oneapi-2024.2.0/modules/Core

module load stack-intel-oneapi-compilers/2024.2.0
module load stack-intel-oneapi-mpi/2021.13
```

Intel oneAPI (`ifx`)
```
module purge

module use /nobackup/gmao_SIteam/modulefiles
module use /nobackup/gmao_SIteam/spack-stack/spack-stack-2.2.0/envs/toss4/ue-oneapi-2025.3.0/modules/Core

module load stack-intel-oneapi-compilers/2025.3.0
module load stack-intel-oneapi-mpi/2021.17
```

#### NASA NAS - TOSS5

The instructions below are for the [NASA NAS facility](https://www.nas.nasa.gov/hecc/index.html) for use on the Athena machines. NOTE: These modules will *NOT* work on the TOSS4-based platforms due to the different operating system and compiler environment.

GCC
```
module purge

module use /nobackup/gmao_SIteam/modulefiles-TOSS5
module use /nobackup/gmao_SIteam/spack-stack/spack-stack-2.2.0/envs/toss5/ue-gcc-15.3.0/modules/Core

module load stack-gcc/15.3.0
module load stack-cray-mpich/8.1.33
```

Intel oneAPI (`ifort`)
```
module purge

module use /nobackup/gmao_SIteam/modulefiles-TOSS5
module use /nobackup/gmao_SIteam/spack-stack/spack-stack-2.2.0/envs/toss5/ue-oneapi-2024.2.0/modules/Core

module load stack-intel-oneapi-compilers/2024.2.0
module load stack-cray-mpich/8.1.33
```

Intel oneAPI (`ifx`)
```
module purge

module use /nobackup/gmao_SIteam/modulefiles-TOSS5
module use /nobackup/gmao_SIteam/spack-stack/spack-stack-2.2.0/envs/toss5/ue-oneapi-2025.3.0/modules/Core

module load stack-intel-oneapi-compilers/2025.3.0
module load stack-cray-mpich/8.1.33
```

#### U.S. Navy (NRL Atlantis)

The instructions below load the NEPTUNE/JEDI environment instead of the unified environment. For all compilers except LLVM, the unified environment can be loaded with the same instructions by replacing `ne-<compiler>-<version>` with `ue-<compiler>-<version>`.

GCC
```
module purge
module load slurm

module use /gpfs/neptune/spack-stack/gcc-13.4.0/modulefiles
module use /gpfs/neptune/spack-stack/openmpi-5.0.11/gcc-13.4.0/modulefiles
module use /gpfs/neptune/spack-stack/spack-stack-2.2.0/envs/ne-gcc-13.4.0/modules/Core

module load stack-gcc/13.4.0
module load stack-openmpi/5.0.11
```

Intel oneAPI
```
module purge
module load slurm
module load gcc/11.2.0

module use /gpfs/neptune/spack-stack/oneapi-2026.0.0/modulefiles
module use /gpfs/neptune/spack-stack/spack-stack-2.2.0/envs/ne-oneapi-2026.0.0/modules/Core

module load stack-intel-oneapi-compilers/2026.0.0
module load stack-intel-oneapi-mpi/2021.18
```

LLVM
```
module purge
module load slurm

module use /gpfs/neptune/spack-stack/llvm-23.1.2/modulefiles
module use /gpfs/neptune/spack-stack/openmpi-5.0.11/llvm-23.1.2/modulefiles
module use /gpfs/neptune/spack-stack/spack-stack-2.2.0/envs/ne-clang-23.1.2/modules/Core

module load stack-llvm/23.1.2
module load stack-openmpi/5.0.11
```

The Cylc environment `ce-gcc-13.4.0` is available on this platform. See [below](Release-2.2.0#special-environments) for using it.

#### U.S. Navy HPCMP Blueback

The instructions below load the NEPTUNE/JEDI environment instead of the unified environment. For all compilers, the unified environment can be loaded with the same instructions by replacing `ne-<compiler>-<version>` with `ue-<compiler>-<version>`.

GCC
```
module unload PrgEnv-cray
module load PrgEnv-gnu/8.7.0
module unload gcc-native
module load gcc-native/14.2
module unload craype-network-ofi
module load craype-network-ofi
module unload cray-mpich
module load cray-mpich/8.1.32
module unload cray-libsci
module unload cray-pals
module unload cray-libpals

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-2.2.0/envs/ne-gcc-14.3.0/modules/Core
module load stack-gcc/14.3.0
module load stack-cray-mpich/8.1.32
```

Intel oneAPI
```
module use /p/app/projects/NEPTUNE/spack-stack/oneapi-2026.0.0/modulefiles
module unload PrgEnv-cray
module load PrgEnv-intel/8.7.0
module unload intel
module load intel-oneapi/2026.0.0
module unload craype-network-ofi
module load craype-network-ofi
module unload cray-mpich
module load cray-mpich/8.1.32
module unload cray-libsci
module unload cray-pals
module unload cray-libpals

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-2.2.0/envs/ne-oneapi-2026.0.0/modules/Core
module load stack-intel-oneapi-compilers/2026.0.0
module load stack-cray-mpich/8.1.32
```

The Cylc environment `ce-gcc-14.3.0` is available on this platform. See [below](Release-2.2.0#special-environments) for using it.

#### U.S. Navy HPCMP Narwhal

The instructions below load the NEPTUNE/JEDI environment instead of the unified environment. For all compilers, the unified environment can be loaded with the same instructions by replacing `ne-<compiler>-<version>` with `ue-<compiler>-<version>`.

GCC
```
module unload PrgEnv-cray
module load PrgEnv-gnu/8.5.0
module unload gcc
module load gcc-native/13.2
module unload craype-network-ofi
module load craype-network-ucx
module unload cray-mpich
module load cray-mpich-ucx/8.1.30
module load libfabric/1.22.0
module unload cray-libsci
module unload cray-pals
module unload cray-libpals

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-2.2.0/envs/ne-gcc-13.3.0/modules/Core
module load stack-gcc/13.3.0
module load stack-cray-mpich/8.1.30
```

Intel oneAPI
```
module use /p/app/projects/NEPTUNE/spack-stack/oneapi-2026.1.0/modulefiles
module unload PrgEnv-cray
module load PrgEnv-intel/8.5.0
module unload intel
module load intel-oneapi/2026.1.0
module unload craype-network-ofi
module load craype-network-ucx
module unload cray-mpich
module load cray-mpich-ucx/8.1.30
module load libfabric/1.22.0
module unload cray-libsci
module unload cray-pals
module unload cray-libpals

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-2.2.0/envs/ne-oneapi-2026.1.0/modules/Core
module load stack-intel-oneapi-compilers/2026.1.0
module load stack-cray-mpich/8.1.30
```

The Cylc environment `ce-gcc-13.3.0` is available on this platform. See [below](Release-2.2.0#special-environments) for using it.

#### U.S. Navy HPCMP Nautilus

The instructions below load the NEPTUNE/JEDI environment instead of the unified environment. For all compilers, the unified environment can be loaded with the same instructions by replacing `ne-<compiler>-<version>` with `ue-<compiler>-<version>`.

GCC
```
module unload penguin/openmpi/4.1.6/aocc-4.0.0
module unload penguin/mpi-vars/aocc
module unload amd/aocl/aocc/4.0
module unload amd/aocc/4.0.0
module load slurm

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-2.2.0/envs/ne-gcc-13.3.1/modules/Core
module load stack-gcc/13.3.1
module load stack-openmpi/5.0.8
```

Intel oneAPI
```
module use /p/app/projects/NEPTUNE/spack-stack/oneapi-2026.1.0/modulefiles
module unload penguin/openmpi/4.1.6/aocc-4.0.0
module unload penguin/mpi-vars/aocc
module unload amd/aocl/aocc/4.0
module unload amd/aocc/4.0.0
module load slurm

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-2.2.0/envs/ne-oneapi-2026.1.0/modules/Core
module load stack-intel-oneapi-compilers/2026.1.0
module load stack-intel-oneapi-mpi/2021.18
```

The Cylc environment `ce-gcc-13.3.1` is available on this platform. See [below](Release-2.2.0#special-environments) for using it.

#### NCAR MMM Derecho

The instructions below load the unified environment.

Intel oneAPI
```
module --force purge

module use /glade/work/spk_stk_adm/contrib/spack-stack/derecho/spack-stack-2.2.0/envs/ue-oneapi-2025
.3.2/modules/Core

module load stack-intel-oneapi-compilers/2025.3.2
module load stack-cray-mpich/8.1.32
```
GCC
```
module --force purge

module use /glade/work/spk_stk_adm/contrib/spack-stack/derecho/spack-stack-2.2.0/envs/ue-gcc-14.3.0/modules/Core
module load stack-gcc/14.3.0
module load stack-cray-mpich/8.1.32
```

#### NOAA EPIC Gaea-C6

The instructions below load the unified environment.

Intel oneAPI
```
module purge

module use /ncrc/proj/epic/spack-stack/c6/spack-stack-2.2.0/envs/ue-oneapi-2025.2.1/modules/Core

module load stack-intel-oneapi-compilers/2025.2.1
module load stack-cray-mpich/8.1.32
```

#### NOAA EPIC Gaea-C7

The instructions below load the unified environment.

Intel oneAPI
```
module purge

module use /ncrc/proj/epic/spack-stack/c7/spack-stack-2.2.0/envs/ue-oneapi-2025.3.1/modules/Core
module load stack-intel-oneapi-compilers/2025.3.1
module load stack-cray-mpich/9.2.0
module use /ncrc/proj/epic/spack-stack/c7/spack-stack-2.2.0/envs/ue-oneapi-2025.3.1/modules/intel-oneapi-compilers/2025.3.1
module use /ncrc/proj/epic/spack-stack/c7/spack-stack-2.2.0/envs/ue-oneapi-2025.3.1/modules/cray-mpich/9.2.0/intel-oneapi-compilers/2025.3.1
```

#### NOAA EPIC Orion

The instructions below load the unified environment.

Intel oneAPI
```
module purge

module use /apps/contrib/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2025.3.1/modules/Core
module load stack-intel-oneapi-compilers/2025.3.1
module load stack-intel-oneapi-mpi/2021.17
module use /apps/contrib/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2025.3.1/modules/intel-oneapi-compilers/2025.3.1
module use /apps/contrib/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2025.3.1/modules/intel-oneapi-mpi/2021.17/intel-oneapi-compilers/2025.3.1
```

#### NOAA EPIC Hercules

The instructions below load the unified environment.

GCC
```
module purge

module use /apps/contrib/spack-stack/spack-stack-2.2.0/envs/ue-gcc-14.2.0/modules/Core
module load stack-gcc/14.2.0
module load stack-openmpi/4.1.6
module use /apps/contrib/spack-stack/spack-stack-2.2.0/envs/ue-gcc-14.2.0/modules/gcc/14.2.0
module use /apps/contrib/spack-stack/spack-stack-2.2.0/envs/ue-gcc-14.2.0/modules/openmpi/4.1.6/gcc/14.2.0
```

Intel oneAPI 
```
module purge

module use /apps/contrib/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2025.3.1/modules/Core
module load stack-intel-oneapi-compilers/2025.3.1
module load stack-intel-oneapi-mpi/2021.17
module use /apps/contrib/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2025.3.1/modules/intel-oneapi-compilers/2025.3.1
module use /apps/contrib/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2025.3.1/modules/intel-oneapi-mpi/2021.17/intel-oneapi-compilers/2025.3.1
```

#### NOAA EPIC Ursa

The instructions below load the unified environment.

GCC
```
module purge

module use /contrib/spack-stack/spack-stack-2.2.0/envs/ue-gcc-12.4.0/modules/Core
module use /contrib/spack-stack/spack-stack-2.2.0/envs/ue-gcc-12.4.0/modules/openmpi/4.1.6/gcc/12.4.0
module load stack-gcc/12.4.0
module load stack-openmpi/4.1.6
```

Intel oneAPI / oneAPI MPI
```
module purge

module use /contrib/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2025.3.1/modules/Core
module use /contrib/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2025.3.1/modules/intel-oneapi-mpi/2021.17/intel-oneapi-compilers/2025.3.1
module use /contrib/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2025.3.1/modules/intel-oneapi-mpi/2021.17/gcc/12.4.0

module load stack-intel-oneapi-compilers/2025.3.1
module load stack-intel-oneapi-mpi/2021.17
```

#### NOAA AWS ParallelWorks 

The instructions below are for loading the spack-stack unified environment and building software using Rocky9 ParallelWorks cluster, OS image Rocky 9.8 (x86, 2026-11-09). A filesystem storage _nagapenonecaepiccontrib_ needs to be attached and mounted on /contrib. 

Intel oneAPI (`ifx`)/ oneAPI MPI
```
module purge

module use /contrib/spack-stack-rocky9/spack-stack-2.2.0/envs/ue-oneapi-2025.3.0/modules/Core

module load stack-intel-oneapi-compilers/2025.3.0
module load stack-intel-oneapi-mpi/2021.17
```

GCC
```
module purge

module use /contrib/spack-stack-rocky9/spack-stack-2.2.0/envs/ue-gcc-12.4.0/modules/Core

module load stack-gcc/12.4.0
module load stack-openmpi/4.1.6
```

#### NOAA Azure ParallelWorks 

The instructions below are for loading the spack-stack unified environment and building software using Rocky9 ParallelWorks cluster, OS image Rocky 9.8 (x86, HPC, 2026-11-09). A filesystem storage _nfsazclusternoaav2use1_ needs to be attached and mounted on /contrib. 

Intel oneAPI (`ifx`)/ oneAPI MPI
```
module purge

module use /contrib/spack-stack-rocky9/spack-stack-2.2.0/envs/ue-oneapi-2025.3.0/modules/Core

module load stack-intel-oneapi-compilers/2025.3.0
module load stack-intel-oneapi-mpi/2021.17
```

GCC
```
module purge

module use /contrib/spack-stack-rocky9/spack-stack-2.2.0/envs/ue-gcc-12.4.0/modules/Core

module load stack-gcc/12.4.0
module load stack-openmpi/4.1.6
```

#### NOAA Gcloud ParallelWorks 

The instructions below are for loading the spack-stack unified environment and building software using Rocky9 ParallelWorks cluster, OS image Rocky 9.8 (x86, HPC, 2026-11-09). A filesystem storage _nfs-contrib_ needs to be attached and mounted on /contrib. 

Intel oneAPI (`ifx`)/ oneAPI MPI
```
module purge

module use /contrib/spack-stack-rocky9/spack-stack-2.2.0/envs/ue-oneapi-2025.3.0/modules/Core

module load stack-intel-oneapi-compilers/2025.3.0
module load stack-intel-oneapi-mpi/2021.17
```

GCC
```
module purge

module use /contrib/spack-stack-rocky9/spack-stack-2.2.0/envs/ue-gcc-12.4.0/modules/Core

module load stack-gcc/12.4.0
module load stack-openmpi/4.1.6
```


#### U.S. Navy HPCMP ParallelWorks

spack-stack-2.2.0 is not yet supported on this platform.

#### NOAA Acorn

**NEEDS REVIEW**

```console
# Intel 19.1.3.304:
module use /lfs/h1/emc/nceplibs/noscrub/spack-stack/spack-stack-2.2.0/envs/ue-intel-19.1.3.304/modules/Core
module load stack-intel-oneapi-compilers-classic/19.1.3.304
module load stack-cray-mpich/8.1.9

# Intel 19.1.3.304, without metamodules (flat module directory):
module use /lfs/h1/emc/nceplibs/noscrub/spack-stack/spack-stack-2.2.0/envs/ue-intel-19.1.3.304/modules_flat/Core

# oneAPI 2024.2.1:
module use /lfs/h1/emc/nceplibs/noscrub/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2024.2.1/modules/Core
module load stack-intel-oneapi-compilers/2024.2.1
module load stack-cray-mpich/8.1.29

# oneAPI 2024.2.1, without metamodules (flat module directory):
module use /lfs/h1/emc/nceplibs/noscrub/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2024.2.1/modules_flat/Core
```

### Post-release updates

None yet.

### Special environments

Instructions for special environments are provided here.

#### Cylc environment

The use of the Cylc environment is described [here](Configuration-Files-And-Templates#cylc-environment).

### Versions

|  Package name                    |  Version          |
|  ---                             |  ---              |
|  awscli-v2                       |  2.35.16          |
|  bacio                           |  2.6.0            |
|  bats                            |  1.13.0           |
|  bison                           |  3.8.2            |
|  boost                           |  1.84.0           |
|  bufr                            |  12.3.0           |
|  bufr-query                      |  0.0.5            |
|  cdo                             |  2.6.1            |
|  cloc                            |  2.00             |
|  cmake                           |  3.31.11          |
|  codee                           |  2026.1.2         |
|  cprnc                           |  1.0.8            |
|  crtm                            |  3.1.5            |
|  curl                            |  8.20.0           |
|  ecbuild                         |  3.15.2           |
|  eccodes                         |  2.33.0           |
|  ecflow                          |  5.18.0           |
|  eckit                           |  2.0.7            |
|  ecmwf-atlas                     |  0.46.0           |
|  eigen                           |  3.4.0            |
|  esmf                            |  8.9.1            |
|  esmf                            |  9.0.0b17         |
|  esmf                            |  9.0.0b18         |
|  fargparse                       |  1.11.0           |
|  fckit                           |  0.14.3           |
|  flex                            |  2.6.4            |
|  fms                             |  2024.03          |
|  fms                             |  2025.03          |
|  g2                              |  3.5.1            |
|  g2tmpl                          |  1.17.0           |
|  gfsio                           |  1.4.2            |
|  gftl-shared                     |  1.12.0           |
|  gh                              |  2.92.0           |
|  git                             |  2.35.3           |
|  git-lfs                         |  3.3.0            |
|  grib-util                       |  1.4.0            |
|  gsi-ncdiag                      |  1.1.3            |
|  gsibec                          |  1.4.4            |
|  gsl-lite                        |  0.41.0           |
|  hdf                             |  4.2.15           |
|  hdf5                            |  2.1.0            |
|  imagemagick                     |  7.1.1-39         |
|  intel-oneapi-mkl                |  2026.0           |
|  ioda                            |  2.12.0.20260916  |
|  ip                              |  5.4.0            |
|  jasper                          |  4.2.8            |
|  jedi-cmake                      |  1.4.0            |
|  landsfcutil                     |  2.4.2            |
|  libbacktrace                    |  2020-02-19       |
|  libpng                          |  1.6.55           |
|  libyaml                         |  0.2.5            |
|  mapl                            |  2.69.1           |
|  mapl                            |  2.69.1           |
|  mct                             |  2.11.0           |
|  mepo                            |  2.4.0            |
|  meson                           |  1.11.1           |
|  met                             |  12.1.1           |
|  metis                           |  5.1.0            |
|  metplus                         |  6.1.0            |
|  nccmp                           |  1.9.0.1          |
|  ncio                            |  1.1.2            |
|  nco                             |  5.3.9            |
|  ncview                          |  2.1.9            |
|  nemsio                          |  2.5.5            |
|  nemsiogfs                       |  2.5.4            |
|  netcdf-c                        |  4.9.2            |
|  netcdf-cxx                      |  4.2              |
|  netcdf-cxx4                     |  4.3.1            |
|  netcdf-fortran                  |  4.6.1            |
|  ninja                           |  1.13.2           |
|  nlohmann-json                   |  3.12.0           |
|  nlohmann-json-schema-validator  |  2.3.0            |
|  numactl                         |  2.0.19           |
|  odc                             |  1.6.3            |
|  oops                            |  1.13.0.20260914  |
|  p4est                           |  2.8.7            |
|  parallel-netcdf                 |  1.14.1           |
|  parallelio                      |  2.6.2            |
|  perl                            |  5.26.1           |
|  pflogger                        |  1.18.1           |
|  pfunit                          |  4.19.0           |
|  pigz                            |  2.8              |
|  prod-util                       |  2.1.2            |
|  py-arch                         |  7.0.0            |
|  py-boto3                        |  1.43.17          |
|  py-cartopy                      |  0.25.0           |
|  py-cfgrib                       |  0.9.14.1         |
|  py-cftime                       |  1.6.4            |
|  py-click                        |  8.3.1            |
|  py-cmocean                      |  4.0.3            |
|  py-contourpy                    |  1.3.3            |
|  py-cython                       |  3.2.4            |
|  py-dask                         |  2024.12.1        |
|  py-eccodes                      |  1.5.0            |
|  py-f90nml                       |  1.4.3            |
|  py-fortranformat                |  2.0.0            |
|  py-gitpython                    |  3.1.43           |
|  py-globus-cli                   |  3.16.0           |
|  py-h5py                         |  3.16.0           |
|  py-imageio                      |  2.37.3           |
|  py-jinja2                       |  3.1.6            |
|  py-matplotlib                   |  3.10.8           |
|  py-myst-parser                  |  5.0.0            |
|  py-netcdf4                      |  1.7.2            |
|  py-numpy                        |  2.4.6            |
|  py-openpyxl                     |  3.1.5            |
|  py-pandas                       |  2.3.3            |
|  py-pip                          |  26.1             |
|  py-pkgconfig                    |  1.6.0            |
|  py-pybind11                     |  2.13.6           |
|  py-pycodestyle                  |  2.14.0           |
|  py-pydantic                     |  2.12.5           |
|  py-pydantic-settings            |  2.14.0           |
|  py-pygithub                     |  2.8.1            |
|  py-pyhdf                        |  0.11.4           |
|  py-pyresample                   |  1.35.0           |
|  py-pytest                       |  9.0.3            |
|  py-python-dateutil              |  2.9.0.post0      |
|  py-pyyaml                       |  6.0.3            |
|  py-regionmask                   |  0.12.1           |
|  py-requests                     |  2.34.2           |
|  py-ruamel-yaml                  |  0.17.16          |
|  py-ruamel-yaml-clib             |  0.2.15           |
|  py-scipy                        |  1.17.1           |
|  py-setuptools                   |  80.9.0           |
|  py-setuptools-scm               |  8.2.1            |
|  py-sphinx                       |  9.1.0            |
|  py-sphinxcontrib-bibtex         |  2.6.5            |
|  py-urllib3                      |  1.26.20          |
|  py-wheel                        |  0.45.1           |
|  py-wxflow                       |  0.2.0            |
|  py-xarray                       |  2026.4.0         |
|  py-zarr                         |  3.1.2            |
|  python                          |  3.13.13          |
|  rank-run                        |  1.0.0            |
|  scotch                          |  7.0.10           |
|  sfcio                           |  1.4.2            |
|  sigio                           |  2.3.3            |
|  sp                              |  2.5.0            |
|  udunits                         |  2.2.28           |
|  uwtools                         |  2.17.0           |
|  w3emc                           |  2.13.0           |
|  w3nco                           |  2.4.1            |
|  wget                            |  1.20.3           |
|  wgrib2                          |  3.8.0            |
|  wrf-io                          |  1.3.0            |
|  yaml-cpp                        |  0.8.0            |
|  zlib                            |  1.2.13           |

_Versions taken from blueback:/p/work1/projects/NEPTUNE/spack-stack/spack-stack-2.2.0/envs/ue-oneapi-2026.0.0_

### Known issues

Issues specific to this release of spack-stack are summarized below. Please also consult the [Known Issues](Known-Issues) in the developer and advanced user docs.
