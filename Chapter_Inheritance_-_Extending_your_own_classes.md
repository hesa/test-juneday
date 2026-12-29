# Meta information about this chapter -work in progress

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

## Purpose

We've seen so far how every class extends object, as well as how to
override (redefine) a method inherited from Object. And we've seen that
inheritance is used in classes in the Java API. But how can you use
inheritance between your own classes? And why would you do that? The
purpose of this lecture is to show the student that you can create your
own class hierarchy using inheritance, and what the implications of and
reasons for doing so are.

The lecture talks about abstract classes and final classes, and informs
the student about not taking inheritance too far (so called class
explosion) and we tell the students that we will look at alternatives to
inheritance in lectures to come.

## Goals

The goal is that after this lecture the student knows and understands

- That she can extend her own classes, creating a hierarchy of classes
- That inheritance can lead to class explosions, if not done carefully
- That a class can be abstract in order to define an API for a set of
  related classes
  - That abstract classes can't be instantiated - and that they are not
    meant to be either
- That a class can be final - which prevents extension
- That knowing when and why inheritance is the right choice is very hard
  and advanced - and that there are many conflicting opinions and styles
  surrounding this topic

## Instructions to the teacher

### Common problems related to this chapter

- Learning how to extend one's own classes doesn't mean that inheritance
  should be used all the time
- Simple examples on how to extend a class typically focuses on rules
  and syntax - not on class design
  - Make the students realize that learning about *when* to use
    inheritance is a much more advanced topic than *how* to do it
- If you talk about re-use of code when doing inheritance, be careful to
  point out that this is not the main reason for inheritance
  - Sometimes, like when you end up with a class explosion, you actually
    don't "save" any code, but actually end up writing more code than if
    something other than inheritance were used (like composition, or
    using interfaces with the strategy pattern etc)
- Make sure that the students understand that we are only scratching the
  surface on inheritance in this introductory course material

</div>

</div>

# Inheritance: It is possible to extend your own classes

It is possible to create your own class hierarchy, using inheritance
(and extends). This chapter will introduce you to how to do that but at
the same time show that some of the suggested gains from inheritance may
not actually be a gain at all.

## Chapters on the topic of Inheritance

<figure>
<img src="Flexion_Extension_Arm.png"
title="By Osteomyoamare (Own work) CC BY 3.0, via Wikimedia Commons"
width="512" />
<figcaption>By Osteomyoamare (Own work) <a
href="http://creativecommons.org/licenses/by/3.0">CC BY 3.0</a>, <a
href="https://commons.wikimedia.org/wiki/File%3AFlexion_Extension_Arm.png">via
Wikimedia Commons</a></figcaption>
</figure>

- [Chapter:Inheritance\_-\_What_is_it](Chapter_Inheritance\_-\_What_is_it.md)
  - [Chapter:Inheritance\_-\_What_is_it\_-\_Exercises](Chapter_Inheritance\_-\_What_is_it\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Every_class_extends_Object](Chapter_Inheritance\_-\_Every_class_extends_Object.md)
  - [Chapter:Inheritance\_-\_Every_class_extends_Object\_-\_Exercises](Chapter_Inheritance\_-\_Every_class_extends_Object\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Overriding_methods_in_Object](Chapter_Inheritance\_-\_Overriding_methods_in_Object.md)
  - [Chapter:Inheritance\_-\_Overriding_methods_in_Object\_-\_Exercises](Chapter_Inheritance\_-\_Overriding_methods_in_Object\_-\_Exercises.md)
- **[Chapter:Inheritance\_-\_Extending_your_own_classes](Chapter_Inheritance\_-\_Extending_your_own_classes.md)**
  « you are here!
  - [Chapter:Inheritance\_-\_Extending_your_own_classes\_-\_Exercises](Chapter_Inheritance\_-\_Extending_your_own_classes\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Examples_from_Swing](Chapter_Inheritance\_-\_Examples_from_Swing.md)
  - [Chapter:Inheritance\_-\_Examples_from_Swing\_-\_Exercises](Chapter_Inheritance\_-\_Examples_from_Swing\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Some_rules_and_syntax](Chapter_Inheritance\_-\_Some_rules_and_syntax.md)
  - [Chapter:Inheritance\_-\_Some_rules_and_syntax\_-\_Exercises](Chapter_Inheritance\_-\_Some_rules_and_syntax\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Problems_with_inheritance](Chapter_Inheritance\_-\_Problems_with_inheritance.md)
  - [Chapter:Inheritance\_-\_Problems_with_inheritance\_-\_Exercises](Chapter_Inheritance\_-\_Problems_with_inheritance\_-\_Exercises.md)

