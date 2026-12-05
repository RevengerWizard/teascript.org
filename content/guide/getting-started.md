---
title: Getting Started
weight: 50
toc: true
---

Teascript is a small, embeddable scripting language.

It is dynamically typed, its syntax will look familiar to anyone who has written code in a scripting language before, and its core is small enough to be learned in an afternoon.

This Guide is a tour around the whole language, from its first program to its standard library and its C API. It is written to be read in order, but each part stands reasonably well on its own. It is divided into four parts:

- **Part I** covers the language itself: values, expressions, statements, functions and error handling.
- **Part II** covers data structures and objects: lists, maps, string buffers, modules, classes and iterators.
- **Part III** is for embedders, and covers the C API.
- **Part IV** is a tour of the standard library.

<!--
If you want to skip ahead and try something, the [Playground](/playground) runs Teascript in your browser.
-->

## What is Teascript

Teascript is a programming language built to be easy to read, easy to learn, and easy to fit inside other programs. It keeps the number of concepts to a minimum; a handful of types, a small set of statements, and first-class functions go a long way. Memory is managed for you by the interpreter, so there is never anything to allocate or free by hand.

The language can be used in two ways.

It can be run on its own, as a tool for writing scripts that automate tasks, process text and files, or explore an idea quickly. It can also be _embedded_ in a larger program, written in C, which then uses Teascript as its scripting layer.
The host application exposes its own functionality to the language, and the people who use the application can then customize its behavior without having to recompile the whole application all over again. A game engine, a user interface framework or a graphical tool are typical examples.

Under the hood, Teascript does not interpret source text directly.

A parser first translates the program into a compact binary form called _bytecode_, which is then executed by a small virtual machine (VM). This two-step design is the main reason why Teascript starts quickly and runs efficiently, and it is also what allows a program to be compiled once and loaded many times.

### Installing

To run Teascript programs you need the standalone interpreter, a single executable called `tea`.

<!--
Prebuilt binaries for [platforms] are available on the [download page](/download).
-->

Installing it takes three steps.

Download the archive for your platform and unpack it. Then place the `tea` executable in a directory that is listed in your `PATH`, so that the system can find it from any folder. Finally, check that everything works by asking for the REPL, described below:

```console
$ tea
>
```

If the prompt appears, the interpreter is ready. Press `Ctrl+D` (or `Ctrl+Z` followed by Enter on Windows) to leave it.

### Building from Source

If no prebuilt binary is available for your platform, or you want the latest development version, or you simply want to modify the interpreter, you can directly build it from source. The source code and the complete build instructions are available in the [project repository](https://github.com/RevengerWizard/teascript).

Teascript is written in portable C99 and has no dependencies other than the C standard library (and possibly some OS provided headers depending platform) so all you need is a C compiler. The whole interpreter, including the standard library, is also available as a single file, `onetea.c`, which can be compiled with one command:

```console
$ cc -O2 -o tea onetea.c -lm
```

`cc` will usually be either `gcc` or `clang`, depending on the platform.

The resulting `tea` executable is exactly the one described in the previous section, and it can be installed in the same way.

### Embedding

Teascript is designed to live inside other programs.

If you want to use it as the scripting language of your own C application, skip ahead to [Part III](/guide/embedding/overview-c-api), which begins with an overview of the C API. You do not have to read Part I and Part II in full first, but you will want to be comfortable with the language itself.

## First Program

Teascript programs are plain text files, encoded in UTF-8.

By convention, source files use the `.tea` extension. To get started, create a file named `hello.tea` containing a single line:

```tea
print("Hello World, Teascript!")
```

Then run it by passing its name to the interpreter:

```console
$ tea hello.tea
Hello World, Teascript!
```

That is a complete program.

The interpreter compiles the file, runs it, and exits. Notice that the program needs no `main` function, no declarations and no boilerplate; a script is simply executed from its first statement to its last.

### The REPL

If you start the interpreter without a file name, it opens an interactive prompt, also known as the REPL (read-eval-print loop). You type a line, Teascript runs it, and you see the result immediately:

```console
$ tea
> print("Hello World, Teascript!")
Hello World, Teascript!
> print(6 * 7)
42
```

The REPL is the quickest way to experiment while working through this Guide.

Most of the short examples in the following chapters can be typed into it directly, so feel free to try variations as you read.

When you are ready to write something longer than a line, move it into a file, as we did with `hello.tea`. A slightly larger program already shows the general flavor of the language; variables are declared with `var`, blocks are enclosed in braces, and strings can embed expressions with `${...}`:

```tea
// squares.tea
function square(n)
{
    return n * n
}

for var i in 1..4
{
    print("${i} squared is ${square(i)}")
}
```

```console
$ tea squares.tea
1 squared is 1
2 squared is 4
3 squared is 9
```

Every piece of this program is explained in the chapters of Part I.

With all of that, you are now ready to start on the Language itself!
