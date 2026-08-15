# mereo

| | |
| --- | --- |
| **Paradigm** | Imperative, structured, function-free |
| **Designed by** | Rino Andre Johnsen |
| **Made by** | Claude Opus 5 (Anthropic) |
| **Current version** | 0.1 |
| **Typing discipline** | Values untyped; memory accesses typed |
| **Memory management** | Static and stack only; scope-derived release |
| **Platform** | Linux on x86-64 |
| **Implementation language** | Python (`mereoc`, transpiling to C) |
| **Influenced by** | C, C++, Lua, Ada |
| **License** | Boost Software License 1.0 |
| **Filename extension** | `.mereo` |

**mereo** is a systems programming language for Linux that compiles to
**freestanding** binaries — programs that make system calls directly and link
against no C library, no runtime, no allocator and no garbage collector. Its
implementation, `mereoc`, is a transpiler that emits C, which is then compiled
by an ordinary C compiler. A complete "hello world" builds to a 784-byte static
executable.

The language is distinguished by three decisions. It has **no functions**: reuse
is by *splicing* a template into each use site, so there is no call, no return
and no stack frame, and consequently no recursion or indirect dispatch.
Lifetimes are **derived rather than registered**: a resource is released when
its scope ends, on every path out including a failed check or an interrupt, and
because acquisition is statically known the cleanup requires no drop flags and
no unwinder. Failure is **not a value**: a program states what must be true with
`ensure`, and the cleanup, the exit status and the diagnostic written to
standard error are all derived from it, so a non-zero exit status has exactly
one meaning.

mereo is at version 0.1, designed by Rino Andre Johnsen and written by Claude
Opus. Its two
libraries — one for
computation, one for system calls — total roughly 1,900 lines, and the reference
implementation is checked against external oracles rather than against itself:
system call numbers against the kernel's own headers, resource release order
against equivalent C++ binaries under `strace`, and the generated machine code
against hand-written freestanding C.

## Etymology

The name comes from **mereology**, the study of part–whole relationships, from
Greek *μέρος* (*méros*), "part". The project began under the working name
Mereology-Oriented Programming, whose first-order principle was that everything
is a part and that programs are built by fusing smaller parts into larger
wholes.

Little of that formal apparatus survives in the language as it now stands, but
the idea it was named for does: the **scope** is mereo's part, a named region
that owns what it holds and releases it on the way out, and every other
construct — a loop, a branch road, a template, the program itself — is one.
