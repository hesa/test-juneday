# Meta information about this chapter

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

## Introduction

Comments are an important part of both source code a programmer reads,
and source code that a programmer produces. We will in this short method
show the various types of comments on a syntactic level. How to write
good comments and what not to comment is a topic for almost a dedicated
course (at least a lecture). In this introductory material, the focus
will then be at the syntax, even if we use comments a lot in our
examples which might or might not be examples of good commenting style.

## Purpose

The purpose is to show the students how to make comments in a source
code file. One reason to put this in the chapters about classes, is that
classes are the things closes to code production in Java (whereas
"objects" for instance are more of an abstract concept). When walking
through the various elements in a Java source code file for a class, we
cannot leave out the fact that often a great deal of the text in the
source code are comments meant for humans.

## Goal

After this chapter, the student shall understand:

- how to write a comment syntactically
  - single line comment
  - multi-line comment (javadoc are shown but not taught)
- that source code is written by and for humans - which is why comments
  are a natural part of it

## Instructions to the teacher

### Common problems

Some students may be intrigued by the javadoc system. Explain that
javadoc is outside the scope of this material but that there are many
good resources available online. Also mention that a good way to learn
how to write javadoc comments is to investigate other people's code and
compare with the generated documentation. The Java API source code is a
great source of inspiration, and our code examples sometimes has online
generated documentation (some of the assignments for instance) generated
from the source code.

Explain to the students that high-level programming languages like Java
was invented in order to make programming easier for humans. They allow
us to express ourselves in a formal language closer to how we think and
speak compared to machine code or assembly languages. So, the code we
write in Java is meant to be understood not only by the compiler, but
also other humans and this is why we include comments. The compiler, of
course, couldn't care less about human language and that's why it will
ignore all comments.

</div>

</div>

# Introduction to Comments and documentation

Imagine going back to classes you wrote some years ago. Or image reading
someone else's classes. It is sometimes hard to understand what the
class does, or at least intends to do. Java provides an easy way to
write comments, which is text not considered as code and therefore
ignored by the compiler. There are two ways to write comments in your
code.

There is a format way you can use when writing comments with which you
can create manuals for classes and packages. See [the javadoc section
of the Java page](Java.md#javadoc).

#### single line

You start a single line comment like this.

``` Java
 
// This is a single line comment
```

Using "//" makes the compiler ignore everything after (and including)
the "//". So the comment "This is a single line comment" is ignored.

Let's illustrate this in a class:

``` Java
 
package org.commenteers;

public class Example{ // Compiler ignores this                                   

    // main method, starting point                                              
    public static void main(String[] args) {
        // Print a welcome message                                              
        System.out.println("Welcome to the example class ... ");
    }

}
```

#### multi line

You start a multi line comment like this.

``` Java
 
/*
```

and end it like this:

``` Java
 
*/
```

A multi line comment looks like this:

``` Java
 
/* 
  This is a multi line comment
   ... bla bla
*/
```

Using "/\*" and "\*/" makes the compiler ignore everything between (and
including). So the comment "This is a multi line comment ... bla bla" is
ignored by the compiler.

Let's illustrate this in a class:

``` Java
 
package org.commenteers;

/*                                                                              
  This class is just a simple example                                           
  on how to comment code in Java                                                
                                                                                
 */

public class Example{ // Compiler ignores this                                   

    // main method, starting point                                              
    public static void main(String[] args) {
        // Print a welcome message                                              
        System.out.println("Welcome to the example class ... ");
    }

}
```

## Chapters about classes

Here are the chapters about classes in this book, so that you can keep a
check on your progress:

- [Chapter:Classes\_-\_Introduction](Chapter_Classes\_-\_Introduction.md)
  - [Chapter:Classes\_-\_Introduction\_-\_Exercises](Chapter_Classes\_-\_Introduction\_-\_Exercises.md)
- [Chapter:Classes\_-\_Declaration](Chapter_Classes\_-\_Declaration.md)
  - [Chapter:Classes\_-\_Declaration\_-\_Exercises](Chapter_Classes\_-\_Declaration\_-\_Exercises.md)
- [Chapter:Classes\_-\_Packages](Chapter_Classes\_-\_Packages.md)
  - [Chapter:Classes\_-\_Packages\_-\_Exercises](Chapter_Classes\_-\_Packages\_-\_Exercises.md)
- [Chapter:Classes\_-\_main](Chapter_Classes\_-\_main.md)
  - [Chapter:Classes\_-\_main\_-\_Exercises](Chapter_Classes\_-\_main\_-\_Exercises.md)
- **[Chapter:Classes\_-\_Commenting_code](Chapter_Classes\_-\_Commenting_code.md)**
  « you are here!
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

## Videos and slides

[Java Classes Comments (Full
playlist)](https://vimeo.com/couchmode/channels/1397634) \| [Java -
Classes - Comments](https://vimeo.com/284909896) \| [Classes - Comments
(pdf)](\_Media_Classes\_-\_Comments.pdf.md)

## Further reading

- [Oracle - Tutorial -
  Comments](https://docs.oracle.com/javase/tutorial/getStarted/application/index.html#COMMENTS)
- [Google Java Style
  Guide](https://google.github.io/styleguide/javaguide.html#s4.8.6-comments)
- [Oracle - How to Write Doc Comments for the Javadoc
  Tool](http://www.oracle.com/technetwork/articles/java/index-137868.html)
- [Wikipedia on Java
  classes](https://en.wikipedia.org/wiki/Java_class_file)
- [Wikipedia - Comparison of programming languages -
  comments](https://en.wikipedia.org/wiki/Comparison_of_programming_languages_(syntax)#Comments)
- [Oracle - (old) - Code convention -
  Comments](http://www.oracle.com/technetwork/java/codeconventions-141999.html)

## Where to go next

Next page has exercises for this chapter:
[Classes\_-\_Commenting_code\_-\_Exercises](Chapter_Classes\_-\_Commenting_code\_-\_Exercises.md)

[« Previous](Chapter_Classes\_-\_main\_-\_Exercises.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_Commenting_code\_-\_Exercises.md)
