## Motivation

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
| $PREFIX/share/MODULE_NAME/cmake] | CMAKE_MODULE_PATH                         |


## Implementation

`module config auto_prepend_paths 0|1`