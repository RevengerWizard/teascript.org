---
title: Storing State in C
number: "16."
weight: 3600
---

Frequently, a C function needs to keep some data that outlives a single call; a counter, a cache, a configuration, a handle to a resource. In plain C we would reach for a global or static variable.

When embedding Teascript that is rarely a good idea, for mainly two reasons.

First, a C variable cannot hold a Teascript value, since the value would be invisible to the garbage collector and could be freed at any time.

Second, a library that keeps its data in C variables cannot be used by more than one state, because all of the states would share, and corrupt, the same data.

The alternative that comes to mind is a Teascript global variable. It solves both problems, globals can hold any value, and each state has its own. But, it is often not satisfactory, because it would be still possible to overwrite such global, and one that tampers with it can compromise the data that our C code depends on.

Teascript offers two main mechanisms to avoid this: the _registry_, a map that C code can use freely and that Teascript code cannot reach, and C _upvalues_, values attached to a particular C function at the moment of creation. Together with the per-object state of userdata, which we saw in the previous chapter, they cover everything a library may need to remember.

## The Registry

The registry is always located at a _pseudo-index_, whose value is the macro `TEA_REGISTRY_INDEX`.

A pseudo-index is like an index of the stack, except that the value it refers to is not in the stack. Most functions of the API that take an index also accept pseudo-indices. The exceptions are those that manipulate the stack itself, such as `tea_remove` and `tea_insert`.

The registry is a regular map, so everything we know maps applies to it. The simplest way to use it is with string keys, through `tea_set_key` and `tea_get_key`:

```c
/* REGISTRY["mylib.version"] = "1.2" */
tea_push_string(T, "1.2");
tea_set_key(T, TEA_REGISTRY_INDEX, "mylib.version");

/* read it back */
if(tea_get_key(T, TEA_REGISTRY_INDEX, "mylib.version"))
{
    printf("version %s\n", tea_get_string(T, -1));
    tea_pop(T, 1);
}
```

Since the registry is shared by every C library of the program, we must choose keys with care, to avoid collisions. For string keys there is no bullet-proof method, but there are good practices; avoid common names, and prefix the key with the name of the library, as above. The interpreter itself uses the registry, for instance to find the classes of userdata by name, and a prefix keeps our keys out of its way. String keys have the advantage that independent libraries can share data, since all they need to know is the name.

A key that is guaranteed to unique is the _address_ of a static variable in our code, which no other variable can have. To use it, we push the address as a pointer value, with `tea_push_pointer`, and use the generic field functions, which take the key from the stack. For `tea_set_field` the key is pushed first and the value after it:

```c
/* A variable with a unique address */
static const char KEY = 'k';

/* REGISTRY[&KEY] = 10 */
tea_push_pointer(T, (void*)&KEY);   /* the key */
tea_push_number(T, 10);             /* the value */
tea_set_field(T, TEA_REGISTRY_INDEX);

/* Retrieve it */
tea_push_pointer(T, (void*)&KEY);
if(tea_get_field(T, TEA_REGISTRY_INDEX))    /* the key becomes the value */
{
    tea_Number n = tea_get_number(T, -1);
    tea_pop(T, 1);
}
else
{
    tea_pop(T, 1);                          /* not found: the key remains */
}
```

### What to Keep

Anything can be a value in the registry, and that is its strength.

A C library can keep a function that a script handed to it, as we did in the chapter on calling Teascript from C, or a map or a list that it builds and updates, or a string that it will need later.

Whatever is in the registry is reachable, so the garbage collector will **not** free it. This is also the reason to be careful, nothing in the registry goes away on its own, and a value that is no longer needed has to be remove explicitly, with `tea_delete_key` or `tea_delete_field`, or replaced.

A habit that can help keeps things tidy is to store only one value per library, a map, under a single key, and put everything else inside that map. The library has then one name to protect, and it can remove all of its state at once:

```c
static void ensure_state(tea_State* T)
{
    if(!tea_get_key(T, TEA_REGISTRY_INDEX, "mylib"))
    {
        tea_new_map(T);
        tea_push_value(T, -1);
        tea_set_key(T, TEA_REGISTRY_INDEX, "mylib");
    }
    /* the state map is on top of the stack */
}
```

The registry belongs to a state.

Each state has its own registry, so a library that stores its data there works correctly with any number of states in the same program.

## Upvalues

While the registry implements global values, the _upvalue_ mechanism implements the equivalent of C static variables that are only visible by a particular function.

Every time we create a C function in Teascript, we can associate any number of upvalues with it, each of which holds one value. When the function is called, it has free access to them, through pseudo-indices.

The association of a C function with its upvalues is called a _closure_.

We saw in the chapter on functions that a closure in Teascript is a function that uses variables of an enclosing function, and a C closure is the C counterpart of it. An interesting property is that we can create many closures from the same function code, each with its own upvalues.

As an example, let us write a `new_counter` function, a factory that returns a new counting function each time it is called. All the counters share the same C code, but each keeps its own count:

