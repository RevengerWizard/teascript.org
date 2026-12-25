---
title: v0.1.0 Release
date: 2026-12-25
author: Valentin
---

Hey all, and Merry Christmas! 🎄

Teascript v0.1.0 is here, and it's the very first _official_ release of the language.

Technically, it's been almost 4 whole years since my first commit to Teascript's repository. In retrospect, time has really flown by quite fast.

It is still far from a v1.0, but what is currently included is functional and stable to use today.

Development has been on mood between partially inactive and mostly active, and I can't promise how the future will be, but I have a lot of things and ideas to explore and try, so stay tuned!

What follows is a list of salient points and quirks of the current design:

#### Basics
- Variables declared with `var` or `const`; undefined references are compile-time errors.
- There is a single number type, a double precision float; bitwise operators work on 32-bit unsigned integers.
- Blocks always require braces, conditions do not require parentheses.

#### Control Flow
- There are `if`, `while`, `do`/`while` and `for`, both in its three-clause (generic) and `for`-`in` (iterative) forms.
- Each iteration of a three-clause `for` gets its own copy of the loop variable; fresh closures are captured on each iteration.
- `switch` accepts multiple values per single `case`, and never fall through; requires a block

#### Data
- Strings are immutable sequences of bytes; interpolation!
- Lists are 0-indexed (of course) and can be sliced, unpacked and spread with `...`.
- Map entries are always accessed by indexing, `map[key]`; never as attributes.
- Ranges, such as `0..10`, exclude their end and accept a step.
- `Buffer` to build long strings more efficiently.

#### Functions & Classes
- First class functions; closures, default parameters, variadic parameters and short-form arrow syntax.
- Strict arity checks of arguments.
- Single inheritance for classes; getters, setters, static methods and operator overloading.
- Built-in types behave as objects (not all of them), with their own methods; their classes cannot be inherited from.

#### Errors
- Raise errors with `error`, protect calls (catch) using `pcall`:
```tea
var res = pcall(() => error('Too hot!'))

print(res[0])    // false
print(res[1])
```

#### Modules & Embedding
- Each file is a module; explicit exports per declaration.
- Built-in modules: `math`, `io`, `os`, `random`, `sys`, `time`, `utf8` and `debug`.
- The release also bundles `ffi`, to call into C libraries, and `sqlite3`.
- C API allows embedding Teascript inside other programs.

## Looking Ahead

There's so much more to explore!

To give you a few examples and directions:

- Fibers (coroutines)
- Register based bytecode and VM
- More bundled standard library modules
- Typed (non-growable) arrays
- Sets, views (?), ordered maps, Object (proxy object)
- Hot-reload of modules and modules cache
- Labeled `break`s inside inside loops and `switch`

Many of these are currently still points in my todo list or just ideas.

More to come.

Stay safe.
