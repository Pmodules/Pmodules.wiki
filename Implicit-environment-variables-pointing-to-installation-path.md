## Motivation

Tools such as CMake and autotools use environment variables to determine the installation directory of software packages.   For example CMake is using `<PACKAGE>_ROOT`: since CMake 3.12, find_package() automatically searches `<PackageName>_ROOT` as a hint. The variable typically points to the prefix of the installation (the root from which `bin/`, `lib/`, `include/` etc. hang). Other tools are looking for environment variables like `<PACKAGE>_PREFIX` or `<PACKAGE>_HOME`.

## Proposal

Instead of explicitly setting these environment variables in a modulefile they can be set implicit. For this a configuration option has to be implemented listing the environment variables which should be set to the prefix of the installation path.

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