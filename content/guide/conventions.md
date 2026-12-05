---
title: Conventions
weight: 40
toc: true
---

Before diving in, this short page explains how the Guide looks and reads, so that nothing in the chapters ahead comes as a surprise.

## Code

Teascript code appears in blocks like the one here below. When a block is a complete file, its first line is a comment with the file name:

```tea
// hello.tea
print("Hello World, Teascript!")
```

Examples made of several files give each file its own name, with folders as part of it. A block without a file name is just a fragment, and `// ...` inside it stands for code left out for brevity.

Terminal sessions are shown as `console` blocks. Lines starting with `$` are commands you type, without the `$` itself. Anything else is output:

```console
$ tea hello.tea
Hello World, Teascript!
```

Sessions in the REPL work the same way, but with `>` as the prompt:

```console
> print(6 * 7)
42
```

Short examples that show a single idea usually use the REPL, so you can type them as you read. Longer examples are written as files.

C code is shown in its own blocks, and is only found in [Part III](/guide/embedding/overview-c-api):

```c
#include "tea.h"
```

## Text

- `Monospaced text` is code: a keyword, a name, a file name, or something you type.
- _Italic text_ marks a new term the first time it is explained.
- **Bold text** is used for emphasis.

Functions and methods are written with parentheses, like `print()`, while attributes and properties are written without them, like `buf.len`.

## Terminology

In many languages, words such as _attribute_, _property_ and _field_ are used loosely, and often as synonyms. In Teascript each of them names a different thing, and the Guide uses them consistently. This is especially important because the same dot syntax, `a.b`, can reach several of them. These are the terms that appear most often.

#### Values
- **Value** - a piece of data that a program manipulates, such as a number, a string or a list.
- **Type** - the kind of a value, such as `number` or `string`. Types belong to values, not to variables.
- **Object** - an instance of a class, or a userdata.

#### Storage
- **Attribute** - named part of an object, created by assignment. Only objects have attributes.
- **Property** - a computed attribute, composed of a _getter_ and/or a _setter_. It stores nothing, and looks like an attribute from the outside.
- **Field** - key-value entry of a map, reached by its key. Only maps have fields.
- **Entry** - a key and its value taken together, as one element of a map.
- **Item** - positional element of a list.

#### Code
- **Method** - function declared inside a class, which runs on behalf of an object.
- **Invoke** - method call through an object, `object.method()`.
- **Meta method** - special named method, automatically invoked in response to a construct of the language.
- **Parameter** - a name in a function declaration.
- **Argument** - value given to a function call.
- **Bytecode** - the compact binary form into which source code is translated before it is run.
- **VM** - the virtual machine, which executes bytecode.

#### Embedding
- **State** - one independent interpreter instance.
- **Host** - the program, written in C, in which Teascript is embedded.

## Examples are Meant to be Run

Every example in this Guide is meant to work as written. You will learn far more by typing them in and changing them than by just reading, so experiment freely.

If an example does not behave as described, it might be a bug in the Guide, and a report to the [project repository](TODO-REPO-URL) is highly appreciated.

You shall continue to [Getting Started](/guide/getting-started).
