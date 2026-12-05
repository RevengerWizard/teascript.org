---
title: Calling Teascript from C
number: "12."
weight: 3200
---

The previous chapter introduced the stack, which is the way a C program and the interpreter exchange values.

This chapter puts it into work through one of the most important functions of the C API, which is running Teascript from C. We will load and run source files and strings, call Teascript functions and methods, and handle errors robustly through protected calls.

## Loading and Running Code

The simplest way to run Teascript code from C is `tea_eval`, which takes a string and runs it right away:

```c
tea_State* T = tea_open();
tea_eval(T, "print('hello from C')");
tea_close(T);
```

This may be convenient for short snippets or expressions. However, for anything larger, or anything that is going to be run more than once, loading and running are better kept apart.

The action of _loading_ compiles the code and pushes the result onto the stack as a function, without running it. There are three loaders, depending on where the source comes from:

```c
/* From a file on disk */
int tea_load_file(tea_State* T, const char* filename, const char* name);

/* From a string in memory */
int tea_load_buffer(tea_State* T, const char* buffer, size_t size, const char* name);

/* From a custom reader function */
int tea_load(tea_State* T, tea_Reader reader, void* data, const char* name);
```

The `name` is used in error messages.
For a file it can be `NULL`, and the name of the file is used. For a buffer it is good practice to give a descriptive one, so that errors can be traced back to their origin. The third loader calls a reader function repeatedly to obtain the source piece by piece, which allows loading from any source, such as an archive or even a network stream if one truly desires. A reader returns a pointer to the next block of text and stores its size, and returns `NULL` when there is nothing left.

Each loader returns a status code. On always success the status is `TEA_OK` and the compiled chunk is left on top of the stack. On failure the status says what went wrong, and an error message is left on top of the stack instead:

```c
int status = tea_load_file(T, "config.tea", NULL);
if(status != TEA_OK)
{
    fprintf(stderr, "load error: %s\n", tea_get_string(T, -1));
    tea_pop(T, 1);
    return;
}
```

To run the chunk we call it with `tea_call`, with no arguments:

```c
tea_call(T, 0);
```

From the common case of loading a file and running it immediately, there is the macro `tea_do_file`:

```c
#define tea_do_file(T, fn) \
    (tea_load_file(T, fn, NULL) || tea_pcall(T, 0))
```

Note that it uses `tea_pcall`, the protected version of `tea_call`, which we will meet in just a moment.

Each of the loaders has a variant with an extra `mode` argument, `tea_load_filex`, `tea_load_bufferx` and `tea_loadx`, that controls whether source text, precompiled bytecode, or both are accepted. Passing `NULL` lets the loader accept both. Restricting a program to source code only is the sensible choice when it comes to loading a file that it did not produce itself.

The reverse operation to loading also exists, which is through `tea_dump`, taking the Teascript function on top of the stack and handing its bytecode, block by block, to a writer function, so that it can be saved and loaded again later without having to compile it every time.

## Calling Functions

The protocol for calling any function is the same, whether is comes from a file, a variable, or the return value of another call. First first we push the function, then its arguments in order, and finally we call `tea_call` with the number of arguments:

```c
void tea_call(tea_State* T, int n);
```

The call removes the function and its arguments from the stack and pushes the result in their place. A Teascript function always produces exactly one result; functions that want to return several values should return a list, as we have seen in the Functions chapter.

For example, here is how to call the standard function `tostring` from C:

```c
tea_get_global(T, "tostring");  /* push the function */
tea_push_number(T, 42);         /* push the argument */
tea_call(T, 1);                 /* call it with one argument */

printf("%s\n", tea_get_string(T, -1));  /* 42 */
tea_pop(T, 1);
```

The function `tea_get_global` pushes the value of a global variable. It returns `false` and pushes nothing if the variable does not exist, which is worth testing when the name comes from outside and isn't guaranteed to be present.

### Functions Defined in Scripts

Names declared by a script belong to the module of that script. They are **not** global variables, and so `tea_get_global` cannot find them. The usual way for a host program to get hold of a function written in a script is to let the script hand it over. The host registers a C function, and the script calls it, passing the function as an argument. The C function keeps the value in a place where the script cannot reach it, the registry, which is described in a later chapter:

```c
static const char HANDLER_KEY = 'h';    /* its address is the key */

static void c_on_event(tea_State* T)
{
    tea_check_function(T, 0);

    tea_push_pointer(T, (void*)&HANDLER_KEY);   /* key */
    tea_push_value(T, 0);                       /* value: the argument */
    tea_set_field(T, TEA_REGISTRY_INDEX);

    tea_push_nil(T);    /* the result of on_event */
}
```

The script then registers its handler with a plain Teascript call:

