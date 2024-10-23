The following ~~is~~ will be an up-to-date list of spack-stack environments on each platform.

The current version targeted by the 'latest-ue-<compiler>' symlinks on each platform is: **1.8.0**

Each path represents what a user/model/modulefile should point to with `module use` or by directly adding to the `$MODULEPATH` environment variable.

### Hera
| Path for `module use` | Description |
|-----------------------|-------------|
| /contrib/spack-stack/latest-ue-intel | symlink to latest Unified Env, Intel |
| /contrib/spack-stack/latest-ue-gcc | symlink to latest Unified Env, GCC |
| /contrib/spack-stack/spack-stack-1.8.0/envs/ue-intel-2021.5.0/install/modulefiles/Core | Unified Env (1.8.0), Intel |
| /contrib/spack-stack/spack-stack-1.8.0/envs/ue-gcc-9.2.0/install/modulefiles/Core | Unified Env (1.8.0), GCC |
| /scratch1/NCEPDEV/nems/role.epic/spack-stack/spack-stack-1.7.0/envs/ue-intel/install/modulefiles/Core | Unified Env (1.7.0), Intel |
| /scratch1/NCEPDEV/nems/role.epic/spack-stack/spack-stack-1.7.0/envs/ue-gcc/install/modulefiles/Core | Unified Env (1.7.0), GCC |
| /scratch1/NCEPDEV/nems/role.epic/spack-stack/spack-stack-1.7.0/envs/gsi-addon-intel/install/modulefiles/Core | GSI add-on Env<sup>[1](#foot1)</sup> (1.7.0), Intel |
| /contrib/spack-stack/spack-stack-1.8.0/envs/emc-debug-intel-2021.5.0/install/modulefiles/Core | Add-on env with some debug/logging-enabled packages |
## Add-on environment summary

<a name="foot1">1</a>: The GSI add-on environment (`gsi-addon*`) provides different versions for several packages in order to support the GSI:  python@3.11.6, bufr@11.7.0, met@9.1.3, metplus@3.1.1