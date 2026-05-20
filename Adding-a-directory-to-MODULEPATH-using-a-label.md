## Motivation

Label strings can be assigned to directories in modulepath with the procedure `modulepath-label`. These label are used on avail, whatis, search and spider output to refer to directories in modulepath. Labels improves the readability of the output. Users can quickly scan and process information without having to parse long strings.

From the user's perspective, it would be helpful if labels could also be used to add directories to modulepath. Concise labels are easier to remember and less error prone while typing the command.

The use of labels also serves as a means of abstraction. If the label remains the same, the directory can be changed without affecting the user. Furthermore, it is possible to add or remove multiple directories to modulepath at once with a single `module use|unuse` command. 

## Implementation

In the procedure `runModuleUse` loop over all arguments and check whether an argument is a label. If yes, replace it with the corresponding directory defined with `modulepath-label`.

## Caveats

If users are not aware that the same label can be used for multiple directories, this can lead to errors or unexpected behavior.

If this is considered a problem, a configuration option (e.g. `allow_label_reuse`) can be implemented to either prevent or allow the same label from being assigned to different directories. 

## Comments from Xavier
Could you please elaborate on how the labels are defined and resolved