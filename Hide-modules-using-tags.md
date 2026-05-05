# Hiding modules based on tags

## Motivation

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
