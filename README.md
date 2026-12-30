Programming Abstractions in C: A Second Course in Computer Science
======================================

**English** | [Italiano](README.it.md)

## About this repository

<img src="images/cover.jpg" alt="Cover of Programming Abstractions in C by Eric S. Roberts" width="200" align="right">

This is a fork of [mblair/roberts_abstractions](https://github.com/mblair/roberts_abstractions): the notes and exercises that Matt Blair wrote in October 2010 while reading *Programming Abstractions in C: A Second Course in Computer Science* by Eric S. Roberts, together with the book's library. The work stops at the beginning of chapter 2; the original README, below, describes the state it was left in.

What the repository contains:

- `book_code/`: the `cslib` library distributed with the book, by Eric Roberts (version 3.1 according to its `VERSION` file), in the Unix/X Windows implementation: the folder `unix-xwindows` has 25 files, with `genlib`, `simpio`, `strlib`, `random`, `exception`, the graphics library for X11 and a `Makefile` that builds `cslib.a`. The `Makefile` was changed by the author of the repository to compile with `clang`.
- `roberts_clang`: a shell script that replaces the book's `gccx` wrapper. It compiles a program with `clang` and links it with `cslib.a`, `-lX11` and `-lm`. The path of the library is written in the script as an absolute path on the author's machine, so it has to be edited before use.
- `ch1/as_i_read/`: 10 small C programs written while reading chapter 1.
- `ch1/exercises/`: the solutions to 12 exercises of chapter 1 (`ex1.c` to `ex12.c`).
- `ch1/review_questions.md`: the answers to the 29 review questions of chapter 1.
- `ch2/as_i_read/`: one program on enumerated types (`enums.c`).

The original README says how to build: run `make` in `book_code/unix-xwindows` first, then compile the examples with `roberts_clang`.

Build check (29 December 2026, MinGW gcc 15.2 on Windows, where clang and X11 are not installed). `cslib.a` cannot be built on that machine: `xdisplay.c` needs the X11 headers and `xmanager.c` uses Unix system calls. The other eight library sources (`genlib`, `exception`, `strlib`, `simpio`, `random`, `glibrary`, `graphics`, `xcompat`) compile with `gcc -std=gnu89`; with the default standard of gcc 15 (C23) `genlib.h` does not compile, because `bool` is now a keyword. All 23 programs of `ch1` and `ch2` compile, link and run, the two that use the library being linked with `genlib` and `simpio`. For this, the `#include` lines of `ch1/as_i_read/powertab.c` and `ch1/as_i_read/simple_io.c` were corrected in this fork from `../book_code/...` to `../../book_code/...`: they had not been updated when the files were moved into `as_i_read`. The `Makefile` and `roberts_clang` were not run.

Real runs of some of those programs (30 December 2026, the executables of the check above):

| | |
|---|---|
| <img src="images/ch1-exercises.png" alt="Console output of four chapter 1 exercises: reversing the digits of a number, the perfect numbers, the prime factors of a number, a number written in words" width="380"><br>Four exercises of chapter 1: `ex6.c` (digits reversed), `ex7.c` (perfect numbers), `ex8.c` (prime factors) and `ex12.c` (a number in words; "fourty" is how the source spells it) | <img src="images/ch1-powertab.png" alt="Console output of powertab.c: a table of the squares and of the powers of two" width="380"><br>`ch1/as_i_read/powertab.c`, one of the two programs that use the book's library: table of N squared and of 2 to the N (cut at N = 12) |

The cover is a small reproduction, shown only to identify the book; it belongs to its publisher.

---

Intro
-----
I'm reading Eric S. Roberts' [Programming Abstractions in C: A Second Course in Computer Science](http://www-cs-faculty.stanford.edu/~eroberts/books/ProgrammingAbstractionsInC/). Yea, I know, I've barely started [two](a_book_on_c) [other](c_aiwaa) C books. But my [CSE214](http://www.cs.sunysb.edu/~cse214/) class has taught me one thing: Java is not a language with which to learn data structures & algorithms. Even [cperciva](http://news.ycombinator.com/item?id=1748572) thinks so!

Hacking
-------
In order for the code samples to work, you need to run `make` in the `book_code/unix-xwindows` directory first. I'm using [Clang 2.8](http://clang.llvm.org/), so I've modified the book's original Makefile accordingly and have rewritten Roberts' gccx wrapper script, now called `roberts_clang`. Symlink that into `/usr/local/bin` (or somewhere else that's in your PATH) and you're set.

Progress
--------
I'm currently on page 39 (out of the 743 that I plan to read; Chapter 17, 'Looking Ahead to Java', is getting skipped). I'll be writing chapter notes on my [blog, once it's set up](http://matthewblair.net).
