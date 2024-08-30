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
For questions or problems, please consult the known issues (**MISSING LINK TO KNOWN ISSUES BELOW**), the currently open GitHub `issues <https://github.com/jcsda/spack-stack/issues>`_, and the GItHub `discussions <https://github.com/jcsda/spack-stack/discussions>`_ first.

## Supplemental environments
 
The following is a list of supplemental or "add-on" environments that are maintained through spack-stack. These environments are provided on a subset of the tier 1 platforms.

| Environment name | Description                                             | Platforms                         |
| ---------------- | ------------------------------------------------------- | --------------------------------- |
| gsi-addon-*      | Supports GSI and related applications                   |                                   |
| ufswm-*          | Supports UFS Weather Model with WCOSS2 package versions |                                   |