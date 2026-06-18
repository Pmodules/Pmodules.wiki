## Motivation

Tools such as CMake and autotools use environment variables to determine the installation directory of software packages.   For example CMake is using `<PACKAGE>_ROOT`: since CMake 3.12, find_package() automatically searches `<PackageName>_ROOT` as a hint. The variable typically points to the prefix of the installation (the root from which `bin/`, `lib/`, `include/` etc. hang). Other tools are looking for environment variables like `<PACKAGE>_PREFIX` or `<PACKAGE>_HOME`.

In most cases, the software provided via a module is installed entirely in a subdirectory. When a modulefile is executed, this subdirectory must be known in one way or another. Either it has to be specified explicitly in the modulefile or it can be derived from other information. Assuming `<PACKAGE>_ROOT` is know, the environment variables `<PACKAGE>_PREFIX` and `<PACKAGE_HOME` can be set to the value of `<PACKAGE>_ROOT` implicit.

In Pmodules the installation prefix can be derived from the absolute path of the modulefile name with the following algorithm:

The name of a modulefile always follows the following pattern whereby n is an even number or zero:

ROOT/modulefiles/d<sub>1</sub>/d<sub>2</sub>/.../d<sub>n-1</sub>/d<sub>n</sub>NAME/VERSION

1. get the relative modulefile by removing all directories including `modulefiles` from the absolute modulefile
2. pairwise reverse the elements of the relative modulefile.
3. prepend the `ROOT` directory to the relative directory computed in the previous step. 
4. The absolute directory computed in step three is the installation prefix:<br>
   ROOT/NAME/VERSION/d<sub>n-1</sub>/d<sub>n</sub>/.../d<sub>1</sub>/d<sub>2</sub>

**Note:**<br>
While a module file is being executed, the installation prefix can be retrieved using the ‘PREFIX’ variable.

**Examples:**<br>
modulefile: `/opt/psi/Programming/modulefiles/gcc/15.2.0`<br>
installation prefix: `/opt/psi/Programming/gcc/15.2.0/`

modulefile: `/opt/psi/overlays/Alps/MPI/modulefiles/gcc/14.3.0/openmpi/5.0.10/hdf5/1.14.6`<br>
installation prefix: `/opt/psi/overlays/Alps/MPI/hdf5/1.14.6/openmpi/5.0.10/gcc/14.3.0/`


## Implementation

As mentioned above the installation prefix must be known while executing the modulefile. Otherwise it wouldn't be possible to change the values of environment variables like `PAHTH`, `MANPATH`, `LD_LIBRARY_PATH` etc.
https://modules.readthedocs.io/en/latest/design/linked-envvars.html


Implement the configuration option
```
module config implicit_install_prefix VAR1:VAR2...
```
The default value is the empty string. The default value can be set during compilation time with the configure option `--enable-implicit-install-prefix=VAR1:VAR2...`. The associated environment variable is `MODULES_IMPLICIT_INSTALL_PREFIX`.

Setting these environment variables has to be implemented in the procedure `evaluateModulefile`.

Example:
With the following configuration
```
module config implicit_install_prefix _ROOT:_PREFIX:_HOME
```
and after loading a module with name 'boost' with installation prefix `/opt/boost/1.88.0`, the following environment variables are defined:
```
BOOST_ROOT=/opt/boost/1.88.0
BOOST_PREFIX=/opt/boost/1.88.0
BOOST_HOME=/opt/boost/1.88.0
```

## Comments from Xavier
Could you elaborate on how do we know at the modulefile level what value to set to these variables