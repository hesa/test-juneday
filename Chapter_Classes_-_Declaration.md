# Meta information about this chapter (TODO)

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

## Introduction

There are many "chapters" about classes in this course material, this
being the first one. The following chapters will focus on various parts
of the class source code file and other aspects of classes in more
detail, and this chapter and lecture should be seen as an introduction
to the chapters which follow.

## Purpose

Make the student prepared to what the next chapters on classes will look
at, by giving a short overview of the various parts in a Java class
declaration in a source code file.

## Goal

After this chapter, the student shall be prepared for the next chapters
on classes, having a basic idea of the various parts of a source code
file declaring a class.

## Instructions to the teacher

### Common problems

Don't go into too much details when running through this lecture. It is
meant as a preparation and motivation for the next chapters about
classes. The next chapters will have enough details about various topics
related to classes.

</div>

</div>

## Introduction to class declaration

In the previous chapter we introduced objects and classes so we should
all have a basic idea of what objects and classes are.

The chapters on classes deals with the components of a class and the
source code layout for a class declaration. What parts constitutes a
class? Before we answer that, we start by looking at what are the parts
of a class as defined in a source code file. A Java class definition in
a source code file *can* contain the following elements:

- A package declaration - declares logical association expressed as a
  package (which corresponds to the path to the class file)
- import statements (if needed)
- The actual class declaration with the class name and the start of the
  block of code for the class
- The variables needed to keep the state of objects created from this
  class (instance variables)
- The variables common to all instances created from this class (static
  variables)
- The constructor(s) providing means to create instances from this class
- The methods of instances of this class - what objects of this class
  can do
- The methods which exist independently from instances of this class
  (methods which don't involve instances of this class)
- Nested and inner classes - a class definition can actually contain
  other classes - this is outside of the scope for this book
- Initializers - you can actually put blocks of code directly in the
  class body - this is outside of the scope for this book

We'll discuss these components one by one, in the chapters on Classes.
Note that the last two components are only included here in order for us
to be more complete. We don't want to hide these components for you, but
we will not go into any details about the use of them in the scope of
this book.

## Chapters about classes

Here are the chapters about classes in this book, so that you can keep
check on your progress:

- [Chapter:Classes\_-\_Introduction](Chapter_Classes\_-\_Introduction.md)
  - [Chapter:Classes\_-\_Introduction\_-\_Exercises](Chapter_Classes\_-\_Introduction\_-\_Exercises.md)
- **[Chapter:Classes\_-\_Declaration](Chapter_Classes\_-\_Declaration.md)**
  « you are here!
  - [Chapter:Classes\_-\_Declaration\_-\_Exercises](Chapter_Classes\_-\_Declaration\_-\_Exercises.md)
- [Chapter:Classes\_-\_Packages](Chapter_Classes\_-\_Packages.md)
  - [Chapter:Classes\_-\_Packages\_-\_Exercises](Chapter_Classes\_-\_Packages\_-\_Exercises.md)
- [Chapter:Classes\_-\_main](Chapter_Classes\_-\_main.md)
  - [Chapter:Classes\_-\_main\_-\_Exercises](Chapter_Classes\_-\_main\_-\_Exercises.md)
- [Chapter:Classes\_-\_Commenting_code](Chapter_Classes\_-\_Commenting_code.md)
  - [Chapter:Classes\_-\_Commenting_code\_-\_Exercises](Chapter_Classes\_-\_Commenting_code\_-\_Exercises.md)
- [Chapter:Classes\_-\_Declaring_variables](Chapter_Classes\_-\_Declaring_variables.md)
  - [Chapter:Classes\_-\_Declaring_variables\_-\_Exercises](Chapter_Classes\_-\_Declaring_variables\_-\_Exercises.md)
- [Chapter:Classes\_-\_Defining_constructors](Chapter_Classes\_-\_Defining_constructors.md)
  - [Chapter:Classes\_-\_Defining_constructors\_-\_Exercises](Chapter_Classes\_-\_Defining_constructors\_-\_Exercises.md)
- [Chapter:Classes\_-\_Defining_methods](Chapter_Classes\_-\_Defining_methods.md)
  - [Chapter:Classes\_-\_Defining_methods\_-\_Exercises](Chapter_Classes\_-\_Defining_methods\_-\_Exercises.md)
- [Chapter:Classes\_-\_Static_members](Chapter_Classes\_-\_Static_members.md)
  - [Chapter:Classes\_-\_Static_members\_-\_Exercises](Chapter_Classes\_-\_Static_members\_-\_Exercises.md)
- [Chapter:Classes\_-\_final_members](Chapter_Classes\_-\_final_members.md)
  - [Chapter:Classes\_-\_final_members\_-\_Exercises](Chapter_Classes\_-\_final_members\_-\_Exercises.md)
- [Chapter:Classes\_-\_Using_packages](Chapter_Classes\_-\_Using_packages.md)
  - [Chapter:Classes\_-\_Using_packages\_-\_Exercises](Chapter_Classes\_-\_Using_packages\_-\_Exercises.md)
- [Chapter:Classes\_-\_Testing_your_classes](Chapter_Classes\_-\_Testing_your_classes.md)
  - [Chapter:Classes\_-\_Testing_your_classes\_-\_Exercises](Chapter_Classes\_-\_Testing_your_classes\_-\_Exercises.md)
- [Chapter:Classes\_-\_Using_your_classes](Chapter_Classes\_-\_Using_your_classes.md)
  - [Chapter:Classes\_-\_Using_your_classes\_-\_Exercises](Chapter_Classes\_-\_Using_your_classes\_-\_Exercises.md)
- [Chapter:Classes\_-\_API_source_code](Chapter_Classes\_-\_API_source_code.md)
  - [Chapter:Classes\_-\_API_source_code\_-\_Exercises](Chapter_Classes\_-\_API_source_code\_-\_Exercises.md)
- [Chapter:Classes\_-\_Other_keywords](Chapter_Classes\_-\_Other_keywords.md)
  - [Chapter:Classes\_-\_Other_keywords\_-\_Exercises](Chapter_Classes\_-\_Other_keywords\_-\_Exercises.md)
- [Chapter:Classes\_-\_Strings_are_immutable](Chapter_Classes\_-\_Strings_are_immutable.md)
  - [Chapter:Classes\_-\_Strings_are_immutable\_-\_Exercises](Chapter_Classes\_-\_Strings_are_immutable\_-\_Exercises.md)

# Links

## Slides and videos

[Java Classes Declaration intro (Full
playlist)](https://vimeo.com/couchmode/channels/1397632) \| [Java -
Classes - Declaration intro (video)](https://vimeo.com/284910359) \|
[Classes - Declaration - Intro
(pdf)](\_Media_Classes\_-\_Declaration.pdf.md)

## Further reading

- [Oracle's tutorial section on
  Classes](https://docs.oracle.com/javase/tutorial/java/javaOO/classes.html)
- [Wikipedia on Java
  classes](https://en.wikipedia.org/wiki/Java_class_file)
- [Oracle's tutorial section on
  Packages](https://docs.oracle.com/javase/tutorial/java/concepts/package.html)
- [Wikipedia on Java
  packages](https://en.wikipedia.org/wiki/Java_package)

## Where to go next

Next page has the exercises for this chapter (if any):
[Classes\_-\_Declaration\_-\_Exercises](Chapter_Classes\_-\_Declaration\_-\_Exercises.md)

[« Previous](Chapter_Classes\_-\_Introduction\_-\_Exercises.md) •
[Book TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_Declaration\_-\_Exercises.md)
