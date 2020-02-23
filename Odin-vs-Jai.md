## Odin vs Jai

Time of writing: February 2020 


Similarities:

* [Named-Focused Declaration Syntax](https://www.gingerbill.org/article/2018/03/12/on-the-aesthetics-of-the-syntax-of-declarations/)
* `using` statement
* `defer` statement
* Parametric Polymorphic name syntax with `$`
* Implicit `context` System
* `any` (Odin) statement / `Any` (Jai) type
* `when` (Odin) statement / `#if` (Jai) statement
* Default procedure parameter values

Differences:

Odin | Jai
-----|------
&mdash; | Arbitrary Compile Time Execution
&mdash; | Compile Time AST modification
Publicly Available | Private Beta Only
Strong Typed with virtually no implicit conversions | Many implicit conversions similar to C++
Modula/Go style directory-based package system | File-based library system
Discriminated `union` type | &mdash;
`bit_set` | &mdash;
`bit_field` | &mdash;
`cstring` | `*u8` (not equivalent)
`distinct` type declarations | &mdash;
Slicing notation with like Python/Go `[lo:hi]` | &mdash;
`where` clauses for procedure and record types | &mdash;
`switch` statements which allow for multiple cases, ranges, and `any`/`union` types | `if cond=={ case x:`
Explicit parameter declaration with `for val, idx in array{}` | Implicit parameter declaration with `for array { val, idx := it, it_index; }`
Extensive constant system which "just works" | Basic constant system
`rune` type for Unicode Codepoints | `s32` (signed 32-bit integer) 
Unicode identifiers | (Unknown)
Array programming | Available explicitly through operator overloading
&mdash; | Operator overloading
Explicit procedure overloading | Implicit procedure overloading
Zero is initialized | Default struct fields
Built-in complex and quaternion types | (User-level type)
