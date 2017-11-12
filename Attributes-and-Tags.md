## Attributes
* **@(link_name = \<string\>)**  
This attribute can be attached to variable and procedure declarations inside a `foreign` block. This specifies what the variable/proc is called in the library.  
Example;  
```
foreign foo {
    @(link_name = "bar")
    testbar :: proc(baz : int) ---;
}
```
* **@(link_prefix = \<string\>)**  
This attribute can be attached to a `foreign` block to specify a prefix to all names. So if functions are prefixed with `ltb_` in the library is you can attach this and not specify that on the procedure on the odin side. Example;
```
@(link_prefix = "ltb_")
foreign foo {
    testbar :: proc(baz : int) ---; // This now refers to ltb_testbar
}
```
* **@(default_calling_convention = \<string\>)**  
This attribute can be attached to a `foreign` block to specify the default calling convention for all procedures in the block. Example;
```
@(default_calling_convention = "std")
foreign kernel32 {
    @(link_name="LoadLibraryA") load_library_a  :: proc(c_str: ^u8) -> Hmodule ---;
}
```
## Tags
* **#packed**   
This tag can be applied to struct. By doing so, the Odin compiler will omit padding and preserve the order of fields in a struct.
* **#ordered**  
This tag can be applied to struct. The Odin compiler can choose to rearragne fields in a struct to minimize padding, this tag tells the compiler to preserve the ordering, for example required when binding with C or the struct is mapped to same binary format. Example;
```
foo :: struct #ordered {
    bar    : string,
    foobar : int,
    bill   : uint,
}
```
* **#raw_union**    
This tag can be applied to a struct. Struct's fields will share the same memory space which serves the same functionality as `union`s in C language. Useful when writing bindings especially.
* **#align**   
This tag can be applied to struct. This tag in form `#align N` specifies the struct's alignment to N bytes.
* **#alias #no_alias**
* **#caller_location**
* **#type**  
This tag doesn't serve a functional purpose in the compiler, this is for telling someone reading the code that this procedure without a body is a type and not just missing it's body, example;
```
foo :: #type proc(foo : string);

bar :: struct {
    gin : foo;
}
```
* **#bounds_check**
* **#no_bounds_check**
* **#require_results**
* **#file #line #procedure**
* **#c_varags**

