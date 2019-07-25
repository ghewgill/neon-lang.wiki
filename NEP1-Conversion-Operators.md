NEP1 Conversion Operators
=========================

Currently, converting between representations involves a variety of ad hoc global functions:

* `num`
* `str`
* `strb` (I don't like this one at all and will probably remove it eventually anyway)

This proposal eliminates those functions and introduces a new `CONVERT` keyword that uniformly converts between built-in types:

    CONVERT <expression> TO <type>
    
For example:

    VAR s: String := "123"
    VAR n: Number := CONVERT s TO Number
    
There would be a defined conversion between each of the built-in types `Boolean`, `Number`, and `String`.