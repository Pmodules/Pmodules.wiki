## Motivation

In most cases, when a module is loaded, directories are added to one or more path-like variables. Examples (with `$PREFIX` as installation directory):

* `$PREFIX/bin` to `PATH`
* `$PREFIX/sbin` to `PATH` (if user is root)
* `$PREFIX/share/man` to `MANPATH`
* `$PREFIX/include` to `C_INCLUDE_PATH`, `CPLUS_INCLUDE_PATH` and `CPATH`
* ...

Currently all these has to be implemented in modulefiles with the `prepend-path` procedure.

Instead of implementing all this in each modulefile
If PREFIX is defined, prepend directory to environment variable if directory exists:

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

`module config auto_prepend_paths 0|1`