---
title: Handling Types and Values
number: "14."
weight: 3400
---

The previous chapters covered how to call Teascript from C, and how to expose C functions to Teascript.

This chapter covers the remaining part of the interface, which is how to build and take apart the values that move between the two worlds. We will see how to work with lists, maps, ranges, objects and modules directly from C, how to validate the arguments of a C function, and what the garbage collector expects from the C code that manipulates values.

All the operations of this chapter follow the conventions of the stack described earlier. A function that _creates_ or _reads_ a value pushes it, a function that _stores_ a value pops it from the top, and the collection or object concerned is always designated by a stack index.

## List Operations

A list is created with `tea_new_list`, which takes a hint of the number of items the list will hold. This hint is purely just an optimization, since the list grows on demand, and `0` is fine when the capacity of the final list is not known in advance. The new list is pushed onto the stack:

```c
void tea_new_list(tea_State* T, size_t n);
```

Items are appended with `tea_add_item`, which pops the value present on top of the stack and adds it to the end of the list at the given index. As an example, here is a function that returns a list of the first `n` squares:

```c
static void c_squares(tea_State* T)
{
    int n = (int)tea_check_integer(T, 0);

    tea_new_list(T, n);
    for(int i = 0; i < n; i++)
    {
        tea_push_number(T, i * i);
        tea_add_item(T, -2);    /* the list is just below the number */
    }
}
```

The list is the last thing pushed that remains on the stack, so it is the value that the function will return.

Items are read and written by position, counting from zero.
`tea_get_item` pushes the item at a position and returns `true`, or returns `false` and pushes **nothing**, if the position is outside the list. Likewise `tea_set_item` pops the value on top of the stack and stores it at a position, and returns `false` if there is no such position. In that case however, the value is still left on the stack:

```c
if(tea_get_item(T, list, 0))
{
    double first = tea_get_number(T, -1);
    tea_pop(T, 1);
}

tea_push_string(T, "replaced");
if(!tea_set_item(T, list, 1))
    tea_pop(T, 1);      /* there was no position 1 */
```

Negative positions are not accepted, they are simply invalid positions, outside of the list.

`tea_insert_item` inserts the value present on top of the stack at a position that must already exist, and moves the following list items up to make room for the new element. To add at the end, use `tea_add_item`.

The number of items of a list is returned by `tea_len`, the same function that gives the length of a string or the number of entries of a map. It returns `-1` for any value that has no length. Together with `tea_get_item`, it makes iterating over a list a short loop. The following function adds up the numbers of the list it receives:

```c
static void c_total(tea_State* T)
{
    tea_check_list(T, 0);

    double total = 0;
    int n = tea_len(T, 0);
    for(int i = 0; i < n; i++)
    {
        tea_get_item(T, 0, i);
        total += tea_check_number(T, -1);
        tea_pop(T, 1);
    }
    tea_push_number(T, total);
}
```

## Map Operations

A map is created using `tea_new_map`, which pushes an empty map. The most common keys are strings, and for those there are two separate C API functions. `tea_set_key` pops the value present on top of the stack and stores it under the key, and `tea_get_key` pushes the value of a key, or returns `false` and pushes **nothing** if there is no such key:


```c
tea_new_map(T);

tea_push_number(T, 42);
tea_set_key(T, -2, "answer");

tea_push_bool(T, true);
tea_set_key(T, -2, "active");
```

```c
if(tea_get_key(T, -1, "answer"))
{
    printf("answer = %g\n", tea_get_number(T, -1));
    tea_pop(T, 1);
}
```

The function `tea_delete_key` removes an entry, and returns whether there was one.

For keys of any other type, the key is also taken from the stack.
`tea_set_field` expects the key first and then the value, with the value on top, and pops both. `tea_get_field` takes the key from the top of the stack and replaces it with the value when there is one. When the key is not found, it returns `false`, and the key is still left on the stack, to be popped by the caller:

