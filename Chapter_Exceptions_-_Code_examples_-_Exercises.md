# Exercises

## 1 - What could go wrong when trying to write to a file

Name three things which could go wrong when we open a file which we
later want to write to. What do you think the corresponding exceptions
are called? (This is not something you need to memorize for the exam -
if this book is used in a course. Rather, we will encourage you to think
about cases which can go wrong, and investigate the API to get hints
about how it works!)

*Hint: The
[FileOutputStream](https://docs.oracle.com/javase/7/docs/api/java/io/FileOutputStream.html)
class might have some hints, regarding files - look at the constructors*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

- The file might exist but actually be a directory - not good ;-) -
  FileNotFoundException
- The file cannot be created by us (filesystem/OS says NO!) -
  SecurityException
- The file exists, but we cannot open it for some reason -
  SecurityException

Actually, the constructor for FileOutputStream(File f) will additionally
throw a NullPointerException if the reference for the file object used
in the constructor which takes a File reference is null. But this is a
programmer error, and not a problem with opening files in general!

</div>

</div>

## 2 - The JavaReader

In this exercise, we'll have a small application which can read and
print the contents of a java source code file. The main uses the class
JavaReader (provided as source code) to create an object and call the
readAndPrint() method on this object.

However, the readAndPrint() method calls some API method which throw
IOExceptions, so we must fix this in order to be able to compile!

This is the source tree for the code in this example:

``` bash
.
`-- org
    `-- corporation
        |-- files
        |   `-- JavaReader.java
        `-- main
            `-- Main.java
```

By now, it should be fairly clear to you that the application consists
of two classes from two packages:

- org.corporation.files.JavaReader
- org.corporation.main.Main

It's your first task to create the classes as source code files in the
correct directory structure. Start by creating the directories:

``` bash
$ mkdir -p org/corporation/files
$ mkdir -p org/corporation/main
```

Next create the sourcode files (for instance by opening atom giving it
the argument org/corporation/files/JavaReader.java for the first file,
then creating the other file in a similar fashion in
org/corporation/files/main/Main.java ). These are code listings of the
classes:

``` Java
package org.corporation.main;
import org.corporation.files.JavaReader;

public class Main{
  public static void main(String[] args){
    JavaReader reader = new JavaReader("org/corporation/files/wrong.java");
    reader.readAndPrint();
  }
}
```

And:
<img src="JavaReader.png" title="JavaReader class diagram" width="200"
alt="JavaReader class diagram" />

``` Java
package org.corporation.files;
import java.io.IOException;
import java.io.BufferedReader;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.charset.Charset;
import java.nio.file.FileSystems;

public class JavaReader{
  private String file;
  public JavaReader(String file){
    this.file = file;
  }
  public void readAndPrint(){
    Path path = FileSystems.getDefault().getPath(file);
    BufferedReader reader =
      Files.newBufferedReader(path,Charset.forName("US-ASCII"));
    String line = null;
    while ((line = reader.readLine()) != null) {
      System.out.println(line);
    }
  }
}
```

So, the main method creates an instance of
org.corporation.files.JavaReader giving the constructor one argument
`"org/corporation/files/wrong.java"`. This is meant to create a
JavaReader which knows the name and relative path of a Java-file.

Next, main tries to call readAndPrint() on the object just created. But
the readAndPrint() won't be compiled, since the method uses calls which
may throw an IOException. So the readAndPrint() must be changed somehow.

Compile the org/corporation/main/Main.java application.

``` bash
$ javac org/corporation/main/Main.java
```

The compiler will say:

``` bash
./org/corporation/files/JavaReader.java:19: error: unreported exception IOException; must be caught or declared to be thrown
      Files.newBufferedReader(path,Charset.forName("US-ASCII"));
                             ^
