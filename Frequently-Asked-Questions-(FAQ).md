# General
## What have been the major influences in the language's design?
The language borrows heavily from (in order of philosophy and impact): Pascal (in general), C, Go, Oberon.

[Niklaus Wirth](https://en.wikipedia.org/wiki/Niklaus_Wirth) has been the programming language design idol throughout the project.

## How is Odin licensed?
The Odin compiler and the library are under the [BSD 2-Clause license](https://github.com/odin-lang/Odin/blob/master/LICENSE).

# Design
## Why does Odin not have feature X?
## Why does Odin not have exceptions?

# Types
## Is Odin an objective oriented language?
## Why does Odin have explicit procedure overloading rather than implicit procedure overloading?
## Why does Odin not have operator overloading?
## What does `distinct` do?

# Values
## Why does Odin not have implicit numeric type conversions?
## Why are slices, dynamic arrays, and maps references whilst arrays are values?

# Procedures
## Why is it named `proc`?
Procedure used to be the common term as opposed to a function or subroutine. A function is a mathematical entity that has no side effects. A subroutine is something that has side effects but does not return anything.

## Why does Odin not have any methods?
## How do I define a procedure with a different calling convention?

# Context System
## What is the context system for?

# Pointers and Allocation
## When are procedure parameters passed by value?
## What is the difference between `new` and `make`?
## What is the difference between `free` and `delete`?
## What is the size of `int`?

# Packages
## How do I create a multiple file package?
## Why isn't X in the core library?


# Syntax
## What does `:=` mean?
## What does `::` mean?
## Why are two ways to do type conversions?
```
cast(type)value
type(value) or (type)(value)
```

# Implementation
## What does the compiler use?

# Changes from C
## Why is the syntax so different from C?
## Why are declarations backwards?
## Why is there no pointer arithmetic?
## Why are there no `++` or `--` operators?
