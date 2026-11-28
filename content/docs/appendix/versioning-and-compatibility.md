---
title: Versioning and Compatibility
number: B.
weight: 2200
---

This appendix defines how Teascript releases are numbered, which parts of Teascript a version number covers, and what a program or host application may rely on when it moves from one release to another.

## Version Numbers

A release is identified by a version number `MAJOR.MINOR.PATCH`, following a format similarly to [Semantic Versioning](https://semver.org). The three numbers are non-negative integers, compared numerically, field by field. The number identifies the _whole_ release; the language, the bundled standard library and the C API are not versioned separately. A release is published as the tag `vMAJOR.MINOR.PATCH`.

The version is available to programs and to host applications from the C API header `tea.h`, as `TEA_VERSION_MAJOR`, `TEA_VERSION_MINOR` and `TEA_VERSION_PATCH`. The version of the bytecode is separate, see [Bytecode Version](#bytecode-version).

## Compatibility Surfaces

A change can break three different kinds of users, and a version number promises something different to each. These are the **compatibility surfaces**:

| Surface | What it comprises | Who depends on it |
| --- | --- | --- |
| **Source** | The syntax and semantics of the language, and the behavior of the standard modules and of the predefined globals | Authors of Teascript programs |
| **C API** | The declarations, signature and documented behavior of `tea.h` | Authors of host applications and native extension modules |
| **Bytecode** | The opcodes and the layout of dumped chunks | Anyone who stores or distributes precompiled code |

A change is _breaking_ for a surface if a program, host or file that worked correctly on the previous release no longer does. A change is **additive** if it only adds something that previously did not exist (new syntax that was a compile-time error before, a new standard function, a new C API function) and so cannot change the behavior of a program that was valid before.

The following are **not** part of any surface, and may change in any release:

- the wording and layout of error messages and diagnostics (see [The Error Value](docs/language-specification/error-model#the-error-value)); a program must not depend on them
- every behavior that this specification calls unspecified, undefined or implementation defined, including the implementation limits
- performance, memory consumption, and the timing of garbage collection
- anything not declared in the C API `tea.h` header (internal headers, functions, representations)

## Release Rules

### Before 1.0

While the major number is `0`, the language is under development and anything may change at any release, as Semantic Versioning permits. Teascript uses this room in a fixed capacity:

| Release | May break | Guarantee |
| --- | --- | --- |
| `0.Y.0` -> `0.(Y + 1).0` (minor) | source, C API and bytecode | none beyond the changelog |
| `0.Y.Z` -> `0.Y.(Z + 1)` (patch) | nothing | source, C API and bytecode stay compatible |

Within one `0.Y` line, a patch release is interchangeable with the others; it contains fixes, and may contain additive changes, but never breaks a surface. The version `0.0.0` denotes a development state that has not been released.

### From 1.0

From `1.0.0` on, the numbers have their Semantic Versioning meaning:

| Release | May contain | Guarantee |
| --- | --- | --- |
| major | breaking changes to source or to the C API | none across the boundary |
| minor | additive changes | programs and hosts that worked on an earlier release of the same major continue to work |
| patch | fixes only | no change to any surface |

A change that corrects a behavior to agree with this specification is a fix, even if a program relied on the old behavior. A change to the specification that alters the defined behavior is a change to the language and follows the rules above.

Bytecode is not covered by this guarantee, see [Bytecode Version](#bytecode-version).

## Bytecode version

Pre-compiled chunks (see [Candidates](language-specification/module-system#candidates) and [Source Encoding](language-specification/lexical-structure#source-encoding))) carry a **bytecode version** in their header. It is a single integer, `TEA_BYTECODE_VERSION`, with its own numbering independent of the release number:

- it is increased by one for _any_ change to the opcodes or to the layout of dumped chunks, including a change that appears compatible
- it is not decreased, and a value is never reused for a different format
- a loader accepts a chunk only if the chunk's bytecode version is equal to its own; otherwise the chunk is rejected with an error and no part of it is run

Bytecode is _unstable_ by design. No compatibility is promised between releases with different bytecode versions, in any phase of the numbering, and a precompiled chunk is valid only for the releases that share its bytecode version. Since the version check is only a safety net, pre-compiled chunks should be treated as a cache that is rebuilt from source, and **source is the form in which programs are kept and distributed**.

A release that differs from the previous one only in the patch number has the same bytecode version, in every phase of the numbering.

## Deprecation

From `1.0.0`, a feature of the source or of the C API is removed only in a major release, and only after it has been _deprecated_ for at least one earlier minor release. Deprecation is announced in the changelog and in the documentation of the feature, and does not change its behavior. Before `1.0`, a feature may be removed in any minor release, and deprecation is given when practical.

## The Changelog

Every release is accompanied by a changelog that lists, grouped as **Added**, **Changed**, **Deprecated**, **Removed** and **Fixed**, each change visible to a user of one of the surfaces. The groups correspond to the questions in [Deciding the Number](#deciding-the-number):

| Group | Effect on the number |
| --- | --- |
| Removed, or a breaking Changed | breaking (minor before 1.0, major from 1.0) |
| Added | additive (patch before 1.0, minor from 1.0) |
| Fixed only | patch |

## Reaching 1.0

The version `1.0.0` is a promise of stability and is published when the following criteria are eventually, hopefully, met:

- this specification is complete, and the implementation agrees with it
- no known defect affects the correctness of valid programs
- the names and signatures of `tea.h` have been reviewed, since from `1.0` they can no longer be renamed in a minor release
- the standard modules have been reviewed in the same way

Releases of the `0.Y` lines are published before that point so that the release process can be exercised and so that users can rely on a tagged, usable version.
