---
title: Overview of the C API
number: "11."
weight: 3100
---

Teascript is a _scripting_ language, but it has been designed from the ground up to live inside other applications as well. We call this process _embedding_.

When we embed Teascript, we are in full control of the language.
We can decide which functions and modules are to be registered, which C functions are exposed to scripts, and what the language is allowed to do at all.

A game engine might expose a rich set of scene and entity functions while leaving out modules such as `io` and `os`, which have no place in a sandboxed environment. A configuration system might load only a minimal subset of the language. The interpreter does nothing that has not explicitly requested.

The whole relationship between a host application and the interpreter is mediated by the _C API_; a collection of C functions, macros and conventions that allow us to create interpreter states, load and run scripts, call Teascript functions from C, register C functions that scripts can call, and inspect or build any value the interpreter holds.

The API is deliberately low-level.

It gives us direct, explicit control over what the interpreter is doing, and its design will be immediately familiar to anyone who has embedded Lua. It is based on a _stack_; all communication between C and Teascript goes through a virtual stack. To pass a value to a Teascript function, we first push it onto the stack, and to read a value the interpreter returned we query it by its position in the stack. This keeps the API small and uniform, and it solves two fundamental mismatches between C and Teascript.

The first is memory management; Teascript is garbage collected, while C requires explicit allocation and de-allocation.

The second is typing; Teascript is dynamically typed, while C is statically typed. The stack allows us to mediate both.

The header that declares the C API is `tea.h`. Everything needed for normal embedding is there. A companion header, `teaconf.h`, holds the build-time configuration and is included by `tea.h` automatically.

## A First Example

The simplest meaningful use of the API is to open an interpreter state, run a script, and clean up:

```c
#include <stdlib.h>
#include <stdio.h>

#include <tea.h>

int main(int argc, char** argv)
{
    tea_State* T = tea_open();
    tea_set_argv(T, argc, argv, 0);

    if(tea_do_file(T, "hello.tea"))
    {
        /* An error occurred: its value is on top of the stack */
        fprintf(stderr, "%s\n", tea_to_string(T, -1));
        tea_pop(T, 2);  /* the converted message, and the error itself */
    }
    else
    {
        tea_pop(T, 1);  /* the value returned by the script */
    }

    tea_close(T);

    return EXIT_SUCCESS;
}
```

Every function of the API takes a pointer to a `tea_State` as its first argument. A _state_ is an opaque structure that holds everything associated with one instance of the interpreter: the value stack, the global environment, the garbage collector, the loaded modules and any registered C functions. We can create as many states as we like, and they are completely independent of each other. Most applications use only one.

The function `tea_open` creates and initializes a new state, and `tea_close` releases every resource associated with it. We are responsible for creating the state before calling any other function of the API, and for closing it when we are done. The function `tea_set_argv` hands the argument vector of the program to the interpreter, so that scripts can read it through `sys.argv`.

The macro `tea_do_file` loads a file and runs it. It returns zero on success, and a non-zero status code if loading or running failed. In the latter case, the error value is left on top of the stack. We use `tea_to_string` to convert the received text into a string for printing it. We will see why that function leaves an extra value on the stack in a moment.

Notice that, in case of errors, this program simply prints the message to the standard error stream. Real error handling can be quite complex in C, and how it is done often depends on the nature of the application. Teascript **never** writes anything directly to an output stream to report a problem; it only signals errors through status codes and error values, and each application is free to handle them in the way that suits it. Error handling is covered in later chapters.

Teascript can be compiled both as C and as C++, but `tea.h` does not include the adjustments that C++ needs to link correctly. In a C++ program we include `tea.hpp` instead.

## The Stack

Each time the interpreter calls a C function, it gives that function a fresh section of the stack, which initially holds only the arguments of the call. The function pushes its own values above them, and when it returns, the value on top of the stack is its result. A C function is never concerned with the elements of the stack that belong to the function that called it.

Each stack slot holds one Teascript value of any type. In the sections that follow we use the word _stack_ to mean this section of it. The program in the example above, which is not itself a C function called by the interpreter, owns the bottom of the stack.

### Indices

The functions of the API refer to the elements of the stack by _index_. A non-negative index counts from the bottom of the stack, and the  first element has index `0` (after all, Teascript is 0-indexed). A negative index counts from the top; `-1` is the element on top, `-2` the one below it, and so on. Consider a stack holding three values:

