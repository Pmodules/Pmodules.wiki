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

<ins>**ToDo**</ins>

**PSI:** Test whether labels can be used to get the same functionality.

### Module availability

#### Module configuration files

Pmodules features YAML configuration files per module and version with the following naming convention:
```
$PREFIX/GROUP/modulefiles/NAME/VERSION          1.)
$PREFIX/GROUP/modulefiles/NAME/.config-VERSION  2.)
```
1. ) A modulefile.
2. ) Configuration file for this modulefile.

Example:
```
/opt/psi/Tools/modulefiles/git/.config-2.49.0
```
In configuration files the the availability of a module is defined. This includes life cycle management and availability based on hostname or operating system.

**Modules** does not support configuration files per modules. Instead
everything must be `.modulerc` files, for example
```
/opt/psi/Tools/modulefiles/git/.modulerc
```
This approach makes automated changes to the configuration a bit more
difficult. On the other hand, this significantly reduces the number of
files and improves performance especially on network filesystems with higher latency or huger block sizes.

<ins>**Proposal**</ins>

**Modules:** Configuration files per module would nice to have. Maybe `.modulerc-VERSION`?

**PSI:** Use `.modulerc` files.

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

<ins>**Proposal**</ins>

**Modules:** A module with the release stage unstable is almost equivalent to a module that is hidden until a future date. A deprecated module corresponds to a module that becomes unavailable after a certain time. What’s still missing are equivalents for `module use unstable|deprecated` commands. This could be implemented by either overloading the use/unuse sub-commands, extending an existing command (which one?), or introducing a new command — perhaps something like `module-unhide`?

**Pmodules:** Use a module rc file with the new command. Maybe: site specific procedure during a transition period.

#### Availability based on hostname or OS

At PSI, modules are centrally provided for various systems, including beamline systems, local HPC clusters, and our HPC cluster at the Swiss Supercomputing Center (CSCS). We currently support RHEL 8 and 9 as well as SLES 15 on very inhomogeneous hardware. If possible, the modules are built to run on all platforms. Of course, this is not always possible. A module built on RHEL 8 might not run on RHEL 9 and modules for open-mpi or MPICH must be compiled with different option for our HPC systems. To solve this we implemented module availability based on operating system (Linux distribution) and hostname. 

<ins>**Proposal**</ins>

**Modules**: Implementation of a new procedure. Name? (`module-avail`?)

**PSI**: Site specific procedure during a transition period?

### Module conflicts
In Pmodules only conflicts declared by loading modules against loaded modules (through conflict) are handled. Loading a module with the same name as an already loaded module is always conflicting due to an implicit `module conflict NAME`.

**Proposal** 

**Modules:** No changes.

**PSI:** use the conflict management of Modules.

### Module info messages
Both module systems provide a mechanism to print (warning) messages. 

<ins>**Proposal**</ins>

**PSI:** use `module-warn` in a `.modulerc` file.

**Modules:** A version independent message would be nice to have. Example: the FLUKA module has to print a message with license information. This message is the same for all FLUKA modules.

### Module dependencies
In Pmodules dependencies are defined in a file name `.dependencies` in the same directory as the installation path of the software. The original idea was to reuse the same modulefile for different versions by setting symbolic links.

<ins>**Proposal**</ins>

**Modules:** No changes.

**PSI:** Add dependencies to the modulefile. In a transition period it might be required to implement a site specific Tcl procedure.

### Environment variables set by default
The following environent variables are set by default (no `setenv VAR VALUE` in the modulefile required):

`$NAME_VERSION`, `$NAME_DIR`, `$NAME_HOME`, `$NAME_PREFIX`

<ins>**Proposal**</ins>

**Modules:** No changes required but nice to have. Should be configurable system wide: enabled/disabled and list of variables to set. An exclude list is required. E.g. in Git `GIT_DIR` defines the root of a Git repository.

**PSI:** Implement as site specific feature if not implemented in Modules.

### Variables defined in modulefiles

`P`, `V`, `V_MAJOR`, `V_MINOR`, `V_PATCHLVL`, `PREFIX`

<ins>**Proposal**</ins>

**Modules:** No changes required. Nice to have.

**PSI:** Implement as site specific procedure.

### Path manipulations

Pmodules prepends directories to common paths automatic. `prepend-path` is not required for the following directories

| if exists                   | prepend to                              |
| --------------------------- | --------------------------------------- |
| `$PREFIX/bin`               | `PATH`                                  |
| `$PREFIX/sbin`              | `PATH`                                  |
| `$PREFIX/include`           | `C_INCLUDE_PATH`                        |
| `$PREFIX/lib`               | `LIBRARY_PATH` and `LD_LIBRARY_PATH`    |
| `$PREFIX/lib64`             | `LIBRARY_PATH` and `LD_LIBRARY_PATH`    |
| `$PREFIX/share/man`         | `MANPATH`                               |
| `$PREFIX/lib/pkgconfig`     | `PKG_CONFIG_PATH`                       |
| `$PREFIX/share/pkgconfig`   | `PKG_CONFIG_PATH`                       |
| `$PREFIX/lib/cmake`         | `CMAKE_MODULE_PATH`                     |
| `$PREFIX/share/cmake`       | `CMAKE_MODULE_PATH`                     |
| `$PREFIX/share/$NAME/cmake` | `CMAKE_MODULE_PATH`                     |

<ins>**Proposal**</ins>

