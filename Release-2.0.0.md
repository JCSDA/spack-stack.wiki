## Overview

This page provides end user documentation for spack-stack-2.0.0 of 2026/01/05. The purpose of this document is mainly to provide information on using spack-stack environments on fully supported tier 1 platforms; certain additional information is included (e.g. supported compilers) that differs between releases of spack-stack. For all other information not covered here, refer to the [Developer and advanced user docs](Developer-Corner).

* [Supported compilers](Release-2.0.0#supported-compilers)
* [Preconfigured (tier-1) sites](Release-2.0.0#preconfigured-sites)
* [Post-release updates](Release-2.0.0#post-release-updates)
* [Special environments](Release-2.0.0#special-environments)
* [Known Issues](Release-2.0.0#known-issues)

### Supported compilers

| Compiler                                | Versions                          | Spack compiler identifiers                 |
| --------------------------------------- | --------------------------------- | ------------------------------------------ |
| Intel classic (icc, icpc, ifort)        | 2021.3.0 to 2021.10.0 \*          | `intel` / `intel-oneapi-compilers-classic` |
| Intel mixed (icx, icpx, ifort)          | 2024.1.2 to 2024.2.1              | `oneapi` / `intel-oneapi-compilers`        |
| Intel LLVM (icx, icpx, ifx)             | 2025.0.0 to 2025.3.0              | `oneapi` / `intel-oneapi-compilers`        |
| GNU (gcc, g++, gfortran)                | 9.2.0 to 13.3.1                   | `gcc`                                      |
| LLVM (clang, clang++, flang(-new))      | 20.1.x \*\*                       | `clang` / `llvm`                           |

### Preconfigured sites

### Post-release updates

### Special environments

Instructions for special environments are provided here.

#### Cylc environment

The use of the Cylc environment is described [here](Configuration-Files-And-Templates#cylc-environment).

### Known issues

Issues specific to this release of spack-stack are summarized below. Please also consult the [Known Issues](Known-Issues) in the developer and advanced user docs.