```c
static void counter(tea_State* T);

static void new_counter(tea_State* T)
{
    tea_push_number(T, 0);                  /* the initial value of the upvalue */
    tea_push_cclosure(T, counter, 1, 0, 0);
}
```

The key function here is `tea_push_cclosure`, which creates the closure.

Its second argument is the C function to enclose, and the third is the number of upvalues, already pushed on the stack, to use as upvalues. Those values are consumed, and only the new closure is left on the stack in their place, ready to be returned as the result of `new_counter`. The last two arguments are the number of arguments that the function requires and accepts optionally, as for any C function.

The function `counter` reads and updates its upvalue through `tea_upvalue_index`, a macro that produces the pseudo-index of an upvalue. The first upvalue is `tea_upvalue_index(0)`, the second `tea_upvalue_index(1)`, and so on:

```c
static void counter(tea_State* T)
{
    tea_Number n = tea_get_number(T, tea_upvalue_index(0));
    n++;

    tea_push_number(T, n);                      /* the new value */
    tea_push_value(T, -1);                      /* duplicate it */
    tea_replace(T, tea_upvalue_index(0));       /* store one copy in the upvalue */
    /* the other copy is the result */
}
```

As the upvalue pseudo-index is like any other index, the usual functions will work on it.

Here `tea_get_number` reads the current value, and `tea_replace` pops the top of the stack and stores it in the upvalue. The copy that stays on top is the value that the function returns.

An upvalue index that is beyond the number of upvalues of the function is invalid, and these indices are only meaningful inside a C function, as they always refer to the function that is currently running.

Unlike the closures of Teascript, C closures cannot share upvalues, and each one has its own independent set. What can be shared is an object that two upvalues refer to. If the upvalue of several functions is the same map, then all of them see and modify that map, and it becomes a common place for them to exchange data. This is how functions registered by `tea_set_funcs` can share state, as we saw in the chapter on calling C from Teascript.

## Choosing Where to Keep State

The mechanisms of this and the previous chapters answer slightly different needs, and it helps to keep in mind which one fits which.

| Need | Where |
| --- | --- |
| Data of one object, such as a buffer or a handle | A userdata, with its fields and uservalues |
| Data private to one function, or to a family of functions | C upvalues |
| Data of a library, shared by all its functions, for each state | The registry |
| Data that scripts are meant to read and write | A global variable, or a variable of a module |
| Constants that never change | C `static const` data |

The first three are safe from scripts, and the fourth is deliberately not. Only the last one lives in C itself, and it must never hold anything that can change or that belongs to one state.

## An Example

The module `idgen` generates identifiers.

It uses the registry for the state that is shared by the whole library, the last identifier handed out, and upvalues for the state that belongs to each counter that scripts create:

```c
#include <tea.h>

#define IDGEN_KEY "idgen.last"

/* The last identifier, kept in the registry */
static double last_id(tea_State* T)
{
    double n = 0;
    if(tea_get_key(T, TEA_REGISTRY_INDEX, IDGEN_KEY))
    {
        n = tea_get_number(T, -1);
        tea_pop(T, 1);
    }
    return n;
}

static void c_next(tea_State* T)
{
    double n = last_id(T) + 1;

    tea_push_number(T, n);
    tea_set_key(T, TEA_REGISTRY_INDEX, IDGEN_KEY);

    tea_push_number(T, n);
}

static void c_reset(tea_State* T)
{
    tea_push_number(T, 0);
    tea_set_key(T, TEA_REGISTRY_INDEX, IDGEN_KEY);

    tea_push_nil(T);
}

/* The function inside each counter: its count is upvalue 0 */
static void counter_next(tea_State* T)
{
    tea_Number n = tea_get_number(T, tea_upvalue_index(0)) + 1;

    tea_push_number(T, n);
    tea_push_value(T, -1);
    tea_replace(T, tea_upvalue_index(0));
}

/* counter(start = 0) creates a new counter */
static void c_counter(tea_State* T)
{
    tea_Number start = tea_opt_number(T, 0, 0);

    tea_push_number(T, start);
    tea_push_cclosure(T, counter_next, 1, 0, 0);
}

static const tea_Reg idgen_module[] = {
    {"next", c_next, 0, 0},
    {"reset", c_reset, 0, 0},
    {"counter", c_counter, 0, 1},
    {NULL}
};

TEA_API void tea_import_idgen(tea_State* T)
{
    tea_create_module(T, "idgen", idgen_module);
}
```

From a script, the two kinds of state behave very differently. The identifier of the library is single, and the counters are independent:

```tea
import idgen

print(idgen.next())     // 1
print(idgen.next())     // 2

var a = idgen.counter(100)
var b = idgen.counter(200)

print(a())              // 101
print(a())              // 102
print(b())              // 201

idgen.reset()
print(idgen.next())     // 1
print(a())              // 103
```

Resetting the library does not affect the counters, because the one lives in the registry and the others in the upvalues of their own functions. And since neither is in a C variable, running several states in the same program, each with its own scripts, causes no interference at all.

This closes the part of the guide that deals with embedding.

The functions that make up the standard library, and which are written with the same tools, are described in the next part.
