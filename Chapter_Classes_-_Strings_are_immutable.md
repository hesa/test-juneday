# Meta information about this chapter

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

## Introduction

We wanted to include the concept of immutability in this course
material, but not dive too deep into the matter. Therefore, we are using
String as an example of immutable classes.

## Purpose

Knowing about immutability is key to import both classes in the Java API
(the wrapper classes Integer, Double etc, and BigDecimal and its
friends, and of course String), and code that the students are bound to
encounter in the wild.

In fact, mutability is key to understand how the String class works and
behaves, and String is surely the most common type in many applications.
Understanding how String is immutable also helps understand the need and
applications for the StringBuilder class.

So, the purpose of this chapter is to prepare the students for
immutability and thus grasp how String objects behave differently from
mutable objects from classes the student typically writes herself.

## Goal

After this chapter, the student shall understand:

- Mutability on a basic level
- That Strings are immutable - and what the result of calling e.g.
  `toLowerCase()` is
- How mutability is achieved (on a basic level)
  - No manipulation of private variable to change state
  - Returning a new instance with a new state in mutator methods
- That mutability exists in many classes in the API
- That some people strongly advise to use mutability as much as possible
- That other people are not so strongly opinionated

## Instructions to the teacher

### Common problems

Some students will panic when they understand the nature of String
objects, in that they can't be changed "inplace", since all methods with
names indicating a change of state rather returns a reference to a new
String with the new state. Respect this and motivate this potentially
new insight by telling them that lots of classes in the API are
immutable and that this must be understood in order to become a Java
programmer.

If they ask if mutable classes (like many classes they have seen and
written so far) are "wrong", explain that this is a matter of taste and
style.

There are subtle benefits from using immutability like thread-safety
(which is a concept outside of the scope of this course material),
pooling (like the constant pools of String, Integer, Double etc). Since
an object of class Integer can't be changed, we can reuse the same
object without worrying about it being changed. Note that the number of
values pooled in the wrapper classes is limited!

One can also argue that the benefit of mutability, on the other hand, is
that objects whose state frequently changes, would result in a lot of
object creation if everything was immutable. As an example, use the
difference between updating a String in a loop and updating a
StringBuilder. At least in theory, the StringBuilder seems like the more
memory efficient alternative, since updating an immutable String in a
loop, would result in new objects in every iteration.

</div>

</div>

# Classes: Strings are immutable

Some objects are impossible to change once they are created. Such
objects are said to be "immutable". Strings are examples of such
objects. Once you have created a String, you cannot change it.

There are instance methods in the class String which might lead you to
think that you can change a String object, such as toLowerCase(),
concat(), append() etc.

But every such instance method in the class String actually returns a
reference to a brand new String object with a state as if the previous
object would have been changed!

Some examples might be in place:

``` Java
// Change all letters to lower case:
String city = "Liverpool";
String lowerCaseCity = city.toLowerCase();
```

In the above example code, we must save the result of calling
toLowerCase() in a variable if we are to use it. Simply calling
`city.toLowerCase()` doesn't change the textual contents of the String
referred to by `city`. So, this code below would compile but not change
anything:

``` Java
// call toLowerCase()
String city = "Liverpool";
city.toLowerCase();
// city is still representing "Liverpool" with a capital "L"
```

The append() method works in a similar way:

``` Java
String city = "Liverpool";
String cityAndCountry = city.concat(", Great Britain");
```

Simply calling concat() on a String reference doesn't change the String
referred to by the reference. It actually creates a new String object
with the contents produced from concatenating the original String with
the argument, and returns a reference to this new String. All instance
methods in String works this way.

By the way, how do we check if two reference variables refer to the same
instance/object? We can use the `==` operator!

When applied to reference variables, the `==` operator compares the
"address" (reference) of the two variables, which means "do they refer
to the exact same object in memory?".

Consider the following snippets:

``` Java
 Member first  = new Member("James");
 Member second = first;
 Member third  = new Member("James");
 System.out.println(first == second); // true  - same object!
 System.out.println(first == third);  // false - same name but different objects!
 System.out.println(second == second);// true  - same object!
 System.out.println(second == third); // false - same name but different objects!
```

And, using Strings:

``` Java
 String name = "James";
 String fullName = name.concat(" Brown");
 System.out.println(name == fullName); // false - concat creates a new object!
 System.out.println( name == name.concat(" Stewart") ); // false - concat creates a brand new object!
```

If we want to check whether two different objects should be considered
"equal" to each other, we must use a method called equals() instead.
String has a functioning version of this method:

``` Java
 String name = new String("James");
 String otherName = new String("James");
 System.out.println( name.equals(otherName) ); // true - different objects, but the same contents!
```

Bonus information (you may skip this part if you want, it is only for
the keen students who want to know the whole truth):

There is actually something special with some immutable classes like
String. Java maintains a pool of String objects created with the special
syntax with double quotes: `String s = "Some text";`. Since Strings are
immutable and will never change, they can be reused by the runtime
system. So creating two Strings using the double quote style with the
same text, actually only creates one String object! So this would print
true:

``` Java
 String one = "Hello";
 String two = "Hello";
 System.out.println(one == two); // true - actually only one object is created and reused...
```

But using the operator `new` when creating a String really creates a
brand new object, regardless of the pool of reusable existing String
objects. So the following will print "false":

``` Java
 String one = "Hello";
 String two = new String("Hello");
 System.out.println(one == two); // false - the operator new forces the creation of a new object!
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
- **[Chapter:Classes\_-\_Strings_are_immutable](Chapter_Classes\_-\_Strings_are_immutable.md)**
  « you are here!
  - [Chapter:Classes\_-\_Strings_are_immutable\_-\_Exercises](Chapter_Classes\_-\_Strings_are_immutable\_-\_Exercises.md)

Hey! After the exercise chapter (next), you are done with all the
chapters on Classes! Well done!

# Videos

- Strings are immutable [(Eng)](https://vimeo.com/183847043)
  [(Swe)](https://vimeo.com/183847049)
  [PDF](\_Media_Classes_III\_-\_Strings_are_Immutable.pdf.md)

# Links

## Further reading

- [Oracle tutorial -
  Strings](https://docs.oracle.com/javase/tutorial/java/data/strings.html)
- [Oracle tutorial - Immutable
  Objects](https://docs.oracle.com/javase/tutorial/essential/concurrency/immutable.html)
- [Oracle tutorial - A Strategy for Defining Immutable
  Objects](https://docs.oracle.com/javase/tutorial/essential/concurrency/imstrat.html)
- [DZone-JavaZone - Why String is Immutable in
  Java](https://dzone.com/articles/why-string-immutable-java)
- [Java 8 online API documentation for
  java.lang.String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

## Where to go next

Next page has exercises for this chapter:
[Classes\_-\_Strings_are_immutable\_-\_Exercises](Chapter_Classes\_-\_Strings_are_immutable\_-\_Exercises.md)

[« Previous](Chapter_Classes\_-\_Other_keywords\_-\_Exercises.md) •
[Book TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_Strings_are_immutable\_-\_Exercises.md)
