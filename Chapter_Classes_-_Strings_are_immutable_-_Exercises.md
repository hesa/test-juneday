# Exercises on immutable Strings

## Q1

What is printed from this small snippet?

``` Java
String name = "Anton";
name.toUpperCase();
System.out.println(name);
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

"Anton" is printed. toUpperCase() doesn't change the string, it creates
a new one

</div>

</div>

## Q2

Change the snippet above so that it prints ANTON instead, with the help
of toUpperCase().

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggestion: `System.out.println(name.toUpperCase());`

</div>

</div>

## Q3

A private instance variable of type reference to String exists in a
class Passport. The variable is called passportNumber. A public instance
method passportNumber() returns a reference to the variable. Can code
from a different class change the value of the passportNumber instance
variable of any Passport object?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

No, even if code in other classes can get a reference to the instance
variable, it cannot change it. Strings are immutable, and since the
variable is private, no code can re-assign it to a new String either.

</div>

</div>

## Q4

You want to make a class immutable. How would you change the
changeColor() method? The only constructor for the class is included.

``` Java
// The only constructor
public SomeClass(Color c) {
  this.color = c;
}
// The method to change color:
public void changeColor(Color c) {
  this.color = c;
}
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

This is one solution, make the method return a new instance with the new
color as argument to the only constructor:

``` Java
public SomeClass changeColor(Color c){
  return new SomeClass(c); // don't change the object, return a reference to a new one instead!
}
```

</div>

</div>

# Links

## Further reading

- [Optional extra exercises on creating classes
  (Oracle)](https://docs.oracle.com/javase/tutorial/java/javaOO/QandE/creating-answers.html)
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

Next page is:
[Java_Classes_Wrapping_it_up](Java_Classes_Wrapping_it_up.md)

[« Previous](Chapter_Classes\_-\_Strings_are_immutable.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Java_Classes_Wrapping_it_up.md)
