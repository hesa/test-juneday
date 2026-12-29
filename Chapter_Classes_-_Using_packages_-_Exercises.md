# Exercises on grouping stuff in packages

This exercise aims to make you reflect on how one could divide classes
into packages.

Given the following classes for some project, how could you divide the
classes into directories (and packages) which better describe their role
in the project? Be creative! There is not one single answer to this
question, you have to use your imagination here.

    $ ls -1
    Book.java
    Main.java
    MathStuff.java
    Newspaper.java
    TestMathStuff.java
    TextUtilities.java

# Solutions to grouping stuff in packages

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see one possible solution.

<div class="mw-collapsible-content">

One possible division could be the following:

``` bash
.
|-- literature
|   |-- Book.java
|   `-- Newspaper.java
|-- main
|   `-- Main.java
|-- math
|   `-- MathStuff.java
|-- test
|   `-- TestMathStuff.java
`-- text
    `-- TextUtilities.java
```

</div>

</div>

# Links

## Further reading

- [Oracle's tutorial section on
  Packages](https://docs.oracle.com/javase/tutorial/java/concepts/package.html)
- [Wikipedia on Java
  packages](https://en.wikipedia.org/wiki/Java_package)
- [javapractices - Package by feature, not
  layer](http://www.javapractices.com/topic/TopicAction.do?Id=205)

## Where to go next

Next page is:
[Classes\_-\_Testing_your_classes](Chapter_Classes\_-\_Testing_your_classes.md)

[« Previous](Chapter_Classes\_-\_Using_packages.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_Testing_your_classes.md)
