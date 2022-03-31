spack-stack uses standard Spack configuration files to define compilers and external packages. Creating new configuration files requires setting up `compilers.yaml`, `packages.yaml` and optionally `modules.yaml` and `config.yaml`. By default Spack will place configuration files in `$HOME/.spack` directory, or in `spack.yaml` if an environment is currently activated.

For more information on Spack configuration files see: https://spack.readthedocs.io/en/latest/configuration.html


## Quickstart

```
# Default site will add empty configuration files to your environment directory which can be filled in
./create-env --site default --app all
cd envs/default.all
spacktivate -d .

spack compiler find
spack external find

# Entries will be placed into `spack.yaml`. 
# These settings can be configured and modified and placed in their own files and committed to the repository
```

## Python

Python 3.7+ is required. If necessary, Python can be installed with Miniconda. 

See https://github.com/NOAA-EMC/spack-stack/tree/develop/miniconda

### Note about py-poetry

Due to a bug with `py-poetry` in Spack, `poetry` should be installed beforehand using Pip or Conda.

### Note about `libpython-static`

Cython and py-mpi require static Python libraries which can be installed using Conda if not present.

### Note about Intel Python

The Python shipped with newer version of Intel OneAPI (2020+) do not work with spack-stack on Linux. The interpreter works fine, but packages that link to `libpython` fail. This is due to how Intel distributes Python and its libraries. Intel uses two builds to generate the Python interpreter and libraries. It first builds the interpreter with static libraries and deletes them, and uses another build to generate shared libraries that it installs. Spack uses `python3 -m sysconfig` to search for libraries. The library output of `sysconfig` will show `libpython.a` which doesn't exist because the interpreter was built with static libraries that weren't installed.

## Compilers

Spack can automatically find compilers using `spack compiler find`. Spack will search compilers in your `PATH` and add them to `compilers.yaml`. Spack may not find compilers requiring modules. If using modules, add the module(s) to the `modules` section of the compiler.


### Note about Intel compilers and libstdc++

Some packages in spack-stack require C++11, and Intel compilers use the system `libstdc++` by default, which may be too old to support the C++11 features required. However, Intel compilers can use a newer GCC than the system default by adding the newer GCC to the `PATH`. 

See site configs for Hera or Orion as an example.


## External Packages

Spack can use external packages of common system tools such as git, curl, CMake, etc. This can reduce build time and decrease the likelihood of build failures.

External packages are added to `packages.yaml`. Running `spack external find` will search for all possible external packages and add them to `packages.yaml`. 

### Note about Intel packages (MPI, MKL, etc)

The `prefix` section for `impi` and `intel-oneapi-mpi` are a bit different than other packages. Instead of pointing to the install directory that contains `bin/mpicc`, the prefix should point to the top-level Intel install directory which contains the individual components. For example, `prefix: /opt/intel/oneapi`, instead of `/opt/intel/oneapi/mpi/latest`.


## Modules

Spack can generate modulefiles for both LMod and Environment Modules. By default it generates Environment modules, but for systems that use LMod, hierarchical LMod modules are preferred.

## Configuration (`config.yaml`)

`config.yaml` handles overall Spack configuration such as cache directories and number of build jobs. By default Spack will use all available threads when building software. This can be problematic on shared systems such as HPC head nodes, and a lower number of build jobs should be used.