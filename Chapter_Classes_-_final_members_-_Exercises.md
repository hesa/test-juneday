# Exercises on final variables and methods

Let's go back to our Member class. We added a variable separator that we
turned into a static variable, in the previous chapter. Why should
anyone, including ourselves, be able to change it? We (the authors) see
no reason to be able to change it. So let's make the variable
"unchangeable". This opens up for the possibility to also make it
public - but that's a decision we leave up to you.

Having a public static final variable is considered OK for constant
values. It is, however, not always the case that we want to expose such
constants to the world. Knowing the name of constants could create a
dependency to your class.

It is, however quite common with public static final constants. See for
instance the three thousand or so `public static final` values defined
in the [Java
API](https://docs.oracle.com/javase/7/docs/api/constant-values.html).

## Q1

Make it impossible to change the `separator` variable. Do this by using
the keyword `final`. Also make sure that the method
`setSeparator(String separator)` is present in the code. Compile. Does
it work?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Change the `separator` declaration to look something like this:

``` Java
  private static final String separator = ";";
```

It does not compile since we have a method
`setSeparator(String separator)` that alters (changes) the values of
`separator` which we have made `final`.

</div>

</div>

## Q2

Remove the `setSeparator(String separator)` and compile again. Compile
and explain why this happens.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Now it compiles again. So we can't change, or even provide a method with
which we can change, the value of a final variable.

</div>

</div>

## Q3

There is a coding convention which says that final static variables
(constants) should be named with all upper case letters with underscore
as word separator if the name consists of several words. What should you
rename `separator` to? (No underscore is needed, since it consists of
only one word)

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

`SEPARATOR`

</div>

</div>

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

Next chapter is:
[Classes\_-\_Using_packages](Chapter_Classes\_-\_Using_packages.md)

[« Previous](Chapter_Classes\_-\_final_members.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_Using_packages.md)
