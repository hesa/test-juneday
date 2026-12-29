# Meta information about this chapter (TODO)

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

## Introduction

This chapter is a part of the suite of chapters about classes. Since the
`final` keyword is likely to turn up when the students read source code,
we decided to include a short chapter on the topic. We think it is good
to try and cover most parts of a Java class, including various modifiers
such as the `final` keyword.

## Purpose

This chapter is included for completeness. The `final` keyword is
something the students will encounter in other programmers' code, so it
is important that they have some basic understanding of the purpose of
the keyword.

Since the keyword can occur at different levels and contexts of a class'
source code, and with different meanings and implications, it is also
important that the students understand the various uses of the keyword.

We don't think this is very important knowledge which should be examined
and tested, but we do believe that it is important enough to have been
exposed to, and have a basic understanding of.

## Goal

After this chapter, the student shall understand:

- The meaning of a final static variable
- The meaning of a final instance variable
- That methods and the class itself can be declared final, but more on
  that comes in later chapters
- That local variables too can be declared final and what that means

## Instructions to the teacher

### Common problems

We realize that it is hard to discuss `final` as a modifier of classes
and methods, before we have introduced inheritance properly. Inheritance
is a topic for later chapters in the book, but we think it is worth the
risk to mention that classes and even methods can be final too here, and
refer to later chapters on inheritance.

The focus should be on variables though.

A problem here might be to discuss with the students or explain to the
students that local variables are actually not members of a class. This
is a topic which is a very common source of confusion when teaching
Java.

Just like it is important to remind the students of the fact that local
variables don't get default values, it is important here to point out
again that local variables are not part of the class per se, they are
part of parts of the class. Local variables are just that - local. A
final local variable cannot be changed after its initialization in the
local scope. Since it is not visible (or probably doesn't even exist)
after the execution has left the method (or other local scope), the
variable isn't reachable anyway, so the final modifier indeed only is
relevant within the scope of the local variable.

Other variables, namely static or instance variables, are in scope in
much more places in the class, compared to local variables. That's
something worth mentioning to or discussing with the students, when
talking about e.g. final static variables (which if they are public are
accessible even outside the class!).

Another thing which might be hard for the students to grasp, is the
concept of reference variables combined with the final modifier.

Imagine a final instance variable

``` Java
private final List<String> names;
```

which is initialized in the constructor. If the class exposes the list,
e.g. via an accessor method

``` Java
public List<String>names() { return names; }
```

, then the contents of the list can be changed, even if there is no way
to re-assign the `names` variable to a completely new list reference!

Exposing a final reference to an immutable object, however, like a
String, is not problematic at all. Even if other objects can get a
reference to a final String, they cannot modify it, since Strings are
immutable.

This is, in our experience, a challenge to explain to the students,
which it is important to not shy away from the discussion. If the topic
comes up, use the whiteboard and recap the concepts of references to
objects in the heap, etc.

</div>

</div>

# Introduction

Note: Final variables, when used as global constants, are mentioned in
the video for static variables.

*Note: a method and a class can also be final but this does not make
sense before we introduce inheritance so we'll skip it for now*

## Final instance variables

A final instance variable of a class, can't have its value changed after
it is initialized. This is typically used when you want to create a
class which is immutable, like
[java.lang.String](Chapter_Classes\_-\_Strings_are_immutable.md) for
instance. Having the instance variables declared final, means that users
of the class can trust that the value of a variable will never change.
Typically, you set the value once and for all in the constructor, when
you have final instance variables. See
[Chapter:Classes\_-\_Strings_are_immutable](Chapter_Classes\_-\_Strings_are_immutable.md)
for more information (later in the book).

## Final methods

A method which is declared final cannot be changed by a class which
inherits the class with the final method. You'll read more about that in
the chapters about inheritance.

## Final static variables

A static variable which is declared final, cannot be re-assigned with a
new value after initialization, just like final instance variables. A
typical use of final static variables are for constant values. The [Java
API is full of
examples](https://docs.oracle.com/javase/8/docs/api/constant-values.html)
of this.

Let's say, you are writing an application for invoices. The application
should calculate the payment due date, and has three values (for
different kinds of customers): Normal customers have 10 days, gold
customers have 20 days and platinum customers have 30 days before
payment due date.

A class could define three global constants using `public static final`:

``` Java
public class PaymentTerms {
  public final static int NORMAL_CUSTOMER_PAYMENT_DAYS = 10;
  public final static int GOLD_CUSTOMER_PAYMENT_DAYS = 20;
  public final static int PLATINUM_CUSTOMER_PAYMENT_DAYS = 30;
  ...
}
```

Now, code in the Invoice class could calculate the payment due date
using those constants:

``` Java
...
switch (CUSTOMER_TYPE) {
  case NORMAL:
  days = PaymentTerms.NORMAL_CUSTOMER_PAYMENT_DAYS;
  break;
  case GOLD:
  days = PaymentTerms.GOLD_CUSTOMER_PAYMENT_DAYS;
  break;
  ... etc etc...  
}
```

Lately, however, it is more common to use the
`[enum](Java_Language_-_Enums.md)` construct for this. An
[enum](Java_Language\_-\_Enums.md) has all the benefits of constants,
plus it can have constructors and methods. Using the example above, an
[enum](Java_Language\_-\_Enums.md) could hold both customer type by
its name and the payment days as a method:

``` Java
// simplified example where the switch is on an enum:
switch (customer.TYPE) {
  case GOLD:
  days = customer.TYPE.paymentDays();
  break;
  ... etc ... etc ...
}
```

## Local final variables

Local variables are not "members" of a class, but occur rather inside
constructors and methods of a class. A final local variable cannot be
changed, which signals to programmers reading the code that they don't
have to worry about some variable being changed further down in the
code. It is not uncommon to make parameters to methods final.

Head on to the next chapter with exercises!

# Chapters about classes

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
- **[Chapter:Classes\_-\_final_members](Chapter_Classes\_-\_final_members.md)**
  « you are here!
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

# Videos and slides

[Java Classes Final (Full
playlist)](https://vimeo.com/couchmode/channels/1397635) \| [Java
Classes Final](https://vimeo.com/284909878) \| [Classes - Final
members.pdf](\_Media_Classes\_-\_Final_members.pdf.md)

# Links

## Further reading

- [Wikipedia: Final (Java)](https://en.wikipedia.org/wiki/Final_(Java))
- [Oracle tutorial - A Strategy for Defining Immutable
  Objects](https://docs.oracle.com/javase/tutorial/essential/concurrency/imstrat.html)
- [Oracle tutorial - Writing Final Classes and
  Methods](https://docs.oracle.com/javase/tutorial/java/IandI/final.html)
- [JavaTPoint - Final keyword](https://www.javatpoint.com/final-keyword)
- [Java online API - Constant values in the API (final
  static)](https://docs.oracle.com/javase/7/docs/api/constant-values.html)

## Where to go next

Next page has exercises for this chapter: [Classes - final members -
Exercises](Chapter_Classes\_-\_final_members\_-\_Exercises.md)

[« Previous](Chapter_Classes\_-\_Static_members\_-\_Exercises.md) •
[Book TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_final_members\_-\_Exercises.md)
