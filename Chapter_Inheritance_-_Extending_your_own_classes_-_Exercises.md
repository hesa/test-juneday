# Exercises

Let's write ourself a File browser. Since we don't yet know how to
create graphical user interfaces we'll settle for a text interface. We
need a class representing the files on the disk - the files we want to
manage. If we call this class `File` we have a name collision with the
`File` class that already exists in Java. Since we have packages this
will work fine - but it may be confusing for the reader se we need
another name for the class representing files. Let's use: `FBFile`, as
in **F**ile **B**rowser **File**.

We provide a class, `FileList`, which you can use to create a List (e g
ArrayList) files and directories. Copy the code below and save it
according to its package declaration.

\<source lang="Java\> package com.superpower.filebrowser.utils;

import java.util.List; import java.util.ArrayList; import java.io.File;

import com.superpower.filebrowser.\*;

public class FileList {

`   public static List`<FBFile>` list() {`  
`       return list(".");`  
`   }`

`   public static List`<FBFile>` list(String dir) {`  
`       return list(new File(dir));`  
`   }`  
`   `  
`   public static List`<FBFile>` list(File dir) {`

`       if ( (dir==null) || dir.isFile() ) {`  
`           return null;`  
`       }`  
`       `  
`       List`<FBFile>` list = new ArrayList`<FBFile>`();`

`       // Note that we use File below. File is a class in Java.`  
`       File[] files = dir.listFiles();`  
`       for (File file : files) {`  
`           if (file.isFile()) {`  
`               list.add(new FBFile(file.getPath()));`  
`           } else if (file.isDirectory()) {`  
`               System.err.println("Ignoring directory: " + file.getPath());`  
`           }`  
`       }`  
`       return list;`  
`   }`

}

</source>

*Note: this code uses the old File class instead the newer Path classes.
We will update this some day.*

<figure>
<img src="FBFile.png" title="FBFile class diagram" width="200" />
<figcaption>FBFile class diagram</figcaption>
</figure>

## Q1.

Let's write the class `FBFile`, with methods and parameters as follows:

- an instance variable `name` representing the actual file's name.
- a method, `name()` returning the name of the file.
- a method, `thumbnail()` returning a thumbnail image, which in our case
  will be a String "[file]".
- a constructor whith which we can set the name variable. No other
  constructor is needed. Do not create a contrsuctor with an empty
  argument list.

and the class use the package `com.superpower.filebrowser`. The package
name reflects that we're a **com**pany called Superpower and our product
is class File Browser.

*Note: We could choose several other different ways to solve this but we
will settle for this solution since we're currently practicing
inheritance*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
package com.superpower.filebrowser;

public class FBFile {

    private String name;

    public FBFile(String name) {
        this.name = name;
    }

    public String name() {
        return name;
    }

    public String thumbnail() {
        return "[file]";
    }

}
```

</div>

</div>

## Q2.

Write a class called `TextMain` with a main method. We suggest you use
the method `list` in the class, `FileList` listed above that returns a
List (ArrayList inherits from List) of files. You can get a list of
files from that class like this:
`List`<FBFile>` files = FileList.list();`The class should use the
package name `com.superpower.filebrowser.main`

We provide a zip file
[:Media:Inheritance-files.zip](\_Media_Inheritance-files.zip.md) where
you can find some example/sample files. Download and unpack the zip
file. Make sure that the `files` directory (in the zip file) is located
in the same directory as where you com directory is located. We provide
a file listing below to (hopefully) make things clearer:

``` bash
.
|-- com
|   `-- superpower
|       `-- filebrowser
|           |-- FBFile.java
|           |-- main
|           |   `-- TextMain.java
|           `-- utils
|               `-- FileList.java
`-- files
    |-- directory
    |   `-- new-file.txt
    |-- hello
    |-- hello.c
    |-- medium.txt
    |-- Sample.java
    `-- small.txt
