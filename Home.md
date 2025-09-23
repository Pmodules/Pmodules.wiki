# Pmodules vs Tcl Environment Modules

Pmodules is an environment module system based on the Tcl Environment Modules (Modules) version 3.2.10. When we started development, the further development of Modules had stalled and Lmod was not yet as widespread as it is today. We missed the following features in Modules at this time: 

* support of a hierarchical module structure
* a release cycle for Modules
* labels for directories with modulefiles
* pre-pending directories to common environment variables like `C_INCLUDE_PATH`, `LIBRARY_PATH` with coding in the modulefile
* printing an informational message when a module is loaded
* ...

Many of these features are now implemented Modules - somethime in a slightly different way. In this document we summarize the features available in Pmodules which are not available or implemented differently in the current version of Modules.
## Features not available or implemented different

### Release cycle


unstable, stable, deprecated vs date before and date after

### Module availability

system: hostname or OS

### Module configuration files


### Module conflicts

### Module info messages

### Module dependencies

### Environment variables set by default

**Pmodules**

The following environent variables are set by default (no `setenv VAR VALUE` in the modulefile required):

`$NAME_VERSION`, `$NAME_DIR`, `$NAME_HOME`, `$NAME_PREFIX`

**Modules**
### Path manipulations

`PATH`

`C_INCLUDE_PATH`, `CPLUS_INCLUDE_PATH`

`LIBRARY_PATH`, `LD_LIBRARY_PATH`

`MANPATH`

`PKG_CONFIG_PATH`

`CMAKE_MODULE_PATH`


### Overlays

### Lmod support

## Site specific changes

### Procedures like `module-maintainer`, `module-url`, `module-url`

Define in `siteconfig.tcl`. Longer term: add info to `module-help` text.

### Support for PSI specific module hierarchy

Hooks in `siteconfig.tcl`. 