| Value | `"tea"` | `3.14` | `true` |
| --- | --- | --- | --- |
| Index from the bottom | `0` | `1` | `2` |
| Index from the top | `-3` | `-2` | `-1` |

The function `tea_get_top` returns the number of elements in the stack, which is also the index of the first free slot. The index of the top element is therefore `tea_get_top(T) - 1`, and it is always the same as `-1`.

Negative indices have the advantage of not depending on what is below, but their meaning changes whenever something is pushed or popped. When an index must be kept while the stack changes, `tea_absindex` converts it to the equivalent non-negative one.

An index may also refer to a slot that does not hold a value, such as `5` in a stack of three elements, Such an index is not error. It is said to be _acceptable_ but _none_, and querying it gives the special type `TEA_TYPE_NONE`. This is how a C function can tell that an optional argument was not passed.

Finally, a few indices are not positions in the stack at all. They are called _pseudo-indices_, and they give access to values that live elsewhere, like the registry (`TEA_REGISTRY_INDEX`) and the upvalues of a C function (`tea_upvalue_index`). They are described in the chapter on storing state in C, and most functions that take an index accept them.

### Pushing Elements

The API has a push function for each kind of C value that we may want to hand Teascript. Each pushes one new element on top of the stack:

```c
tea_push_nil(T);
tea_push_bool(T, true);
tea_push_number(T, 3.14);
tea_push_integer(T, 42);
tea_push_string(T, "tea");
```

Numbers in Teascript are always doubles, so `tea_push_integer` converts its argument. There are also `tea_push_true` and `tea_push_false`, `tea_push_pointer` for a raw C pointer, and `tea_push_range` for a range given by its start, end and step.

Strings deserve a little more attention. Teascript strings can contain any byte, including zero, so it is not always enough to pass a pointer to a terminated string. `tea_push_lstring` takes the length explicitly, and `tea_push_literal` is a macro for string literals that computes it for us:

```c
tea_push_lstring(T, "a\0b", 3);
tea_push_literal(T, "no need to count");
```

The function `tea_push_fstring` creates a new string with a `printf`-like format and pushes it. In all of these cases Teascript makes its own copy of the string, so the C buffer can be modified or freed as soon as the function returns. The functions return a pointer to the internal copy.

The functions `tea_new_list` and `tea_new_map` push new empty collections, and `tea_push_cfunction` and `tea_push_cclosure` push C functions. We will use them in the chapters that follow.

The stack is not unbounded.

Whenever the interpreter calls a C function, the stack is guaranteed to have room for at least `TEA_MIN_STACK` more values, which is plenty for most functions. A function that needs more, for instance one that pushes the items of a list in a loop, should ask first with `tea_check_stack`, which raises an error if the room cannot be had, or with `tea_test_stack`, which returns `false` instead.

### Querying Elements

To get a value back out of the stack, we first need to know what it is.

The function `tea_get_type` returns the type of the element at an index as one of the constants of the list below, and `tea_typeof` returns its simple name as a string, the same one that the `typeof` function gives to scripts, or `"no value"` for a none:

`TEA_TYPE_NONE`, `TEA_TYPE_NIL`, `TEA_TYPE_BOOL`, `TEA_TYPE_NUMBER`, `TEA_TYPE_POINTER`, `TEA_TYPE_STRING`, `TEA_TYPE_RANGE`, `TEA_TYPE_FUNCTION`, `TEA_TYPE_MODULE`, `TEA_TYPE_CLASS`, `TEA_TYPE_INSTANCE`, `TEA_TYPE_LIST`, `TEA_TYPE_MAP`, `TEA_TYPE_USERDATA`

For the common cases there is a family of macros, `tea_is_nil`, `tea_is_number`, `tea_is_string`, `tea_is_list` and so on, which return a boolean. Two of them test several types at once; `tea_is_none` is true for a missing element, and `tea_is_nonenil` is true for either a missing element or `nil`.

Reading the value itself comes in three flavors, which differ in how much they trust us.

#### get functions
Return the the C value of an element of the right type, with no conversion and no checks. Calling `tea_get_number` on a string is a programming mistake, not something a script is allowed to cause. They are the right choice when we have just checked the type ourselves, or know it in advance from the way the stack was built.

