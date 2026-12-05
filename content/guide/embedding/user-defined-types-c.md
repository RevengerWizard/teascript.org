---
title: User-Defined Types in C
number: "15."
weight: 3500
---

C functions and modules let scripts call into C.

Sometimes, though, the interesting thing is not a function, but a _thing_; an image buffer, a socket, a physics body, a database connection, a piece of hardware. Such a thing has state that lives in C, behavior that is best written in C, and a lifetime that the language must respect. In Teascript we represent those with a new type, written in C and used by scripts just like any other object.

In this chapter we will build two such types. The first is a `Canvas`, an image that can be drawn on from a script, and which a C routine can fill with a rendering of the Mandelbrot set, a job that is far faster in C than in Teascript itself. It will introduce userdata, methods and finalizers. The second is a `Signal`, an object that keeps a set of Teascript callbacks and runs them when it is fired, which will introduce a bit uservalues.
Along the way we will also see how raw pointers fit it.

## Userdata

The mechanism that makes all of this possible is _userdata_.

A userdata is a block of raw memory, of a size we choose, that Teascript allocates and whose lifetime it manages through the garbage collector. To a script, it is an opaque value; it cannot see or modify the bytes. Everything it can do with it goes through the methods and attributes of the class that we attach to it.

Our canvas is a rectangle of pixels, each with a red, green and blue component of one byte. We describe it with using the following C structure:

```c
typedef struct Canvas
{
    int width;
    int height;
    unsigned char* pixels;      /* width * height * 3 bytes */
} Canvas;
```

### Creating the Object

A whole userdata is created with `tea_new_udata`, which takes the size of the block and the _name_ of a registered class, pushes the new value on the stack, and returns a pointer to the block. Since the pixels are a separate allocation, the structure itself remains small:

```c
#define CANVAS_TYPE "canvas.Canvas"

static void canvas_new(tea_State* T)
{
    tea_Integer w = tea_check_integer(T, 1);
    tea_Integer h = tea_check_integer(T, 2);
    if(w <= 0 || h <= 0)
        tea_error(T, "the size of a canvas must be positive");

    Canvas* c = (Canvas*)tea_new_udata(T, sizeof(Canvas), CANVAS_TYPE);
    tea_set_finalizer(T, canvas_free);

    c->width = (int)w;
    c->height = (int)h;
    c->pixels = (unsigned char*)calloc((size_t)(w * h), 3);
    if(c->pixels == NULL)
        tea_error(T, "not enough memory for a %d x %d canvas", (int)w, (int)h);
}
```

This function will be the constructor of the class, so a script can create a new canvas with `Canvas.new(320, 200)`.

When a class is created in C, its constructor is called with the class itself at index `0`, so arguments of the call begin at index `1`. The function must leave the new object on top of the stack, and here the userdata is exactly that.

The function `canvas_free`, which we will write in a moment, is a _finalizer_; it's the function that the collector calls once it is able to free the userdata. `tea_set_finalizer` attaches it to the userdata on top of the stack, and it is called for that object only, so it has to be done for each one that is created. We set it before doing anything that can fail, so that even a canvas whose memory allocation failed is cleaned up properly.

### Finalizers

A userdata is only a block of memory, and the collector knows nothing about what we put in it. If that block owns something else, an allocation, a file handle, a lock, a handle of a graphics library, nobody will release it unless we do.
This is what the finalizer is for:

```c
static void canvas_free(void* p)
{
    Canvas* c = (Canvas*)p;
    free(c->pixels);
    c->pixels = NULL;
}
```

The finalizer always receives a pointer to the block, and nothing else.

It does not receive `tea_State`, since it can run while the state is being closed, so it must restrict itself only to releasing C resources and may not call the API of Teascript. For the same reason it **must** use the allocator that the resource came from, stdlib's `free` in this case.

It is worth noting the alternative.

