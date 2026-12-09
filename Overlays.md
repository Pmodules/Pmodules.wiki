# Overlays

## Define an overlay
Overlays are defined via `module config overlays def` with `def`:
```
[+-]name=layout&type&install_root[&modulefiles_root][:...]
```
If `modulefile_root` is not set, it will be set to `install_root`

> NOTE: `module config` only set the environment variable. A syntax check is not possible.

## Use/enable an overlay

`module use name_of_overlay`

Sketch of procedure:
* is the overlay already used/enabled? If yes: do nothing
* is the overlay defined? If no: output error and return
* set environment variables `__MODULES_OVERLAY_<NAME>` to the directories owned by the overlay
* add directories owned by the overlay to `MODULEPATH` if they belong to a used group
* add overlay to `__MODULES_OVERLAYS_USED`

## Hook into the execution of a modulefile
* get and save directory in `MODULEPATH` of modulefile





