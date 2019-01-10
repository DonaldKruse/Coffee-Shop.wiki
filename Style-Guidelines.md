The [Coffee-Shop](https://github.com/DonaldKruse/Coffee-Shop) will have simple style to start with.

## Code Style
### Indentation and Braces
Insert spaces as tabs with a width of 4, e.g,
```c++
for (int i = 0, i < 100, i++) {
    A[i] += B[i]*C[i];
    do_something(A);
}
```
### Naming conventions
Underscores are used to break up names: `get_fancy_thing()`.

Public setters and getters will have `get` and `set` as prefixes.

Private variable names will be prefixed with an underscore ' `_` ':
```c++
Class Example {
    private:
        int _size;
         ...
}
```


