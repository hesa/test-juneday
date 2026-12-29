# Meta information about this chapter

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

## Purpose

The purpose of this chapter, is to introduce the online Java API
documentation. Without the documentation of the fairly huge API which
comes with the SDK, it would be impossible to work as a Java programmer.
The sheer amount of classes makes it impossible to remember what classes
exists and what they consist of.

Introducing the online documentation at this early stage in the course
material makes students used to looking up classes and their use, even
before the students know how to write classes on their own.

We think that using the online API documentation also works as a
compromise when teaching about objects before teaching about classes and
how to write them. Having the huge API with prefab well-documented
classes, allows us to create and use objects without having to know how
to write classes!

We can now talk about constructors of a class, or methods of a class,
without knowing the details of what the code for a constructor or method
looks like.

## Goals

- Creating a habit of the student to look at the documentation and
  understand how to read it
- Giving the student a basic understanding of packages - by looking at
  some basic packages in the Java API
- Making the student understand that you can't know everything about
  every class, but documentation solves that problem

## Instructions to the teacher

### Common problems related to this chapter

As usual, beware that talking about classes before the student knows
what the source code of a class looks like might be a challenge. You can
motivate this by explaining that the only thing you need to know about a
class, in order to use and object of that class, is the public API of
the class - that is, what public constructors, variables and methods
exist. With a well documented class, like `java.lang.String`, there is
no need to look at the source code, neither in order to find out that
there is a `charAt()` method, nor how to use it.

This is also a good opportunity to bring up the difference between the
roll of the API programmer (those who wrote e.g. String) and the role of
an application programmer (the ones writing programs using Strings).

</div>

</div>

# The Java API online documentation

You might (rightfully) wonder how we could know what classes exist in
the Java API and, perhaps even more so, how we knew what constructors
and instance methods existed in those classes. The answer is, that we
cheated and looked in the API documentation!

The thing is, that Java comes with quite an extensive library, what is
often called the Java API. There are so many classes included in the API
and many of the classes are quite large, so that no one is expected to
learn all the classes and how to use them by heart. For this, the good
people at Oracle have created an online API where you can explore the
API and examine the classes.

The API is divided in packages, and the packages include related classes
(and so called interfaces, which we haven't learned about yet). To
examine for instance the ArrayList class (in the java.util package) you
can navigate to the java.util package and click on the ArrayList class.
You are then presented with a web page describing the ArrayList class.
First on such a class page in the API documentation is a descriptive
text about the class, its purpose and sometimes some example uses. Next
the public parts of the class (public parts are such parts which you can
use as a programmer) such as variables (fields), constructors (if any)
and methods.

In this chapter (videos and the next chapter exercises) we show you how
to find the Java online documentation, how to navigate it and how to
read about constructors for some classes and about instance methods.
Later in the course, we will learn that we can create such documentation
pages in HTML ourselves using a certain type of comments directly in our
source code.

## Chapters about Objects

Here are the chapters about objects in this book:

- [Chapter:Objects\_-\_Introduction](Chapter_Objects\_-\_Introduction.md)
  - [Chapter:Objects\_-\_Introduction\_-\_Exercises](Chapter_Objects\_-\_Introduction\_-\_Exercises.md)
- [Chapter:Objects\_-\_Relation_to_classes](Chapter_Objects\_-\_Relation_to_classes.md)
  - [Chapter:Objects\_-\_Relation_to_classes\_-\_Exercises](Chapter_Objects\_-\_Relation_to_classes\_-\_Exercises.md)
- [Chapter:Objects\_-\_Creating](Chapter_Objects\_-\_Creating.md)
  - [Chapter:Objects\_-\_Creating\_-\_Exercises](Chapter_Objects\_-\_Creating\_-\_Exercises.md)
- [Chapter:Objects\_-\_Using](Chapter_Objects\_-\_Using.md)
  - [Chapter:Objects\_-\_Using\_-\_Exercises](Chapter_Objects\_-\_Using\_-\_Exercises.md)
- **[Chapter:Objects\_-\_Java_API_documentation](Chapter_Objects\_-\_Java_API_documentation.md)**
  « you are here!
  - [Chapter:Objects\_-\_Java_API_documentation\_-\_Exercises](Chapter_Objects\_-\_Java_API_documentation\_-\_Exercises.md)
- [Chapter:Objects\_-\_Questions_and_Answers](Chapter_Objects\_-\_Questions_and_Answers.md)

# Links

## Lecture slides and Videos

- Lecture: [Java - API (Full
  playlist)](https://vimeo.com/couchmode/channels/1373964) \| [Java -
  API 1/1](https://vimeo.com/269183406) \| [Java API documentation -
  Slides(PDF)](\_Media_Java_s_API_documentation.pdf.md)
- Live videos:
  - Introduction to the online documentation
    [eng](https://vimeo.com/175211069)
    [swe](https://vimeo.com/175211070)
  - How to read about a class in Java's API documentation
    [eng](https://vimeo.com/175211067)
    [swe](https://vimeo.com/175211068)
  - Documentation for ArraryList [eng](https://vimeo.com/175211061)
    [swe](https://vimeo.com/175211063)
  - Documentation page for Properties [eng](https://vimeo.com/175211060)
    [swe](https://vimeo.com/175211059)
  - Documentation page for System [eng](https://vimeo.com/175211057)
    [swe](https://vimeo.com/175211056)

{{#ev:vimeo\|175211069}}

{{#ev:vimeo\|175211067}}

{{#ev:vimeo\|175211061}}

{{#ev:vimeo\|175211060}}

{{#ev:vimeo\|175211057}}

## Further reading

- [Java™ Platform, Standard Edition 8 API Specification - Always keep
  this one open in a browser when writing
  Java!](http://docs.oracle.com/javase/8/docs/api/index.html)
- [Java Platform Standard Edition 8
  Documentation](http://docs.oracle.com/javase/8/docs/)
- [Java Platform, Standard Edition (Java SE)
  8](http://docs.oracle.com/javase/8/)

## Where to go next

Next page has the exercises for this chapter:
[Objects\_-\_Java_API_documentation\_-\_Exercises](Chapter_Objects\_-\_Java_API_documentation\_-\_Exercises.md)

[« Previous](Chapter_Objects\_-\_Using\_-\_Exercises.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Objects\_-\_Java_API_documentation\_-\_Exercises.md)
