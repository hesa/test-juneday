# Exercises on the Java main method

The starting point for a class is the main method, which has to be
declared exactly as Java requires (with the exception that you may chose
the name of the parameter).

We have written some exercises to let you played around with the main
method and with two main methods.

## Q1.

Write a simple class, called `Game`, in the package
`org.gamefactory.textgame`. This means that you should have a directory
structure as follows:

``` bash
`-- org
    `-- gamefactory
        `-- textgame
            `-- Game.java
```

The class should have no main method.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The class could look something like this:

``` Java
package org.gamefactory.textgame;

public class Game{

}
```

</div>

</div>

## Q2.

Compile and execute the class. Did it work? Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

It compiles but will not execute. It compiles because it is a valid Java
class but fails to execute since the class does not contain a valid main
method.

</div>

</div>

## Q3.

Add a main method to the class. The main method could simply output the
class' name, using println. The code looks something like this:

``` Java
  public static void main(String[] args) {
    System.out.println("Game");
  }
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The class could now look something like this:

``` Java
package org.gamefactory.textgame;

public class Game{

  public static void main(String[] args) {
      System.out.println("Game");
  }

}
```

</div>

</div>

## Q4.

Compile and execute the class. Did it work? Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

It both compiles and executes. It can be executed since it has a valid
main method.

</div>

</div>

## Q5.

Write one more simple class, called `Gamer`, in the package
`org.gamefactory.textgame`. This means that you should have a directory
structure as follows:

``` bash
`-- org
    `-- gamefactory
        `-- textgame
            |-- Game.java
            `-- Gamer.java
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The class could look something like this:

``` Java
package org.gamefactory.textgame;

public class Gamer{

}
```

</div>

</div>

## Q6.

Add a main method to the new class (Gamer). The main method could simply
output the class' name, using println.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The class could now look something like this:

``` Java
package org.gamefactory.textgame;

public class Gamer{

  public static void main(String[] args) {
      System.out.println("Gamer");
  }

}
```

</div>

</div>

## Q7.

Compile and execute the Gamer class. Did it work? Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

It both compiles and executes. It can be executed since it has a valid
main method.

</div>

</div>

## Q8.

Execute the Game class (the first class you wrote). Did it work? Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

It worked now as it worked before. Nothing has changed so why shouldn't
it work.

</div>

</div>

## Q9.

Change the name of the method `main` to `maine` in the Game class.
Compile and execute. Did it work? Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

Changing the name to `maine` does not satisfy the requirements Java sets
on a main method so, although the class compiles fine, the class can't
be executed.

</div>

</div>

## Q10.

Change the name of the method back to main. Change the main methods's
access modifier `public` to `private` in the Game class. Compile and
execute. Did it work? Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

Changing the access modifier to `private` does not satisfy the
requirements Java sets on a main method so, although the class compiles
fine, the class can't be executed.

</div>

</div>

## Q11.

Make the main method, in the Game class, public again. Compile and
execute. Did it work? Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

Now it compiles and can be executed again, since the class is valid Java
and the main method satisfies the requirements.

</div>

</div>

## Q12.

Ok, one more time. Let's rename the method `main` to `maine` in the Game
class. In the main method of the Gamer class we want to invoke the
`maine` method in the Game class. You can do it like this:

``` Java
 
package org.gamefactory.textgame;

public class Gamer{

  public static void main(String[] args) {
      Game.maine(null); // using a class in the same package works without import!
      System.out.println("Gamer");
  }
        
}
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The Game and Gamer classes compile. Gamer class executes fine. We can
see that the Gamer class can invoke the `maine` method in the Game
class.

</div>

</div>

## Q13.

Change the name of the `maine` back to `main`. Compile both classes and
execute the Gamer class. Did it work? Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The Game class compiles and executes fine. The Gamer class will not
compile since it invokes a method (`maine`) that does not exist (any
more) in the Game class.

</div>

</div>

# Links

## Further reading

- [Oracle Java Tutorial - Lesson: A Closer Look at the "Hello World!"
  Application](https://docs.oracle.com/javase/tutorial/getStarted/application/)
- [Oracle - Essentials, Part 1, Lesson 2: Building
  Applications](http://www.oracle.com/technetwork/java/prog-140388.html)
- [Wikipedia - Entry point](https://en.wikipedia.org/wiki/Entry_point)
- [Oracle's tutorial section on
  Classes](https://docs.oracle.com/javase/tutorial/java/javaOO/classes.html)
- [Wikipedia on Java
  classes](https://en.wikipedia.org/wiki/Java_class_file)

## Where to go next

The next page is:
[Classes\_-\_Commenting_code](Chapter_Classes\_-\_Commenting_code.md)

[« Previous](Chapter_Classes\_-\_main.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_Commenting_code.md)