When all of the data can live inside the block, as in a structure with a fixed size or one whose size is known when it is created, a single call to `tea_new_udata` with the full size specified is enough, and no finalizer is needed.
The whole block is also counted by the collector, which then knows how much memory the object really costs. A separate allocation, as in our canvas, is the right choice when the memory has to be resized, or it is owned by another library.

### Registering the Class

The name given to `tea_new_udata` is a key.

The interpreter looks up the class under that name in the _registry_, the private map of the C side. We have to put it there when the class is created, and since all the libraries of a program share this registry, the name should be distinctive.
In this case, we use a prefix, `canvas.`.

```c
/* Store the class on top of the stack in the registry, under a name */
static void register_class(tea_State* T, const char* name)
{
    tea_push_string(T, name);
    tea_push_value(T, -2);
    tea_set_field(T, TEA_REGISTRY_INDEX);
}
```

The same name is used to verify the type of a userdata later on. This is also what makes this whole scheme safe to use; a script is free to pass anything to a method, including different userdata, so we must **never** trust the pointers we receive blindly.

```c
static Canvas* check_canvas(tea_State* T, int index)
{
    return (Canvas*)tea_check_udata(T, index, CANVAS_TYPE);
}
```

The function `tea_check_udata` returns the pointer if the value at the index is a userdata of that specified class, and raises an error otherwise. A softer version, `tea_test_udata`, returns `NULL` instead of raising an error, for the cases where the argument may be of more than on type.
Compare these with the simpler `tea_get_userdata`, which does no checks at all, and which is only appropriate when the type is known by construction.

## Methods and Properties

The behavior of the canvas is a set of C functions, each which starts by checking its `self`, found at index `0`.

The simplest are the properties of the canvas. A _getter_ is run when a script reads `canvas.width`, as if it were an attribute of the object:

```c
static void canvas_get_width(tea_State* T)
{
    tea_push_integer(T, check_canvas(T, 0)->width);
}

static void canvas_get_height(tea_State* T)
{
    tea_push_integer(T, check_canvas(T, 0)->height);
}
```

The functions that draw follow the same pattern.

They take the color as three numbers, which must be between 0 and 255, so we validate them in one single place:

```c
static int channel(tea_State* T, int index)
{
    tea_Integer v = tea_check_integer(T, index);
    if(v < 0 || v > 255)
        tea_arg_error(T, index, "color components are between 0 and 255");
    return (int)v;
}

static unsigned char* pixel(Canvas* c, int x, int y)
{
    return c->pixels + ((size_t)y * c->width + x) * 3;
}

static void canvas_put(tea_State* T)
{
    Canvas* c = check_canvas(T, 0);
    tea_Integer x = tea_check_integer(T, 1);
    tea_Integer y = tea_check_integer(T, 2);
    int r = channel(T, 3), g = channel(T, 4), b = channel(T, 5);
 
    if(x >= 0 && x < c->width && y >= 0 && y < c->height)
    {
        unsigned char* p = pixel(c, (int)x, (int)y);
        p[0] = (unsigned char)r;
        p[1] = (unsigned char)g;
        p[2] = (unsigned char)b;
    }

    tea_push_value(T, 0);   /* return the canvas itself */
}
```

A pixel outside the canvas is ignored, which makes it easy to draw shapes that are partly out of the picture.

Notice the last line. A method has nothing special to return, but if it returns `self`, calls can be chained in a script, in the same way as `add` does for lists.

Reading a pixel gives back a list of the three components. The list is built with the functions of the previous chapter:

```c
static void canvas_get(tea_State* T)
{
    Canvas* c = check_canvas(T, 0);
    tea_Integer x = tea_check_integer(T, 1);
    tea_Integer y = tea_check_integer(T, 2);

    if(x < 0 || x >= c->width || y < 0 || y >= c->height)
        tea_error(T, "pixel (%d, %d) is outside the canvas", (int)x, (int)y);

    unsigned char* p = pixel(c, (int)x, (int)y);
    tea_new_list(T, 3);
    for(int i = 0; i < 3; i++)
    {
        tea_push_number(T, p[i]);
        tea_add_item(T, -2);
    }
}
```

