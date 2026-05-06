## Motivation

Label strings can be assigned to directories in modulepath with the procedure `modulepath-label`. These label are used on avail, whatis, search and spider output to refer to directories in modulepath. Labels improves the readability of the output. Users can quickly scan and process information without having to parse long strings.

From the user's perspective, it would be helpful if labels could also be used to add directories to modulepath. Concise labels are easier to remember and less error prone while typing the command.

## Implementation

In the procedure `runModuleUse` check whether the given argument is a label. If yes, replace it with the corresponding directory defined with `modulepath-label`. If multiple directories are labeled with the same string, exit with an error message.

Sample code:
```
set n 0
set path {}
foreach {dir label} [array get ::g_modulepathLabel] {
   if {$arg eq $label} {
      incr n 1
      set path $dir
   }
}
if {$n == 1} {
   set arg $path
} elif {$n > 1} {
   reportErrorAndExit ...
}
```

## Restrictions/caveats

If multiple directories are labeled with the same string, the first match is used.