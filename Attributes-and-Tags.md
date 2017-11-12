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
@(link_name = "ltb_")
foreign foo {
    testbar :: proc(baz : int) ---; // This now refers to ltb_testbar
}
```
* **@(default_calling_convention = \<string\>)**
This attribute can be attached to a `foreign` block to specify the default calling convention for all procedures in the block. 
## Tags
* **#packed**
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
* **#align**
* **#alias #no_alias**
* **#caller_location**
* **#type**
* **#bounds_check**
* **#no_bounds_check**
* **#require_results**
* **#file #line #procedure**
* **#c_varags**
* **#require_results**

