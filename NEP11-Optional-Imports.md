Currently, any module referenced in an `IMPORT` statement is required. This proposal introduces the concept of optional imports.

## Motivation

Sometimes it is useful to write a program that has module dependencies that may or may not be available at compilation or execution time. For example, a program that does platform-specific operations may need to import both the `posix` and the `win32` modules. This presents a dilemma because both of them will be expected to exist at runtime.

## Proposal

This extends the syntax of the `IMPORT` declaration so it may have an `OPTIONAL` clause:

    IMPORT OPTIONAL opt

The exact behaviour depends on whether the module is available at compile time, and at execution time.

### Case 0: Module available at both compile time and execution time

This case has no change to the case where the module is imported without `OPTIONAL`.

### Case 1: Module available at compile time but not execution time

In this case the compiler knows the contents of the module and can complete the compilation normally.

At runtime, a special form of the `IF` statement allows testing of module presence:

    IF IMPORTED opt THEN
        # ... use module "opt"
    END IF

All references to an optional module `opt` must be within an `IF IMPORTED opt` block.

### Case 2: Module not available at compile time

Because all references to an optional module `opt` must be within an `IF IMPORTED opt` block, the compiler can skip over blocks if the module `opt` is not available at compile time.

## Errors

The following errors are possible:

* Using `IF IMPORTED` with a name that is not a module.
* Referencing an optional module `opt` outside an `IF IMPORTED opt` block.

It is not an error to use the `IF IMPORTED` construct with a non-optional import.