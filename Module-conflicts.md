## Motivation

In most cases, it doesn't make sense to load different versions of the same software as modules. Currently, this is possible as long as no explicit conflict has been defined in the module file. Example:
```
ml gcc/12.4.0 gcc/15.2.0
ml
Currently Loaded Modulefiles:
 1) gcc/12.4.0   2) gcc/15.2.0 
```
Instead of having to explicitly define conflicts between modules with the same name, it would generally be easier to define these types of conflicts implicitly via a configuration option. 

## Implementation

A new configuration option has to be implemented:
```
module config implicit_conflicts 1|0
```
If set to 1, implicit conflicts are enabled otherwise disabled. The default is 0. The default can be changed during compile time with the configure option `--enable-implicit-conflicts`.

## Comments from Xavier
The [`unique_name_loaded`](https://modules.readthedocs.io/en/latest/module.html#mconfig-unique_name_loaded) configuration option is made for this use case