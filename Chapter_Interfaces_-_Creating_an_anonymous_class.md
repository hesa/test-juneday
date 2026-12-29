# Meta information about this chapter

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

## Introduction

Background about this chapter topics...

## Purpose

Make the student familiar with stuff brought up in this chapter...

## Goal

After this chapter, the student shall understand:

- this
- that
- those
- them
- and the reset

## Instructions to the teacher

### Common problems

TODO! Students often ask about X and have problems with Y...

</div>

</div>

# Interfaces: Creating an anonymous class

For interfaces which declare only one or a few methods, it is actually
common to create an object of a class implementing the interface "on the
fly" without bothering to create a class declaration with a class name
etc.

Let's say that we want to create a Comparator<String> for comparing two
String objects without caring about the case of the text. We want to be
able to compare two String objects as if they were both only lower case,
for instance. So, we'd like to be able to compare e.g. "ABBA" with
"abba" and get 0 (equality), or "ABBA" with "baba" and get a negative
number, because disregarding the case "abba" is less than "baba".

We'll just need to create a class which implements Comparator<String>
and override the compare(String, String) method to reflect this
behavior.

The thing we could do here is to skip the step of actually defining such
a class in a source code file with a class name and all. We could
instead actually use the syntax for creating a nameless (anonymous)
class. With this syntax we create an object and define its type in one
long statement. In order to do this, we use the following syntax:

``` Java
new InterfaceName(){
  methodToOveride(){
    // code for the method
  }
};
```

This syntax also works for creating anonymous classes which uses
inheritance. The following would create a new `Object` of a type which
`extends Object` and overrides `toString()`:

``` Java
Object o = new Object(){
  public String toString(){
    return "We are anonymous. Fear us.";
  }
};
System.out.println(o); // would print the text returned from toString above
```

So, going back to our String comparator which doesn't care about case.
This code would sort a list of Strings without regard for the case of
the Strings in the list:

``` Java
import java.util.Comparator;
import java.util.ArrayList;
import java.util.Collections;
public class TestAnonymous{
  public static void main(String[] args){
    ArrayList<String> strings = new ArrayList<>();
    strings.add("CEPA");
    strings.add("bepa");
    strings.add("APA");
    strings.add("ABBA");
    strings.add("DEPA");
    strings.add("Baba");
    System.out.println("Unsorted: ");
    System.out.println(strings);
    Collections.sort(strings, new Comparator<String>(){
        @Override
        public int compare(String first, String other){
          return first.toLowerCase().compareTo(other.toLowerCase());
        }
      });
    System.out.println("Sorted disregarding case:");
    System.out.println(strings);
    Collections.sort(strings);
    System.out.println("Sorted using String's default compareTo:");
    System.out.println(strings);
  }
}
```

A test run of the program would print:

``` bash
$ javac TestAnonymous.java && java TestAnonymous
Unsorted: 
[CEPA, bepa, APA, ABBA, DEPA, Baba]
Sorted disregarding case:
[ABBA, APA, Baba, bepa, CEPA, DEPA]
Sorted using String's default compareTo:
[ABBA, APA, Baba, CEPA, DEPA, bepa]
```

## Chapters on the topic of Interfaces

You can check your progress on this chapter using this list:

- [Chapter:Interfaces\_-\_Introduction](Chapter_Interfaces\_-\_Introduction.md)
  - [Chapter:Interfaces\_-\_Introduction\_-\_Exercises](Chapter_Interfaces\_-\_Introduction\_-\_Exercises.md)
- [Chapter:Interfaces\_-\_Implementing_an_interface](Chapter_Interfaces\_-\_Implementing_an_interface.md)
  - [Chapter:Interfaces\_-\_Implementing_an_interface\_-\_Exercises](Chapter_Interfaces\_-\_Implementing_an_interface\_-\_Exercises.md)
- [Chapter:Interfaces\_-\_Writing_an_interface](Chapter_Interfaces\_-\_Writing_an_interface.md)
  - [Chapter:Interfaces\_-\_Writing_an_interface\_-\_Exercises](Chapter_Interfaces\_-\_Writing_an_interface\_-\_Exercises.md)
- [Chapter:Interfaces\_-\_Program_against_an_interface](Chapter_Interfaces\_-\_Program_against_an_interface.md)
  - [Chapter:Interfaces\_-\_Program_against_an_interface\_-\_Exercises](Chapter_Interfaces\_-\_Program_against_an_interface\_-\_Exercises.md)
- **[Chapter:Interfaces\_-\_Creating_an_anonymous_class](Chapter_Interfaces\_-\_Creating_an_anonymous_class.md)**
  « you are here!
  - [Chapter:Interfaces\_-\_Creating_an_anonymous_class\_-\_Exercises](Chapter_Interfaces\_-\_Creating_an_anonymous_class\_-\_Exercises.md)
- [Chapter:Interfaces\_-\_Rules_and_syntax](Chapter_Interfaces\_-\_Rules_and_syntax.md)
  - [Chapter:Interfaces\_-\_Rules_and_syntax\_-\_Exercises](Chapter_Interfaces\_-\_Rules_and_syntax\_-\_Exercises.md)

# See also

- [Java:Language\_-\_Streams_and_Lambdas](Java_Language\_-\_Streams_and_Lambdas.md) -
  Lambda expressions allow you to express an implementing class even
  more concisely than using an anonymous class (works for functional
  interfaces - those who declare one single abstract method) - This is
  extra reading for the curious students.

# Lecture slides and Videos

- [Java - Anonymous classes (Full
  playlist)](https://vimeo.com/couchmode/channels/1377079) \| [Java -
  Anonymous classes 1/3](https://vimeo.com/271451378) \|
  [2/3](https://vimeo.com/271451723) \|
  [3/3](https://vimeo.com/271451388) \| [Interfaces - Anonymous
  classes.pdf](\_Media_Interfaces\_-\_Anonymous_classes.pdf.md)

# Links

## Further reading

- [Oracle tutorial - Anonymous
  classes](https://docs.oracle.com/javase/tutorial/java/javaOO/anonymousclasses.html)
- [Oracle tutorial - What is an
  interface?](https://docs.oracle.com/javase/tutorial/java/concepts/interface.html)
- [Oracle tutorial - Interfaces in
  Java](https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html)
- [Java online API docs - Comparable
  interface](https://docs.oracle.com/javase/7/docs/api/java/lang/Comparable.html)
- [Java online API docs - Comparator
  interface](https://docs.oracle.com/javase/7/docs/api/java/util/Comparator.html)
- [Oracle tutorial on arrays (bonus
  reading!)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/arrays.html)

## Where to go next

Next page has exercises (if any) for this chapter:
[Interfaces\_-\_Creating_an_anonymous_class\_-\_Exercises](Chapter_Interfaces\_-\_Creating_an_anonymous_class\_-\_Exercises.md)

[«
Previous](Chapter_Interfaces\_-\_Program_against_an_interface\_-\_Exercises.md)
• [Book TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Interfaces\_-\_Creating_an_anonymous_class\_-\_Exercises.md)
