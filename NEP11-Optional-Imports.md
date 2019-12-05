Currently, any module referenced in an `IMPORT` statement is required. This proposal introduces the concept of optional imports.

## Motivation

Sometimes it is useful to write a program that has module dependencies that may or may not be available at compilation or execution time. For example, a program that does platform-specific operations may need to import both the `posix` and the `win32` modules. This presents a dilemma because both of them will be expected to exist at runtime.

## Proposal

This extends the syntax of the `IMPORT` declaration so it may have an `OPTIONAL` clause:

    IMPORT OPTIONAL win32

The exact behaviour depends on whether the module is available at compile time, and at execution time.

### Case 0: Module available at both compile time and execution time

This case has no change to the case where the module is imported without `OPTIONAL`.

### Case 1: Module available at compile time but not execution time

In this case the compiler knows the contents of the module and can complete the compilation normally.

The `runtime` module has a function called `moduleAvailable`:

    DECLARE FUNCTION moduleAvailable(module: String): Boolean

which code can use to determine whether a given module is available and whether a call to it may succeed.

### Case 2: Module not available at compile time

This case presents a problem for the compiler, since it cannot complete the analyzer phase without knowing the declarations of the functions it would call, even if they would not be called at runtime.