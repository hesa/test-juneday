## Meta information about this chapter

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

### Introduction

Having a development environment is crucial when developing. This
chapters tells you how to install a [shell](shell.md), a [C
compiler](C.md#gcc) and an [editor](editor.md).

### Purpose

Make sure every student have a development environment setup.

### Goal

No educational goals.

### Instructions to the teacher

#### Common problems

It is very important that all students complete this chapter in due
time, since the rest of the chapters requires that the tools are in
place (and all examples are using these tools). Also, this book is based
on exercises and without a functional environment the students won't be
able to do the exercises.

It is common for students using windows to get confused by Window's
default setting "hide extension for known file types". It is good to
turn that option off, so that extensions are always shown. This will
hopefully avoid situations such as students ending up with file names
such as "hello.c.txt" while seeing only "hello.c".

Also, we recommend using a text editor such as Atom (since we don't
teach IDEs and we definitely don't want to promote using notepad!). When
we installed the Atom editor, again, the installer didn't set the PATH
to the editor and it was actually some work to figure out where it was
installed...

</div>

</div>

## Chapter videos

No videos specifically for this chapter. The sections conatin links to
pages which in some cases include links to videos.

## Your environment

Your environment for the Programming with [C](C.md) programming book
consists of these parts:

- Terminal environment with a [Shell](Shell.md) (e.g.
  [Cygwin](Cygwin.md) and [bash](bash.md))
  - [Install bash](Using_bash.md#Install) and
  - [Install additional
    software](Using_bash.md#Install_additional_software)
- Editor - e.g. Atom - a text editor for writing programs and text
  - [Install Atom](Editor.md#Atom_editor)
  - For advanced users with a developing background and experience from
    using the command line in UNIX-like environments, we recommend emacs
    or vim (probably not a good idea for beginners).

<!-- -->

- Additional software (see below)
  - gcc (GNU Compiler Collection) and other tools are included in the
    "Additional software" (see below)

### Videos

- Install GCC on Windows10 using cygwin (manually):
  [(eng)](https://vimeo.com/188975929) (not needed if you've followed
  the instructions above)
- Navigate through directories using [ls](ls.md), [cd](cd.md) and
  [pwd](pwd.md) and create and remove directories and files using
  [mkdir](mkdir.md), [rmdir](rmdir.md) and [rm](rm.md)
  [(eng)](https://vimeo.com/172745629)

# Questions and Answers

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

Q: “You have chosen to use a terminal and this bash shell thing,
throughout the course. What’s the reasoning behind that? Aren’t there
any fancier tools for programming in C?”  
A: We don’t know about fancy, but we have some reasons behind choosing
command line (a terminal window where you enter commands interpreted by
a shell like ‘bash’) together with a texteditor as the programming
environment and tools. First, learning a shell like bash is a very
useful skill when working with programming and with computers in
general. Being confident about using the shell and terminal let’s you
learn about the file system, files, the standard streams for output and
input, paths, and some environment variables like the PATH variable. The
environment for the command line we have chosen (bash or bash via
Cygwin) is the standard command line interface for UNIX, GNU/Linux and
Mac OS. Being familiar with the bash shell (command interpreter) will
prepare you for working with servers and other systems that are running
quite a few different operating environments. Also, since we expect all
students to run and use bash inside a terminal, all the examples will
look the same and we don’t have to provide examples for three (or more)
different types of systems.

Q: “So the practice of programming is basically these activities:
Edit/save, compile, run?”  
A: Yes! However, typically you first analyse what your program should
do, what restraints are there and what requirement exist. Then you model
the things your programming is managing and lastly you write code to
implement how the program will use the things in order to perform the
task which the program is there to do. When the actual coding has
started, there is typically a cycle of “edit-change, compile, run” which
is repeated until you have a functional program. On top of this, it is
very common that the programmer also documents the code that is written
(so other programmers later can understand how the program and code
works) and sometimes even writes a more high-level documentation of the
system and even a manual.

The analyses and design are material for a later course and will not be
the focus of this course. Writing documentation will be touched upon and
that too is something for later courses.

</div>

</div>

# Chapter Links

Our [C FAQ](C_FAQ.md)

## Books this chapter is a part of

### Programming with C book

[Book TOC](Programming_with_C.md#Chapters) \| [previous
chapter](Chapter_Programming_introduction.md) \| [next
chapter](Chapter_Programming_in_C.md)

<a href="Category:Chapter" class="wikilink"
title="Category:Chapter">Category:Chapter</a>
