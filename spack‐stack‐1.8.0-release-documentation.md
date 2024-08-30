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

.. note::
  This release of spack-stack uses different versions of ``mapl`` with different variants, depending on the version of the compiler and whether the system is used for UFS or GEOS. Please see the following table.

+----------------------------+--------------------------------------+-----------------------------------------------------------------------+
| Compiler                   | mapl configuration                   | Affected systems                                                      |
+============================+======================================+=======================================================================+
| gcc (any)                  | ``mapl@2.40.3 +pflogger +extdata2g`` | All systems with GCC stacks                                           |
+----------------------------+--------------------------------------+-----------------------------------------------------------------------+
| intel@2021.6.0 and earlier | ``mapl@2.40.3 +pflogger +extdata2g`` | Discover SCU16, Acorn, Hera, Jet, Narwhal, Nautilus, S4, RDHPCS Cloud |
+----------------------------+--------------------------------------+-----------------------------------------------------------------------+
| intel@2021.7.0 and later   | ``mapl@2.40.3 ~pflogger ~extdata2g`` | Hercules, Orion, Acorn, Gaea and Derecho                              |
+----------------------------+--------------------------------------+-----------------------------------------------------------------------+
| intel@2021.7.0 and later   | ``mapl@2.43.0 +pflogger +extdata2g`` | Discover SCU17                                                        |
+----------------------------+--------------------------------------+-----------------------------------------------------------------------+

.. note::
  We have noted problems on some - not all - platforms with ``intel@2021.5.0`` when we switched from ``zlib`` to ``zlib-ng`` in spack-stack-1.7.0. These issues went away when using a different version of the compiler (anything between 2021.3.0 and 2021.11.0). It is therefore recommended to avoid using ``intel@2021.5.0`` unless it is the only option.

**To use one of the above installations** via the system default environment module system, and adding certain modules first (see individual sections below), add ``/install/modulefiles/Core`` to the path from the above table and prepend that path to $MODULEPATH, e.g.,

.. code-block:: console

  # On Gaea:
  module use /ncrc/proj/epic/spack-stack/spack-stack-1.6.0/envs/unified-env/install/modulefiles/Core
  module load stack-intel
  module load bacio netcdf-c ...

For more information about a specific platform, please see the individual sections below.

For questions or problems, please consult the known issues in :numref:`Section %s <KnownIssues>`, the currently open GitHub `issues <https://github.com/jcsda/spack-stack/issues>`_ and `discussions <https://github.com/jcsda/spack-stack/discussions>`_ first.

.. _supplemental_environments:

## Supplemental environments
 
The following is a list of supplemental or "add-on" environments that are maintained through spack-stack. These environments are provided on a subset of the tier 1 platforms.

+------------------+---------------------------------------------------------+------------------------+-------------------------------------------+
| Environment name | Description                                             | spack-stack release(s) | Platforms                                 |
+==================+=========================================================+========================+===========================================+
| gsi-addon-*      | Supports GSI and related applications                   | 1.6.0, 1.7.0           | Hera, Hercules, Gaea, Jet, S4             |
+------------------+---------------------------------------------------------+------------------------+-------------------------------------------+
| ufswm-*          | Supports UFS Weather Model with WCOSS2 package versions | 1.6.0                  | Acorn, Hera, Hercules, Jet, Orion         |
+------------------+---------------------------------------------------------+------------------------+-------------------------------------------+