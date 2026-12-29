## Meta information about this chapter

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

### Introduction

Background about this chapter topics...

#### Purpose

Make the student familiar with stuff brought up in this chapter...

#### Goal

After this chapter, the student shall understand:

- this
- that
- those
- them
- and the reset

### Instructions to the teacher

#### Common problems

TODO!

</div>

</div>

# Interfaces: Implementing an interface

<img src="SomeClass_implements_Comparable.png"
title="SomeClass implements Comparable" width="400"
alt="SomeClass implements Comparable" /> If we want to create a class,
SomeClass, whose objects are comparable to each other, we use the
keyword `implements` followed by `Comparable`<SomeClass>:

``` Java
public class SomeClass implements Comparable<SomeClass>{
  // we now need to implement the compareTo(SomeClass o) method!
}
```

How would we know how to implement the compareTo() method, and whether
we have to implement some more methods? Easy! We have to read [the
documentation for
Comparable](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
It lists the abstract methods we need to implement (in this case, only
one, luckily for us!) and what these methods should do. If we read about
this only method, compareTo(), we'll see that it should return an int
representing the result of the comparison. A negative value represents
that the object is less than the other object (given as argument), a
value of 0 means they are considered equal and a positive value means
that the object is greater than the object given as argument.

Let's exemplify this using Strings (which we know are comparable,
because reading the documentation for String tells us that String
implements the Comparable<String> interface, and thus has a functioning
implementation of compareTo(String o) ).

``` Java
    String s = "Ape";
    System.out.println(s.compareTo("Zebra"));  // -25
    System.out.println(s.compareTo("Ape"));    //   0
    System.out.println(s.compareTo("Abraham"));//  14
```

The comments show what would be printed if we ran this snippet of code
(in a main method for instance). A negative number for the comparison of
"Ape" to "Zebra" (because "Ape" is considered less than "Zebra"
lexicographically), a 0 for the comparison of "Ape" to "Ape" (because
they are equal) and a positive number for the comparison of "Ape" to
"Abraham" (because lexicographically, "Ape" is greater than "Abraham"
because of the second character).

So, in order to implement the Comparable<SomeClass> interface, we must
write an instance method compareTo(SomeClass o) where we compare this
object with the object referred to by o which we get as a parameter.
Then we must return an int representing the result of the comparison -
if this object and o are equal (in terms of comparisons) we should
return 0. If this object is less than the object referred to by o, we
should return a negative number. Otherwise we should return a positive
number.

What the negative and positive numbers are doesn't matter. It is just
the sign which is important.

Now, we can actually ask some method to sort an array (or list) of
SomeClass references. The sorting method will use the fact that
SomeClass objects are comparable, and call the compareTo method on each
one of them in order to find out how to sort the array (or list). One
such method we could use is the static method sort() in the
java.util.Arrays class, which exists in a version which accepts an array
reference. Note that the sort method would crash if we sent it an array
whose elements are not Comparable.

What if we want to sort an array whose elements are not comparable?
Maybe the elements are of some class which we cannot change into being
Comparable (because we don't have access to the source code for
instance). Don't worry! There is another version of sort in Arrays (and
the similar class for lists, Lists) which take two arguments. This
version takes as the first argument the reference to the array to be
sorted, and as the second argument an object which indeed can compare
two objects of the array element type.

<img src="MemberComparator_implements_Comparator.png"
title="MemberComparator implements Comparator" width="400"
alt="MemberComparator implements Comparator" /> How have they
implemented this? Well, again with the help of interfaces (admit that
you start to like interfaces!). The comparator object is of type
Comparator which is an interface in the java.util package. The
Comparator<T> interface has a method which you need to implement in
order to claim that some class is a Comparator:
`public int compare(T first, T second)`.

As you see, a comparator object can compare two objects of some type.
This means that we can retrofit comparability to a class using a
comparator helper object.

Let's say that we have a class Member which is not Comparable. But we
want to be able to sort an array of Member references. Now, we can
create a Comparator by writing a new class
`MemberComparator implements Comparator`<Member>. This class must
implement the method `int compare(Member first, Member second)` and
return an int as if we compared first to second.

Again, if first is less than second, we should return a negative value.
If they are equal we should return 0 and otherwise return a positive
number. Using this class, we can create a MemberComparator object and
use that as the second argument to the version of sort() which took two
arguments.

``` Java
public class MemberComparator implements java.util.Comparator<Member>{
  @Override
  public int compare(Member first, Member other){
    return... // code which produces an int according to the rules...
  }
}
```

The call to sort would then be something like
`Arrays.sort(memberArray, new MemberComparator());`

## Chapters on the topic of Interfaces

You can check your progress on this chapter using this list:

