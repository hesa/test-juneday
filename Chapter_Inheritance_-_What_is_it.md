## Meta information about this chapter

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

### Introduction

Inheritance is a mechanism to create sub types from a more general type.
This is similar to the way we think in normal life.

#### Purpose

Getting familiar with inheritance is important since a lot of existing
code uses inheritance (in some way or another) and also the fact that
every class we write, or use, extends the class Object - either directly
or indirectly.

#### Goal

The student shall after the completion of all chapters on inheritance:

- understand the inheritance concept
- be able to extend an existing class
- write a class for later extension
- make it impossible to extend a class
- override methods in a super class
- understand and use polymorphism

#### Concepts

Concepts covered in all chapters on inheritance together, include, but
are not limited to:

- Inheritance - hierarchy of classes
- All classes extend object
  - You can, but you don't have to, explicitly extend Object
- Single-rooted hierarchy - a class can extend only one class
- Overriding a method
- Reference type versus object type
- Casting from a type to a subtype
- instanceof operator
- basic methods inherited from Object
  - toString()
  - equals(Object)
  - hashCode()
- Calling a constructor in the superclass
  - implicitly (compiler adds `super()`
  - explicitly (programmer adds call to one constructor using
    `super(...)`
- Final classes
- Final methods
  - Methods called from a constructor should be final, if the class can
    be inherited
- Abstract classes
  - abstract methods
- Polymorphism
  - Collections of superclass references
  - Methods accepting arguments of superclass reference type
  - Dynamic binding - the actual object type decides which version of an
    instance method should run

### Instructions to the teacher

#### Common problems

Spend some time on explaining the difference between the type of a
reference variable and the type of an object. Reference type cannot be
changed, but the type of the object may vary in runtime, since
references can refer to objects of subclass types.

Avoid writing a parameter-less constructor in a superclass just to
handle the fact that the compiler might add an implicit call to such a
constructor - discuss with the students why it would be a bad idea
(often) to allow for a parameter-less constructor, if that means that
the object will be partially or completely uninitialized.

Explain that in such cases, it is better to not have a parameter-less
constructor, and instead having subclasses constructors' call a
superclass constructor (with parameters) explicitly.

Some students confuse inheritance with packages. Explain that you can
inherit a class from a different package, but then you either need to
fully qualify that class' name, or import the short name. Explain at the
same time that this isn't uncommon. In fact, all classes the students
have written so far, extend Object (which resides in java.lang) and the
students' classes are definitely not placed in java.lang!

Avoid motivating inheritance as the silver bullet for "saving/reusing"
code. It isn't. Composition often works as well (or better). A typical
indication of careless overuse of inheritance is when you get a class
explosion, where new classes inheriting some superclass constantly needs
to be added to meet needs.

</div>

</div>

# Full frontal - code example up front!

This code is not supposed to be understood immediately, and is only here
as an early code example of some of the syntax involving inheritance.

``` Java
/* This class is everything an Object is, and then some...
 * To extend a class, is to inherit everything from that
 * class, with the option of adding stuff or changing
 * stuff you "inherit".
 */
public class Customer extends Object {
  
  private String name;
  private String email;

  public Customer(String name, String email) {
    this.name = name;
    this.email = email;
  }

  /* I actually "inherited" this method from Object,
   * but I want to change how the method behaves,
   * so I "override" the method and provide my own
   * implementation of it.
   */
  @Override
  public String toString() {
    return name + " <" + email + ">";
  }
}
```

# What is inheritance

Many object oriented languages have a mechanism for extending existing
classes to a subtype. Public (and protected) members of a class will
still exist in an extending class, but their implementation may be
"overridden" (changed) by the subclass.

To extend (create a subclass, or subtype) a class, you use the `extends`
keyword. There are many examples of this in the Java API (the class
library which comes with your Java installation).

Objects of a subtype should have properties and behavior so that they
can take the place of any objects of the supertype whithout hurting the
(expected) behavior of your system.

An often used example of what could go wrong if this rule is not
followed, is if you have a type Rectangle which allows you to change the
sides independently from each other, and then create a type Square as a
subclass to Rectangle. The Square class will inherit the behavior of
changing sides independently from each other, which is not how we think
about Squares - Squares sides are equal in length.

If we changed the implementation of the methods for changing one
particular side so that it changes both sides, we will break the
expected effect for how Rectangles behave!

Note that this problem consists of two parts, first a questionable
decision to consider Squares as a subtype of Rectangles, second the
decision to make Rectangles mutable. If no rectangles were mutable (they
would have only methods to read the sides, not change them), this
problem would disappear.

We'll explain inheritance in this chapter by looking at existing
inheritance in classes from the Java API (the class library which comes
with your Java installation), and by looking at the fact that actually
all classes eventually extends the java.lang.Object class.

## Chapters on the topic of Inheritance

- **[Chapter:Inheritance\_-\_What_is_it](Chapter_Inheritance\_-\_What_is_it.md)**«
  you are here!
  - [Chapter:Inheritance\_-\_What_is_it\_-\_Exercises](Chapter_Inheritance\_-\_What_is_it\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Every_class_extends_Object](Chapter_Inheritance\_-\_Every_class_extends_Object.md)
  - [Chapter:Inheritance\_-\_Every_class_extends_Object\_-\_Exercises](Chapter_Inheritance\_-\_Every_class_extends_Object\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Overriding_methods_in_Object](Chapter_Inheritance\_-\_Overriding_methods_in_Object.md)
  - [Chapter:Inheritance\_-\_Overriding_methods_in_Object\_-\_Exercises](Chapter_Inheritance\_-\_Overriding_methods_in_Object\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Extending_your_own_classes](Chapter_Inheritance\_-\_Extending_your_own_classes.md)
  - [Chapter:Inheritance\_-\_Extending_your_own_classes\_-\_Exercises](Chapter_Inheritance\_-\_Extending_your_own_classes\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Examples_from_Swing](Chapter_Inheritance\_-\_Examples_from_Swing.md)
  - [Chapter:Inheritance\_-\_Examples_from_Swing\_-\_Exercises](Chapter_Inheritance\_-\_Examples_from_Swing\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Some_rules_and_syntax](Chapter_Inheritance\_-\_Some_rules_and_syntax.md)
  - [Chapter:Inheritance\_-\_Some_rules_and_syntax\_-\_Exercises](Chapter_Inheritance\_-\_Some_rules_and_syntax\_-\_Exercises.md)
- [Chapter:Inheritance\_-\_Problems_with_inheritance](Chapter_Inheritance\_-\_Problems_with_inheritance.md)
  - [Chapter:Inheritance\_-\_Problems_with_inheritance\_-\_Exercises](Chapter_Inheritance\_-\_Problems_with_inheritance\_-\_Exercises.md)

# Videos

## Videos for this particular chapter

To date (2018-10-22), there is only one video in English and one video
in Swedish. More may be added later.

### English videos

- [Java - Inheritance - What is it (Full
  playlist)](https://vimeo.com/couchmode/channels/1414357) \|
  [Inheritance - What is it](https://vimeo.com/185034429) \| [(download
  presentation as PDF)](\_Media_Inheritance-What_is_inheritance.pdf.md)

### Swedish videos

- [Java - Arv - Vad är det (Full
  playlist)](https://vimeo.com/couchmode/channels/1414360) \| [Arv - Vad
  är det](https://vimeo.com/185034430) \| [(download presentation as
  PDF)](\_Media_Inheritance-What_is_inheritance.pdf.md)

## Look ahead! All Videos for all chapters on Inheritance

All videos for all chapters about inheritance (quite a few, quite long
screentime):

### All English videos for all chapters

- [Java-Inheritance (Full
  playlist)](https://vimeo.com/couchmode/channels/1139255) \|
  [Inheritance - What is it](https://vimeo.com/185034429) \|
  [Inheritance - Everything is an object I](https://vimeo.com/185034421)
  \| [II](https://vimeo.com/185034420) \| [Inheritance -
  Override](https://vimeo.com/185034418) \| [Inheritance - Live
  I](https://vimeo.com/185466937) \| [Live
  II](https://vimeo.com/185466935) \| [Live
  III](https://vimeo.com/185466934) \| [Live
  IV](https://vimeo.com/185466933) \| [Inheritance - Your own
  classes](https://vimeo.com/185645468) \| [Inheritance - Example: Swing
  part 1 of 2](https://vimeo.com/185645466) \| [Swing part 2 of
  2](https://vimeo.com/185645465) \| [Inheritance - Rules and
  syntax](https://vimeo.com/185645461) \| [Rules and syntax
  II](https://vimeo.com/185645460) \| [Inheritance -
  Problems](https://vimeo.com/185645458)

### All Swedish videos for all chapters

- [Java-Arv (Full
  playlist)](https://vimeo.com/couchmode/channels/1139256) \| [Arv - Vad
  är det](https://vimeo.com/185034430) \| [Arv - Allting är ett ett
  Object I](https://vimeo.com/185034425) \|
  [II](https://vimeo.com/185034426) \| [Arv - Omdefiniera
  (Override)](https://vimeo.com/185034419) \| [Inheritance - Live
  I](https://vimeo.com/185466937) \| [Live
  II](https://vimeo.com/185466935) \| [Live
  III](https://vimeo.com/185466934) \| [Live
  IV](https://vimeo.com/185466933) \| [Arv - Dina egna
  klasser](https://vimeo.com/185645470) \| [Arv Exempel: Swing
  I](https://vimeo.com/185645467) \| [Swing
  II](https://vimeo.com/185645469) \| [Arv - Regler och syntax
  I](https://vimeo.com/185645463) \| [Regler och syntax
  II](https://vimeo.com/185645462) \| [Arv -
  Problem](https://vimeo.com/185645459)

See above for only the videos in this first chapter.

# Links

## Source code to investigate

Here's some introductory examples - note that these examples just show
you basic syntax as a small introduction.

- [Github -
  inheritance-what-is-it/intro-example](https://github.com/progund/inheritance/tree/master/inheritance-what-is-it/intro-example)

## Further reading

These are some recommended readings for those who want to learn more or
get a different explanation about inheritance.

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

Next page contains exercises (if any) for this chapter:
[Inheritance\_-\_What_is_it\_-\_Exercises](Chapter_Inheritance\_-\_What_is_it\_-\_Exercises.md)

[«
Previous](Chapter_Classes\_-\_Strings_are_immutable\_-\_Exercises.md) •
[Book TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Inheritance\_-\_What_is_it\_-\_Exercises.md)