`fill` paints the whole canvas with one color.

And now the method that makes writing the type in C worthwhile.
`mandelbrot`, which renders the fractal into the canvas. For each pixel it iterates `z = z² + c`, for the complex number `c` that the pixel represents, and colors it by the number of steps needed for `z` to escape. It takes an optional argument, the maximum number of iterations:

```c
static void canvas_mandelbrot(tea_State* T)
{
    Canvas* c = check_canvas(T, 0);
    int max = (int)tea_opt_integer(T, 1, 64);

    for(int y = 0; y < c->height; y++)
    {
        for(int x = 0; x < c->width; x++)
        {
            double cr = ((double)x / c->width) * 3.5 - 2.5;
            double ci = ((double)y / c->height) * 2.0 - 1.0;
            double zr = 0, zi = 0;
            int n = 0;

            while(n < max && zr * zr + zi * zi <= 4.0)
            {
                double t = zr * zr - zi * zi + cr;
                zi = 2.0 * zr * zi + ci;
                zr = t;
                n++;
            }

            unsigned char* p = pixel(c, x, y);
            if(n == max)
            {
                p[0] = p[1] = p[2] = 0;     /* inside the set */
            }
            else
            {
                p[0] = (unsigned char)((n * 9) & 255);
                p[1] = (unsigned char)((n * 5) & 255);
                p[2] = (unsigned char)((n * 13) & 255);
            }
        }
    }

    tea_push_value(T, 0);
}
```

Finally, `save` writes the canvas to a file in the PPM format, a very simple image format that most image viewers understand; a short text header, followed by the raw RGB bytes. And `tostring` gives the the canvas a readable form for `print`:

```c
static void canvas_save(tea_State* T)
{
    Canvas* c = check_canvas(T, 0);
    const char* path = tea_check_string(T, 1);

    FILE* f = fopen(path, "wb");
    if(f == NULL)
        tea_error(T, "cannot open '%s' for writing", path);

    fprintf(f, "P6\n%d %d\n255\n", c->width, c->height);
    fwrite(c->pixels, 3, (size_t)c->width * c->height, f);
    fclose(f);

    tea_push_value(T, 0);
}

static void canvas_tostring(tea_State* T)
{
    Canvas* c = check_canvas(T, 0);
    char buf[64];
    snprintf(buf, sizeof(buf), "<Canvas %dx%d>", c->width, c->height);
    tea_push_string(T, buf);
}
```

### Assembling the Class

The functions are collected in an array of `tea_Methods`, in which each entry has a tag that says what kind of member it is:

| Tag | Meaning |
| --- | --- |
| `"method"` | An ordinary method. The object is at index `0`. |
| `"getter"` | A property that is read, as in `canvas.width`. |
| `"setter"` | A property that is assigned. |
| `"static"` | A function of the class itself, with no object. |

The name `new` marks the constructor, and the meta methods of the language, like `tostring`, are registered with their usual names. The numbers at the end of each entry are the arguments that the method requires and may receive besides the object, which is counted in the first.

```c
static const tea_Methods canvas_methods[] = {
    { "new",        "method", canvas_new,        3, 0 },
    { "width",      "getter", canvas_get_width,  1, 0 },
    { "height",     "getter", canvas_get_height, 1, 0 },
    { "put",        "method", canvas_put,        6, 0 },
    { "get",        "method", canvas_get,        3, 0 },
    { "fill",       "method", canvas_fill,       4, 0 },
    { "mandelbrot", "method", canvas_mandelbrot, 1, 1 },
    { "save",       "method", canvas_save,       2, 0 },
    { "tostring",   "method", canvas_tostring,   1, 0 },
    { NULL }
};
```

`tea_create_class` builds the class from the array and leaves it on the stack. We register it in the registry, as we said, and then it is added to a module, like any other value:

