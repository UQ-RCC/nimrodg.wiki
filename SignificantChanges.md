# Significant Changes

## Removal of _rootstart_ and _rootfinish_
TL;DR: Use a workflow.

Nimrod is a parameterised job scheduler, it is not it’s job to handle a job dependency graph.
If you need such functionality, consider using a workflow engine that has Nimrod integration such as Kepler. Additionally, the experiment master now manages ALL experiments, not just a single one, which greatly increases the complexity of the state logic. Removing _rootstart_ and _rootfinish_ make the code significantly simpler.

## Removal of the _substitution_ command from the Planfile syntax

The old Nimrod allowed substitutions in a so-called _skeleton_ file. Substitutions in this file would be replaced with the values of their corresponding variable at execution time.

This functionality was removed in the new version due to the inherent complexity of such an apparently-simple operation - there are too many ways for this to go wrong:
* What if the user tries to substitute a binary file?
    * A multi-terabyte file?
        * Is the file streamed in chunks? This adds complexity such as if a substitution is at the end of a chunk.
        * What’s the optimal chunk size?
        * Inefficient for small files.
    * A small-file?
        * Load the entire file into memory and operate there.
        * Won't work for large files.
    * A file with specific escaping requirements?
        * Think SQL injection, etc.

This is now the user's responsibility to tailor any substitutions to the specific experiment. It is strongly recommended to use a specific tool such as `sed` or `awk`, as they can do a much better job than Nimrod can.