- [Chapter:Interfaces\_-\_Introduction](Chapter_Interfaces\_-\_Introduction.md)
  - [Chapter:Interfaces\_-\_Introduction\_-\_Exercises](Chapter_Interfaces\_-\_Introduction\_-\_Exercises.md)
- **[Chapter:Interfaces\_-\_Implementing_an_interface](Chapter_Interfaces\_-\_Implementing_an_interface.md)**
  « you are here!
  - [Chapter:Interfaces\_-\_Implementing_an_interface\_-\_Exercises](Chapter_Interfaces\_-\_Implementing_an_interface\_-\_Exercises.md)
- [Chapter:Interfaces\_-\_Writing_an_interface](Chapter_Interfaces\_-\_Writing_an_interface.md)
  - [Chapter:Interfaces\_-\_Writing_an_interface\_-\_Exercises](Chapter_Interfaces\_-\_Writing_an_interface\_-\_Exercises.md)
- [Chapter:Interfaces\_-\_Program_against_an_interface](Chapter_Interfaces\_-\_Program_against_an_interface.md)
  - [Chapter:Interfaces\_-\_Program_against_an_interface\_-\_Exercises](Chapter_Interfaces\_-\_Program_against_an_interface\_-\_Exercises.md)
- [Chapter:Interfaces\_-\_Creating_an_anonymous_class](Chapter_Interfaces\_-\_Creating_an_anonymous_class.md)
  - [Chapter:Interfaces\_-\_Creating_an_anonymous_class\_-\_Exercises](Chapter_Interfaces\_-\_Creating_an_anonymous_class\_-\_Exercises.md)
- [Chapter:Interfaces\_-\_Rules_and_syntax](Chapter_Interfaces\_-\_Rules_and_syntax.md)
  - [Chapter:Interfaces\_-\_Rules_and_syntax\_-\_Exercises](Chapter_Interfaces\_-\_Rules_and_syntax\_-\_Exercises.md)

# Videos

## English videos

- [Java - Interfaces - Implementing an interface - Interfaces in the
  Java API (Full
  playlist)](https://vimeo.com/couchmode/channels/1414887) \| [Java -
  Interfaces in the Java API - Comparable](https://vimeo.com/186257742)
  \| [Java - interfaces - Comparator part
  1/2](https://vimeo.com/186265943) \| [Comparator pt
  2/2](https://vimeo.com/186268355)
  - [Java - Interfaces in the Java API - Comparable
    (PDF)](\_Media_Interfaces-II-interfaces-in-Java_s-API.pdf.md)
  - [Java - interfaces - Comparator part 1/2
    (PDF)](\_Media_Interfaces-III-Comparator.pdf.md)
  - [Java - interfaces - Comparator pt 2/2
    (PDF)](\_Media_Interfaces-IIII-Comparator-continued.pdf.md)

## Swedish videos

- [Java - Interface - Implementera ett interface - Interface i Javas API
  (Full playlist)](https://vimeo.com/couchmode/channels/1414893) \|
  [Java - Interface - Interface i Javas API -
  Comparable](https://vimeo.com/186257743) \| [Java - Interface -
  Comparator (swe) pt 1/2](https://vimeo.com/186265944) \| [Comparator
  (swe) pt 2/2](https://vimeo.com/186268253)
  - [Java - Interfaces in the Java API - Comparable
    (PDF)](\_Media_Interfaces-II-interfaces-in-Java_s-API.pdf.md)
  - [Java - interfaces - Comparator part 1/2
    (PDF)](\_Media_Interfaces-III-Comparator.pdf.md)
  - [Java - interfaces - Comparator pt 2/2
    (PDF)](\_Media_Interfaces-IIII-Comparator-continued.pdf.md)

# Links

## Further reading

- [Oracle tutorial - What is an
  interface?](https://docs.oracle.com/javase/tutorial/java/concepts/interface.html)
- [Oracle tutorial - Interfaces in
  Java](https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html)
- [Java online API docs - Comparable
  interface](https://docs.oracle.com/javase/7/docs/api/java/lang/Comparable.html)
- [Java online API docs - Comparator
  interface](https://docs.oracle.com/javase/7/docs/api/java/util/Comparator.html)
- [Oracle tutorial on arrays(bonus
  reading!)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/arrays.html)

## Where to go next

Next page has exercises for this chapter: [Interfaces - Implementing an
interface -
Exercises](Chapter_Interfaces\_-\_Implementing_an_interface\_-\_Exercises.md)

[« Previous](Chapter_Interfaces\_-\_Introduction\_-\_Exercises.md) •
[Book TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Interfaces\_-\_Implementing_an_interface\_-\_Exercises.md)
