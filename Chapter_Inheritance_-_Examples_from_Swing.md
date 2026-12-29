# Meta information about this chapter

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

## Purpose

The purpose of this chapter is to show some interesting and good uses of
inheritance in the Java API. We look at the Swing framework to see what
can be achieved using inheritance. The purpose is not to teach the Swing
framework, but rather to talk about the abstractions expressed via
inheritance, and in particular the "is-a" relationship between e.g. a
JFrame is a Container, and all Containers are Components.

We think this chapter will make the students think about the use of
inheritance as something interesting and potentially useful, and that
they realize that done right, it can be quite handy.

Another example from the Java API in this lecture is PrintStream and how
it relates to FilterOutputStream and OutputStream.

## Goals

After this lecture, the students shall know and understand

- The hierarchical nature of the Swing framework, and how this relates
  to inheritance
- That sometimes the design can be surprising, e.g. that JMenu extends
  JMenuItem
  - But when you think of it, it allows us to consider menus a
    specialization of menu items
  - A menu is a special type of menu item, which means that in a menu,
    some items are submenus
- That the Swing framework is based on two major abstractions:
  - Component - almost everything is a component
  - Container - Some components are special and can contain other
    components
- Subclasses are typically specializations of some abstraction
  - Specializations are often more concrete than their super classes
  - We can go from a very general abstract class down to more and more
    specialized concrete classes

## Instructions to the teacher

### Common problems related to this chapter

- If the students want to know more about Swing, show them the source
  code of a simple Swing application (available online from the exercise
  chapter)
  - Stress that this is not a course about Swing
  - Swing is rather old and becoming replaced by JavaFX
- Feel free to give examples from the JavaFX framework instead
- Encourage students to investigate the online Java API documentation,
  to get an understanding on how inheritance is used in the Swing
  framework, or in the `java.io` streams API
- If the students don't understand the purpose of this lecture, explain
  that it is to show both a well-designed real API using inheritance and
  to relate it both to client code using the API, and to show that the
  design matches the way we think about e.g. a GUI
  - A window has components
  - Some components actually are containers for other components
  - You can add a menu to a menu, in order to create a submenu
  - You can add a button to a panel
  - etc

</div>

</div>

# Inheritance: Examples from Swing

<img src="WLA_hmaa_Winslow_Homer_Girl_on_a_Swing.jpg"
title="&quot;Girl on a Swing&quot; - by -Winslow Homer Public domain, via Wikimedia Commons"
width="256"
alt="&quot;Girl on a Swing&quot; - by -Winslow Homer Public domain, via Wikimedia Commons" />
Swing, which is a graphical framework in Java, uses inheritance
extensively and is therefor a good example on inheritance. We will look
briefly at some of the Swing components and at the hierarchy.

## Chapters on the topic of Inheritance

- [Chapter:Inheritance\_-\_What_is_it](Chapter_Inheritance\_-\_What_is_it.md)
  - [Chapter:Inheritance\_-\_What_is_it\_-\_Exercises](Chapter_Inheritance\_-\_What_is_it\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Every_class_extends_Object](Chapter_Inheritance\_-\_Every_class_extends_Object.md)
  - [Chapter:Inheritance\_-\_Every_class_extends_Object\_-\_Exercises](Chapter_Inheritance\_-\_Every_class_extends_Object\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Overriding_methods_in_Object](Chapter_Inheritance\_-\_Overriding_methods_in_Object.md)
  - [Chapter:Inheritance\_-\_Overriding_methods_in_Object\_-\_Exercises](Chapter_Inheritance\_-\_Overriding_methods_in_Object\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Extending_your_own_classes](Chapter_Inheritance\_-\_Extending_your_own_classes.md)
  - [Chapter:Inheritance\_-\_Extending_your_own_classes\_-\_Exercises](Chapter_Inheritance\_-\_Extending_your_own_classes\_-\_Exercises.md)
- **[Chapter:Inheritance\_-\_Examples_from_Swing](Chapter_Inheritance\_-\_Examples_from_Swing.md)**
  « you are here! It's soon over!
  - [Chapter:Inheritance\_-\_Examples_from_Swing\_-\_Exercises](Chapter_Inheritance\_-\_Examples_from_Swing\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Some_rules_and_syntax](Chapter_Inheritance\_-\_Some_rules_and_syntax.md)
  - [Chapter:Inheritance\_-\_Some_rules_and_syntax\_-\_Exercises](Chapter_Inheritance\_-\_Some_rules_and_syntax\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Problems_with_inheritance](Chapter_Inheritance\_-\_Problems_with_inheritance.md)
  - [Chapter:Inheritance\_-\_Problems_with_inheritance\_-\_Exercises](Chapter_Inheritance\_-\_Problems_with_inheritance\_-\_Exercises.md)

# Videos

## English videos

- [Java - Inheritance - Examples from Swing (Full
  playlist)](https://vimeo.com/couchmode/channels/1414744) \|
  [Inheritance - Example: Swing part 1 of
  2](https://vimeo.com/185645466) \| [part 2 of
  2](https://vimeo.com/185645465) \| [(download presentation as
  PDF)](\_Media_Inheritance-Examples_from_Swing.pdf.md)

## Swedish videos

- [Java - Arv - Exempel från Swing (Full
  playlist)](https://vimeo.com/couchmode/channels/1414762) \| [Arv
  Exempel: Swing I](https://vimeo.com/185645467) \| [Swing
  II](https://vimeo.com/185645469) \| [(download presentation as
  PDF)](\_Media_Inheritance-Examples_from_Swing.pdf.md)

# Links

## Further reading

- [Google Books - Joshua Bloch - Effective Java on
  hashcodes](https://books.google.se/books?id=ka2VUBqHiWkC&pg=PA45&lpg=PA45&dq=joshua+bloch+hashcode&source=bl&ots=yZJkNkq0V0&sig=WrATKE4gw-ZcK1xi7IQxeapYc88&hl=en&sa=X&ved=0ahUKEwik0vf_xcDPAhXKCywKHZ9QCNwQ6AEIPTAF#v=onepage&q=joshua%20bloch%20hashcode&f=false)
- [Java practices -
  hashcodes](http://www.javapractices.com/topic/TopicAction.do?Id=28)
- [Oracle tutorial -
  Inheritance](http://docs.oracle.com/javase/tutorial/java/IandI/subclasses.html)
- [Oracle tutorial - inheritance - Simpler
  version](http://docs.oracle.com/javase/tutorial/java/concepts/inheritance.html)
- [Java World - Inheritance
  I](http://www.javaworld.com/article/2987426/core-java/java-101-inheritance-in-java-part-1.html)
- [Java World - Inheritance
  II](http://www.javaworld.com/article/2987584/core-java/java-101-inheritance-in-java-part-2.html)

## Where to go next

Next page has exercises (if any) for this chapter:
[Inheritance\_-\_Examples_from_Swing\_-\_Exercises](Chapter_Inheritance\_-\_Examples_from_Swing\_-\_Exercises.md)

[«
Previous](Chapter_Inheritance\_-\_Extending_your_own_classes\_-\_Exercises.md)
• [Book TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Inheritance\_-\_Examples_from_Swing\_-\_Exercises.md)
