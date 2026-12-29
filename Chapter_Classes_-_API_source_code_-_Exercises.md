# Exercises on the source code for API classes

Locate the file `src.zip` on your system. It should be located in the
Java installation directory, for instance under the JDK1.8XXX directory
(the exact location might vary a little from computer system to computer
system).

If you are on a Mac, try this:

``` Bash
$ find /Library/Java -name 'src.zip'
```

If (still on a Mac) you can't find it there, find out where to look by
issuing the command `/usr/libexec/java_home` which should tell you where
to look for the file (using find as above).

On Windows you should look in your Java installation directory,
typically `C:\Program Files\Java\jdk1.8.0\` (note the version number
being a part of the folder name - change accordingly).

Copy this zip file to your home directory and some directory under it
(we suggest that you start by creating a directory somewhere under your
home directory and copy the zip file to that place).

Enter the directory where you put your copy of src.zip. Unzip the zip
file (this will create a lot of new files and directories, which is why
we **strongly urge you to do this in a new directory dedicated for this
exercise**).

``` bash
$ unzip src.zip
```

Let's study the directory structure from this zip file a little. It is
the directory tree under the `java` directory we are most interested in.
List the contents of the `java` directory.

## Q1

What are the folder names under the java directory?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The folder names under the java directory are
`applet beans lang net rmi sql time awt io math nio security text util`

</div>

</div>

## Q2

Do you recognize any of the folder names from package names? Change
directory to the relative path `java/lang/`. List the file String.java:

``` bash
$ cd java/lang
$ ls String.java
```

***Note**: if you're using jdk10 chances are that the directory `java`
is no longer in the root so you may have to change directory to
`java.base` (e g `cd java.base`).*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

You might recognize `lang`, and `util` which are part of the packages
`java.lang` and `java.util`. Remember, package names are relative paths,
so the package `java.lang` corresponds to the path `java/lang` and the
package `java.util` corresponds to the path `java/util` and the paths
really exists also for the compiled class files used in runtime (class
files are organized in the java installation in the file `rt.jar` in the
exact same directory structure as in the zip file used here with the
source code files).

</div>

</div>

## Q3

<img src="Less_java_lang_String_java.png"
title="Using less to view java/lang/String.java" width="400"
alt="Using less to view java/lang/String.java" /> Does the file
java/lang/String.java exist?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

Yes, it exists!

</div>

</div>

Let's look inside the file. You may open String.java in an editor, or if
you think it is easier to stay in the terminal, you can use a pager,
such as `less` (to move around a file in less, use the arrow keys, to
quit you press "q").

## Q4

What is the package declaration in the source code for String?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

`package java.lang;`

</div>

</div>

## Q5

How many methods called toUpperCase can you find in the source code for
String?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

2 methods exist with the name toUpperCase

</div>

</div>

## Q6

Locate the definition of the method toUpperCase() (with no arguments).
What is the return type of that method?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The return type of the toUpperCase() method is `String`

</div>

</div>

## Q7

Go to the online API documentation for String (use a search engine if
you don't know the address by heart). How many methods called
toUpperCase does the documentation list?

> **Hint:** For Java 7, the online API is located at [this
> page](https://docs.oracle.com/javase/7/docs/api/java/lang/String.html)
> and for Java 8, it is located at [this
> page](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html).
>
> A great way to quickly find the online API documentation for a class,
> is to [use a search
> engine](https://www.google.se/search?q=java.lang.string+se8) to find
> it. A good search phrase for the documentation of String would be
> [java.lang.string
> se8](https://www.google.se/search?q=java.lang.string+se8) for the Java
> 8 version. Often, [you don't need to include the package
> name](https://www.google.se/search?q=java+stringbuilder+se8), simply
> search for *java ClassName* where ClassName could be e.g. *arraylist*.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The documentation also lists two methods called toUpperCase

</div>

</div>

## Q8

Also in the online API documentation, lookup

``` Java
toUpperCase()
```

(with no arguments). Can you see that the return type is the same as in
the source code?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

Yes, the return type is listed as String also in the documentation

</div>

</div>

## Q9

Now, look at the source code for java.lang.System. Are there any
constructors?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

Yes, there is one constructor in java.lang.System, `private System(){}`

</div>

</div>

## Q10

What is the access modifier for the constructor(s)?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The access modifier of the only constructor in System is `private`

</div>

</div>

## Q11

Can you create an instance of System?

> **Hint:** If you don't know the answer from looking at the
> constructors, try to write a small program and to the following in the
> main method: `System sys = new System();`

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

It is not possible to call a private member of a class, and since the
only constructor is private, it is not possible to create an instance of
java.lang.System!

</div>

</div>

## Q12

Locate the class variable with the name `out`. What is the full
declaration of `out`?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The full declaration of `out` in System is:
`public final static PrintStream out = null;`

</div>

</div>

## Q13

Can we use `out` from another class?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

Yes, `out` is declared public, so we can use it from another class!

</div>

</div>

## Q14

Have you used `out` before?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

Yes, you have used it many times, for printing to the standard out
stream like this: `System.out.println("hello");`, for instance. The
variable `out` is of type "reference to PrintStream" and PrintStream has
an instance method called `println` which you have used many times.

</div>

</div>

## Q15

How would we use `out` from another class?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

`out` is declared `public static`, so the syntax from another class
would be `System.out`

</div>

</div>

## Q16

What is the full class name (the qualified name) of the class which
`out` is a reference to?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The `out` is of type reference to `java.io.PrintStream`

</div>

</div>

## Q17

How can the System class use the name `PrintStream` which is defined in
another class in another package?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

1.  The class System has an import statement saying `import java.io.*;`
    which allows System to use the shorter class name `PrintStream` for
    `java.io.PrintStream`

How did we know that it must be the `import java.io.*;` that allowed
them to say only `PrintStream` instead of the real, longer, name
`java.io.PrintStream`?

Well... A lot of named classes were imported, like:

- import java.lang.reflect.Executable;
- import java.lang.annotation.Annotation;
- import java.security.AccessControlContext;
- import java.util.Properties;
- import java.util.PropertyPermission;
- import java.util.StringTokenizer;
- import java.util.Map;
- import java.security.AccessController;
- import java.security.PrivilegedAction;

etc...

But in that list of explicitly named classes, PrintStream was missing.
Hmmmm... So why didn't they have to use the long (full) name
java.io.PrintStream when they declared the `out` variable?

The answer **must** be that some import statement was used **without**
explicitly naming the `PrintStream` class!

The answer, thus, must be the only import statement which doesn't
explicitly name a class, e.g.: `import java.io.*;`

So, from this we learn, that importing a "directory" or "package" using
the `*` in place of a Type name, means, *"this is also a package, from
which we are using a lot of names"* .

In fact, if we do:

``` Bash
$ ls java/io/
```

then, we'd get a list of many types in that package, one of which is
PrintStream.java. So the really long answer is:

"Since the java.io.PrintStream class is not explicitly imported, it must
be the only import statement left, which was the one that used the `*`."

Probably, they used the `*` because, they were using a lot of named
types from the java.io package, so it was simply more practical to
import all of those names.

</div>

</div>

## Q18

Next, look at the source code for java.lang.Math. Can you create an
instance of Math? Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

No, you cannot create an instance of Math, because the only constructor
is private.

</div>

</div>

## Q19

Are there any instance methods in java.lang.Math?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

No, there are only static (class) methods in java.lang.math

</div>

</div>

## Q20

How many methods are called `max`?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

There are four methods in java.lang.Math called `max`

</div>

</div>

## Q21

What are the differences between the various versions of `max()`?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The parameters differ. Max returns the greater of two numbers, and is
defined for comparing:

- Two int numbers
- Two long numbers
- Two float numbers
- Two double numbers

This is called "overloading" a method. You provide variations of a
method with the same name, but different arguments.

</div>

</div>

# Links

## Where to go next

Next page is:
[Classes\_-\_Other_keywords](Chapter_Classes\_-\_Other_keywords.md)

[« Previous](Chapter_Classes\_-\_API_source_code.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_Other_keywords.md)
