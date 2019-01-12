The [Coffee-Shop](https://github.com/DonaldKruse/Coffee-Shop) style guide will be based of the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html).

## Naming Guidelines
### Variables
All variable names should be as descriptive as possible, especially in Class prototypes. Use underscores ' `_` ' to separate names if needed, though it is fine to concatenate words if it still makes sense.

Example
```c++
int num_errors;                 // okay
Normal_Vector unitnormals[MESH_SIZE];   // unitnormals is readable
```
**Constants** and `#define`s should be all capitols that use underscores only to break up words.

**Class names**, **typedefs**, **enums**, **structs**, and **aliases** should start with a capitol letter and obey [camel case](https://en.wikipedia.org/wiki/Camel_case) conventions.

**Private data members** should begin with an underscore '`_`'. Note that this deviates from the style used by Google.

**Public data members** should be all lowercase obeying typical variable name rules.

## Formatting
**Indents** should be **4** spaces. Please set your editor to emit spaces instead of tab characters.

Attempt to keep **lines** no more than 80 characters long if possible. Sometimes this can't be helped and that is okay.

**Class constructors** should have parameters on a single line. For example
```c++
cool_class(int _arg1, 
           int arg2,
           std::string _name) :
           _arg1(a1),
           arg2(a2),
           _name(name)
           {}
```

## Comments
Comments are crucial to the code, so use them. There will be more guidelines for comments in the future.

## Other
Try to remain consistent throughout a file (or the code base in general) when it comes to using parentheses, brackets, braces and indentation.  This guideline is a work in progress and will probably get bigger and change (within reason). **If in doubt**, refer to the Google style sheet and use your best judgement.