```c
/* map[2.5] = "half" */
tea_push_number(T, 2.5);        /* key */
tea_push_string(T, "half");     /* value */
tea_set_field(T, map);

tea_push_number(T, 2.5);
if(tea_get_field(T, map))       /* the key becomes the value */
{
    /* use the value */
    tea_pop(T, 1);
}
else
{
    tea_pop(T, 1);              /* the key is still there */
}
```

Values such as strings, numbers, booleans are compared by content (value) when used as keys. Lists, maps, instances and other objects are compared by identity, so only the very same object finds its entry (reference).

Integer keys have their own pair of functions, `tea_get_fieldi` and `tea_set_fieldi`, which take the integer as an argument and save the push of the key:

```c
tea_push_string(T, "seven");
tea_set_fieldi(T, map, 7);      /* map[7] = "seven" */

if(tea_get_fieldi(T, map, 7))
    tea_pop(T, 1);
```

`tea_delete_field` removes the entry whose key is on top of the stack, and pops the key.

Two keys, as covered in previous parts are never allowed: `nil` and `NaN`. Trying to store a value under either of them raises an error.

### Traversing a Map

The function `tea_next` visits all the entries.

It works like a cursor, with the key on top of the stack used as the current position. A traversal starts by pushing `nil`. Each call replaces the key with the next key, and its value, and returns `true` until there are no entries left. It then pops the key and returns `false`:

```c
tea_push_nil(T);                    /* the starting position */
while(tea_next(T, map))
{
    /* the key is at -2, and the value at -1 */
    if(tea_is_string(T, -2))
        printf("%s\n", tea_get_string(T, -2));

    tea_pop(T, 1);                  /* pop the value, keep the key */
}
```

Two precautions are needed.

The first is that the map has to be designated by an index that is able to survive the pushes of the traversal. A negative index, which counts from the top, would change its meaning when the `nil` is pushed, so we use a non-negative index, or convert it with `tea_absindex`.

The second is that the key at the top must be left alone. Conversion functions such as `tea_to_string` push a new value, which would take the place of the key and confuse successive calls; so, inside the loop we test and read the key with `tea_is_*` and `tea_get_*`, as above.

The entries come in no particular order, and the map must not be modified during traversal.

## Ranges

Ranges are values storing three numbers.

`tea_push_range` creates one from a start, an end and a step, `tea_get_range` reads the three numbers of the range at an index, and `tea_check_range` does the same but raises an error if the value is not a range:

```c
static void c_span(tea_State* T)
{
    tea_Number start, end, step;
    tea_check_range(T, 0, &start, &end, &step);

    /* the end of a range is not included */
    tea_push_number(T, end - start);
}
```

## Strings

We saw how to push and read strings in the overview of the API.

A couple more functions make it easier to assemble them.

`tea_push_fstring` creates a string from a format, and `tea_concat` joins strings that are already on the stack; it takes the top `n` elements, which must all be strings, and replaces them with their concatenation.

```c
tea_push_string(T, "Hello, ");
tea_push_string(T, name);
tea_push_string(T, "!");
tea_concat(T, 3);           /* one string, "Hello, ...!" */
```

For anything that is not a string, convert first with `tea_to_string`, pushing the text form of any value, with the effects on the stack already described.

## Object Operations

Instances, and any other value that has attributes, are accessed through `tea_get_attr` and `tea_set_attr`. They go through the same lookup as the dot operator of Teascript: fields, properties declared with getters and setters, and the `getattr` and `setattr` methods are all honored.

```c
void tea_get_attr(tea_State* T, int obj, const char* key);
void tea_set_attr(tea_State* T, int obj, const char* key);
```

`tea_get_attr` pushes the value of the attribute, and raises an error if none is present.

`tea_set_attr` pops the value on top of the stack and assigns it. When what is read is a method, the result is bound to the object, as we saw when calling methods from C, and for this the object has to be on top of the stack and the moment of the call.

Reading an attribute that might not exist, without an error, is the job of `tea_has_attr`. It tests for _attributes_ of instances and for the names exported by a module, and it does **not** see methods:

```c
if(tea_has_attr(T, obj, "name"))
{
    tea_get_attr(T, obj, "name");
    printf("name: %s\n", tea_get_string(T, -1));
    tea_pop(T, 1);
}
```

`tea_delete_attr` removes an attribute.

The subscript operator has its own pair of functions.

`tea_get_index` takes the key from the top of the stack and replaces it with `obj[key]` equivalent semantics, and `tea_set_index` takes a key and a value, with the value on top, and performs `obj[key] = value` semantics:

```c
tea_push_number(T, 0);
tea_get_index(T, list);         /* replaces 0 with list[0] */

tea_push_number(T, 0);          /* key */
tea_push_string(T, "first");    /* value */
tea_set_index(T, list);         /* list[0] = "first" */
```

Because these functions run the same code as their respective Teascript operators, they work with lists, strings, negative indices, and with `[]` and `[]=` methods of classes that overload them.

They also fail like the operator does; an index outside a list, or a key missing in a map, raises an error, whereas `tea_get_item` and `tea_get_key` would only report back `false`. The generic functions are the right choice when absence is an expected case, and the subscript ones when we want the behavior a script would use.

## Module Operations

Modules are values just like any other.

`tea_new_module` creates an empty one with a name, and `tea_new_submodule` creates a new submodule. Both push the new module on the stack. A module is filled with `tea_set_attr`, `tea_set_funcs` and the other functions that we have met, and `tea_create_module` wraps the common case of a module made from an array of functions.

The most flexible way of building a module is to do it by hand, when it must be put together in stages, or when some of its contents are conditional:

```c
TEA_API void tea_import_mymod(tea_State* T)
{
    tea_new_module(T, "mymod");

    tea_push_number(T, 3.14159);
    tea_set_attr(T, -2, "PI");

    tea_create_submodule(T, "util", util_funcs);
    tea_set_attr(T, -2, "util");

    tea_push_integer(T, 0);                 /* upvalue shared by the functions */
    tea_set_funcs(T, counted_funcs, 1);
}
```

The variables that a module exports can be read and written from outside through their name, without having the module on the stack. `tea_get_var` pushes the value of a variable of a module already present, and returns `false` if the module exports no such name. `tea_set_var` stores the value on top of the stack:

```c
if(tea_get_var(T, "mymod", "version"))
{
    printf("version: %s\n", tea_get_string(T, -1));
    tea_pop(T, 1);
}

tea_push_bool(T, true);
tea_set_var(T, "mymod", "debug");
```

These functions are convenient for reading or updating the state of a module from deep inside C code, without having to pass the module value around. For the global variables that belong to the module, `tea_get_global` and `tea_set_global` are used instead.

## Checking Arguments

A C function that is called by scripts cannot assume anything about its arguments, and the API provides a family of functions that validate them and raise a descriptive error when something is wrong. We have used `tea_check_number` and `tea_check_string`. For other types there is a generic function, and macros built on it:

```c
tea_check_type(T, 0, TEA_TYPE_LIST);
tea_check_list(T, 0);           /* the same */
```

There are such macros for lists, maps, functions, modules, classes and instances.

`tea_check_any` makes sure that an argument was passed at all, even if it is `nil`.

When a function accepts several types for an argument, the type of the value can be tested against a _mask_.
Masks are the `TEA_MASK_*` constants, which can be combined, and `tea_is_mask` returns non-zero if the type of the value is in the mask:

```c
if(tea_is_mask(T, 0, TEA_MASK_NUMBER | TEA_MASK_STRING))
{
    /* a number or a string */
}
else
{
    tea_type_error(T, 0, "number or string");
}
```

Arguments that must be one of a fixed set of strings are common enough to have their own helper.
`tea_check_option` compares the argument against an array of names that ends with `NULL`, and returns the position of the one that matches, or raises an error if it matches none. The default, if any, is used when the argument is missing:

```c
static const char* const shapes[] = { "circle", "square", "triangle", NULL };

static void c_sides(tea_State* T)
{
    int shape = tea_check_option(T, 0, "circle", shapes);
    static const int sides[] = { 0, 4, 3 };

    tea_push_integer(T, sides[shape]);
}
```