```c
TEA_API void tea_import_canvas(tea_State* T)
{
    tea_create_module(T, "canvas", NULL);

    tea_create_class(T, "Canvas", canvas_methods);
    register_class(T, CANVAS_TYPE);
    tea_set_attr(T, -2, "Canvas");
}
```

From a script there nothing that sets this class apart from one written in Teascript:

```tea
from canvas import Canvas

var img = Canvas.new(2, 2).fill(10, 20, 30)

print(img)              // <Canvas 2x2>
print(img.get(1, 1))    // [10, 20, 30]
print(img.width)        // 2
```

## Uservalues

Our canvas keeps only numbers, which the collector does not need to know about.

Things change however when an object has to hold on to _Teascript values_; strings, lists, instances, and especially functions. The collector cannot look inside the block of a userdata, so if we store a reference to a function there, for example, it will believe that nobody uses the function and just free it. The object is therefore left with a dangling reference.

_Uservalues_ help solve this particular problem.
They are a fixed number of extra slots attached to a userdata, each of which can hold to any Teascript value, and which the collector does see. A value stored in a slot is alive for as long as the userdata is.

As an illustration, we build a `Signal`, an object to which any number of callbacks can be connected, and which calls them all when it is fired. It is the sort of object that a user interface or a game may need for handling events. Its callbacks will live in uservalues.

We can create the userdata with `tea_new_udatav`, which is a variant that takes the number of uservalue slots:

```c
#define SIGNAL_TYPE "signal.Signal"

typedef struct Signal
{
    int capacity;
    int count;
} Signal;

static Signal* check_signal(tea_State* T, int index)
{
    return (Signal*)tea_check_udata(T, index, SIGNAL_TYPE);
}

static void signal_new(tea_State* T)
{
    tea_Integer capacity = tea_opt_integer(T, 1, 8);
    if(capacity <= 0)
        tea_error(T, "the capacity of a signal must be positive");

    Signal* s = (Signal*)tea_new_udatav(T, sizeof(Signal), (int)capacity, SIGNAL_TYPE);
    s->capacity = (int)capacity;
    s->count = 0;

    for(int i = 0; i < (int)capacity; i++)
    {
        tea_push_nil(T);
        tea_set_udvalue(T, -2, i);      /* slot i = nil */
    }
}
```

The slots are written using `tea_set_udvalue`, which pops the value on top of the stack and stores it in a slot `n` of the userdata at the given index, and read with `tea_get_udvalue`, which pushes the value of the slot, or returns `false` if there is no such slot.
The requested uservalue slots are `nil` by default.

Connecting a callback stores it in the next free slot:

```c
static void signal_connect(tea_State* T)
{
    Signal* s = check_signal(T, 0);
    tea_check_function(T, 1);

    if(s->count == s->capacity)
        tea_error(T, "a signal holds at most %d handlers", s->capacity);

    tea_push_value(T, 1);
    tea_set_udvalue(T, 0, s->count);
    s->count++;

    tea_push_value(T, 0);       /* chainable */
}
```

And firing it is a loop that calls each stored function with the arguments that `emit` received. This is where calling Teascript from C, which we've seen before, is put to use inside a method:

```c
static void signal_emit(tea_State* T)
{
    Signal* s = check_signal(T, 0);
    int nargs = tea_get_top(T) - 1;     /* everything after self */
    tea_check_stack(T, nargs + 2, "too many arguments to emit");

    for(int i = 0; i < s->count; i++)
    {
        tea_get_udvalue(T, 0, i);       /* push the handler */
        for(int a = 1; a <= nargs; a++)
        {
            tea_push_value(T, a);       /* and a copy of each argument */
        }
        tea_call(T, nargs);
        tea_pop(T, 1);                  /* discard its result */
    }

    tea_push_number(T, s->count);       /* how many handlers ran */
}
```

The method is registered with `TEA_VARG` as its argument count, so that it accepts any number of arguments, and the class is created and registered as before:

