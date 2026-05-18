# Hiding modules based on tags

## Motivation

With a large number of modules, a defined release cycle is essential. 

When modules follow a defined lifecycle — development, stable release, deprecation, and removal — users know what to expect. They can plan their workflows around known timelines rather than discovering that a critical compiler or library version has silently disappeared.

Without lifecycle governance, module trees accumulate dozens of outdated, untested, or broken modulefiles. Periodic, managed retirement of old versions keeps the software stack lean, lowers maintenance burden, and reduces the risk of users unknowingly relying on unsupported or vulnerable software.

The Tcl Environment Modules currently support release cycle with the command `module-hide` and a given date. A release state 'development'/'unstable' can be implemented by hiding a module before a certain date (`module-hide --soft --before DATE MODULEFILE...`). A release state 'deprecated' can be implemented by hiding a module after a certain date (`module-hide --soft --after DATE MODULEFILE...`). This mechanism can be used to implement three release stage 'development|unstable', 'stable' and 'deprecated'.

With the option `--all` a user can query information about all modules independently from the assigned release stage. However, it is not possible to obtain information about modules with the release stages 'development' and 'stable' only.

## Implementation

Two new configuration options

soft-hidden:
```
module config avail_hide_tagged 'TAG1:TAG2...'
```
hard-hidden:
```
module config hide_tagged 'TAG1:TAG2...'
```

In `proc getModuleHidingLevel` add test whether module is tagged with a hiding tag and return level if.