## Values and the Garbage Collector

Teascript values live in memory that the garbage collector manages, and the collector decides what is alive by looking at what it can be reached. A value is reachable if it is on the stack, in a global variable, in the registry, in an upvalue, or inside another reachable value. A value that exists only in a C variable is invisible to the collector, and may disappear at any moment!

This has consequences for the C code.
Anything we want to keep must be kept in one of those places. A pointer obtained from `tea_get_string`, or any other function that gives access to the internals of a value, is valid as long as the actual Teascript value is reachable somehow, and in practice for as long as it stays on the stack. If the value is popped, the pointer must be considered dangling, and the text to be copied first if it is needed elsewhere.

```c
const char* name = tea_get_string(T, 0);    /* fine: the argument is on the stack */
char copy[64];
snprintf(copy, sizeof(copy), "%s", name);   /* a copy that outlives the value */
```

The collector runs automatically, at any time, and there is rarely a reason to call it manually. When it is needed, for instance before a long operation or after releasing a large amount of data, `tea_gc` forces a complete collection and returns the approximate number of kilobytes that were freed.

## An Example

The following module, `stats`, brings together the functions covered in this chapter. The function `describe` takes a list of numbers and returns a map with a few statistics, and `histogram` counts how many times each whole number appears in the list:

```c
#include <tea.h>

/* describe(list) -> { count, sum, min, max, mean } */
static void c_describe(tea_State* T)
{
    tea_check_list(T, 0);

    int n = tea_len(T, 0);
    if(n == 0)
        tea_error(T, "cannot describe an empty list");

    double sum = 0, min = 0, max = 0;
    for(int i = 0; i < n; i++)
    {
        tea_get_item(T, 0, i);
        double x = tea_check_number(T, -1);
        tea_pop(T, 1);

        if(i == 0 || x < min) min = x;
        if(i == 0 || x > max) max = x;
        sum += x;
    }

    tea_new_map(T);

    tea_push_number(T, n);
    tea_set_key(T, -2, "count");
    tea_push_number(T, sum);
    tea_set_key(T, -2, "sum");
    tea_push_number(T, min);
    tea_set_key(T, -2, "min");
    tea_push_number(T, max);
    tea_set_key(T, -2, "max");
    tea_push_number(T, sum / n);
    tea_set_key(T, -2, "mean");
}

/* histogram(list) -> { value = number of occurrences } */
static void c_histogram(tea_State* T)
{
    tea_check_list(T, 0);

    int n = tea_len(T, 0);
    tea_new_map(T);                     /* the result, at index 1 */

    for(int i = 0; i < n; i++)
    {
        tea_get_item(T, 0, i);
        tea_Integer v = tea_check_integer(T, -1);
        tea_pop(T, 1);

        double count = 0;
        if(tea_get_fieldi(T, 1, v))
        {
            count = tea_get_number(T, -1);
            tea_pop(T, 1);
        }

        tea_push_number(T, count + 1);
        tea_set_fieldi(T, 1, v);
    }
}

static const tea_Reg stats_module[] = {
    { "describe",  c_describe,  1, 0 },
    { "histogram", c_histogram, 1, 0 },
    { NULL }
};

TEA_API void tea_import_stats(tea_State* T)
{
    tea_create_module(T, "stats", stats_module);
}
```

Used from a script, the results are ordinary maps:

```tea
import stats

var d = stats.describe([4, 8, 15, 16, 23, 42])
print(d["count"])   // 6
print(d["max"])     // 42
print(d["mean"])    // 18

var h = stats.histogram([1, 2, 2, 3, 3, 3])
print(h[1])         // 1
print(h[3])         // 3
```

Both functions read their arguments with the `check` family, so that a script that passes the wrong thing gets a clear error instead of a crash, each function take care to leave the stack as they found it, apart from their result, and they build their results with the same few operations of this chapter.

The next chapter uses the to go one step further, and define whole new types in C.
