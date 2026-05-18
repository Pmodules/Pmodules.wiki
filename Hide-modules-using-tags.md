# Hiding modules based on tags

## Motivation

With a large number of modules, a defined release cycle is essential. 

When modules follow a defined lifecycle — development, stable release, deprecation, and removal — users know what to expect. They can plan their workflows around known timelines rather than discovering that a critical compiler or library version has silently disappeared.

Without lifecycle governance, module trees accumulate dozens of outdated, untested, or broken modulefiles. Periodic, managed retirement of old versions keeps the software stack lean, lowers maintenance burden, and reduces the risk of users unknowingly relying on unsupported or vulnerable software.

The Tcl Environment Modules currently support release cycle with the command `module-hide` and a given date. A release state 'development'/'unstable' can be implemented by hiding a module before a certain date (`module-hide --soft --before DATE MODULEFILE...`). A release state 'deprecated' can be implemented by hiding a module after a certain date (`module-hide --soft --after DATE MODULEFILE...`). This mechanism can be used to implement three release stage 'development|unstable', 'stable' and 'deprecated'.

With the option `--all` a user can query information about all modules independently from the assigned release stage. However, it is not possible to obtain information about modules with the release stages 'development' and 'stable' only.

Implementing more than three release stages is difficult using the existing mechanisms. In many cases it would be better to have more than three release stages. For example

**development**<br>
The module is under development and not yet ready to use.

**unstable|testing**<br>
The module is ready for testing but might be changed/updated or even removed without further notice.

**stable**<br>
The module is ready to use and will not be changed any more.

**deprecated**<br>
The module is still available but should not be used any more.

**to-be-removed**<br>
The module will be removed soon.

Another drawback is that the dates are fixed. While this is ok for deprecation, it might not be the best solution for changing a release stage from 'development' to 'testing' or from 'testing' to 'stable' since development and/or testing takes longer than expected.

## Proposal

Instead of implementing release stage by hiding modules tagged with certain dates, release stages can be implemented by tagging modules and the ability to show or hide modules using tags. The hiding level by tag corresponds to the 'soft' hiding level of the `module-hide` command.

## Implementation

A new configuration option has to be implemented:
```
module config avail_hide_tagged 'TAG1:TAG2...'
```
Modules tagged with a tag in the given list are hidden.

The corresponding environment variable is `MODULES_AVAIL_HIDE_TAGGED`. The value is a list of tags:
```
MODULES_AVAIL_HIDE_TAGGED=TAG1:TAGS...
```
In the procedure `getModuleHidingLevel` a test has to be added whether a module is hidden by a tag or not.
