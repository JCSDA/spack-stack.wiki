## Developer and advanced user documentation

The following documentation aims at developers and advanced users of spack-stack.

spack-stack is a mainly a collection of Spack configuration files, including common and site-specific configurations for compilers, modules, and packages. Templates are used to install environments for specific applications or users. A spack extension to simplify the installation process is provided in `spack-ext`. This extension is registered with a fork of the spack engine in the Git submodule `spack`. Most package recipes reside in a fork of the spack-packages repository in the Git submodule `repos/builtin`. Additional packages that are not suitable for inclusion in the authoritative spack-packages repository can be found in `repos/spack-stack`.

### Getting started

Any work with or on spack-stack requires registering spack-stack and the spack engine in the current shell. Unless otherwise noted in the site-specific documentation linked below, the following commands clone a specific branch of spack-stack (`develop` in this example) with all it submodules and register it in the current shell; note that support is limited to `bash` shells.
```
git clone -b develop --recurse-submodules https://github.com/jcsda/spack-stack
cd spack-stack
source setup.sh
```

### Directory layout

```
./
  cache/                        # Temporary data (created by spack)
  configs/
    common/                     # Config for all sites and environments
    containers/                 # Container recipes, currently not used
    sites/                      # Tier-1 and tier-2 site configurations
    templates/                  # Environment templates
  envs/                         # Default directory for spack environments
  LICENSE
  README.md
  repos/
    builtin/                    # Fork of upstream spack-packages repo
    spack-stack/                # Additional packages
  setup.sh                      # Sourced to activate spack/spack-stack
  spack/                        # Fork of upstream spack engine repo
  spack-ext/                    # Extension of spack with tests
  util/                         # Miscellaneous utilities and scripts
```

### Supported compilers

The following compilers are currently supported for the `develop` version of spack-stack. Check the end user release docs for supported compilers for specific releases. New or older versions of the following compilers, or different compilers may or may not work. Note that we have limited resources available for support. Further note that Intel compiler versions are confusing, because the oneAPI version doesn't match the compiler version. We generally refer to the compiler version being the version string in the path to the compiler, e.g, `oneapi@2025.3.0` for `/apps/oneapi/compiler/2025.3.0/linux/bin/ifx`.

| Compiler                                  | Versions tested/in use in one or more site configs              | Spack compiler identifier                  |
| ----------------------------------------- | --------------------------------------------------------------- | ------------------------------------------ |
| Intel classic (icc, icpc, ifort)          | 2021.3.0 to the final version in oneAPI 2023.2.4 (2021.10.0) \* | `intel` / `intel-oneapi-compilers-classic` |
| Intel mixed (icx, icpx, ifort)            | 2024.1.2 to 2024.2.1                                            | `oneapi` / `intel-oneapi-compilers`        |
| Intel LLVM (icx, icpx, ifx)               | 2025.0.0 to 2025.3.0                                            | `oneapi` / `intel-oneapi-compilers`        |
| GNU (gcc, g++, gfortran)                  | 9.2.0 to 13.3.1                                                 | `gcc`                                      |
| LLVM clang (clang, clang++, flang(-new))  | 20.1.x (experimental, NEPTUNE standalone environment only)      | `clang` / `llvm`                           |
| Nvidia HPC SDK (nvcc, nvc++, nvfortran)   | 12.6 (Nvidia HPC SDK 25.1) \*\*                                 | `nvhpc`                                    |

\* We have noted problems on some - not all - platforms with `intel@2021.5.0` in spack-stack-1.7.0. These issues went away when using a different version of the compiler (anything between 2021.3.0 and 2021.11.0). It is therefore recommended to avoid using ``intel@2021.5.0`` unless it is the only option.

\*\* Support for Nvidia compilers is experimental and limited to a subset of packages. Please refer to the tier2 site config [here](https://github.com/climbfuji/spack-stack/wiki/Configurable-Sites#azure-ubuntu-2404-with-nvidia-compilers).

### Navigation

* [Configuration files and templates](Configuration-Files-And-Templates)
* [Preconfigured (tier-1) sites](Preconfigured-Sites)
* [Configurable (tier-2) sites, user systems](Configurable-Sites)
* [User installations and extensions of environments for existing sites](New-and-chained-environments-for-existing-sites)
* [Creating new site configurations, user systems](New-Site-Configs)
* [Containers](Containers)
* [Spack extension](Spack-Extension)
