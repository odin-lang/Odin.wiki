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
```d
foo :: struct #ordered {
    bar    : ^byte,
    foobar : i32,
    bill   : u32,
}
```
is analogous to the C
```c
struct foo {
    unsigned char *bar;
    int foobar;
    unsigned int bill;
};
```
* **#raw_union**    
This tag can be applied to a struct. Struct's fields will share the same memory space which serves the same functionality as `union`s in C language. Useful when writing bindings especially.
* **#align**    
This tag can be applied to struct. This tag in form `#align N` specifies the struct's alignment to N bytes.
```
Foo :: struct #align 4 { 
    b: bool,
}
```
* **#no_alias**
This tag can be applied to a procedure parameter that is a pointer. This is a hint to the compiler that this parameter will not alias other parameters. This is equivalent to C's `__restrict`.
```erlang
foo :: proc(#no_alias a, b: ^int) {}
```
* **#caller_location**    
This tag is used as a function's parameter value. In the following function signature,
```swift
alloc :: inline proc(size: int, alignment: int = DEFAULT_ALIGNMENT, loc := #caller_location) -> rawptr
```
`loc` is a variable of type `Source_Code_Location` (see `core/_preload.odin`) that is automatically filled with the location of the line of code calling the function (in this case, the line of code calling `alloc`).
* **#type**  
This tag doesn't serve a functional purpose in the compiler, this is for telling someone reading the code that this procedure without a body is a type and not just missing it's body, example;
```
foo :: #type proc(foo : string);

bar :: struct {
    gin : foo;
}
```
* **#type_alias**
This tag can be used to create a type alias of a named type.
```
byte  :: #type_alias u8;
c_int :: #type_alias i32;
Foo   :: #type_alias Some_Really_Long_Name_For_A_Type;
```
* **#bounds_check**
* **#no_bounds_check**    
`#bounds_check` and `#no_bounds_check` are flags that control Odin's built-in bounds checking of arrays and slices. Any statement, block, or function with one of these flags will have their bounds checking turned on or off, depending on the flag provided. Valid uses of these flags include:
```erlang
proc_without_bounds_check :: proc() #no_bounds_check {
    #bounds_check {
        #no_bounds_check fmt.println(os.args[1]);
    }
}
```
* **#require_results**
* **#file #line #procedure**
Return the current file path, line number, or procedure name, respectively. Used like a constant value. `file_name :: #file;`
* **#c_varags**

