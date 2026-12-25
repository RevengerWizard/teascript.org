---
title: Hello Teascript!
date: 2025-01-07
author: Valentin
---

Hello, everyone!

This very first article of the blog is a general introduction to Teascript, if one could call it that.

It all started back on _January 22, 2022_.

I'm using the very first [commit date](https://github.com/RevengerWizard/teascript/commit/c35747bc8280b1d11c7947a08778ac389cb7620f) of Teascript's repository since it is verifiable.

You may have stumbled upon this article casually, and arrived at teascript.org randomly, either through me or some other external source.

This project is very much personal in nature, but as I've iterated on it with time it has become at least in mind something more, one could say a separate entity of its own, maybe to be shared with others.

The scope of this article in particular is to provide a very first look to the language, straying as much as possible from referencing other programming languages or personal history of the project and author (myself) of the language itself.

## What is Teascript

You may be asking what exactly is Teascript, and why should I even care about it?

After all, there are many many other similar languages to it, big and small, lesser and better known.

Teascript is a little scripting language thought to be used primarily for embedding purposes inside other programs and applications, but also for standalone usage, be it utility scripts, small one-off running programs and much more.

It's very dynamic, allowing you to change the type of a variable, attribute or field at any time during the execution of the program.

It is, however, very strict in other parts of the design.

For example, you _must_ declare a variable before being able to reference it:

```tea
var hello = 'Salut!'
print(hello)
```

Each `.tea` Teascript file implicitly represents a language module, all declarations are private by default and must be explicitly exported to be imported into other Teascript modules.

Re-declarations are _not_ allowed, and the list of globals must be determined _before_ a program is parsed and its bytecode is executed. This feature allows the language to resolve all variable declarations within a certain module at compile time. However, this does not include variables being imported from other external modules.

This is just a very small subset of the features that the language offers, and all details can be explored through the website pages.

## The Name

As for the name itself, Teascript, I had it in mind way before working on the language.

It also helped the fact that at that time, 2022, there were no notable active project repositories online referencing the name. Naturally, there were still some from the past, most of them written in JS and abandoned.

I'm unable to protect in any way or form the name "Teascript" itself from being used in other projects.

In such judgement, however, I orient myself with the rule of "the oldest and still active project".

And, after all, you're reading this blog article from [teascript.org](https://teascript.org).

## The Spirit of Teascript

I mentioned what I call the _spirit_ of Teascript, and what do I mean by that?

I consider the spirit to be the nature and characteristics regarding the language that must remain immutable with the passage of time. Many things change, and to maintain a stable and growing language it _must not_ radically change.

The runtime and features of the language interpreter must remain small.

All data structures or complex implementations which have no reason to be included in the core runtime must be implemented separately and imported on a need to use basis.

The interpreter and VM, however, still expose a small set of types and values embedded and used directly inside the runtime itself.

To interact with the host OS and system the runtime still needs various functionalities provided by such host. Such features, while still part of the interpreter runtime, can still be easily disabled and/or excluded from any variations necessary to a certain program application.

The official executable `tea` and its bundled standard library, modules and scripts, released on each new version of Teascript, contains by default all the functionalities provided by the implementation.

We welcome the addition of bundled standard library modules that aid in the usage of Teascript code.

Libraries are essential for the development of a nice and useful language ecosystem.

We very much welcome external independent implementations, however, such implementations must abide by the syntax and semantics of the language. Any departure from these aspects should then be considered as an entirely separate language, and must not bear the name "Teascript".

Furthermore, none of this means that Teascript is meant to stand still.

The spirit is what allows it to move, by giving a measure against which every new idea and feature can be weighted in or out.

## The Future of Teascript

I very much cannot predict the future.

What can be controlled is the size and scope of the language.

A new feature should not be added just because it is possible to add it, or because it would be convenient in one very particular case. It has to earn its place, since whatever enters the core of the language is destined to be harder to take out once integrated.

These considerations do not leave Teascript without any room to grow.

Rather, they are to be taken as guardrails, to guide the scope, design and improve the language itself and the overall ecosystem around the interpreter and its runtime.

The implementation can become faster, leaner and more robust, error messages cleaner, documentation more complete.

New needs can very often be answered by a module or library, leaving the core as it is.

---

My only hope is for Teascript to be useful to at least somebody, to keep it small, dynamic, and simple as it is.

Thank you for reading.
