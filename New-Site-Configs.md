## Overview

The following instructions install a new spack environment on a pre-configured site. Instructions for creating a new site config on a configurable system (i.e. a generic Linux or macOS system) can be found in :numref:`Section %s <NewSiteConfigs>`. The options for the `spack stack` extension are explained in :numref:`Section %s <SpackStackExtension>`.

The following instructions apply to the basic environments (`unified-dev`, `skylab-dev`, `neptune-dev`). Add-on (i.e. chained) environments and the `cylc` environment require special instructions (see below).

.. code-block:: console

   git clone --recurse-submodules https://github.com/jcsda/spack-stack.git
   cd spack-stack

   # Ensure Python 3.6+ is available and the default before sourcing spack.
   # Note this is only used for building the environment. Once the
   # environment is built, spack-stack provides the proper python
   # executable which needs to be utilized to build applications with the
   # newly created environment.

   # Sources Spack from submodule and sets ${SPACK_STACK_DIR}
   source setup.sh

   # See a list of sites and templates
   spack stack create env -h

   # Create a pre-configured Spack environment in envs/<template>.<site>
   # (copies site-specific, application-specific, and common config files into the environment directory)
   spack stack create env --site hera --template unified-dev --name unified-dev.hera.intel --compiler intel

   # Activate the newly created environment
   # Optional: decorate the command line prompt using -p
   #     Note: in some cases, this can mess up long lines in bash
   #     because color codes are not escaped correctly. In this
   #     case, use export SPACK_COLOR='never' first.
   cd envs/unified-dev.hera.intel/
   spack env activate [-p] .

   # Optionally edit config files (spack.yaml, packages.yaml compilers.yaml, modules.yaml, ...)
   emacs spack.yaml
   emacs common/*.yaml
   emacs site/*.yaml

   # Process/concretize the specs; optionally check for duplicate packages
   spack concretize | ${SPACK_STACK_DIR}/util/show_duplicate_packages.py

   # Optional step for systems with a pre-configured spack mirror, see below.

   # Install the environment, recommended to always use --source
   # to install the source code with the compiled binary package
   spack install --source [--verbose] [--fail-fast]

   # Create lua module files
   spack module lmod refresh

   # Create meta-modules for compiler, mpi, python
   spack stack setup-meta-modules

   # Check permissions for systems where non-owning users/groups need access
   ${SPACK_STACK_DIR}/util/check_permissions.sh

.. note::
  You may want to capture the output from :code:`spack concretize` and :code:`spack install` comands in log files.
  For example:

  .. code-block:: bash

    spack concretize 2>&1 | tee log.concretize
    spack install [--verbose] [--fail-fast] 2>&1 | tee log.install

For installing chained environments, the user is referred to section :numref:`%s <Add_Test_Packages>`.

The `cylc` environment is another special environment. This environment is not chained, thus the instructions provided above until and including the `spack install` are still valid. The following differences apply:

1. The `cylc` environment can only be built with a reasonably recent version of the GNU compilers (`gcc` version `10` or later, as long as spack-stack in general supports the version; see section :numref:`%s <NewSiteConfigs>` for a compiler compatibility matrix). Further, on Cray systems, the Cray compiler wrappers can not be used (see the comment in `configs/sites/tier1/narwhal/compilers.yaml`). Note that, as long as the `cylc` environment does not use MPI (which is currently the case), it is not necessary to toggle the `wrappers` variant for the external `cray-mpich` package when using the native compilers without the Cray wrappers.

2. Instead of creating `tcl` or `lmod` modules and the associated meta-modules, this environment creates a spack environment view in `/path/to/spack-stack/envs/env-name/view`. In order to use the `cylc` installation provided in that view, the user is advised to create a `cylc-wrapper` similar to the following bash script, and then create an alias `cylc` pointing to the wrapper script. This approach ensures that the environment in which `cylc` operates is encapsulated from the environment that users or `cylc` tasks operate in.

.. code-block:: bash

   > cat cylc-wrapper

   #!/bin/bash

   # Define environment variable CYLC_INSTALL_PREFIX here,
   # pointing to /path/to/spack-stack/envs/env-name/view,
   # or make sure the user did set it before calling the wrapper
   [ -z ${CYLC_INSTALL_PREFIX} ] && echo "CYLC_INSTALL_PREFIX not set!" && exit 1

   PATH=${CYLC_INSTALL_PREFIX}/bin:$PATH
   unset PYTHONPATH
   cylc "$@"

   > alias
   
   alias cylc='/path/to/cylc-wrapper'


.. _Preconfigured_Sites_ExtendingEnvironments:

======================
Extending environments
======================

Additional packages (and their dependencies) or new versions of packages can be added to existing environments. It is recommended to take a backup of the existing environment directory (e.g. using `rsync`) or test this first as described in :numref:`Section %s <MaintainersSection_Testing_New_Packages>`, especially if new versions of packages are added that act themselves as dependencies for other packages. In some cases, adding new versions of packages will require rebuilding large portions of the stack, for example if a new version of `hdf5` is needed. In this case, it is recommended to start over with an entirely new environment.

In the simplest case, a new package (and its basic dependencies) or a new version of an existing package that is not a dependency for other packages can be added as described in the following example for a new version of `ecmwf-atlas`.

1. Check if the package has any variants defined in the common (`env_dir/common/packages.yaml`) or site (`env_dir/site/packages.yaml`) package config and make sure that these are reflected
   correctly in the `spec` command:

.. code-block:: console

   spack spec ecmwf-atlas@0.29.0

2. Add package to environment specs:

.. code-block:: console

   spack add ecmwf-atlas@0.29.0

3. Run `concretize` step

.. code-block:: console

   spack concretize

4. Install

.. code-block:: console

   spack install [--verbose] [--fail-fast]

Further information on how to define variants for new packages, how to use these non-standard versions correctly as dependencies, ..., can be found in the `Spack Documentation <https://spack.readthedocs.io/en/latest>`_. Details on the `spack stack` extension of the `spack` are provided in :numref:`Section %s <SpackStackExtension>`.

.. note::
   Instead of `spack add ecmwf-atlas@0.29.0`, `spack concretize` and `spack install`, one can also just use `spack install ecmwf-atlas@0.29.0` after checking in the first step (`spack spec`) that the package will be installed as desired.
