## Overview

This page provides end user documentation for spack-stack-2.0.0 of 2026/01/05. The purpose of this document is mainly to provide information on using spack-stack environments on fully supported tier 1 platforms; certain additional information is included (e.g. known issues) that likely differs between releases of spack-stack. For all other information not covered here, refer to the [Developer and advanced user docs](Developer-Corner).

* [Preconfigured (tier-1) sites](Release-2.0.0#preconfigured-sites)
* [Post-release updates](Release-2.0.0#post-release-updates)
* [Special environments](Release-2.0.0#special-environments)
* [Known Issues](Release-2.0.0#known-issues)

### Preconfigured sites

Fully supported sites for this release are listed in the order of deployment. The spack-stack-2.0.0 release is deployed in subdirectory `spack-stack-2.0.0` under the top-level spack-stack directory in the table on each of the systems.

| Organization        | System                | Compilers          | Location of top-level spack-stack directory          | Maintainers     |
| ------------------- | --------------------- | ------------------ | ---------------------------------------------------- | --------------- |
|                     | **HPC systems**       |
| NASA                | Discover SCU17        | GCC, oneAPI        | `/gpfsm/dswdev/jcsda/spack-stack/scu17`              | JCSDA           |
| NASA                | NAS (Electra/Aitken)  | GCC, oneAPI        | `/nobackup/gmao_SIteam/spack-stack/`                 | NASA GMAO             |
| U.S. Navy (NRL)     | Atlantis              | GCC, oneAPI, LLVM  | `/gpfs/neptune/spack-stack/`                         | NRL             |
| U.S. Navy (HPCMP)   | Blueback              | GCC, oneAPI        | `/p/app/projects/NEPTUNE/spack-stack/`               | NRL             |
|                     | Narwhal               | GCC, oneAPI        | `/p/app/projects/NEPTUNE/spack-stack/`               | NRL             |
|                     | Nautilus              | GCC, oneAPI        | `/p/app/projects/NEPTUNE/spack-stack/`               | NRL             |
|                     | **Cloud platforms**   |
| U.S. Navy (HPCMP)   | HPCMP Parallel Works  | GCC, oneAPI        | `/project/spack-stack/`                              | NRL             |
| NOAA                | Derecho               | oneAPI             | `/glade/work/epicufsrt/contrib/spack-stack/derecho/` | EPIC             |
| NOAA                | Gaea-C6               | oneAPI             | `/ncrc/proj/epic/spack-stack/c6`                     | EPIC             |
| NOAA                | Hercules              | GCC                | `/apps/contrib/spack-stack`                          | EPIC             |
| NOAA                | Ursa                  | oneAPI             | `/contrib/spack-stack`                               | EPIC             |

The following subsections describe the necessary commands to use spack-stack-2.0.0 environments on the respective platforms.

#### NASA Discover SCU17

The following is required for using spack to build and run software with any of the compilers below. 

GCC
```
module purge
module use /discover/swdev/gmao_SIteam/modulefiles-SLES15
module use /discover/swdev/jcsda/spack-stack/scu17/modulefiles

module use /gpfsm/dswdev/jcsda/spack-stack/scu17/spack-stack-2.0.0/envs/ue-gcc-13.4.0/modules/Core
module load stack-gcc/13.4.0
module load stack-openmpi/4.1.8
```

Intel oneAPI
```
module purge
module use /discover/swdev/gmao_SIteam/modulefiles-SLES15
module use /discover/swdev/jcsda/spack-stack/scu17/modulefiles

module use /gpfsm/dswdev/jcsda/spack-stack/scu17/spack-stack-2.0.0/envs/ue-oneapi-2024.2.0/modules/Core
module load stack-intel-oneapi-compilers/2024.2.0
module load stack-intel-oneapi-mpi/2021.13
```

#### NASA NAS

The instructions below are for the [NASA NAS facility](https://www.nas.nasa.gov/hecc/index.html) for use on the Electra and Aitken machines. NOTE: These modules will *NOT* work on the new TOSS5-based Athena platform (aka the AMD Turin nodes) due to the different operating system and compiler environment.

GCC
```
module purge

module use /nobackup/gmao_SIteam/modulefiles
module use /nobackup/gmao_SIteam/spack-stack/spack-stack-2.0.0/envs/ue-gcc-13.2.0/modules/Core

module load stack-gcc/13.2.0
module load stack-openmpi/4.1.8
```

Intel oneAPI (`ifort`)
```
module purge

module use /nobackup/gmao_SIteam/modulefiles
module use /nobackup/gmao_SIteam/spack-stack/spack-stack-2.0.0/envs/ue-oneapi-2024.2.0/modules/Core

module load stack-intel-oneapi-compilers/2024.2.0
module load stack-mpt/2.30
```

#### U.S. Navy (NRL Atlantis)

The instructions below load the NEPTUNE/JEDI environment instead of the unified environment. For all compilers except LLVM, the unified environment can be loaded with the same instructions by replacing `ne-<compiler>-<version>` with `ue-<compiler>-<version>`.

GCC
```
module purge
module load slurm

module use /gpfs/neptune/spack-stack/gcc-13.4.0/modulefiles
module use /gpfs/neptune/spack-stack/openmpi-4.1.8/gcc-13.4.0/modulefiles
module use /gpfs/neptune/spack-stack/spack-stack-2.0.0/envs/ne-gcc-13.4.0/modules/Core

module load stack-gcc/13.4.0
module load stack-openmpi/4.1.8
```

Intel oneAPI
```
module purge
module load slurm
module load gcc/11.2.0

module use /gpfs/neptune/spack-stack/oneapi-2025.3.0/modulefiles
module use /gpfs/neptune/spack-stack/spack-stack-2.0.0/envs/ne-oneapi-2025.3.0/modules/Core

module load stack-intel-oneapi-compilers/2025.3.0
module load stack-intel-oneapi-mpi/2021.17
```

LLVM
```
module purge
module load slurm

module use /gpfs/neptune/spack-stack/llvm-21.1.0/modulefiles
module use /gpfs/neptune/spack-stack/openmpi-4.1.8/llvm-21.1.0/modulefiles
module use /gpfs/neptune/spack-stack/spack-stack-2.0.0/envs/ne-clang-21.1.0/modules/Core

module load stack-llvm/21.1.0
module load stack-openmpi/4.1.8
```

The Cylc environment `ce-gcc-13.4.0` is available on this platform. See [below](Release-2.0.0#special-environments) for using it.

#### U.S. Navy HPCMP Blueback

The instructions below load the NEPTUNE/JEDI environment instead of the unified environment. For all compilers, the unified environment can be loaded with the same instructions by replacing `ne-<compiler>-<version>` with `ue-<compiler>-<version>`.

GCC
```
module unload PrgEnv-cray
module load PrgEnv-gnu/8.6.0
module unload gcc-native
module load gcc-native/13.2
module unload craype-network-ofi
module load craype-network-ofi
module unload cray-mpich
module load cray-mpich/8.1.32
module load libfabric/1.22.0
module unload cray-libsci
module unload cray-pals
module unload cray-libpals

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-2.0.0/envs/ne-gcc-13.3.0/modules/Core

module load stack-gcc/13.3.0
module load stack-cray-mpich/8.1.32

export PE_GCC_EXTERNAL="native"
```

Intel oneAPI
```
module unload PrgEnv-cray
module load PrgEnv-intel/8.6.0
module unload intel
module load intel-oneapi/2025.0
module unload craype-network-ofi
module load craype-network-ofi
module unload cray-mpich
module load cray-mpich/8.1.32
module load libfabric/1.22.0
module unload cray-libsci
module unload cray-pals
module unload cray-libpals

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-2.0.0/envs/ne-oneapi-2025.0.4/modules/Core

module load stack-intel-oneapi-compilers/2025.0.4
module load stack-cray-mpich/8.1.32

export PATH="/p/app/intel/oneapi-combined/compiler/2025.0/bin/compiler:${PATH}"
```

The Cylc environment `ce-gcc-13.3.0` is available on this platform. See [below](Release-2.0.0#special-environments) for using it.

#### U.S. Navy HPCMP Narwhal

The instructions below load the NEPTUNE/JEDI environment instead of the unified environment. For all compilers, the unified environment can be loaded with the same instructions by replacing `ne-<compiler>-<version>` with `ue-<compiler>-<version>`.

GCC
```
module unload PrgEnv-cray
module load PrgEnv-gnu/8.4.0
module unload gcc
module load gcc/12.2.0
module unload craype-network-ofi
module load craype-network-ucx
module unload cray-mpich
module load cray-mpich-ucx/8.1.26
module load libfabric/1.22.0
module unload cray-libsci
module unload cray-pals
module unload cray-libpals

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-2.0.0/envs/ne-gcc-12.2.0/modules/Core

module load stack-gcc/12.2.0
module load stack-cray-mpich/8.1.26
```

Intel oneAPI
```
module unload PrgEnv-cray
module load PrgEnv-intel/8.4.0
module unload intel
module load intel-oneapi/2024.2
module unload craype-network-ofi
module load craype-network-ucx
module unload cray-mpich
module load cray-mpich-ucx/8.1.26
module load libfabric/1.22.0
module unload cray-libsci
module unload cray-pals
module unload cray-libpals

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-2.0.0/envs/ne-oneapi-2024.2.0/modules/Core

module load stack-intel-oneapi-compilers/2024.2.0
module load stack-cray-mpich/8.1.26

export INTEL_COMPILER_TYPE="RECOMMENDED"
```

The Cylc environment `ce-gcc-12.2.0` is available on this platform. See [below](Release-2.0.0#special-environments) for using it.

#### U.S. Navy HPCMP Nautilus

The instructions below load the NEPTUNE/JEDI environment instead of the unified environment. For all compilers, the unified environment can be loaded with the same instructions by replacing `ne-<compiler>-<version>` with `ue-<compiler>-<version>`.

GCC
```
module purge

module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-2.0.0/envs/ne-gcc-13.3.1/modules/Core

module load stack-gcc/13.3.1
module load stack-openmpi/5.0.8
```

Intel oneAPI
```
module purge

module use /p/app/projects/NEPTUNE/spack-stack/oneapi-2025.3.0/modulefiles
module use /p/app/projects/NEPTUNE/spack-stack/spack-stack-2.0.0/envs/ne-oneapi-2025.3.0/modules/Core

module load stack-intel-oneapi-compilers/2025.3.0
module load stack-intel-oneapi-mpi/2021.17
```

The Cylc environment `ce-gcc-13.3.1` is available on this platform. See [below](Release-2.0.0#special-environments) for using it.

#### U.S. Navy HPCMP ParallelWorks

The instructions below load the NEPTUNE/JEDI environment instead of the unified environment. For all compilers, the unified environment can be loaded with the same instructions by replacing `ne-<compiler>-<version>` with `ue-<compiler>-<version>`.

GCC
```
module purge

module use /project/spack-stack/gcc-13.4.0/modulefiles
module use /project/spack-stack/openmpi-4.1.8/gcc-13.4.0/modulefiles
module use /project/spack-stack/spack-stack-2.0.0/envs/ne-gcc-13.4.0/modules/Core

module load stack-gcc/13.4.0
module load stack-openmpi/4.1.8
```

Intel oneAPI
```
module purge

module use /project/spack-stack/oneapi-2025.3.0/modulefiles
module use /project/spack-stack/spack-stack-2.0.0/envs/ne-oneapi-2025.3.0/modules/Core

module load stack-intel-oneapi-compilers/2025.3.0
module load stack-intel-oneapi-mpi/2021.17
```

The Cylc environment `ce-gcc-13.4.0` is available on this platform. See [below](Release-2.0.0#special-environments) for using it.

#### NOAA EPIC Derecho

The instructions below load the unified environment.

Intel oneAPI
```
module purge

module use /glade/work/epicufsrt/contrib/spack-stack/derecho/spack-stack-2.0.0/envs/ue-oneapi-2025.2.1/modules/Core

module load stack-intel-oneapi-compilers/2025.2.1
module load stack-cray-mpich/8.1.32
```

#### NOAA EPIC Gaea-C6

The instructions below load the unified environment.

Intel oneAPI
```
module purge

module use /ncrc/proj/epic/spack-stack/c6/spack-stack-2.0.0/envs/ue-oneapi-2025.2.1/modules/Core

module load stack-intel-oneapi-compilers/2025.2.1
module load stack-cray-mpich/8.1.32
```

#### NOAA EPIC Hercules

The instructions below load the unified environment.

GCC
```
module purge

module use /apps/contrib/spack-stack/spack-stack-2.0.0/envs/ue-gcc-12.2.0/modules/Core

module load stack-gcc/12.2.0
module load stack-openmpi/4.1.4
```

#### NOAA EPIC Ursa

The instructions below load the unified environment.

Intel oneAPI / oneAPI MPI
```
module purge

module use /apps/contrib/spack-stack/spack-stack-2.0.0/envs/ue-gcc-12.2.0/modules/Core

module load stack-intel-oneapi-compilers/2025.2.1
module load stack-intel-oneapi-mpi/2021.13
```

Intel oneAPI / HPC-X MPI
```
module purge

module use /contrib/spack-stack/spack-stack-2.0.0/envs/ue-oneapi-2025.2.1-hpcx/modules/Core

module load stack-intel-oneapi-compilers/2025.2.1
module load stack-hpcx-mpi/2.18.1
```


### Post-release updates

None yet.

### Special environments

Instructions for special environments are provided here.

#### Cylc environment

The use of the Cylc environment is described [here](Configuration-Files-And-Templates#cylc-environment).

### Known issues

Issues specific to this release of spack-stack are summarized below. Please also consult the [Known Issues](Known-Issues) in the developer and advanced user docs.

