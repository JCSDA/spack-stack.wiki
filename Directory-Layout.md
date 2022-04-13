# Directory Layout

## create-env.py

`create-env.py` is used to setup a Spack environment configured for a specific site and app. It takes an app and site as arguments, copies site/common configs into the env folder, processes the apps `spack.yaml`, and outputs a usable Spack environment in `envs/<name>`. The `@CONFIG_INCLUDES@` present in the app's `spack.yaml` is replaced with site specific and common configuration includes.

Running `./create-env.py -h` will show usage and available arguments.


For example, after running `create-env.py --site orion --app jedi-ufs` the `jedi-ufs` app `spack.yaml` is transformed from:

```
spack:
  concretization: separately
  view: false

  @CONFIG_INCLUDES@

  specs:
  - jedi-ufs-bundle-env
```

to:


```
spack:
  concretization: separately
  view: false

  include:
  - site/config.yaml
  - site/packages.yaml
  - site/compilers.yaml
  - site/modules.yaml
  - common/config.yaml
  - common/packages.yaml
  - common/modules.yaml
  - ${SPACK_STACK_DIR}/configs/repos/repos.yaml

  specs:
  - jedi-ufs-bundle-env
```

in `envs/jedi-ufs.orion`.

Common configs can be excluded by passing the argument `--exclude-common-configs` to `create-env.py`. In the above example that would exclude the `common/*` configurations.

## Configs


### apps

An app is a Spack environment that builds a specific set of libraries tailored to specific applications. It is a `spack.yaml` with a list of specs to build and some included site/common configurations.


### common

Common configuration files relevant to all packages. Sets preferences for versions and variants in `packages.yaml`, modulefile customization in `modules.yaml`, and general install preferences such as install directory, hash length in `config.yaml`.

### repos

Custom Spack `package.py` files. Contains `common`, `jedi`, and `ufs` sub repos.

### sites

* `packages.yaml` specifies external packages and compiler/MPI preferences. Note this does not choose what's being built only preferences for versions/variants for things that are built.

* `modules.yaml` specifies module generation using LMod/TCL modules. LMod is preferred if the system supports it.

* `compilers.yaml` specifies available compilers and customized environment configurations.

* `config.yaml` specifies the number of build processes for the system. If not given Spack will use all available threads which may be undesirable on a shared system.