## Motivation

In most cases, when a module is loaded, directories are added to one or more path-like variables. Supposed that `$PREFIX` is the installation path of a software provided by a module, the directory `$PREFIX/bin` has to be prepended to the `PATH` environment variable in the modulefile if it exists. Other directories with associated path-like environment variables are

* `$PREFIX/sbin` (if user is root)
* `$PREFIX/share/man`
* `$PREFIX/include`
* `$PREFIX/lib`
* `$PREFIX/lib64`
* `$PREFIX/lib/pkgconfig`
* `$PREFIX/share/pkgconfig`
* `$PREFIX/lib/cmake`
* `$PREFIX/share/cmake`
* `$PREFIX/share/MODULE_NAME/cmake`
* ...

Prepending these directories to the associated environment variable in modulefiles is error prone and it is easy to forget something.

## Proposal

Instead of explicitly implementing this in every modulefile, this can be done implicit. The only required information is the installation prefix of the software. If the prefix is known, the module-system can prepend directories to associate path-like environment variables if the directory exists. 

| directory                        |   environment variable(s)                 |
|----------------------------------|-------------------------------------------|
| $PREFIX/bin                      | PATH                                      |
| $PREFIX/sbin                     | PATH                                      |
| $PREFIX/share/man                | MANPATH                                   |
| $PREFIX/include                  | C_INCLUDE_PATH, CPLUS_INCLUDE_PATH, CPATH |
| $PREFIX/lib                      | LIBRARY_PATH, LD_LIBRARY_PATH             |
| $PREFIX/lib64                    | LIBRARY_PATH, LD_LIBRARY_PATH             |
| $PREFIX/lib/pkgconfig            | PKG_CONFIG_PATH                           |
| $PREFIX/share/pkgconfig          | PKG_CONFIG_PATH                           |
| $PREFIX/lib/cmake                | CMAKE_MODULE_PATH                         |
| $PREFIX/share/cmake              | CMAKE_MODULE_PATH                         |
| $PREFIX/share/MODULE_NAME/cmake  | CMAKE_MODULE_PATH                         |

## Implementation

A new configuration option has to be implemented:
```
module config auto_prepend_paths 0|1
```
If set to 1, the above listed directories are prepended to the associated environment variables, if the directory exists. The default is 0, but can be changed at compile time with the configure option `--enable-auto-prepend-paths`. The state is made persistent via the environment variable `MODULES_AUTO_PREPEND_PAth`.