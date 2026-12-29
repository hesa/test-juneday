# Exercises - Our first Java program chapter

The file Simple.java:

``` Java
import lib.Greeter;

public class Simple {

    public static void main(String[]args) {

        Greeter hello = new Greeter();
        Greeter hi    = new Greeter("Hi, I am simple");

        hello.greet();
        hi.greet();
    }

}
```

This program defines a new Java "class" called Simple. What characters
do you think symbolizes the start of the class, and the end of the class
respectively? (You do not need to understand what a Java class is yet!
This is just a reading exercise.)

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

The symbol signifying "begin" is:

``` Java
{
```

It's called "left [curly brace](Term_curly-brace.md)". It is said to
start (begin) a block, in this case a block of code for the class
definition.

The symbol signifying "end" is:

``` Java
}
```

It's called "right [curly brace](Term_curly-brace.md)". It is said to
end a block, in this case a block of code for the class definition.

</div>

</div>

The class Simple declares a "method" called main. What characters do you
think symbolizes the start of the method, and the end of the method
respectively? (You do not need to understand what a method is yet! This
is just a reading exercise.)

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

The same symbols for start and end are used: `{` and `}` respectively.
This time they are said to start and end a block for the method main.
The block is everything between the two [curly
braces](Term_curly-brace.md).

</div>

</div>

What names used in this small program starts with a capital letter?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

These are the names beginning with a capital letter:

- ``` Java
  Greeter
  ```

- ``` Java
  Simple
  ```

- ``` Java
  String
  ```

They are all names of [Java Classes](Class.md). `String` is a Java
class that comes with the Java development kit (our Java environment).
The rest are classes that we have written for you. `Simple` is the class
in which the small program above is defined. It, in turn, uses `Greeter`
which is a class we have written for you and is actually located in the
lib directory. `String` is used in the definition of the main method.
It's significance and use will be discussed later on. It is not used in
this simple program, but needs to be part of the main method
declaration.

</div>

</div>

## Instructions for setting up the program

Start by creating a directory for this chapter (you may call it what you
want but "our-first-java-program" could be a decent name).

Enter that directory and create a directory called "lib" (for the lib
package where the Greeter.java should be).

Download Simple.java to the "our-first-java-program" directory (or
whatever you called the directory).

Download Greeter.java to the "lib" directory. You should now have the
following structure:

    .
    |-- lib
    |   `--Greeter.java
    `--Simple.java

Still in the directory where you have downloaded Simple.java (and also
put the lib directory!), do the following to compile and run:

``` bash
$ javac Simple.java
$ java Simple
```

## Now run it!

Follow the instructions above to set up the directories, download the
source code, and, compile and run the Simple program.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

See Videos for compiling and running
[(eng)](https://vimeo.com/173330126)
[(swe)](https://vimeo.com/173329944)

</div>

</div>

# Links

## Further reading

- [Optional extra exercises
  (Oracle)](https://docs.oracle.com/javase/tutorial/getStarted/QandE/questions.html)

## Where to go next

Next page is: [Variables and types](Chapter_Variables_and_types.md)