```

Print the list to stdout using `System.out.println` in a loop, one
FBFile at the time, to see the files. Add this code to TextMain and
compile.

Enter the `files/` directory you extracted from the zip file, and
execute the program. When entering the directory Java will no longer
find your class if your using the same command line as before. We need
to tell java to look for our Java classes in the parent directory:

``` Bash
$ java -cp ../ com.superpower.filebrowser.main.TextMain
```

*Note:you should enter the `files` directory before you start your
program, hence the `-cp` flag passed to Java. The -cp flag stands for
class path and tells Java where to look for the `com/` directory, which
will let Java also find the TextMain class which is in the relative path
`../com/superpower/filebrowser/main/TextMain.class`* .

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
package com.superpower.filebrowser.main;

import java.util.List;

import com.superpower.filebrowser.utils.FileList;
import com.superpower.filebrowser.FBFile;

public class TextMain {

    public static void main(String[] args) {

        List<FBFile> files = FileList.list();

        for (FBFile f : files) {
            System.out.println("f: " + f);
    }

    }

}
```

</div>

</div>

## Q3.

Change the output, in the main method of the TextMain class, so that it
prints the thumbnail of the file followed by the name of the file.

The output should look something like this:

``` Bash
[file] ./medium.txt
[file] ./small.txt
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

Suggested solution:

Change the main method to something like this:

``` Java
    public static void main(String[] args) {

        List<FBFile> files = FileList.list();

        for (FBFile f : files) {
            System.out.println(f.thumbnail() + " " + f.name());
        }

    }
```

</div>

</div>

## Q4.

It's a bit disappointing not adding directories to the list of files and
instead see a warning printout (see below). Good thing we have already
written some code for you to solve this. Do the following to make things
work a bit better. In the class `FileList` we want you to remove the
call to `System.err.println` and instead add code that adds the
directory as an FBFile (see below).

Example of warning printouts:

``` Bash
Ignoring directory: ./com
Ignoring directory: ./files
```

Code to add directories:

``` Java
            } else if (file.isDirectory()) {
                list.add(new FBFile(file.getPath()));                                                  
            }
```

*Note: you hopefully think that it is not very clever to create and add
a FBFile in both branches of the if-statement. We agree, but want you to
keep it this way since we will change one of the statements in the
coming exercise.*

Compile and execute again.

<figure>
<img src="FBDir_extends_FBFile.png"
title="FBDir extends FBFile class diagram" width="200" />
<figcaption>FBDir extends FBFile class diagram</figcaption>
</figure>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
            } else if (file.isDirectory()) {
                //             } else if (file.isDirectory()) {
                list.add(new FBFile(file.getPath()));
            }
```

</div>

</div>

## Q5.

It is rather confusing for the user to see a directory listed as a file,
even if a directory is a file in Java. Let's sub class `FBFile`. Create
a new class `FBDir` extending `FBFile`. The class should override the
method `thumbnail` and return "[dir ]" instead.

Compile and execute again. Nothing happened. Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
package com.superpower.filebrowser;

public class FBDir extends FBFile {

    public FBDir(String name) {
        super(name);
    }

    public String thumbnail() {
        return "[dir ]";
    }
    
}
```

Nothing happened since we've only created a class which no one uses.

</div>

</div>

Also make sure to change the method `list` in the class `FileList` so
that it creates an `FBDir` object when it finds a directory.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
           if (file.isFile()) {
               list.add(new FBFile(file.getPath()));
            } else if (file.isDirectory()) {
               list.add(new FBDir(file.getPath()));
            }
 
```

</div>

</div>

## Q6.

Create a class called `FBJavaFile` that will represent Java files.
Change to logic of `FileList` to create FBJavaFile instances if it finds
a Java file. The class should override the method thumbnail and return
"[java]" instead.

*Hint: to check if a string ends with a string you can use the method
`endsWith` in String. If you write `name.endsWith("am")` we will get
true returned if `name` ends with "am" and false otherwise.*

**Concluding remarks**: We can see that it is rather easy to create
subclasses to `FBFile` and use them accordingly. It would be fairly easy
to extend this software to be able to handle all sorts of files. This
will, however, mean that we'll have tons of classes (one per file type)
with basically the same content. Are we gaining a lot by using
inheritance? Would it be easier to let FBFile have a property (e g an
instance variable) representing the file type?

*Note: in the root of the
`it-is-possible-to-extend-your-own-classes`directory you'll find a file
called `Makefile`. Feel free to use it with the `make` command. Make
(together with a Makefile) is a tool to control the building/compilation
of software.*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
package com.superpower.filebrowser;