```c
static const tea_Methods signal_methods[] = {
    {"new", "method", signal_new, 1, 1},
    {"connect", "method", signal_connect, 2, 0},
    {"emit", "method", signal_emit, TEA_VARG, 0},
    {NULL}
};

TEA_API void tea_import_signal(tea_State* T)
{
    tea_create_module(T, "signal", NULL);

    tea_create_class(T, "Signal", signal_methods);
    register_class(T, SIGNAL_TYPE);
    tea_set_attr(T, -2, "Signal");
}
```

A script can then use closures as handlers. Because each handler is held in a uservalue, it will stay alive even if the script keeps no other reference to it:

```tea
from signal import Signal

var clicked = Signal.new()
var total = 0

clicked.connect((x, y) => print("clicked at ${x}, ${y}"))
clicked.connect((x, y) => { total += x + y })

print(clicked.emit(3, 4))   // prints "clicked at 3, 4", then 2
print(total)                // 7
```

When a handler is no longer needed, its slot should be set back to `nil`.
A slot holds a strong reference, so a value that is left there will stay alive for as long as the object does.

## Pointers

There is a third way to give a script a handle on something in C.

Teascript has a lightweight _pointer_ type, which is just a `void*` with nothing attached. The interpreter does not allocate it, does not own what it points to, and the collector pays it no attention. `tea_push_pointer` pushes one, and `tea_get_pointer` and `tea_check_pointer` read it back.

Pointers are the right tool when an object has a lifetime that C controls completely, like a static global variable.
Consider a game engine that keeps its entities in a fixed pool, because allocating during a frame is not an optimal option. Rather than copying the entities into userdata, the engine hands the script a pointer to each, and the script uses it as a handle:

```c
typedef struct Entity
{
    double x, y;
} Entity;

static Entity entities[64];
static int entity_count = 0;

static void c_spawn(tea_State* T)
{
    if(entity_count == 64)
        tea_error(T, "too many entities");

    Entity* e = &entities[entity_count++];
    e->x = tea_check_number(T, 0);
    e->y = tea_check_number(T, 1);
    tea_push_pointer(T, e);
}

static void c_move(tea_State* T)
{
    Entity* e = (Entity*)tea_check_pointer(T, 0);
    e->x += tea_check_number(T, 1);
    e->y += tea_check_number(T, 2);
    tea_push_nil(T);
}

static void c_position(tea_State* T)
{
    Entity* e = (Entity*)tea_check_pointer(T, 0);
    tea_new_list(T, 2);
    tea_push_number(T, e->x);
    tea_add_item(T, -2);
    tea_push_number(T, e->y);
    tea_add_item(T, -2);
}
```

```tea
var e = spawn(10, 20)
move(e, 1, 2)
print(position(e).join(", "))   // 11, 22
```

The price here is the loss of any safety net.
Teascript cannot verify what a pointer will point to, or whether that memory is still valid. Nothing stops a script from passing a pointer that came from somewhere else, or one that was valid a moment ago, and a function that trusts it would read or write whatever is at that address.
A pointer is to be used when the lifetime of the object is guaranteed by C to outlast every value that refers to it. In every other case a userdata, with its checked type and its finalizer, is the better choice.

## A Few Notes

Some of the choices made throughout this chapter are worth stating, because they apply to every type Teascript written in C.

#### Always check `self`
Every method begins by getting its object through `tea_check_udata`. A script may call a method with the wrong kind of object, through a stored method or any other roundabout way, and a bare cast of the received pointer would turn a mistake into possible memory corruption.

#### Return `self` from methods that modify it
A method that has no natural result can return the object itself, which lets scripts chain the calls. The method has to push it, since the result of a C function is the value on top of the stack.

#### Report errors, don't hide them
Invalid arguments and impossible requests raise errors with `tea_error`, `tea_arg_error` and the `tea_check_*` functions. The script author finds out immediately, and with a message to work with.