```c
if(tea_is_number(T, -1))
{
    double n = tea_get_number(T, -1);
}
```

#### check functions
Are mainly meant for the arguments of C functions. They verify the type, and raise a descriptive Teascript error if it is wrong, so the function does not have to handle that case at all:

```c
double x = tea_check_number(T, 0);
const char* s = tea_check_string(T, 1);
```

Their companions the opt functions are for optional arguments; they return a given default if the element is missing or `nil`, and otherwise behave like the corresponding `check` function:

```c
double scale = tea_opt_number(T, 2, 1.0);
```

Checks are strict, a string is not accepted where a number is expected, nor the other way around, just as in the language.

There is a fourth family, the to functions, which try to _convert_ the element instead of requiring a type. `tea_to_bool` is false for `nil` and `false`, and true for everything else. `tea_to_number` and `tea_to_integer` convert what can be converted, and have `x` variants which also tell us, through a flag, whether the conversion succeeded. `tea_to_string` converts any value to a string, as the function `tostring` does, calling the `tostring` method of instances that define one:

```c
const char* text = tea_to_string(T, -1);
```

Note that `tea_to_string` and `tea_to_lstring` push the resulting string on top of the stack, and it is that new element that `text` points into. We pop it when we are finished with the text, as the first example did.

A pointer to a string, whatever function produced it, points into memory that belongs to the interpreter. It stays valid only while the string is alive, which as far as C is concerned means while the string is still in the stack. We must not keep the pointer after popping the string, unless we have made our own copy. The functions with an `l` in their names, like `tea_get_lstring`, also return the length of the string, which is the only reliable way to handle strings with embedded zeros.

The function `tea_len` gives the length of strings, lists and maps (the number of entries) and userdata, and `-1` for any other type. To compare two elements, `tea_equal` applies the same rule as the `==` operator, and `tea_rawequal` compares without calling any overloaded operator.

### Other Stack Operations

The functions above build or inspect single elements. A handful of others manipulate the stack as a whole:

| Function | Effect |
| --- | --- |
| `tea_get_top(T)` | Returns the number of elements. |
| `tea_set_top(T, i)` | Sets the number of elements to `i`, filling with `nil` or discarding as needed. `tea_set_top(T, 0)` empties the stack. |
| `tea_pop(T, n)` | Removes the top `n` elements. |
| `tea_push_value(T, i)` | Pushes a copy of the element at `i`. |
| `tea_insert(T, i)` | Moves the top element to position `i`, shifting the ones above it up. |
| `tea_remove(T, i)` | Removes the element at `i`, shifting the ones above it down. |
| `tea_replace(T, i)` | Pops the top element and stores it at `i`. |
| `tea_copy(T, a, b)` | Copies the element at `a` over the one at `b`. |
| `tea_swap(T, a, b)` | Exchanges two elements. |

Together, these allow us to rearrange the stack into any order that a following call requires. Note that most of them take an index, but `tea_insert` and `tea_remove` need a real position of the stack, not a pseudo-index.

## An Example

When we are learning, or debugging, it helps to see what the stack holds. The following function prints the type of each element, from bottom to top:

```c
static void dump_stack(tea_State* T)
{
    int top = tea_get_top(T);
    for(int i = 0; i < top; i++)
    {
        printf("%d: %s\n", i, tea_typeof(T, i));
    }
}
```

We can use it to follow what the operations of this chapter do:

```c
tea_push_bool(T, true);
tea_push_number(T, 3.14);
tea_push_string(T, "tea");
tea_push_nil(T);
dump_stack(T);

tea_insert(T, 0);       /* move the nil to the bottom */
tea_remove(T, 1);       /* discard the bool above it */
printf("--\n");
dump_stack(T);

tea_set_top(T, 0);      /* empty the stack */
```

```console
0: bool
1: number
2: string
3: nil
--
0: nil
1: number
2: string
```

The first four calls push values, so they appear in the order in which they were pushed. Then `tea_insert` takes the `nil` from the top and places it at index `0`, which pushes everything else up by one, and `tea_remove` discards the element that has just moved to index `1`, the boolean.

The next chapters build on all of these covered functionalities; calling Teascript from C, registering C functions that scripts can call, and building lists, maps and new types of our own, all by pushing and querying values on this stack.