# Videos

Note that to date (2018-10-23), there is only one single video for
English and one single video for Swedish. More may be added later.

## English videos

- [Java - Inheritance - Extending your own classes (Full
  playlist)](https://vimeo.com/couchmode/channels/1414740) \|
  [Inheritance - Your own classes](https://vimeo.com/185645468) \|
  [(download presentation as
  PDF)](\_Media_Inheritance-Inheriting_your_own_classes.pdf.md)

## Swedish videos

- [Java - Arv - Ärva dina egna klasser (Full
  playlist)](https://vimeo.com/couchmode/channels/1414742) \| [Arv -
  Dina egna klasser](https://vimeo.com/185645470) \| [(download
  presentation as
  PDF)](\_Media_Inheritance-Inheriting_your_own_classes.pdf.md)

# Links

## Further reading

- [Google Books - Joshua Bloch - Effective Java on
  hashcodes](https://books.google.se/books?id=ka2VUBqHiWkC&pg=PA45&lpg=PA45&dq=joshua+bloch+hashcode&source=bl&ots=yZJkNkq0V0&sig=WrATKE4gw-ZcK1xi7IQxeapYc88&hl=en&sa=X&ved=0ahUKEwik0vf_xcDPAhXKCywKHZ9QCNwQ6AEIPTAF#v=onepage&q=joshua%20bloch%20hashcode&f=false)
- [Java practices -
  hashcodes](http://www.javapractices.com/topic/TopicAction.do?Id=28)
- [Oracle tutorial -
  Inheritance](http://docs.oracle.com/javase/tutorial/java/IandI/subclasses.html)
- [Oracle tutorial - Simpler
  version](http://docs.oracle.com/javase/tutorial/java/concepts/inheritance.html)
- [Java World - Inheritance
  I](http://www.javaworld.com/article/2987426/core-java/java-101-inheritance-in-java-part-1.html)
- [Java World - Inheritance
  II](http://www.javaworld.com/article/2987584/core-java/java-101-inheritance-in-java-part-2.html)
- [Oracle tutorial -
  Polymorphism](https://docs.oracle.com/javase/tutorial/java/IandI/polymorphism.html)
- [Oracle tutorial - Summary of
  inheritance](https://docs.oracle.com/javase/tutorial/java/IandI/summaryinherit.html)
- [Oracle tutorial - Questions and Exercises:
  Inheritance](https://docs.oracle.com/javase/tutorial/java/IandI/QandE/inherit-questions.html)
- [tutorialspoint - Java -
  Inheritance](https://www.tutorialspoint.com/java/java_inheritance.htm)
- [javaworld - Java 101: Inheritance in Java, Part
  1](http://www.javaworld.com/article/2987426/core-java/java-101-inheritance-in-java-part-1.html)
- [javaworld - Java 101: Inheritance in Java, Part
  2](http://www.javaworld.com/article/2987584/core-java/java-101-inheritance-in-java-part-2.html)
- [javaworld - Java 101: Polymorphism in
  Java](http://www.javaworld.com/article/3033445/learn-java/java-101-polymorphism-in-java.html)

## Where to go next

Next page contains exercises for this chapter:
[Inheritance\_-\_Extending_your_own_classes\_-\_Exercises](Chapter_Inheritance\_-\_Extending_your_own_classes\_-\_Exercises.md)

[«
Previous](Chapter_Inheritance\_-\_Overriding_methods_in_Object\_-\_Exercises.md)
• [Book TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Inheritance\_-\_Extending_your_own_classes\_-\_Exercises.md)