./org/corporation/files/JavaReader.java:21: error: unreported exception IOException; must be caught or declared to be thrown
    while ((line = reader.readLine()) != null) {
                                  ^
2 errors
```

Change the readAndPrint() method in
org/corporation/files/JavaReader.java so that it declares that it
`throws IOException`. Recompile.

What you just did, was to pass on the responsibility for the IOException
to the caller of readAndPrint(), which is the main method. But the main
method doesn't have a try-block with a handler for IOException. So the
compiler will now complain:

``` bash
org/corporation/main/Main.java:6: error: unreported exception IOException; must be caught or declared to be thrown
    reader.readAndPrint();
                       ^
1 error
```

Just as we suspected. Next, add a try-block in main, with a catch-block
which catches an IOException. You will need to import
`java.io.IOException` in the Main class for this to work. The following
is a hint for how to write the try-catch handler in the main method:

``` Java
try{
  // call the method here
}catch(IOException e){
  // Print an error message, print e (or ask e for the message it might have using e.getMessage() )
  // See the slides and video for examples
}
```

Compile again and confirm that compilation works.

Now run the program:

``` bash
$ java org.corporation.main.Main
```

Note that there's an error message (because the code can't find the file
called "org/corporation/files/wrong.java" (because there is no such
file). If your handler in Main printed the reference to the exception,
e, this is an example result:

``` Java
Something went wrong: java.nio.file.NoSuchFileException: org/corporation/files/wrong.java
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

Suggested source for JavaReader:

``` Java
package org.corporation.files;
import java.io.IOException;
import java.io.BufferedReader;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.charset.Charset;
import java.nio.file.FileSystems;

public class JavaReader{
  private String file;
  public JavaReader(String file){
    this.file = file;
  }
  public void readAndPrint() throws IOException{
    Path path = FileSystems.getDefault().getPath(file);
    BufferedReader reader =
      Files.newBufferedReader(path,Charset.forName("US-ASCII"));
    String line = null;
    while ((line = reader.readLine()) != null) {
      System.out.println(line);
    }
  }
}
```

The suggested code for Main is (note the import statement of
IOException):

``` Java
package org.corporation.main;
import java.io.IOException;
import org.corporation.files.JavaReader;
public class Main{
  public static void main(String[] args){
    JavaReader reader = new JavaReader("org/corporation/files/wrong.java");
    try{
      reader.readAndPrint();
    }catch(IOException e){
      System.err.println("Something went wrong: " + e);
    }
  }
}
```

</div>

</div>

## 3 - The JavaReader - with chained (wrapped) RuntimeException

Now, we shall change the JavaReader's readAndPrint() method again, so
that it doesn't say `throws IOException`. Instead, we will write a
handler for IOException in the method itself, and throw a
RuntimeException with the IOException inside it, together with a
message.

Start by removing the throws IOException from readAndPrint(). Next,
surround the code inside the method with a try-block which ends with a
catch-block catching IOException. Call the IOException you catch `e`.
Inside the catch-block, throw a new RuntimeException with the following
two parameters in the call to the constructor: `"Error reading file"`
and `e`. Something like:

``` Java
...
...
catch(IOException e){
  throw new RuntimeException("Error reading file", e);
}
```

Next, remove the import statement in main which imports the
java.io.IOException class. And change the catch-block so that it catches
a RuntimeException instead (or even Exception if you want to catch all
kinds of exceptions). In the catch-block, make the following printout to
standard error:

``` Java
   System.err.println("Critical failure: " + e.getMessage());
   System.err.println("Cause: " + e.getCause());
```

Compile your classes and run again. What was the output this time?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

Suggested new version of JavaReader:

``` Java
package org.corporation.files;
import java.io.IOException;
import java.io.BufferedReader;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.charset.Charset;
import java.nio.file.FileSystems;

public class JavaReader{
  private String file;
  public JavaReader(String file){
    this.file = file;
  }
  public void readAndPrint(){
    try{
      Path path = FileSystems.getDefault().getPath(file);
      BufferedReader reader =
    Files.newBufferedReader(path,Charset.forName("US-ASCII"));
      String line = null;
      while ((line = reader.readLine()) != null) {
    System.out.println(line);
      }
    }catch(IOException e){
      throw new RuntimeException("Error reading file", e);
    }
  }
}
```

Suggested new version of Main:

``` Java
package org.corporation.main;
import org.corporation.files.JavaReader;
public class Main{
  public static void main(String[] args){
    JavaReader reader = new JavaReader("org/corporation/files/wrong.java");
    try{
      reader.readAndPrint();
    }catch(Exception e){
      System.err.println("Critical failure: " + e.getMessage());
      System.err.println("Cause: " + e.getCause());
    }
  }
}
```

Note that main doesn't have to import java.io.IOException any more. It
handles any exception (or if you chose to catch RuntimeException, any
runtime exception) instead. We have less coupling between Main and
JavaReader, but we can still catch critical exceptions.

The output will now be:

``` Java
$ javac org/corporation/main/Main.java && java org.corporation.main.Main
Critical failure: Error reading file
Cause: java.nio.file.NoSuchFileException: org/corporation/files/wrong.java
```

</div>

</div>

## 4 - Fix the file name

Now, change the filename in the constructor call to JavaReader to take
the argument of a correct file which exists:

``` Java
JavaReader reader = new JavaReader("org/corporation/files/JavaReader.java");
```

Re-compile and run again. What was the output from the program?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The output should be the source code for
org/corporation/files/JavaReader.java !

</div>

</div>

# Links

## Source code

- Code from presentations and solutions
  [(github)](https://github.com/progund/exceptions)

## Further reading

- [Oracle tutorial on
  exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/)
- [Exception online
  docs](http://docs.oracle.com/javase/7/docs/api/java/lang/Exception.html)
- [IOException online
  docs](http://docs.oracle.com/javase/7/docs/api/java/io/IOException.html)
- [Objects.requireNonNull() method online
  docs](https://docs.oracle.com/javase/7/docs/api/java/util/Objects.html#requireNonNull(T))
- [PrintWriter online
  docs](http://docs.oracle.com/javase/7/docs/api/java/io/PrintWriter.html)
- [FileWriter online
  docs](http://docs.oracle.com/javase/7/docs/api/java/io/FileWriter.html)
- [Extra reading for the ambitious student: Effective exceptions
  (Oracle)](http://www.oracle.com/technetwork/java/effective-exceptions-092345.html)
- [Java Language Specification on exceptions (extra
  reading)](https://docs.oracle.com/javase/specs/jls/se7/html/jls-11.html)

## Where to go next

The next page is:
[Exceptions\_-\_Creating_your_own](Chapter_Exceptions\_-\_Creating_your_own.md)

[« Previous](Chapter_Exceptions\_-\_Code_examples.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Exceptions\_-\_Creating_your_own.md)
