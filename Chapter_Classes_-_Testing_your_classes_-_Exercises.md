# Exercises on testing your classes

This exercise aims to make you familiar with how to write test code to
test your classes.

You should Write test code to test the Passport class below

``` Java
package org.police.passportsystem;

public class Passport {

  private String  name;
  private String  birth;

  public Passport(String name, String birth) {
    this.name  = name;
    this.birth = birth;
  }

  public String toString() {
    return name + " " + birth;
  }

  public String name() {
    return name;
  }

  public String birth() {
    return birth;
  }
}
```

## Q1

Create a class `PassportTest` in the package
`org.police.passportsystem.test` The class should have a main method.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a possible solution/answer.

<div class="mw-collapsible-content">

Suggested solution

``` Java
package org.police.passportsystem.test;

public class PassportTest {

    public static void main(String[] args) {


    }
}
```

To compile and execute the tests:
`javac org/police/passportsystem/test/PassportTest.java && java -ea org.police.passportsystem.test.PassportTest`

</div>

</div>

## Q2

Add, to the main method in the test class above, code to create a
passport object with the following arguments "Ada Lovelace"
"1815-12-10". It really seems a bit odd to create a passport for someone
who died many years ago but we couldn't resist to give a bit of history
lesson. Make sure that the name and birth is stored correctly in the
object.

*Hint: you could check that the name in the Passport object has the same
content as the text you passed as argument. Do the same with birth. It
is easier to do this if you save the arguments in two String reference
variables. You may use `assert` to do this.*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a possible solution/answer.

<div class="mw-collapsible-content">

Suggested solution

``` Java
package org.police.passportsystem.test;

import org.police.passportsystem.Passport;

public class PassportTest {

  public static void main(String[] args) {

    String name  = "Ada Lovelace";
    String birth = "1815-12-10";
    Passport p        = new Passport(name, birth);

    assert p.name().equals(name)   : "Wrong name";
    assert p.birth().equals(birth) : "Wrong birth date string";
  }
}
```

To compile and execute the tests:
`javac org/police/passportsystem/test/PassportTest.java && java -ea org.police.passportsystem.test.PassportTest`

</div>

</div>

## Q3

Verify (or test) that the `toString` method returns the correct string.

*Hint: create a string yourself with the expected result and compare
that string with the actual string returned from the method.*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a possible solution/answer.

<div class="mw-collapsible-content">

Suggested solution

``` Java
package org.police.passportsystem.test;

import org.police.passportsystem.Passport;

public class PassportTest {

  public static void main(String[] args) {

    String name  = "Ada Lovelace";
    String birth = "1815-12-10";
    Passport p        = new Passport(name, birth);
    String expected   = name + " " + birth;

    assert p.name().equals(name)   : "Wrong name";
    assert p.birth().equals(birth) : "Wrong birth date string";
    assert p.toString().equals(expected) : "Wrong toString() format";
  }
}
```

To compile and execute the tests:
`javac org/police/passportsystem/test/PassportTest.java && java -ea org.police.passportsystem.test.PassportTest`

</div>

</div>

# Links

## Further reading

- [Oracle - Programming With
  Assertions](http://docs.oracle.com/javase/8/docs/technotes/guides/language/assert.html)
- [Vogella - Unit Testing with JUnit -
  Tutorial](http://www.vogella.com/tutorials/JUnit/article.html)
- [Jenkov - Java Unit
  Testing](http://tutorials.jenkov.com/java-unit-testing/index.html)

## Where to go next

Next page is:
[Classes\_-\_Using_your_classes](Chapter_Classes\_-\_Using_your_classes.md)

[« Previous](Chapter_Classes\_-\_Testing_your_classes.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_Using_your_classes.md)
