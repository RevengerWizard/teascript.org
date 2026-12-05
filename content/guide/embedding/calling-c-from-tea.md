---
title: Calling C from Teascript
number: "13."
weight: 3300
---

One of the basic ways to extend Teascript is for the host application to _register_ new C functions that scripts can call. This is how the standard modules are written, and it is how a host exposes its own features to the scripts it runs: a game engine its entities, an editor its buffers, a server its connections.

Teascript cannot call just any C function. A function that scripts can call has to follow a specific protocol for receiving arguments and returning a value through the stack, and the type `tea_CFunction` captures it:

```c
typedef void (*tea_CFunction)(tea_State* T);
```

A C function takes a `tea_State*` and returns nothing. Its arguments are found on the stack, and its result is the value it leaves on top of the stack when it returns. Everything else, such as checking the types of the arguments, or reporting errors, is the responsibility of the function itself, and the API gives us the tools to do it.

## C Functions

As a first example, we will write a function `clamp` that restricts a number to a range:

```c
static void c_clamp(tea_State* T)
{
    double value = tea_check_number(T, 0);
    double min   = tea_check_number(T, 1);
    double max   = tea_check_number(T, 2);

    if(min > max)
        tea_error(T, "min must be less than or equal to max");

    double result = value < min ? min : value > max ? max : value;
    tea_push_number(T, result);
}
```

The arguments are at indices `0`, `1` and `2`, in the order in which the script passed them. The function `tea_check_number` returns the number at the given index, or raises an error describing the problem if the value is of another type, so the wrong-type case never has to be handled by hand. Finally, the function pushes its result. Note that the result is whatever is on top of the stack at the end, so a function that has nothing to return pushes `nil` explicitly.

To make the function available to scripts as a global, we push it with `tea_push_cfunction` and name it with `tea_set_global`:

```c
tea_push_cfunction(T, c_clamp, 3, 0);
tea_set_global(T, "clamp");
```

The third and fourth arguments of `tea_push_cfunction` declare how many arguments the function requires and how many more it accepts optionally. The interpreter checks every call against them, and raises an error before the function is even entered if the count is wrong. From a script, the function is now indistinguishable from one written in Teascript:

```tea
print(clamp(15, 0, 10))     // 10
print(clamp(-3, 0, 10))     // 0
print(clamp(7, 0, 10))      // 7
```

### Optional Arguments

An argument that is declared optional may be missing, in which case its index refers to nothing. The `opt` functions take care of this, and return a default value when the argument is absent or `nil`:

```c
static void c_scale(tea_State* T)
{
    double x = tea_check_number(T, 0);
    double factor = tea_opt_number(T, 1, 2.0);
    tea_push_number(T, x * factor);
}

tea_push_cfunction(T, c_scale, 1, 1);   /* one required, one optional */
```

### Variable Arguments

A function that accepts any number of arguments is declared with `TEA_VARG` as its argument count. The call is then not checked, and the function finds out how many arguments it received by asking for the size of the stack:

```c
static void c_sum(tea_State* T)
{
    int n = tea_get_top(T);
    double total = 0;

    for(int i = 0; i < n; i++)
        total += tea_check_number(T, i);

    tea_push_number(T, total);
}

tea_push_cfunction(T, c_sum, TEA_VARG, 0);
```

### C Closures

A C function can carry values with it. Such a function is called a _closure_, and the values it carries are its _upvalues_. We create one with `tea_push_cclosure`, after pushing the upvalues:

```c
void tea_push_cclosure(tea_State* T, tea_CFunction fn, int nupvalues, int nargs, int nopts);
```

Inside the function, the upvalues are reached through pseudo-indices, produced by the macro `tea_upvalue_index`, which counts from zero:

```c
static void c_adder(tea_State* T)
{
    double addend = tea_get_number(T, tea_upvalue_index(0));
    double value  = tea_check_number(T, 0);
    tea_push_number(T, value + addend);
}

/* Create a function that adds 10 to its argument */
tea_push_number(T, 10.0);
tea_push_cclosure(T, c_adder, 1, 1, 0);
tea_set_global(T, "add10");
```

```tea
print(add10(5))     // 15
print(add10(32))    // 42
```

Each closure has its own copy of the upvalues, so the same C function can be used to create many closures, each with different captured values.

## C Modules

Registering functions one by one as globals is fine for small integrations, but anything larger is better organized as a _module_. Modules keep the global namespace clean, and let scripts import only what they need.

A module is described by an array of `tea_Reg` structures:

```c
typedef struct tea_Reg
{
    const char* name;
    tea_CFunction fn;
    int nargs;
    int nopts;
} tea_Reg;
```

Each entry gives the name under which the function is registered, the function, and the argument counts we already know. The array ends with an entry whose name is `NULL`. An entry whose function is `NULL` registers the name with the value `nil`, which is useful to reserve a name that will be filled in later.

The function `tea_create_module` takes the name of the module and the array, and builds the module in a single call. It leaves the new module on top of the stack:

```c
static void c_clamp(tea_State* T) { /* ... */ }
static void c_lerp(tea_State* T)  { /* ... */ }
static void c_sum(tea_State* T)   { /* ... */ }

static const tea_Reg mathx_module[] = {
    { "clamp", c_clamp, 3, 0 },
    { "lerp",  c_lerp,  3, 0 },
    { "sum",   c_sum,   TEA_VARG, 0 },
    { NULL }
};

TEA_API void tea_import_mathx(tea_State* T)
{
    tea_create_module(T, "mathx", mathx_module);
}
```

We follow here the convention used by the standard modules, where one function creates each module and leaves it on the stack. From a script, the result is a module like any other:

```tea
import mathx

print(mathx.clamp(15, 0, 10))
print(mathx.lerp(0, 100, 0.25))
```

or, importing only some of the names:

```tea
from mathx import clamp, lerp

print(clamp(15, 0, 10))
```

### Constants and Submodules

A module can hold more than functions. Any value can be added to the module on top of the stack with `tea_set_attr`, which pops the value and stores it under the given name:

```c
tea_push_number(T, 6.283185307179586);
tea_set_attr(T, -2, "TAU");
```

Large modules can be organized in submodules. `tea_create_submodule` builds one in the same way as `tea_create_module`, and leaves it on the stack, from where it is attached to its parent like any other value:

```c
static const tea_Reg mathx_trig[] = {
    { "sin", c_sin, 1, 0 },
    { "cos", c_cos, 1, 0 },
    { NULL }
};

TEA_API void tea_import_mathx(tea_State* T)
{
    tea_create_module(T, "mathx", mathx_module);

    tea_create_submodule(T, "trig", mathx_trig);
    tea_set_attr(T, -2, "trig");    /* mathx.trig */
}
```

```tea
from mathx import trig

print(trig.sin(0))
```

### Shared State

The functions of a module often need to share some state: a cached resource, a configuration, a counter. For that purpose, `tea_set_funcs` registers an array of functions like `tea_create_module` does, but into the module already on the stack, and gives every function the upvalues pushed above the module:

```c
void tea_set_funcs(tea_State* T, const tea_Reg* reg, int nup);
```

Every function receives its own copy of the upvalues, as C closures never share them. What can be shared is the _object_ that an upvalue refers to. If the upvalue is a map, a list or an instance, all the functions see and modify the same one. The following module keeps a counter in a map that is shared by its two functions:

```c
static void c_increment(tea_State* T)
{
    tea_push_value(T, tea_upvalue_index(0));    /* the shared map */
    tea_get_key(T, -1, "count");
    double n = tea_get_number(T, -1) + 1;
    tea_pop(T, 1);                              /* the old count */

    tea_push_number(T, n);
    tea_set_key(T, -2, "count");                /* count = n */

    tea_push_number(T, n);                      /* the result */
}

static void c_current(tea_State* T)
{
    tea_push_value(T, tea_upvalue_index(0));
    tea_get_key(T, -1, "count");                /* the result */
}

static const tea_Reg counter_module[] = {
    { "increment", c_increment, 0, 0 },
    { "current",   c_current,   0, 0 },
    { NULL }
};

TEA_API void tea_import_counter(tea_State* T)
{
    tea_create_module(T, "counter", NULL);

    tea_new_map(T);                         /* the shared state */
    tea_push_number(T, 0);
    tea_set_key(T, -2, "count");

    tea_set_funcs(T, counter_module, 1);    /* the map becomes upvalue 0 */
}
```

This is the standard way to give a module a private state, without resorting to C global variables, which would be shared by all the states of the program.

## C Classes

Modules group free functions. When behavior belongs to a particular kind of value, we want a _class_. The structure `tea_Methods` is the counterpart of `tea_Reg`, with a tag that says how each entry takes part in the dispatch of the language:

```c
typedef struct tea_Methods
{
    const char* name;
    const char* type;
    tea_CFunction fn;
    int nargs;
    int nopts;
} tea_Methods;
```

