## Overview

Configuration files and templates are split into common configuration files, container recipes, site configurations, and templates.

### Common configuration files

Several configuration files in YAML format are stored under `configs/common`:

- `config.yaml`: basic settings like number of parallel build processes, location of spack cache
- `modules*.yaml`: generic module configuration, and settings for `Tcl/Tk` environment modules and `Lua/Lmod` modules
- `packages.yaml`: generic package configuration (providers, versions, build variants)
- `packages_*.yaml`: compiler-specific package configuration that overrides the generic package configuration; currently, spack-stack does not support version-specific compiler configuration files in `configs/common` (unlike for site configurations)
