# About Pmodules

**Pmodules** is an environment module system based on the Tcl **Environment Modules** (hereafter **Modules**) version 3.2.10. When Pmodules development began, Modules’ development had slowed and **Lmod** was not yet as widely adopted as it is today. At that time, we were missing several features in Modules, including:

* Support of a hierarchical module structure
* Release cycles
* Labels for directories containing modulefiles
* Pre-pending directories to common environment variables like `C_INCLUDE_PATH`, `LIBRARY_PATH` by default if the corresponding directories exist
* Printing an informational message when a module is loaded
* ...

Many of these features are now implemented Modules - sometimes in a
slightly different way.  This document summarizes the features that Pmodules provides which are either unavailable in the current Modules release or implemented differently.

---

# Features not available or implemented different

## Module groups and module names

At PSI modules are provided centrally and organized into groups like `Tools`,
`Programming`, `System`, `MX`, `EM` etc. Users can define their own groups in overlays or add a directory to `MODULEPATH` with `module use DIR`. The
naming schema inside the groups is `NAME/VERSION`. The hierarchy on
the filesystems is
```
$PREFIX/GROUP/modulefiles/NAME/VERSION           # 1)
$PREFIX/GROUP/modulefiles/NAME/.config-VERSION   # 2)
$PREFIX/GROUP/NAME/VERSION                       # 3)
```
1) The modulefile for the module `NAME/VERSION`

2) A configuration file for the module `NAME/VERSION`. (See next
section for more details.)

3) the installation path for the module `NAME/VERSION`

Groups are defined implicit: each directories under `$PREFX` that matches
`[A-Z].*/modulefiles` is a group; the first matching part is used as the group name. 

Groups can be added to `MODULEPATH` with the command
```
module use GROUP
```

**Modules** provides a similar concept with labels. Example:
```
modulepath-label $PREFIX/GROUP/modulefiles GROUP
```
Labels must be defined explicit in a `.modulerc` file or the system
configuration file.

<ins>**Proposed changes**</ins>  
**Pmodules/PSI:**  
Configure labels in an extra site config file `$INSTALL_ROOT/etc/siteconfig-psi.tcl`.

**Modules:**  
It should be possible to use labels instead of the directory in `module use`.

`module use` (without argument) should show labels.

`module use` should show unused labels.

For example:  
```
module use --show-labels
Search path for module files (in search order):
  /opt/psi/Programming/modulefiles (Programming)
  /opt/psi/Tools/modulefiles (Tools)
  /opt/psi/MX/modulefiles (MX)
  /opt/psi/EM/modulefiles (EM)

Not used:
  /opt/psi/Libraries/modulefiles (Libraries)
```

---

## Label/group name in load sub-command

In the Pmodules `load` sub-command a group name can be used as prefix to a module name. For example:
```
module load System:patchelf
```
this is a equivalent to
```
module use System
module load patchily
```

<ins>**Proposed changes**</ins>  
**Pmodules/PSI:**
None.  
**Modules**
Nice to have.

## Module availability

### Module configuration files

Pmodules supports per-module, per-version YAML configuration files with the following naming convention:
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
These configuration files define a module’s availability, including life-cycle state and conditions based on hostname or operating system.

**Modules** does not support per-module configuration files. Instead, you place
everything in `.modulerc` files, for example:
```
/opt/psi/Tools/modulefiles/git/.modulerc
```
This approach can make automated configuration changes more difficult; however, it reduces the number of files and can improve performance—especially on network filesystems with higher latency or larger block sizes.

<ins>**Proposed changes**</ins>  
**Pmodules/PSI:**  
Use a `.modulerc` file per directory in `$MODULEPATH`.

Comment from Xavier (2025-11-01):
> `.modulerc` file may also contain code that reads a central registry
file holding all the configuration for all versions, then renders
modulerc commands based on the retrieved configurations.

ToDo: Best way to manage these files?

**Modules:**  
No changes required.

---

### Life cycle

Pmodules and Modules implement life cycles differently. In Pmodules, life-cycle state is managed in the **module configuration file**.

**Pmodules** supports the release stages **unstable**, **stable**, and **deprecated**.
  - By default, only **stable** modules are visible.
  - Users can opt in to **unstable** and **deprecated** modules with:
    ```
    module use unstable|deprecated
    ```
  - **Unstable**: may change or be removed without notice.
  - **Stable**: never changed.
  - **Deprecated**: discouraged for use and may be removed without further notice.

**Modules** uses **dates** rather than named stages. You can hide a modulefile before or after a specified date/time:
  ```
  module-hide --before datetime modulefile
  module-hide --after  datetime modulefile
  ```
  This can be combined with `--(not-)user` and/or `--(not-)group`. If the hiding is *soft*, users can override it by passing `--all` to commands like `module avail`. There is no equivalent to `module use unstable` or `module use deprecated` to selectively reveal date-hidden modules.

Modules can also **forbid** modules:
```
module-forbid --before|--after datetime [--(not-)user user] [--(not-)group group] modulefile
```
The Pmodules release stage **unstable** is roughly equivalent to a module hidden until a future date and **deprecated** roughly corresponds to a module that becomes unavailable after a certain date.