The tag in the `type` field is one of the following:

| Tag | Meaning |
|---|---|
| `"method"` | An ordinary method. The instance is at index `0`. |
| `"getter"` | A property read, as in `obj.name`. |
| `"setter"` | A property assignment, as in `obj.name = value`. |
| `"static"` | A static method, called on the class. It has no `self`. |

For methods, getters and setters, the instance is the first argument, so the argument count includes it. A method that receives two values, then, is declared with a count of `3`.

The names are not restricted to plain identifiers. The meta methods of the language are written with their usual names, such as `tostring` and `iter`, and an operator is registered under the operator itself, as a static method that receives both operands. The special name `new` declares the constructor of the class.

```c
static const tea_Methods point_methods[] = {
    { "new",       "method", point_new,       3, 0 },
    { "x",         "getter", point_get_x,     1, 0 },
    { "y",         "getter", point_get_y,     1, 0 },
    { "translate", "method", point_translate, 3, 0 },
    { "tostring",  "method", point_tostring,  1, 0 },
    { "+",         "static", point_add,       2, 0 },
    { "origin",    "static", point_origin,    0, 0 },
    { NULL }
};
```

The function `tea_create_class` takes a name and an array of methods, and leaves the new class on top of the stack. Since a class is an ordinary value, it is attached to a module in the same way as a constant:

```c
TEA_API void tea_import_geometry(tea_State* T)
{
    tea_create_module(T, "geometry", NULL);

    tea_create_class(T, "Point", point_methods);
    tea_set_attr(T, -2, "Point");
}
```

To add methods that need upvalues to a class that is already on the stack, there is `tea_set_methods`, which works like `tea_set_funcs`.

From a script, the class is used like any class written in Teascript:

```tea
from geometry import Point

var p = Point.new(3, 4)
print(p.x)                  // 3
p.translate(1, 1)
print(p)                    // (4, 5)
print(p + Point.origin())   // (4, 5)
```

Construction, method calls, properties, operators and `for` loops all work through the same mechanisms for a class written in C and for one written in Teascript, so a script cannot tell them apart. What remains to be seen is what an instance of a C class actually is: a block of C memory that the garbage collector looks after. This is the subject of the chapter on user-defined types.

## An Example

We finish with a complete module that gathers the elements of this chapter: required, optional and variable arguments, a constant and error reporting.

```c
#include <tea.h>

/* clamp(value, min, max) */
static void c_clamp(tea_State* T)
{
    double value = tea_check_number(T, 0);
    double min   = tea_check_number(T, 1);
    double max   = tea_check_number(T, 2);

    if(min > max)
        tea_error(T, "min must be less than or equal to max");

    tea_push_number(T, value < min ? min : value > max ? max : value);
}

/* lerp(a, b, t) */
static void c_lerp(tea_State* T)
{
    double a = tea_check_number(T, 0);
    double b = tea_check_number(T, 1);
    double t = tea_check_number(T, 2);

    tea_push_number(T, a + (b - a) * t);
}

/* scale(x, factor = 2) */
static void c_scale(tea_State* T)
{
    double x = tea_check_number(T, 0);
    double factor = tea_opt_number(T, 1, 2.0);

    tea_push_number(T, x * factor);
}

/* sum(...) */
static void c_sum(tea_State* T)
{
    int n = tea_get_top(T);
    double total = 0;

    for(int i = 0; i < n; i++)
        total += tea_check_number(T, i);

    tea_push_number(T, total);
}

static const tea_Reg mathx_module[] = {
    { "clamp", c_clamp, 3, 0 },
    { "lerp",  c_lerp,  3, 0 },
    { "scale", c_scale, 1, 1 },
    { "sum",   c_sum,   TEA_VARG, 0 },
    { NULL }
};

TEA_API void tea_import_mathx(tea_State* T)
{
    tea_create_module(T, "mathx", mathx_module);

    tea_push_number(T, 6.283185307179586);
    tea_set_attr(T, -2, "TAU");
}
```

A script can then use it like any other module:

```tea
import mathx

print(mathx.clamp(15, 0, 10))       // 10
print(mathx.lerp(0, 100, 0.25))     // 25
print(mathx.scale(4))               // 8
print(mathx.scale(4, 3))            // 12
print(mathx.sum(1, 2, 3, 4))        // 10
print(mathx.TAU > 6)                // true
```

The module is small, but it is built in the same way as the modules that ship with Teascript. The next chapter shows how to work with the compound values that scripts exchange with C: lists, maps, objects and modules.
