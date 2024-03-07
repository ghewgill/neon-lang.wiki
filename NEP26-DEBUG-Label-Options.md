This proposal is to extend the `DEBUG` statement to accept additional options.

## Current Situation

The `DEBUG` statement takes a sequence of expressions and prints to standard output.
The output is printed only if the "debug switch" is turned on, which is a single flag for everything.

## Proposed Enhancement

Add the ability to attach a tag (textual value) or level (numeric value) to `DEBUG` statements.
Also add the ability to enable or disable debug output by tag and debug level.