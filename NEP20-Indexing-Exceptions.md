This proposal eliminates most or all uses of `StringIndexException` and `BytesIndexException`.

## Motivation

The current rules around when a `StringIndexException` is raised are rather restrictive. For example, here are some selected behaviours:

    CONSTANT s: String := "abc"
 
    TESTCASE s[0 TO 2] = "abc"
    TESTCASE s[0 TO 3] EXPECT StringIndexException

    TESTCASE s[2 TO 2] = "c"
    TESTCASE s[3 TO 2] EXPECT StringIndexException

These sorts of boundary conditions where a `StringIndexException` is raised are inconvenient to work with. For example, there almost always has to be a check against a string `.length()` before indexing, to ensure that an exception is not raised.

## Proposal

It is proposed that the `StringIndexException` be effectively eliminated, and cases where `StringIndexException` were raised would instead either:

* Return as much of the string as possible, or
* Return an empty string

So from the example above:

    TESTCASE s[0 TO 2] = "abc"
    TESTCASE s[0 TO 3] = "abc" -- Four characters requested, but only three available

    TESTCASE s[2 TO 2] = "c"
    TESTCASE s[3 TO 2] = "" -- Indexes endpoints do not form a valid index range

Similarly, indexing a string like `s[4]` where the index is beyond the range of valid characters in the string, would return an empty string instead of raising an exception.