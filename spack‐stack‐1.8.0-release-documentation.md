# Officially supported spack-stack 1.8.0 installations (tier 1)

Ready-to-use spack-stack 1.8.0 installations are available on the following, fully supported platforms. This version supports JEDI-Skylab, various UFS and related applications (UFS Weather Model, EMC Global Workflow, GSI, UFS Short Range Weather Application), and several NEPTUNE applications. Amazon Web Services AMI are available in the US East 1 or 2 regions.

+---------------------+----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
| Organization        | System                           | Compilers       | Location                                                                     | Maintainers (principal/backup)|
+=====================+==================================+=================+==============================================================================+===============================+
| **HPC platforms**                                                                                                                                                                       |
+---------------------+----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
|                     | Hercules                         | GCC, Intel      | ``/work/noaa/epic/role-epic/spack-stack/hercules/spack-stack-1.7.0/envs``    | EPIC / JCSDA                  |
| MSU                 +----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
|                     | Orion                            | GCC, Intel      | ``/work/noaa/epic/role-epic/spack-stack/orion/spack-stack-1.7.0/envs``       | EPIC / JCSDA                  |
+---------------------+----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
|                     | Discover SCU16                   | GCC, Intel      | ``/gpfsm/dswdev/jcsda/spack-stack/scu16/spack-stack-1.7.0/envs``             | JCSDA                         |
| NASA                +----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
|                     | Discover SCU17                   | GCC, Intel      | ``/gpfsm/dswdev/jcsda/spack-stack/scu17/spack-stack-1.7.0/envs``             | JCSDA                         |
+---------------------+----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
| NCAR-Wyoming        + Derecho                          | GCC, Intel      | ``/glade/work/epicufsrt/contrib/spack-stack/derecho/spack-stack-1.7.0/envs`` | EPIC / JCSDA                  |
+---------------------+----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
| NOAA (NCEP)         | Acorn                            | Intel           | ``/lfs/h1/emc/nceplibs/noscrub/spack-stack/spack-stack-1.7.0/envs``          | NOAA-EMC                      |
+---------------------+----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
|                     | Gaea                             | Intel           | ``/ncrc/proj/epic/spack-stack/spack-stack-1.7.0/envs``                       | EPIC / NOAA-EMC               |
|                     +----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
| NOAA (RDHPCS)       | Hera                             | GCC, Intel      | ``/scratch1/NCEPDEV/nems/role.epic/spack-stack/spack-stack-1.7.0/envs``      | EPIC / NOAA-EMC               |
|                     +----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
|                     | Jet                              | GCC, Intel      | ``/mnt/lfs4/HFIP/hfv3gfs/role.epic/spack-stack/spack-stack-1.7.0/envs``      | EPIC / NOAA-EMC               |
+---------------------+----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
|                     | Narwhal                          | GCC, Intel      | ``/p/app/projects/NEPTUNE/spack-stack/spack-stack-1.7.0/envs``               | NRL                           |
| U.S. Navy (HPCMP)   +----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
|                     | Nautilus                         | Intel           | ``/p/app/projects/NEPTUNE/spack-stack/spack-stack-1.7.0/envs``               | NRL                           |
+---------------------+----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
| Univ. of Wisconsin  | S4                               | Intel           | ``/data/prod/jedi/spack-stack/spack-stack-1.7.0/envs``                       | JCSDA                         |
+---------------------+----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
| **Cloud platforms**                                                                                                                                                                     |
+---------------------+----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
|                     | AMI Red Hat 8                    | GCC             | ``/home/ec2-user/spack-stack/spack-stack-1.7.0/envs``                        | JCSDA                         |
+ Amazon Web Services +----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
|                     | Parallelcluster JCSDA R&D        | GCC, Intel      |  *currently unavailable*                                                     | JCSDA                         |
+---------------------+----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+
| NOAA (RDHPCS)       | RDHPCS Cloud (Parallel Works)    | Intel           | ``/contrib/spack-stack/spack-stack-1.7.0/envs``                              | EPIC / JCSDA                  |
+---------------------+----------------------------------+-----------------+------------------------------------------------------------------------------+-------------------------------+

**To use one of the above installations** via the system default environment module system, follow the instructions in the individual sections below.
For questions or problems, please consult the known issues (**MISSING LINK TO KNOWN ISSUES BELOW**), the currently open GitHub `issues <https://github.com/jcsda/spack-stack/issues>`_, and the GItHub `discussions <https://github.com/jcsda/spack-stack/discussions>`_ first.

## Supplemental environments
 
The following is a list of supplemental or "add-on" environments that are maintained through spack-stack. These environments are provided on a subset of the tier 1 platforms.

+------------------+---------------------------------------------------------+------------------------+-------------------------------------------+
| Environment name | Description                                             | spack-stack release(s) | Platforms                                 |
+==================+=========================================================+========================+===========================================+
| gsi-addon-*      | Supports GSI and related applications                   | 1.6.0, 1.7.0           | Hera, Hercules, Gaea, Jet, S4             |
+------------------+---------------------------------------------------------+------------------------+-------------------------------------------+
| ufswm-*          | Supports UFS Weather Model with WCOSS2 package versions | 1.6.0                  | Acorn, Hera, Hercules, Jet, Orion         |
+------------------+---------------------------------------------------------+------------------------+-------------------------------------------+