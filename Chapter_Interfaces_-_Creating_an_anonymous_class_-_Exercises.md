No "official" exercises in this chapter. The previous chapter on
anonymous classes was just for reading! We do however have some
non-tested exercises for you if you feel like it - it would also help us
a lot if you give feedback.

We recommend that you read this: [Oracle tutorial - Anonymous
classes](https://docs.oracle.com/javase/tutorial/java/javaOO/anonymousclasses.html)
and also all links for further reading on the previous page and this
one.

# Exercises on Creating an anonymous class (not yet official)

## Q1

Let's continue with the class (`TestAnonymous`) from the previous
chapter. [Download](Download_files.md) the java file
[TestAnonymous.java](https://raw.githubusercontent.com/progund/interfaces/master/creating-anonymous/TestAnonymous.java).

Compile the class and execute it (just as in the previous chapter):

``` bash
$ javac TestAnonymous.java && java TestAnonymous
Unsorted: 
[CEPA, bepa, APA, ABBA, DEPA, Baba]
Sorted disregarding case:
[ABBA, APA, Baba, bepa, CEPA, DEPA]
Sorted using String's default compareTo:
[ABBA, APA
```

Give some seconds to reflect on what you've just learned about creating
an anonymous class in the following code:

``` java
Collections.sort(strings, new Comparator<String>(){
        @Override
        public int compare(String first, String other){
          return first.toLowerCase().compareTo(other.toLowerCase());
        }
      });
```

Can we see any trace of this? Try the following `ls -al`:

``` bash
$ ls 
'TestAnonymous$1.class'   TestAnonymous.class   TestAnonymous.java
```

What do you think `TestAnonymous$1.class` represent?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The class file `TestAnonymous$1.class` is actually the compiled version
of the class we anonymously created.

</div>

</div>

## Q2

Let's inspect this class file a bit, using the tool
[`javap`](Java_Tools_Javap.md). Try the following:

``` bash
$ javap TestAnonymous\$1.class 
```

You should see something like:

``` bash
$ javap TestAnonymous\$1.class 
Compiled from "TestAnonymous.java"
final class TestAnonymous$1 implements java.util.Comparator<java.lang.String> {
  TestAnonymous$1();
  public int compare(java.lang.String, java.lang.String);
  public int compare(java.lang.Object, java.lang.Object);
}
```

Try to explain what
`TestAnonymous$1 implements java.util.Comparator<java.lang.String>`

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

You're actually seeing the class you created anonymously. Java created
the class, with the name `TestAnonymous$1` for you.

</div>

</div>

## Q3

Now, it is your time to do some coding. Create a class (in a separate
file) called `ReversedStringComparator` that has a `compareTo` method
like this:

``` java
  public int compare(String first, String other){
    return first.toLowerCase().compareTo(other.toLowerCase());
  }
```

The class should be possible to use as a comparator for `String`s.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested class implementation.

<div class="mw-collapsible-content">

``` java
public class ReversedStringComparator {
  
  public int compare(String first, String other){
    return first.toLowerCase().compareTo(other.toLowerCase());
  }

}
```

</div>

</div>

Compile the class:

``` bash
$ javac ReversedStringComparator.java 
```

All fine? Well, yes and no. Yes since it compiles fine. But no, since
the class (as our suggestion looks) is not complete. We wanted to use
the class as a comparator of strings so we need to tell javac that we
are iimplementing the `Comparator` interface. But first, lets try using
`@Override`, like this:

``` java
public class ReversedStringComparator  {
  
  @Override
  public int compare(String first, String other){
    return other.toLowerCase().compareTo(first.toLowerCase());
  }

}
```

Compile again:

``` bash
$ javac ReversedStringComparator.java ReversedStringComparator.java:3: error: method does not override or implement a method from a supertype
  @Override
  ^
1 error
```

Uh oh.... why? With `@Override` we're asking javac to make sure that
we're overriding (ann existing) method called `compare` which we do not
since we're inheriting from Object which has no such method and we're
implementing NO interfaces. Solution? .... Well if we want to use this
class as a `Comparator` we need to specifiy that we're implementing this
interface:

``` java
import java.util.Comparator;

public class ReversedStringComparator implements Comparator<String> {
  
  @Override
  public int compare(String first, String other){
    return other.toLowerCase().compareTo(first.toLowerCase());
  }

}
```

Ok, let's compile:

``` bash
$ javac ReversedStringComparator.java 
```

## Q4

Let's use the class above (`ReversedStringComparator`) in the class
`TestAnonymous`. Add a call to `sort` using a new `TestAnonymous` object
as comparator. Here's a snippet from the file `TestAnonymous.java`

``` java
    System.out.println("Sorted disregarding case:");
    System.out.println(strings);
    Collections.sort(strings);
    System.out.println("Sorted using String's default compareTo:");
    System.out.println(strings);

    Collections.sort(strings, new ReversedStringComparator());
    System.out.println("Sorted using ReversedStringComparator:");
    System.out.println(strings);
```

The class should be possible to use as a comparator for `String`s.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested class implementation.

<div class="mw-collapsible-content">

``` java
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

    Collections.sort(strings, new ReversedStringComparator());
    System.out.println("Sorted using ReversedStringComparator:");
    System.out.println(strings);

  }
}
```

</div>

</div>

Compile and execute:

``` bash
$ javac *.java
$ java TestAnonymous 
Unsorted: 
[CEPA, bepa, APA, ABBA, DEPA, Baba]
Sorted disregarding case:
[ABBA, APA, Baba, bepa, CEPA, DEPA]
Sorted using String's default compareTo:
[ABBA, APA, Baba, CEPA, DEPA, bepa]
Sorted using ReversedStringComparator:
[DEPA, CEPA, bepa, Baba, APA, ABBA]
```

Ok, the new class seems to be sorting in reversed. Fantastic guys. Nobel
prize just around the corner? No. But let's ponder a bit. We have now
created a separate class `ReversedStringComparator` that can sort a list
alphabetically (or lexicographically as some would put it). Ok, big
deal? Well, it's not. But in the next question you should do the same
(order reversed) using an anonymous class.

## Q5

Let's use the code that does the job from the previous exercise:

``` java
  @Override
  public int compare(String first, String other){
    return other.toLowerCase().compareTo(first.toLowerCase());
  }
```

Ok, if we would like to go a bit further you could say that this code is
what matters:

``` java
    return other.toLowerCase().compareTo(first.toLowerCase());
```

...and we agree. But for now the method is what we want to use in an
anonymous class. So let's replace tehe following (rather new) code in
the `TestAnonymous` class:

``` java
    Collections.sort(strings, new ReversedStringComparator());
    System.out.println("Sorted using ReversedStringComparator:");
    System.out.println(strings);
```

with an anonymous class. Compile and execute:

``` bash
$ javac TestAnonymous.java  ReversedStringComparator.java 
$ java TestAnonymous 
Unsorted: 
[CEPA, bepa, APA, ABBA, DEPA, Baba]
Sorted disregarding case:
[ABBA, APA, Baba, bepa, CEPA, DEPA]
Sorted using String's default compareTo:
[ABBA, APA, Baba, CEPA, DEPA, bepa]
Sorted using ReversedStringComparator:
[DEPA, CEPA, bepa, Baba, APA, ABBA]
```

Ok, the new class seems to be sorting in reversed. Fantastic guys. Nobel
prize just around the corner? No. But let's ponder a bit. We have now
created a separate class `ReversedStringComparator` that can sort a list
alphabetically (or lexicographically as some would put it). Ok, big
deal? Well, it's not. But in the next question you should do the same
(order reversed) using an anonymous class.

Compile and execute:

``` bash
$ javac TestAnonymous.java 
$ java TestAnonymous 
Unsorted: 
[CEPA, bepa, APA, ABBA, DEPA, Baba]
Sorted disregarding case:
[ABBA, APA, Baba, bepa, CEPA, DEPA]
Sorted using String's default compareTo:
[ABBA, APA, Baba, CEPA, DEPA, bepa]
Sorted using another anonymous class:
[DEPA, CEPA, bepa, Baba, APA, ABBA]
```

The class should be possible to use as a comparator for `String`s.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested class implementation.

<div class="mw-collapsible-content">

``` java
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

    /* Using separate class 
       Collections.sort(strings, new ReversedStringComparator());
       System.out.println("Sorted using ReversedStringComparator:");
       System.out.println(strings);
     */
    
    Collections.sort(strings, new Comparator<String>(){
        @Override
        public int compare(String first, String other){
          return other.toLowerCase().compareTo(first.toLowerCase());
        }
      });
    System.out.println("Sorted using another anonymous class:");
    System.out.println(strings);

  }
}
```

</div>

</div>

A version of the file `TestAnonymous.java` with all the above changes
can be [downloaded](Download_files.md) from:
[TestAnonymous.java](https://raw.githubusercontent.com/progund/interfaces/master/creating-anonymous-exercises/TestAnonymous.java).
If you would like a verison of the `ReversedStringComparator` class,
download it from here:
[ReversedStringComparator.java](https://raw.githubusercontent.com/progund/interfaces/master/creating-anonymous-exercises/ReversedStringComparator.java).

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

Next page is:
[Interfaces\_-\_Rules_and_syntax](Chapter_Interfaces\_-\_Rules_and_syntax.md)

[« Previous](Chapter_Interfaces\_-\_Creating_an_anonymous_class.md) •
[Book TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Interfaces\_-\_Rules_and_syntax.md)