```tea
on_event((x) => print("got ${x}"))
```

Later on, whenever the host wants to run the handler, it will fetch the function from the registry and call it:

```c
tea_push_pointer(T, (void*)&HANDLER_KEY);
if(tea_get_field(T, TEA_REGISTRY_INDEX))    /* the key becomes the function */
{
    tea_push_number(T, 42);
    tea_call(T, 1);
    tea_pop(T, 1);      /* discard the result */
}
else
{
    tea_pop(T, 1);      /* not found: the key is still there */
}
```

This pattern of callbacks is the backbone of most embeddings, and we will see it again in the example at the end of the chapter.

It is however worth noting that another, much simpler approach, would be to create a global module and let the user through Teascript set function attributes on this module. Say for example:

```tea
function engine.init()
{
    // init logic
}

function engine.update(dt) { /* ... */ }

function engine.draw() { /* ... */ }
```

Through this mechanism, the C code only has to fetch the already set global variable `engine`, available for all modules in the host, and check the presence of these callbacks.

### Instances and Methods

Instances are handled in the same way. Reading an attribute with `tea_get_attr` goes through the full attribute lookup of the language, so it returns the value of a property, or the result of a getter, just as `obj.name` would in a script:

```c
tea_get_attr(T, -1, "value");   /* push obj.value */
```

When the attribute is a method, what `tea_get_attr` pushes is a method already bound to the object, so we must not push the object a second time as an argument. For that to work, the object has to be the element on top of the stack at the moment of the call to `tea_get_attr`.
Assuming an instance of a class with an `increment(by)` method sits at index `0`:

```c
tea_push_value(T, 0);               /* push the instance */
tea_get_attr(T, -1, "increment");   /* push the method, bound to it */
tea_push_number(T, 5);              /* push the argument */
tea_call(T, 1);                     /* instance.increment(5) */
tea_pop(T, 2);                      /* discard the result and the instance */
```

## Protected Calls

The function `tea_call` is _unprotected_ by default. If the function it calls raises any kind of runtime error, the error propagates immediately up through the C code, skipping everything between the failing call and the nearest protected context. If there is no such context at all, the interpreter resorts to call a panic function, which can be set with `tea_atpanic`; this is a last rescue and the program is expected to terminate.
Calling Teascript from C therefore almost always means using the protected variant:

```c
int tea_pcall(tea_State* T, int n);
```

In the success case, `tea_pcall` behaves exactly like `tea_call`, and returns `TEA_OK`. When the function raises an error, `tea_pcall` catches it and returns a status code other than `TEA_OK` (`TEA_ERROR_*`), with the error value on top of the stack in place of the function and its arguments. The C stack frames remain intact, and we can deal with the error as we please:

```c
tea_get_global(T, "tostring");
tea_push_number(T, 42);
 
int status = tea_pcall(T, 1);
if(status != TEA_OK)
{
    fprintf(stderr, "error: %s\n", tea_to_string(T, -1));
    tea_pop(T, 2);  /* the converted message, and the error itself */
}
else
{
    printf("result: %s\n", tea_get_string(T, -1));
    tea_pop(T, 1);
}
```

Often a task needs several API calls in a row, any of which can fail, and checking each of them individually may be tedious. The function `tea_pccall` allows to run a C function in a protected context, so that the whole sequence is protected at once:

```c
int tea_pccall(tea_State* T, tea_CFunction func, void* ud);
```

The pointer `ud` is handed to `func` as its only C argument, as a pointer value at index `0`, which it can read with `tea_get_pointer`. A typical use is to put the setup work in a function of its own:

```c
static void do_setup(tea_State* T)
{
    tea_load_file(T, "init.tea", NULL);
    tea_call(T, 0);
}

int status = tea_pccall(T, do_setup, NULL);
if(status != TEA_OK)
{
    fprintf(stderr, "setup failed: %s\n", tea_to_string(T, -1));
    tea_pop(T, 2);
}
```

If any C API function inside `do_setup` fails, `tea_pccall` catches it and reports the status. Without the wrapper, an error in the middle of the sequence would skip our error handling entirely.

## Error Handling

When a protected call or a loader fails, it returns one of the following status codes, declared in `tea.h`:

| Code | Meaning |
| --- | --- |
| `TEA_OK` | No error |
| `TEA_ERROR_SYNTAX` | Compilation failed |
| `TEA_ERROR_RUNTIME` | Runtime error in the code being run |
| `TEA_ERROR_MEMORY` | The allocator failed |
| `TEA_ERROR_FILE` | A file could not be opened or read |
| `TEA_ERROR_ERROR` | Error while handling another error |

The `tea_to_string`, as used above, accepts any value.

