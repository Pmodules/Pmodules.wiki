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

Many of these features are now implemented Modules - sometimes in a
slightly different way. In this document we summarize the features
available in Pmodules which are not available or implemented
differently in the current version of Modules.

## Features not available or implemented different

### Module groups and module names

The modules provided centrally at PSI are organized into groups like `Tools`,
`Programming`, `System`, `MX`, `EM` etc. Users can define their own groups in overlays or add a directory to `MODULEPATH` with `module use DIR`. The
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

**ToDo**

Test whether labels can be used to get the same functionality.

### Module availability

#### Module configuration files

Pmodules features YAML configuration files per module and version with the following naming convention:
```
$PREFIX/GROUP/modulefiles/NAME/.config-VERSION
```
Example:
```
/opt/psi/Tools/modulefiles/git/.config-2.49.0
```
In these configuration files the the availability of a module is defined. This includes life cycle management and availability based on hostname or operating system.

**Modules** does not support configuration files per modules. Instead
everything must be `.modulerc` files, for example
```
/opt/psi/Tools/modulefiles/git/.modulerc
```
This approach makes automated changes to the configuration a bit more
difficult. On the other hand, this significantly reduces the number of
files and improves performance especially on network filesystems with higher latency or huger block sizes.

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
`--all` in commands like `module avail` (if the hiding is 'soft'). There is no equivalent to `module use unstable` and `module use deprecated` to make modules available which are hidden before or after a certain date.

In Modules it is possible to forbid modules with the command
```
module-forbid --before|--after datetime [--(not-)user user] [--(not-)group group] modulefile
```
Nothing equivalent exists in Pmodules. In Pmodules the modulefile must
be removed.

**Proposal**

A module with the release stage unstable is almost equivalent to a module that is hidden until a future date. A deprecated module corresponds to a module that becomes unavailable after a certain time. What’s still missing are equivalents for `module use unstable|deprecated` commands. This could be implemented by either overloading the use/unuse sub-commands, extending an existing command (which one?), or introducing a new command — perhaps something like module-unhide?

#### Availability based on hostname or OS

At PSI, modules are centrally provided for various systems, including beamline systems, local HPC clusters, and our HPC cluster at the Swiss Supercomputing Center (CSCS). We currently support RHEL 8 and 9 as well as SLES 15 on very inhomogeneous hardware. If possible, the modules are built to run on all platforms. Of course, this is not always possible. A module built on RHEL 8 might not run on RHEL 9 and modules for open-mpi or MPICH must be compiled with different option for our HPC systems. To solve this we implemented module availability based on operating system (Linux distribution) and hostname. 

**Proposal**

**Modules**: Implementation of a new procedure. Name? (`module-avail`?)

**PSI**: Site specific procedure during a transition period?

### Module conflicts
In Pmodules only conflicts declared by loading modules against loaded modules (through conflict) are handled. Loading a module with the same name as an already loaded module is always conflicting due to an implicit `module conflict NAME`.

**Proposal** 

**Modules**: No changes.

**PSI**: use the conflict management of Modules.

### Module info messages
Both module systems provide a mechanism to print (warning) messages. 

**Proposal**

**PSI**: use `module-warn` instead of the Pmodules mechanism.

**Modules**: A version independent message would be nice to have. Example: the FLUKA module has to print a message with license information. This message is the same for all FLUKA modules.

### Module dependencies
In Pmodules dependencies are defined in a file name `.dependencies` in the same directory as the installation path of the software. The original idea was to reuse the same modulefile for different versions by setting symbolic links.

**Proposal**

**Modules**: No changes.

**PSI**: Add dependencies to the modulefile. In a transition period it might be required to implement a site specific Tcl procedure.

### Environment variables set by default
The following environent variables are set by default (no `setenv VAR VALUE` in the modulefile required):

`$NAME_VERSION`, `$NAME_DIR`, `$NAME_HOME`, `$NAME_PREFIX`

**Proposal**

**Modules**: No changes required but nice to have. Should be configurable system wide: enabled/disabled and list of variables to set.

**PSI**: Implement as site specific feature.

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
