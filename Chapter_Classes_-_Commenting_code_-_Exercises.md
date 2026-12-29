# Exercises on commenting code

## Q1

Create a file like the one below (note that the file is in a package and
you need to create (and use) a corresponding directory structure).

``` Java
 
package org.commenteers;

public class Simple{

  public static void main(String[] args) {
        System.out.println("Simple class to test comments");

        for (int i=0; i<10; i++) {
            System.out.println("  i: " + i);
        }
  }

}
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Just create it in the correct directory structure!

</div>

</div>

## Q2

Write a comment before the main method saying "This is the main method".

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggestion:

``` Java
 
package org.commenteers;

public class Simple{

  // This is the main method
  public static void main(String[] args) {
    System.out.println("Simple class to test comments");

    for (int i=0; i<10; i++) {
      System.out.println("  i: " + i);
    }
  }
}
```

</div>

</div>

## Q3

Change the class so that the first println statement is ignored by the
compiler. Use single line comment to achieve this.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggestion:

``` Java
 
package org.commenteers;

public class Simple{

  // This is the main method
  public static void main(String[] args) {
    //System.out.println("Simple class to test comments");

    for (int i=0; i<10; i++) {
      System.out.println("  i: " + i);
    }
  }
}
```

</div>

</div>

## Q4

Write an introduction text to the class using multi line comments.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggestion:

``` Java
 
package org.commenteers;

/*
 *
 * This class is something the authors forced us to work with
 * The class really does nothing useful and all we'll ever get
 * out of it is how to comment things... but, hey that's kind of useful!
*/

public class Simple{

  // This is the main method
  public static void main(String[] args) {
    //System.out.println("Simple class to test comments");

    for (int i=0; i<10; i++) {
      System.out.println("  i: " + i);
    }
  }
}
```

</div>

</div>

## Q5

Change the class so that the for loop is not executed (enclose it in a
multi line comment)

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggestion:

``` Java
 
package org.commenteers;

/*
 *
 * This class is something the authors forced us to work with
 * The class really does nothing useful and all we'll ever get
 * out of it is how to comment things... but, hey that's kind of useful!
*/

public class Simple{

  // This is the main method
  public static void main(String[] args) {
    //System.out.println("Simple class to test comments");

    /*
    for (int i=0; i<10; i++) {
      System.out.println("  i: " + i);
    }
    */
  }
}
```

</div>

</div>

# Links

## Further reading

- [Oracle - Tutorial -
  Comments](https://docs.oracle.com/javase/tutorial/getStarted/application/index.html#COMMENTS)
- [Google Java Style
  Guide](https://google.github.io/styleguide/javaguide.html#s4.8.6-comments)
- [Oracle - How to Write Doc Comments for the Javadoc
  Tool](http://www.oracle.com/technetwork/articles/java/index-137868.html)
- [Wikipedia on Java
  classes](https://en.wikipedia.org/wiki/Java_class_file)
- [Wikipedia - Comparison of programming languages -
  comments](https://en.wikipedia.org/wiki/Comparison_of_programming_languages_(syntax)#Comments)
- [Oracle - (old) - Code convention -
  Comments](http://www.oracle.com/technetwork/java/codeconventions-141999.html)

## Where to go next

Next page is:
[Classes\_-\_Declaring_variables](Chapter_Classes\_-\_Declaring_variables.md)

[« Previous](Chapter_Classes\_-\_Commenting_code.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_Declaring_variables.md)
