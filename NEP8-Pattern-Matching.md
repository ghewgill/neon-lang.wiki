This proposal introduces *pattern matching* to provide a shortcut way to deconstruct compound values.

## Motivation

Consider a fragment of code that needs to inspect an array, and extract the second element if the first element is 1. Without pattern matching, this might be written as follows:

    VAR a: Array<Number>
    % ... populate a
    IF a.size() >= 2 AND a[0] == 1 THEN
        LET x: Number := a[1]
        % ... process x
    END IF

This uses a compound condition to test the first element and requires a second statement to extract `x`.
With pattern matching, this could be written as:

    VAR a: Array<Number>
    % ... populate a
    IF MATCH [1, x, ...] := a THEN
        % ... process x
    END IF

... TODO