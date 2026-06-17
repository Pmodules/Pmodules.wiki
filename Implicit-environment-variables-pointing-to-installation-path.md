## Motivation

Tools such as CMake and autotools use environment variables to determine the installation directory of software packages.   For example CMake is using `<PACKAGE>_ROOT`: since CMake 3.12, find_package() automatically searches `<PackageName>_ROOT` as a hint. The variable typically points to the prefix of the installation (the root from which `bin/`, `lib/`, `include/` etc. hang). Other tools are looking for environment variables like `<PACKAGE>_PREFIX` or `<PACKAGE>_HOME`.

When a modulefile is executed, the installation prefix must be known in one way or another. Either it has to be specified explicitly or it can be derived from other information. In Pmodules the installation prefix can be derived from the modulefile with the following algorithm:

The name of a modulefile always follows the following pattern whereby n is 0 or an even number :

ROOT/modulefiles/d<sub>1</sub>/d<sub>2</sub>/.../d<sub>n-1</sub>/d<sub>n</sub>NAME/VERSION`

1. get the relative modulefile by removing all directories including `modulefiles` from the absolute modulefile
2. pairwise reverse the elements of the relative modulefile.
3. prepend the `ROOT` directory to the relative directory we computed in the step 2. 
4. The absolute directory computed in the step three is the installation prefix:
   ROOT/NAME/VERSION/d<sub>n-1</sub>/d<sub>n</sub>/.../d<sub>1</sub>/d<sub>2</sub>


For non-hierarchical groups:</br>
modulefile: `DIR/modulefiles/NAME/VERSION`</br>
installation prefix: `DIR/NAME/VERSION`

DIR/modulefiles/COMPILER/COMPILER_VERSION/NAME/VERSION
DIR/NAME/VERSION/COMPILER/COMPILER_VERSION

DIR/modulefiles/MPI/MPI_VERSION/COMPILER/COMPILER_VERSION/NAME/VERSION
DIR/NAME/VERSION/COMPILER/COMPILER_VERSION/MPI/MPI_VERSION

DIR/HDF5/modulefiles/hdf5/HDF5_VERSION/MPI/MPI_VERSION/COMPILER/COMPILER_VERSION/NAME/VERSION
DIR/HDF5/NAME/VERSION/COMPILER/COMPILER_VERSION/MPI/MPI_VERSION/hdf5/HDF5_VERSION

Instead of explicitly setting these environment variables in a modulefile they can be set implicit - provided the installation prefix is known. 




For this a configuration option has to be implemented listing the environment variables which should be set to the prefix of the installation path.

## Implementation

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