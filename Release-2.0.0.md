- COMPILER COMPATIBILITY MATRIX
- SPECIAL ENVIRONMENTS
- PRECONFIGURED SITES
- POST-RELEASE UPDATES
- KNOWN ISSUES

### Special environments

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

