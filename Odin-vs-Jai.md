## Odin vs Jai

Time of writing: June 2022 (previously November 2021, February 2020)

### Commentary

[Jonathan Blow](https://en.wikipedia.org/wiki/Jonathan_Blow)'s [language talk](https://www.youtube.com/watch?v=TH9VCN6UkyQ) was a minor inspiration, and thus his language Jai, of which Ginger Bill is quite open about. One of the main reasons people compare the two languages is purely regarding the similarity of the declaration syntax. From a semantic standpoint, the programming languages are quite different (Jai being very C++ like, and Odin being more Pascal/Go like). It is regularly asked about it which is why the minor table below was produced for people to understand the differences at a glance.

The declaration syntax is similar to Jai's but Blow didn't invent it, and in fact took it from [Sean Barrett](https://nothings.org/). And with a little research, you can find that it was [Rob Pike](https://en.wikipedia.org/wiki/Rob_Pike) who first invented that syntax back in the early '90s for [Newsqueak](https://swtch.com/~rsc/thread/newsqueak.pdf) and [Limbo](https://en.wikipedia.org/wiki/Limbo_(programming_language)). 

Some of the similarities that Odin and Jai hold are not unique to either and can be found in earlier languages. `using` is a good example of this in that Ginger Bill was originally going to have [`with`](https://en.wikipedia.org/wiki/Pascal_(programming_language)#Pointer_types) from [Pascal](https://en.wikipedia.org/wiki/Pascal_(programming_language)), but seeing how Jon applied that idea to "live variables" was pretty clever. And the uninitialized value `---` syntax is copied from Jai but it turned out to be a life saver because it was reused as the declaration syntax for (foreign) procedures without a body. The declaration syntax of Odin was changed for a week to a more conventional `proc main()` syntax because it was thought the problem was unsolvable until it was realized this token could be used for that purpose. Hypothetically if Odin was to change its declaration syntax to a more [qualifier-focused](https://www.gingerbill.org/article/2018/03/12/on-the-aesthetics-of-the-syntax-of-declarations/), it could be made to look more like [Go](https://go.dev/) or [Rust](https://www.rust-lang.org/) in its declaration syntax without changing the AST layout whatsoever, and many of the comparisons to Jai would completely disappear.

Other than that, Odin and Jai are very different languages with very different philosophies behind them.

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
* Explicit uninitialization on variable declarations with `x: T = ---`

### Differences:

Odin | Jai
-----|------
Publicly Available | Private Beta Only (Currently)
&mdash; | [Arbitrary Compile Time Execution](https://youtu.be/UTqZNujQOlA?t=2821)
&mdash; | Compile Time AST modification (Outdated video: https://www.youtube.com/watch?v=59lKAlb6cRg)
[Strong Typed with virtually no implicit conversions](https://odin-lang.org/docs/overview/#type-conversion) | Many implicit conversions similar to C++
Pascal-family Type System | C-family Type System
[Modula/Go style directory-based package system](https://odin-lang.org/docs/overview/#packages) | File-based library system
[Discriminated `union` type](https://odin-lang.org/docs/overview/#unions) | `Tagged_Union` (User-level type);
[`bit_set`](https://odin-lang.org/docs/overview/#bit-sets) | &mdash;
[`cstring`](https://odin-lang.org/docs/overview/#cstring-type) | `*u8` (not semantically equivalent because it is not denoting a string type nor is it stating the value is NUL terminated)
[`distinct` type](https://odin-lang.org/docs/overview/#distinct-types) declarations | `#type,distinct` directive
Built-in [`map` type](https://odin-lang.org/docs/overview/#maps) | (User-level type)
[Slicing notation](https://odin-lang.org/docs/overview/#slices) like Python/Go `[lo:hi]` | Use of pointer arithmetic and wrapper procedures
[`where` clauses](https://odin-lang.org/docs/overview/#where-clauses) for procedure and record types | [`#modify` metaprogramming](https://www.youtube.com/watch?v=b5ATngfKQP4)
[`switch` statements](https://odin-lang.org/docs/overview/#switch-statement) which allow for multiple cases, ranges, and `any`/`union` types | [`if cond=={ case x:`](https://www.youtube.com/watch?v=yJukJS81o-k)
Explicit parameter declaration with `for val, idx in array{}` | Implicit parameter declaration with `for array { val, idx := it, it_index; }`,<br>as well as explicit `for val, index : array {}`
Extensive constant system which "just works" reducing the need for implicit conversions | Basic constant system which can be extended with the compile time execution features
`rune` type for Unicode Codepoints | `s32` (signed 32-bit integer) (No default character type)
Unicode identifiers | ASCII identifiers (currently)
[Array programming](https://en.wikipedia.org/wiki/Array_programming) | Available explicitly through [operator overloading](https://www.youtube.com/watch?v=cpPsfcxP4lg)
[`matrix` type](https://odin-lang.org/docs/overview/#matrix-type) | Available explicitly through [operator overloading](https://www.youtube.com/watch?v=cpPsfcxP4lg)
&mdash; | [Operator overloading](https://www.youtube.com/watch?v=cpPsfcxP4lg)
[Explicit procedure overloading](https://odin-lang.org/docs/overview/#explicit-procedure-overloading) | Implicit procedure overloading ([Implicit Poylmorphism](https://www.youtube.com/watch?v=MXNkQ5L4pLo))
Zero is initialized | [Default struct fields](https://www.youtube.com/watch?v=2IBr0XZOPsk)
Built-in complex and quaternion types | (User-level type)
`rawptr` | `*void`
`ptr: ^int; i := ptr^; x := &i;` | `ptr: *int; i := <<ptr; x:= *i;` 
`p: [^]int; q := p[i:]` ([multi-pointers](https://odin-lang.org/docs/overview/#multi-pointers)) | `p: *int; q := p + 1;` (pointer arithmetic)
`proc(T) -> U` | `(T) -> U` (to see proof of the ambiguity: https://gist.github.com/gingerBill/27aec0cd434f2be58d024dccef6e8d13)
`proc(a, b: int, c: string)` | `(a: int, b: int, c: string)`
[`#soa` data types](https://github.com/odin-lang/Odin/blob/15f5c8537942e85d25819c7799991fab73b2564a/examples/demo/demo.odin#L1745) | (User-level type through metaprogramming and operator overloading) (Video: https://www.youtube.com/watch?v=zgoqZtu15kI)
[Enumerated arrays](https://github.com/odin-lang/Odin/blob/15f5c8537942e85d25819c7799991fab73b2564a/examples/demo/demo.odin#L1878) | &mdash;
[Iterators through procedures](https://github.com/odin-lang/Odin/blob/15f5c8537942e85d25819c7799991fab73b2564a/examples/demo/demo.odin#L1699) | [Iterators through macros](https://www.youtube.com/watch?v=QX46eLqq1ps)
[Ranged Fields for array compounds literals](https://github.com/odin-lang/Odin/blob/15f5c8537942e85d25819c7799991fab73b2564a/examples/demo/demo.odin#L1641) | &mdash;
[Implicit Selector Expressions](https://github.com/odin-lang/Odin/blob/15f5c8537942e85d25819c7799991fab73b2564a/examples/demo/demo.odin#L1235) `.A` | Implicit Selector Expressions `.A` (originally did not)
[`#partial switch`](https://github.com/odin-lang/Odin/blob/15f5c8537942e85d25819c7799991fab73b2564a/examples/demo/demo.odin#L1265) | [`#complete if cond == {`](https://www.youtube.com/watch?v=yJukJS81o-k)
&mdash; | [Hygenic Macros](https://www.youtube.com/watch?v=QX46eLqq1ps)
&mdash; | `#run_and_insert`
