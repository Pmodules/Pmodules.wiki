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
```
module config implicit_conflicts 1|0
```