public class FBJavaFile extends FBFile {

    public FBJavaFile(String name) {
        super(name);
    }

    public String thumbnail() {
        return "[java]";
    }
    
}
```

Complete FileList (suggested) class:

``` Java
package com.superpower.filebrowser.utils;

import java.util.List;
import java.util.ArrayList;
import java.io.File;

import com.superpower.filebrowser.*;


public class FileList {

    public static List<FBFile> list() {
        return list(".");
    }

    public static List<FBFile> list(String dir) {
        return list(new File(dir));
    }
    
    public static List<FBFile> list(File dir) {

        if ( (dir==null) || dir.isFile() ) {
            return null;
        }
        
        // By returning a List we can chose any the subclasses (in
        // this case actually sub interfaces - more on that in the
        // coming chapter) and change it afterwards, since the users
        // of this method only uses the methods as "provided" by List
        List<FBFile> list = new ArrayList<FBFile>();
        
        File[] files = dir.listFiles();
        for (File file : files) {
            if (file.isFile()) {
                if (file.getPath().endsWith(".java")) {
                    list.add(new FBJavaFile(file.getPath()));
                } else {
                    list.add(new FBFile(file.getPath()));
                }
            } else if (file.isDirectory()) {
                // System.err.println("Ignoring directory: " + file.getPath());
                //
                //list.add(new FBFile(file.getPath()));
                list.add(new FBDir(file.getPath()));
            }
        }
        return list;
    }

}
```

</div>

</div>

# Links

## Solutions/source code

## Further reading

- [Google Books - Joshua Bloch - Effective Java on
  hashcodes](https://books.google.se/books?id=ka2VUBqHiWkC&pg=PA45&lpg=PA45&dq=joshua+bloch+hashcode&source=bl&ots=yZJkNkq0V0&sig=WrATKE4gw-ZcK1xi7IQxeapYc88&hl=en&sa=X&ved=0ahUKEwik0vf_xcDPAhXKCywKHZ9QCNwQ6AEIPTAF#v=onepage&q=joshua%20bloch%20hashcode&f=false)
- [Java practices -
  hashcodes](http://www.javapractices.com/topic/TopicAction.do?Id=28)
- [Oracle tutorial -
  Inheritance](http://docs.oracle.com/javase/tutorial/java/IandI/subclasses.html)
- [Oracle tutorial - Simpler
  version](http://docs.oracle.com/javase/tutorial/java/concepts/inheritance.html)
- [Java World - Inheritance
  I](http://www.javaworld.com/article/2987426/core-java/java-101-inheritance-in-java-part-1.html)
- [Java World - Inheritance
  II](http://www.javaworld.com/article/2987584/core-java/java-101-inheritance-in-java-part-2.html)
- [Oracle tutorial -
  Polymorphism](https://docs.oracle.com/javase/tutorial/java/IandI/polymorphism.html)
- [Oracle tutorial - Summary of
  inheritance](https://docs.oracle.com/javase/tutorial/java/IandI/summaryinherit.html)
- [Oracle tutorial - Questions and Exercises:
  Inheritance](https://docs.oracle.com/javase/tutorial/java/IandI/QandE/inherit-questions.html)
- [tutorialspoint - Java -
  Inheritance](https://www.tutorialspoint.com/java/java_inheritance.htm)
- [javaworld - Java 101: Inheritance in Java, Part
  1](http://www.javaworld.com/article/2987426/core-java/java-101-inheritance-in-java-part-1.html)
- [javaworld - Java 101: Inheritance in Java, Part
  2](http://www.javaworld.com/article/2987584/core-java/java-101-inheritance-in-java-part-2.html)
- [javaworld - Java 101: Polymorphism in
  Java](http://www.javaworld.com/article/3033445/learn-java/java-101-polymorphism-in-java.html)

## Where to go next

Next page is:
[Inheritance\_-\_Examples_from_Swing](Chapter_Inheritance\_-\_Examples_from_Swing.md)

[« Previous](Chapter_Inheritance\_-\_Extending_your_own_classes.md) •
[Book TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Inheritance\_-\_Examples_from_Swing.md)
