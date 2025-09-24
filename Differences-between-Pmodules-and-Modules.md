## About Pmodules

Pmodules is an environment module system based on the Tcl Environment
Modules (Modules) version 3.2.10. When we started development, the
further development of Modules had stalled and Lmod was not yet as
widespread as it is today. We missed the following features in Modules
at this time: 

* support of a hierarchical module structure
* a release cycle for Modules
* labels for directories with modulefiles
* pre-pending directories to common environment variables like `C_INCLUDE_PATH`, `LIBRARY_PATH` with coding in the modulefile
* printing an informational message when a module is loaded
* ...

Many of these features are now implemented Modules - somethime in a
slightly different way. In this document we summarize the features
available in Pmodules which are not available or implemented
differently in the current version of Modules.

## Features not available or implemented different

### Module groups and module names

In **Pmodules** modules are organized in groups like `Tools`,
`Programming`, `System` etc. Modules outside these groups are of
course also supported, but certain features will not be available. The
naming schema inside the groups is `NAME/VERSION`. The hierarchy on
the filesystems is
```
$PREFIX/GROUP/modulefiles/NAME/VERSION           # 1)
$PREFIX/GROUP/modulefiles/NAME/.config-VERSION   # 2)
$PREFIX/GROUP/NAME/VERSION                       # 3)
```
1) the modulefile for the module `NAME/VERSION`

2) a configuration file for the module `NAME/VERSION`. See next
section for more details.

3) the installation path for the module `NAME/VERSION`

Groups are defined implicit. Each directories under `$PREFX` matching
`[A-Z].*/modulefiles` is a group with the first matching part as name. 

Groups can be added to `MODULEPATH` with the command
```
module use GROUP
```

**Modules** provides a similar feature with labels. Example:
```
modulepath-label $PREFIX/GROUP/modulefiles GROUP
```
Labels must be defined explicit in a `.modulerc` file or in the system
configuration file.

### Module availability

#### Module configuration files

In **Pmodules** the availability of a module is defined in configuration
files per version:
```
$PREFIX/GROUP/modulefiles/NAME/.config-VERSION
```
Example:
```
/opt/psi/Tools/modulefiles/git/.config-2.45.3
/opt/psi/Tools/modulefiles/git/.config-2.46.4
/opt/psi/Tools/modulefiles/git/.config-2.49.0
```
The format of these files is YAML. The availability of a module can be
defined in the configuration files. This includes life cycle
management and availability based on hostname or operating system.

**Modules** does not support configuration files per modules. Instead
everything must be `.modulerc` files, for example
```
/opt/psi/Tools/modulefiles/git/.modulerc
```
This approach makes automized changes to the configuration a bit more
difficult. On the other hand, this significantly reduces the number of
files and improves performance.

**ToDo:**

Configuration files per module are a nice to have. For the module
system at PSI we can use `.modulerc` files and change our build system
accordingly. 

#### Life cycle

Life cycles are implemented in Pmodules and Modules differently.

As already mentioned above, the life cycle of a module is managed in
the module configuration file.

**Pmodules** implements a life cycle via the release stages 'unstable',
'stable' and 'deprecated'. By default only stable modules are
available. Users can make unstable and deprecated modules available by
running the command
```
module use unstable|deprecated
```
The release stage unstable indicates that a module might be changed or
even removed at any time without warning. 

Modules with the release stage stable are never changed.

The release stage deprecated indicates that a module should not be
used any more. Modules with this release stage might be removed
without further warning.

In **Modules** dates are used instead of release stages. The following
command can be used to hide a modulefile before a certain date and time:
```
module-hide --before datetime modulefile
```
and
```
module-hide --after datetime modulefile
```
hides `modulefile` after a certain date and time. Both commands can be
used in combination with the options `--(not-)user` and/or
`--(not-)-group`. Hiding can be disabled by specifying the option
`--all` in commands like `module avail` (if the hiding is 'soft').

In Modules it is possible to forbid modules with the command
```
module-forbid --before|--after datetime [--(not-)user user] [--(not-)group group] modulefile
```
Nothing equivalent exists in Pmodules. In Pmodules the modulefile must
be removed.


#### Availability based on hostname or OS

system: hostname or OS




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

### Module help

Procedures like `module-maintainer`, `module-url`, `module-url`

Define in `siteconfig.tcl`. Longer term: add info to `module-help` text.

### Module hierarchy

Hooks in `siteconfig.tcl`. 

<!--  LocalWords:  Pmodules
 -->