**Modules:** Implement as configurable option, which is by default disabled. In same cases a specific directory should not be prepended to a path variable. A typical exception is prepending   `$PREFIX/lib64` to `$LD_LIBRARY_PATH`. This requires the implementation of an exclude list, or more general exclude/include lists.

**PSI:** If not implemented in Pmodules, this can be implemented as site specific procedure.

### Module help

Pmodules provides procedures to add a module maintainer, a module URL and a module license to the text passed to the `module-help` procedure. Example:\
Git module file
 ```
module-whatis     "distributed version control system"
module-url        "http://git-scm.com/"
module-license	  "GNU GPL v2"
module-maintainer "Achim Gsell <achim.gsell@psi.ch>"

module-help	"
Git is a free and open source distributed version control system
designed to handle everything from small to very large projects
with speed and efficiency.

Git is easy to learn and has a tiny footprint with lightning fast
performance. It outclasses SCM tools like Subversion, CVS, Perforce,
and ClearCase with features like cheap local branching, convenient
staging areas, and multiple workflows. 
"
```
The help text for the Git module is displayed as follows:
```
----------- Module Specific Help for 'git/2.49.0' -----------------

Version:    2.49.0
Homepage:   http://git-scm.com/
License:    GNU GPL v2
Maintainer: Achim Gsell <achim.gsell@psi.ch>

Git is a free and open source distributed version control system
designed to handle everything from small to very large projects
with speed and efficiency.

Git is easy to learn and has a tiny footprint with lightning fast
performance. It outclasses SCM tools like Subversion, CVS, Perforce,
and ClearCase with features like cheap local branching, convenient
staging areas, and multiple workflows.
```

<ins>**Proposal**</ins>

**PSI:** Define in `siteconfig.tcl`. Longer term: add info to `module-help` text.

**Modules:** No changes required.

### Module hierarchy

Modules supports module hierarchies since version 5.6. 

<ins>**Proposal**</ins>

**PSI:** The PSI specific layout can be implemented with hooks defined in `siteconfig.tcl`.

**Modules:** No changes required.

### Overlays

A overlay in Pmodules is an additional modulepath that modifies the available modules underneath. A overlay can be used to add modules, replace existing modules and/or hide modules in the overlays underneath. Overlays are organized as stack. In Pmodules modules are organized in groups. Each group has a label and is mapped to a certain directory in `MODULEPATH`. With overlays this mapping is not one-to-one and multiple directories are mapped to the same label. Example:

`/opt/psi/Tools/modulefiles` is a directory in the "base" overlay and `/opt/psi/overlays/Alps/Tools/modulefile` is a directory in the "Alps" overlay. Both directories are mapped to the label "Tools". Both directories are in `MODULEPATH` if the overlay "Alps" is used. In the following example we have the two groups "Tools" and "Programming":
```
$ echo $MODULEPATH
/opt/psi/overlays/Alps/Tools/modulefiles:/opt/psi/overlays/Alps/Programming/modulefiles:/opt/psi/Tools/modulefiles:/opt/psi/Programming/modulefiles
```

Overlays are particularly useful in non-heterogeneous environments and a central distribution of modules. At PSI we provide a basic set of modules available for all supported Linux systems at PSI. This includes desktops, special systems at beam-lines, Linux login clusters and HPC systems. The supported operating systems are RHEL8, RHEL9 and SLES 15.5 . The supported CPU architectures are x86_64 and aarch64 (NVIDIA Grace Hopper (GH)). On the HPC systems we have nodes with and without GPU (A100, GH and others). With overlays we are able to adapt the available modules based on the system hardware and Linux distribution. For example, it does not make sense to have software which requires a GPU available on systems without a GPU.

A set of "standard" overlays is defined system-wide, but each user can define his/her one overlays in addition. System wide overlays are defined in a single configuration file. Users can define own overlays in a configuration file in their home directory. Overlays can be loaded in system-wide shell profiles.

Overlays are subject to the following restrictions:

* Loaded overlays are organized as stack. So overlays can only be added on to of the other overlays and only the overlay on top of the stack can be removed. 
* Overlays must be loaded before any module

The main reason for these restrictions is to keep the implementation simple.

The overlay implementation supports three modes which are explained in the next sections.

**Default mode**  
In the default mode modules in the same group are merged. If a module with the same name and version exist in two ore more overlays, only the module in the highest overlay is available. The other modules with the same name/version are hidden. The main use case for overlays with this mode is to provide additional modules on dedicated systems.

**Hiding mode**  
In hiding mode a module hides all modules with the same name in lower overlays. Overlays with this mode can be used to provide software with certain feature enabled, for example GPU enabled software (not all software compiled with GPU support are running on systems without GPU).

Example:  
On our main HPC system we cannot use the same MPICH binaries on CPU only systems and systems with GPU. In the base overlay we have the MPICH modules without GPU support. The GPU enabled MPICH modules are provided via an overlay. All MPICH modules in the base overlay are hidden by this overlay. This allows us to ensure that only GPU enable MPICH modules are available on GPU nodes.

**Group shadowing mode**  
In group shadowing mode whole groups can be shadowed by on overlay. If this mode is set and the overlay has the group `Foo`, all modules in this group in lower overlays are hidden after loading the overlay.

### Lmod support
In Pmodules a basic support for loading Lua modules (Lmod) is implemented. The implementation is pretty simple: for modules written in Lua Lmod is called. If you load Lua and Tcl modules with the same call, the Lmod output is added to the output.

Restrictions:
* Mixing hierarchies for Lmod and Pmodules is not tested.
* ...

<!--  LocalWords:  Pmodules
 -->