The code `TEA_ERROR_MEMORY` deserves special mention.
It is reported like any other error, but a state that has run out of memory may be in a degraded condition, because the garbage collector could not do its work properly. In most embeddings, it is wisest to just treat it as unrecoverable and just close the state.

C code can raise errors too, with `tea_error`:

```c
int tea_error(tea_State* T, const char* fmt, ...);
```

It formats a message with `printf`-style format, and throws it. It **never** returns. It should only be called where a protected context exists; inside a C function called by the interpreter, which always has one, or inside a function run with `tea_pccall`. To throw a value that is already on the stack, there is `tea_throw`.

When a C function validates its arguments, the dedicated helpers produce messages that name the offending argument, which makes them far more useful to the author of the script:

```c
int tea_arg_error(tea_State* T, int narg, const char* msg);
int tea_type_error(tea_State* T, int narg, const char* xname);
```

The macro `tea_arg_check(T, cond, narg, msg)` just raises the former when the condition is false.

An interactive interpreter shows how loading and calling combine in practice:

```c
const char* line;
while((line = read_input()) != NULL)
{
    int status = tea_load_buffer(T, line, strlen(line), "stdin");
    if(status == TEA_OK)
    {
        status = tea_pcall(T, 0);
    }

    if(status != TEA_OK)
    {
        fprintf(stderr, "%s\n", tea_to_string(T, -1));
        tea_set_top(T, 0);
    }
    else
    {
        /* Print any string left on the stack */
        int n = tea_get_top(T);
        for(int i = 0; i < n; i++)
        {
            if(tea_is_string(T, i))
                printf("%s\n", tea_get_string(T, i));
        }
        tea_set_top(T, 0);
    }
}
```

The loader is checked first.
A syntax error never reaches `tea_pcall`, the loader reports it directly, with the message already on the stack, and only if loading succeeds do we proceed to the protected call.

## An Example

We conclude with a complete host program in C, built from the pieces of this chapter. It exposes a function `on_tick` to scripts, which a script uses to register a handler. The host then plays the role of a game loop, and calls the handler once per frame, with protection, so that a faulty script cannot bring the program down.

The script, `tick.tea`, keeps a running total:
 
```tea
var total = 0

on_tick((dt) => {
    total += dt
    print("elapsed: ${total}")
})
```

And the C host:

```c
#include <stdio.h>
#include <stdlib.h>

#include <tea.h>

static const char HANDLER_KEY = 'h';

/* on_tick(handler): called by scripts to register their handler */
static void c_on_tick(tea_State* T)
{
    tea_check_function(T, 0);

    tea_push_pointer(T, (void*)&HANDLER_KEY);
    tea_push_value(T, 0);
    tea_set_field(T, TEA_REGISTRY_INDEX);

    tea_push_nil(T);
}

/* Run the handler, if there is one, for a frame of dt seconds */
static int tick(tea_State* T, double dt)
{
    tea_push_pointer(T, (void*)&HANDLER_KEY);
    if(!tea_get_field(T, TEA_REGISTRY_INDEX))
    {
        tea_pop(T, 1);      /* the key: no handler registered */
        return TEA_OK;
    }

    tea_push_number(T, dt);
    int status = tea_pcall(T, 1);
    if(status != TEA_OK)
    {
        fprintf(stderr, "handler failed: %s\n", tea_to_string(T, -1));
        tea_pop(T, 2);
    }
    else
    {
        tea_pop(T, 1);      /* the result of the handler */
    }
    return status;
}

int main(int argc, char** argv)
{
    tea_State* T = tea_open();
    tea_set_argv(T, argc, argv, 0);

    tea_push_cfunction(T, c_on_tick, 1, 0);
    tea_set_global(T, "on_tick");

    if(tea_do_file(T, "tick.tea"))
    {
        fprintf(stderr, "%s\n", tea_to_string(T, -1));
        tea_close(T);
        return EXIT_FAILURE;
    }
    tea_pop(T, 1);      /* the result of the script */

    for(int frame = 0; frame < 3; frame++)
    {
        if(tick(T, 1) != TEA_OK)
            break;
    }

    tea_close(T);
    return EXIT_SUCCESS;
}
```
 
```console
$ ./host
elapsed: 1
elapsed: 2
elapsed: 3
```

Each of the parts has a role we have met.
`tea_do_file` loads and runs the script, which calls `on_tick` and leaves its handler in the registry. The function `tick` fetches the handler and calls it with `tea_pcall`, so a runtime error in the script is reported and ends the loop instead of the program. And because the handler is a closure, the variable `total` lives on between the calls.

The next chapter looks at the opposite direction in more detail, which is how to write C functions, modules and classes that Teascript code can use.
