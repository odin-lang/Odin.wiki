## Odin vs Jai

Time of writing: February 2020 

### Similarities:

* [Named-Focused Declaration Syntax](https://www.gingerbill.org/article/2018/03/12/on-the-aesthetics-of-the-syntax-of-declarations/)
* [`using` statement](https://odin-lang.org/docs/overview/#using-statement)
* [`defer` statement](https://odin-lang.org/docs/overview/#defer-statement)
* [Parametric Polymorphic name syntax with `$`](https://odin-lang.org/docs/overview/#parametric-polymorphism)
* [Implicit `context` System](https://odin-lang.org/docs/overview/#implicit-context-system)
* [`any`](https://odin-lang.org/docs/overview/#any-type) (Odin) type / `Any` (Jai) type
* [`when`](https://odin-lang.org/docs/overview/#when-statement) (Odin) statement / `#if` (Jai) statement
* [`typeid`](https://odin-lang.org/docs/overview/#typeid-type) type (Odin) / `Type` type (Jai)
* [Default procedure parameter values](https://odin-lang.org/docs/overview/#default-values)
* [Named procedure results](https://odin-lang.org/docs/overview/#named-results)
* Default initialization on variable declarations
* Explicit uninitialization on variable declarations with `x: T = ---;`

### Differences:

Odin | Jai
-----|------
Publicly Available | Private Beta Only (Currently)
&mdash; | [Arbitrary Compile Time Execution](https://youtu.be/UTqZNujQOlA?t=2821)
&mdash; | Compile Time AST modification (Outdated video: https://www.youtube.com/watch?v=59lKAlb6cRg)
[Strong Typed with virtually no implicit conversions](https://odin-lang.org/docs/overview/#type-conversion) | Many implicit conversions similar to C++
Pascal-family Type System | C-family Type System
[Modula/Go style directory-based package system](https://odin-lang.org/docs/overview/#packages) | File-based library system
[Discriminated `union` type](https://odin-lang.org/docs/overview/#unions) | &mdash;
[`bit_set`](https://odin-lang.org/docs/overview/#bit-sets) | &mdash;
[`bit_field` type](https://odin-lang.org/docs/overview/#bit-fields) | &mdash;
[`cstring`](https://odin-lang.org/docs/overview/#cstring-type) | `*u8` (not equivalent)
[`distinct` type](https://odin-lang.org/docs/overview/#distinct-types) declarations | &mdash;
Built-in [`map` type](https://odin-lang.org/docs/overview/#maps) | (User-level type)
[Slicing notation](https://odin-lang.org/docs/overview/#slices) like Python/Go `[lo:hi]` | &mdash;
[`where` clauses](https://odin-lang.org/docs/overview/#where-clauses) for procedure and record types | [`#modify` metaprogramming](https://www.youtube.com/watch?v=b5ATngfKQP4)
[`switch` statements](https://odin-lang.org/docs/overview/#switch-statement) which allow for multiple cases, ranges, and `any`/`union` types | [`if cond=={ case x:`](https://www.youtube.com/watch?v=yJukJS81o-k)
Explicit parameter declaration with `for val, idx in array{}` | Implicit parameter declaration with `for array { val, idx := it, it_index; }`,<br>as well as explicit `for val, index : array {}`
Extensive constant system which "just works" reducing the need for implicit conversions | Basic constant system which can be extended with the compile time execution features
`rune` type for Unicode Codepoints | `s32` (signed 32-bit integer) (No default character type)
Unicode identifiers | (Unknown)
[Array programming](https://en.wikipedia.org/wiki/Array_programming) | Available explicitly through [operator overloading](https://www.youtube.com/watch?v=cpPsfcxP4lg)
&mdash; | [Operator overloading](https://www.youtube.com/watch?v=cpPsfcxP4lg)
[Explicit procedure overloading](https://odin-lang.org/docs/overview/#explicit-procedure-overloading) | Implicit procedure overloading ([Implicit Poylmorphism](https://www.youtube.com/watch?v=MXNkQ5L4pLo))
Zero is initialized | [Default struct fields](https://www.youtube.com/watch?v=2IBr0XZOPsk)
Built-in complex and quaternion types | (User-level type)
`rawptr` | `*void`
`ptr: ^int; i := ptr^; x := &i;` | `ptr: *int; i := <<ptr; x:= *i;` 
`proc(T) -> U` | `(T) -> U`
`proc(a, b: int, c: string)` | `(a: int, b: int, c: string)`
[`#soa` arrays](https://github.com/odin-lang/Odin/blob/15f5c8537942e85d25819c7799991fab73b2564a/examples/demo/demo.odin#L1745) | (User-level type through metaprogramming and operator overloading) (Video: https://www.youtube.com/watch?v=zgoqZtu15kI)
[Enumerated arrays](https://github.com/odin-lang/Odin/blob/15f5c8537942e85d25819c7799991fab73b2564a/examples/demo/demo.odin#L1878) | &mdash;
[Iterators through procedures](https://github.com/odin-lang/Odin/blob/15f5c8537942e85d25819c7799991fab73b2564a/examples/demo/demo.odin#L1699) | [Iterators through macros](https://www.youtube.com/watch?v=QX46eLqq1ps)
[Ranged Fields for array compounds literals](https://github.com/odin-lang/Odin/blob/15f5c8537942e85d25819c7799991fab73b2564a/examples/demo/demo.odin#L1641) | &mdash;
[Implicit Selector Expressions](https://github.com/odin-lang/Odin/blob/15f5c8537942e85d25819c7799991fab73b2564a/examples/demo/demo.odin#L1235) `.A`
[`#partial switch`](https://github.com/odin-lang/Odin/blob/15f5c8537942e85d25819c7799991fab73b2564a/examples/demo/demo.odin#L1265) | [`#complete if cond == {`](https://www.youtube.com/watch?v=yJukJS81o-k)
&mdash; | [Hygenic Macros](https://www.youtube.com/watch?v=QX46eLqq1ps)
&mdash; | `#body_text`