This proposal introduces a new `DEBUG` statement for printing diagnostic information.

# Proposal

A new statement `DEBUG` with the following syntax possibilities:

    DEBUG n
    DEBUG "current count:", n
    DEBUG m, n

The output for the above might be:

    n (Number) = 5
    current count: n (Number) = 5
    m (Number) = 7, n (Number) = 5

The debug information would be turned off by default, and enabled by an executor switch. There would also be a compiler switch to disable generation of debug output completely.