<ins>**Proposed changes**</ins>  
**Modules:**  
The following solutions are possible:  

<ins>Use hide/forbid</ins>  
What is missing is a way to unveil modules which are hidden before or after a certain date.

A new config option `???` may be added to unveil either 'unstable' or 'deprecated' modules.

<ins>Use tags</ins>  
In addition to hide and forbid, it is also possible to tag
modulefiles. To keep things generic, "unstable" and "deprecated" may
be tags applied to modulefiles.

What is missing is a way to say that such tag is hidden and the
ability to unveil them but not all the hidden modules.

A new config option "avail_hide_tagged" may be added to list all tag
that should be hidden on a "module avail". This config option value
may be changed by user if they want to see the modules holding these
specific tags.

[AG] Using tags might be the better and more generic solution. 

**Pmodules/PSI:**
Use a `.modulerc` file to set the release stage - either via hid/forbid or tags. To ensure that users at PSI can continue to use the familiar command `module use RELEASE_STAGE` the `use` sub-command can be implemented as a wrapper in the site config file.

---

### Availability based on hostname or OS

At PSI, we provide modules centrally across diverse systems (beamline systems, local HPC clusters, and the CSCS HPC cluster). We currently support RHEL 8/9 and SLES 15 on heterogeneous hardware. Whenever possible, modules are built to run across platforms, but not all software can be universally compatible (e.g., RHEL 8 builds might not run on RHEL 9; MPI stacks for OpenMPI/MPICH require different builds for specific HPC systems).

To address this, Pmodules implements **availability rules based on OS** (Linux distribution) **and hostname**.

<ins>**ToDo**</ins>  
- **Modules:**  
Consider introducing a procedure to manage availability by host/OS (name TBD, e.g., `module-avail`, `module-avail-on`, `module-system`?).
- **Pmodules/PSI:**  
Implement a site-specific procedure during the transition period.

Comment from Xavier (2025-11-01):
> Here I would like to challenge if the following existing approaches can already cover these needs:
> * having specific-modulepaths for the system that only contains the modulefiles compatible with it
> * using "module-virtual" to spawn the modulefile in the modulepath only if the current system is compatible with it

---

## Module conflicts
In Pmodules loading a module with the same name as an already loaded module always conflicts due to an implicit `module conflict NAME`. 

**<ins>ToDo</ins>**  
- **Modules:**  
No changes required.
- **Pmodules/PSI:**  
Use Modules’ conflict management.

---

## Module info messages
Both module systems provide mechanisms to print informational or warning messages.

<ins>**ToDo**</ins>  
- **Modules:**  
A **version-independent** message would be useful. Example: the FLUKA module must display license information identical across all versions.
- **Pmodules/PSI:**  
Use `module-warn` in a `.modulerc` file.

Comment from Xavier (2025-11-01):
> `module-warn` may already target the generic module name to apply message to any version of this module. Is there something more expected?

---

## Module dependencies
In Pmodules, dependencies are declared in a file named `.dependencies` located alongside the software installation path. The original idea was to reuse the same modulefile across versions by using symbolic links and keep differences in version specific (configuration) files.

<ins>**ToDo**</ins>  
- **Modules:**  
No changes required.
- **Pmodules/PSI:**  
Add dependencies directly to the modulefile. During a transition, a site-specific Tcl procedure may be needed.

---

## Environment variables set by default
Pmodules sets the following environment variables automatically (no `setenv VAR VALUE` needed in the modulefile):

- `$NAME_VERSION`
- `$NAME_DIR`
- `$NAME_HOME`
- `$NAME_PREFIX`

<ins>**ToDo**</ins>
- **Modules:**  
No changes required, but this would be nice to have as a **system-wide configurable** feature:
  - Enable/disable toggle,
  - Configurable list of variables to set,
  - An **exclude list** (e.g., in Git, `GIT_DIR` defines a repository root and must not be set).
- **PSI:**  
Implement as a site-specific feature if Modules does not provide it.

---

## Pre-defined variables available in modulefiles
Pmodules provides the following convenience variables in modulefiles:

- `P`, `V`: name and full version
- `V_MAJOR`, `V_MINOR`, `V_PATCHLVL`: major, minor and patch-level number
- `PREFIX`: installation prefix of module

<ins>**ToDo**</ins>  
- **Modules:**  
No changes required. But this would be nice to have as a **system-wide configurable** feature.
- **PSI:**  
Implement as site specific procedure if not implemented in Modules.

## Path manipulations
Pmodules automatically prepends well-known directories to common path variables; `prepend-path` is not required for these:

| if exists                   | prepend to                              |
| --------------------------- | --------------------------------------- |
| `$PREFIX/bin`               | `PATH`                                  |
| `$PREFIX/sbin`              | `PATH`                                  |
| `$PREFIX/include`           | `C_INCLUDE_PATH`, `CPLUS_INCLUDE_PATH`  |
| `$PREFIX/lib`               | `LIBRARY_PATH`, `LD_LIBRARY_PATH`       |
| `$PREFIX/lib64`             | `LIBRARY_PATH`, `LD_LIBRARY_PATH`       |
| `$PREFIX/share/man`         | `MANPATH`                               |
| `$PREFIX/lib/pkgconfig`     | `PKG_CONFIG_PATH`                       |
| `$PREFIX/share/pkgconfig`   | `PKG_CONFIG_PATH`                       |
| `$PREFIX/lib/cmake`         | `CMAKE_MODULE_PATH`                     |
| `$PREFIX/share/cmake`       | `CMAKE_MODULE_PATH`                     |
| `$PREFIX/share/$NAME/cmake` | `CMAKE_MODULE_PATH`                     |

<ins>**ToDo**</ins>  
- **Modules:**  
Implement as configurable option, which is by default disabled. It must be possible to disable this for certain path variables per module. Implement **exclude/include lists** for fine-grained control.
- **Pmodules/PSI:**  
If not implemented in Modules, site-specific procedures can be implemented.

---

## Module help
Pmodules provides procedures to attach a maintainer, URL, and license to the text passed to `module-help`.

**Example (Git modulefile):**
```tcl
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

**Rendered help output:**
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

<ins>**ToDo**</ins>  
- **Pmodules/PSI:**  
Define this in `siteconfig.tcl`. Longer term: include this metadata in the `module-help` text itself.
- **Modules:**  
No changes required.

---

## Module hierarchy
Modules supports module hierarchies since version 5.6. 

<ins>**Proposal**</ins>  
- **Pmodules/PSI:**  
The PSI-specific layout can be implemented with hooks defined in `siteconfig.tcl`.
- **Modules:**  
No changes required.

---

## Overlays
**Overlay** can be used to add modules, replace existing modules and/or hide modules in lower overlays. Overlays are organized as a **stack**.

Overlays are particularly useful in **heterogeneous** environments with centralized module distribution. At PSI we provide a basic set of modules across desktops, beamline systems, login clusters, and HPC systems. Supported OSes are RHEL 8, RHEL 9, and SLES 15.5; supported architectures include `x86_64` and `aarch64` (NVIDIA Grace Hopper (GH)). On HPC systems, nodes may have different accelerators (A100, GH, others). Overlays let us adapt module availability to hardware and distribution—for example, it does not make sense to expose GPU-dependent software on systems without a GPU.

A set of “standard” overlays is defined system-wide; each user can additionally define their **own overlays**. System overlays are defined in a single configuration file. Users can define overlays in a configuration file in their home directory. Overlays can be loaded from system-wide shell profiles.

**Restrictions**  
- Loaded overlays form a **stack**: you can only add overlays on **top**, and only the **top** overlay can be removed.
- Overlays must be loaded **before** any module is loaded.

These restrictions keep the implementation simple.

**Overlay Modes**  
1. **Default mode**  
   Modules in the same group are merged. If the same `NAME/VERSION` exists in multiple overlays, only the highest overlay’s module is visible; lower duplicates are hidden.
   *Use case:* provide additional modules on dedicated systems.

2. **Hiding mode**  
   A module in the top overlay hides **all modules with the same name** in lower overlays (across versions).
   *Use case:* provide feature-specific builds (e.g., GPU-enabled software) and ensure non-GPU-safe builds are hidden where inappropriate.

   **Example**
   On our main HPC system, we cannot use the same MPICH binaries on CPU-only and GPU nodes. The base overlay provides MPICH without GPU support; a dedicated overlay provides GPU-enabled MPICH and **hides** the base MPICH modules. This ensures that only the GPU-enabled MPICH is visible on GPU nodes.

3. **Group shadowing mode**  
   Entire **groups** can be shadowed by an overlay. If this mode is active and the overlay provides group `Foo`, all modules in group `Foo` from lower overlays are hidden once the overlay is loaded.

**Implementation (main concept/idea)**  
In Pmodules each directory in `MODULEPATH` is mapped to a label (the name of the group). With overlays multiple directories in `MODULEPATH` can be mapped to the same label and the modules in these directories are merged into a single view.

**Example**  
- Base overlay: `/opt/psi/Tools/modulefiles`
- “Alps” overlay: `/opt/psi/overlays/Alps/Tools/modulefiles`
- Both map to label `Tools`. If the “Alps” overlay is active, both directories appear in `MODULEPATH`.

<ins>**ToDo**</ins>  
- **Pmodules/PSI:**  
No changes required.
- **Modules:**  
Must be implemented.

---

## Lmod support
Pmodules includes basic support for loading **Lua** modules (Lmod). The implementation is straightforward: when encountering a Lua module, Pmodules invokes Lmod. If a user loads Lua and Tcl modules together, the Lmod output is added to the overall output.

**Restrictions**

- Mixing hierarchies between Lmod and Pmodules is **untested**.
- …

<ins>**ToDo**</ins>  
- **Pmodules/PSI:**  
No changes required.
- **Modules:**  
Must be implemented.

---

<!--  LocalWords:  Pmodules
 -->