#### Use the meta methods
A C class takes part in the language the same way a Teascript class does. Registering `tostring` makes `print` prettier. Registering `iter` lets the object be traversed by an iterative `for`. Operators are registered as `"static"` methods under the symbol of the operator, like `"+"`, and receive both operands as arguments. See the chapter on object-oriented programming for the complete list of what can be overloaded.

#### Think about who owns what
For each resource a type touches, decide who is responsible for releasing it. If it is the userdata, write the finalizer. If a callback or a value from the script is stored, use a uservalue. If C owns it, you can use a simple pointer, and make sure that it outlives everything stored in C.

## An Example

To end, here is the complete `canvas` module, ready to be compiled and registered by the interpreter:

```c
#include <stdio.h>
#include <stdlib.h>

#include <tea.h>

#define CANVAS_TYPE "canvas.Canvas"

typedef struct Canvas
{
    int width;
    int height;
    unsigned char* pixels;
} Canvas;

static void canvas_free(void* p)
{
    Canvas* c = (Canvas*)p;
    free(c->pixels);
    c->pixels = NULL;
}

static Canvas* check_canvas(tea_State* T, int index)
{
    return (Canvas*)tea_check_udata(T, index, CANVAS_TYPE);
}

static int channel(tea_State* T, int index)
{
    tea_Integer v = tea_check_integer(T, index);
    if(v < 0 || v > 255)
        tea_arg_error(T, index, "color components are between 0 and 255");
    return (int)v;
}

static unsigned char* pixel(Canvas* c, int x, int y)
{
    return c->pixels + ((size_t)y * c->width + x) * 3;
}

static void canvas_new(tea_State* T)
{
    tea_Integer w = tea_check_integer(T, 1);
    tea_Integer h = tea_check_integer(T, 2);
    if(w <= 0 || h <= 0)
        tea_error(T, "the size of a canvas must be positive");

    Canvas* c = (Canvas*)tea_new_udata(T, sizeof(Canvas), CANVAS_TYPE);
    tea_set_finalizer(T, canvas_free);

    c->width = (int)w;
    c->height = (int)h;
    c->pixels = (unsigned char*)calloc((size_t)(w * h), 3);
    if(c->pixels == NULL)
        tea_error(T, "not enough memory for a %d x %d canvas", (int)w, (int)h);
}

static void canvas_get_width(tea_State* T)
{
    tea_push_integer(T, check_canvas(T, 0)->width);
}

static void canvas_get_height(tea_State* T)
{
    tea_push_integer(T, check_canvas(T, 0)->height);
}

static void canvas_put(tea_State* T)
{
    Canvas* c = check_canvas(T, 0);
    tea_Integer x = tea_check_integer(T, 1);
    tea_Integer y = tea_check_integer(T, 2);
    int r = channel(T, 3), g = channel(T, 4), b = channel(T, 5);

    if(x >= 0 && x < c->width && y >= 0 && y < c->height)
    {
        unsigned char* p = pixel(c, (int)x, (int)y);
        p[0] = (unsigned char)r;
        p[1] = (unsigned char)g;
        p[2] = (unsigned char)b;
    }

    tea_push_value(T, 0);
}

static void canvas_get(tea_State* T)
{
    Canvas* c = check_canvas(T, 0);
    tea_Integer x = tea_check_integer(T, 1);
    tea_Integer y = tea_check_integer(T, 2);

    if(x < 0 || x >= c->width || y < 0 || y >= c->height)
        tea_error(T, "pixel (%d, %d) is outside the canvas", (int)x, (int)y);

    unsigned char* p = pixel(c, (int)x, (int)y);
    tea_new_list(T, 3);
    for(int i = 0; i < 3; i++)
    {
        tea_push_number(T, p[i]);
        tea_add_item(T, -2);
    }
}

static void canvas_fill(tea_State* T)
{
    Canvas* c = check_canvas(T, 0);
    int r = channel(T, 1), g = channel(T, 2), b = channel(T, 3);

    for(int y = 0; y < c->height; y++)
    {
        for(int x = 0; x < c->width; x++)
        {
            unsigned char* p = pixel(c, x, y);
            p[0] = (unsigned char)r;
            p[1] = (unsigned char)g;
            p[2] = (unsigned char)b;
        }
    }

    tea_push_value(T, 0);
}

static void canvas_mandelbrot(tea_State* T)
{
    Canvas* c = check_canvas(T, 0);
    int max = (int)tea_opt_integer(T, 1, 64);

    for(int y = 0; y < c->height; y++)
    {
        for(int x = 0; x < c->width; x++)
        {
            double cr = ((double)x / c->width) * 3.5 - 2.5;
            double ci = ((double)y / c->height) * 2.0 - 1.0;
            double zr = 0, zi = 0;
            int n = 0;

            while(n < max && zr * zr + zi * zi <= 4.0)
            {
                double t = zr * zr - zi * zi + cr;
                zi = 2.0 * zr * zi + ci;
                zr = t;
                n++;
            }

            unsigned char* p = pixel(c, x, y);
            if(n == max)
            {
                p[0] = p[1] = p[2] = 0;
            }
            else
            {
                p[0] = (unsigned char)((n * 9) & 255);
                p[1] = (unsigned char)((n * 5) & 255);
                p[2] = (unsigned char)((n * 13) & 255);
            }
        }
    }

    tea_push_value(T, 0);
}

static void canvas_save(tea_State* T)
{
    Canvas* c = check_canvas(T, 0);
    const char* path = tea_check_string(T, 1);

    FILE* f = fopen(path, "wb");
    if(f == NULL)
        tea_error(T, "cannot open '%s' for writing", path);

    fprintf(f, "P6\n%d %d\n255\n", c->width, c->height);
    fwrite(c->pixels, 3, (size_t)c->width * c->height, f);
    fclose(f);

    tea_push_value(T, 0);
}

static void canvas_tostring(tea_State* T)
{
    Canvas* c = check_canvas(T, 0);
    char buf[64];
    snprintf(buf, sizeof(buf), "<Canvas %dx%d>", c->width, c->height);
    tea_push_string(T, buf);
}

static const tea_Methods canvas_methods[] = {
    {"new", "method", canvas_new, 3, 0},
    {"width", "getter", canvas_get_width, 1, 0},
    {"height", "getter", canvas_get_height, 1, 0},
    {"put", "method", canvas_put, 6, 0},
    {"get", "method", canvas_get, 3, 0},
    {"fill", "method", canvas_fill, 4, 0},
    {"mandelbrot", "method", canvas_mandelbrot, 1, 1},
    {"save", "method", canvas_save, 2, 0},
    {"tostring", "method", canvas_tostring, 1, 0},
    {NULL}
};

TEA_API void tea_import_canvas(tea_State* T)
{
    tea_create_module(T, "canvas", NULL);

    tea_create_class(T, "Canvas", canvas_methods);
    tea_push_string(T, CANVAS_TYPE);            /* register the class under */
    tea_push_value(T, -2);                      /* its name, so that the    */
    tea_set_field(T, TEA_REGISTRY_INDEX);       /* userdata can find it     */
    tea_set_attr(T, -2, "Canvas");
}
```

And a script that uses it.
It renders the fractal in C, and draws a white line along the real axis from Teascript, one pixel at a time:

```tea
from canvas import Canvas

var img = Canvas.new(320, 200)
img.mandelbrot(100)

for var x in 0..img.width
{
    img.put(x, 100, 255, 255, 255)
}

img.save("mandelbrot.ppm")
print(img)
```

```console
$ tea mandelbrot.tea
<Canvas 320x200>
```

The file `mandelbrot.ppm` can be opened with any image viewer that supports the format.
The division of labor is the one that makes embedding worthwhile; C does the heavy computation and owns the memory, and the script decides what to draw and in which order. The type behind it is only a few dozen lines, and from the script it is just another class.
