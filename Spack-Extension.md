## Extension of spack command in spack-stack

This section describes the `spack stack` extension of the `spack` command, which simplifies the installation process. The `spack stack` extension is automatically registered with Spack when sourcing spack-stack's `setup.sh` script. As for any other `spack` command, help is available with `spack stack -h`. The `spack stack` extension has three subcommands, explained in the following.
```
spack stack [create|check-preferred-compiler|setup-meta-modules]
```
The `spack stack create` command creates a new environment or a new container.
```
spack stack create [env|ctr]
```
The full list of options for creating environments is available by running
```
spack stack create env --help
```
**Note. At the time of writing the container creation is not supported. Do not use `spack stack create ctr`.**

After concretization of an environment (not a container), the `spack stack check-preferred-compiler` command can be used to check if the concretizer used the desired compiler(s) for the environment. For environments that typically use only one compiler (`gcc`, `llvm`), the extension simply checks that this compiler is being used for all packages that do depend on a compiler. Usage:
```
spack stack check-preferred-compiler
```
For environments that use a default preferred compiler (e.g., `intel-oneapi-compilers`) but fall back to another compiler for certain packages (e.g., `gcc`), the extension checks that the latter packages are compiled with the explicitly required (or preferred) compiler, and that all other packages are compiled with the default compiler.

Following a successful installation of an environment (not a container), and the generation of the `spack` `lmod/tcl` module files via `spack module [lmod|tcl] refresh`, the meta modules for the compiler and MPI library are generated with
```
spack stack setup-meta-modules
```
This command takes no arguments; it completes the environment generation and creates a `Core` directory that must be added to the module path (`module use .../Core`) as shown in numerous other places in the documentation.
