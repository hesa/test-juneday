# Exercises - package declaration

Create the following directory structure:

``` bash
.
|-- bin
|   `-- org
|       `-- progund
`-- src
    `-- org
        `-- progund
```

You should remain in the directory signified by "." in above. Download
the
[Game.java](https://raw.githubusercontent.com/progund/classes/master/classes-package-decl/Game.java)
source code into `src/org/progund` (when we say "download a file into a
directory", we actually mean that you should download a file and make
sure you move it to that directory). Open the file and look at the
package declaration. Remember that if there is a package declaration, it
must be on the first line of the source code file.

## Q1. What is the package name?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a proposed solution/answer.

<div class="mw-collapsible-content">

`org.progund`

</div>

</div>

## Q2. What is the full (qualified) name of the Game class?

Use `cd` to change directory down to `src`. Compile Game.java from this
directory (you need to give `javac` the full path to the file
Game.java!). Still in the src directory, list the contents of the
relative path `org/progund/`.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a proposed solution/answer.

<div class="mw-collapsible-content">

`org.progund.Game`

</div>

</div>

## Q3. How many files is in that directory?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a proposed solution/answer.

<div class="mw-collapsible-content">

`src/org/progund/` now contains two files.

</div>

</div>

## Q4. What is the names of those files?

Still in the src directory, run the program Game (Game has a main
method!):

``` bash
$ java org.progund.Game
```

Use the `ls` command to investigate what the file names are in the
`src/org/progund/` directory. Given that you should be located in the
`src` you should exclude that directory from the path so the command to
list should be:

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a proposed solution/answer.

<div class="mw-collapsible-content">

`ls org/progund/` `src/org/progund/Game.java` and
`src/org/progund/Game.class`

</div>

</div>

## Q5. What is printed to the terminal?

Delete the class file you just created:

``` bash
$ rm org/progund/Game.class
```

Change directory up one level:

``` bash
$ cd ..
```

Now try this:

``` bash
$ javac -d bin src/org/progund/Game.java
```

Note the flag `-d bin`! It means that `javac` should no longer put the
class file in the same directory as the source code, but use the `bin`
directory structure instead. Using the package declaration, `javac`
knows that it should put the class file not only somewhere under `bin`
but exactly in `bin/`**`org/progund`**.

But, what was printed to the terminal when you ran the program in the
previous exercise?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a proposed solution/answer.

<div class="mw-collapsible-content">

`Game over!`

</div>

</div>

## Q6. How many files are now inside the src/org/progund directory? (use ls to find out)

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a proposed solution/answer.

<div class="mw-collapsible-content">

`src/org/progund/` now contains one file, `Game.java`. You just deleted
the other one, and you told `javac` to put the class file in the `bin`
directory structure instead, using the flag `-d` which stands for
"destination".

</div>

</div>

## Q7. How many files are now inside the **bin**/org/progund/ directory?

Run the program inside `bin/org/progund/Game.class` For this, you need
to use the class path flag `-cp bin` (since you haven't changed
directory down to bin, java would never find the org directory without
the `-cp bin`!).

Now, check how many files are in the `bin/org/progund/` directory, using
ls.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a proposed solution/answer.

<div class="mw-collapsible-content">

To run the program from the directory above `bin`, you can do like this:

``` Bash
$ java -cp bin/ org.progund.Game
```

The `-cp bin/` flag is needed, since you are in the directory above bin,
and want Java to run a class in a package called `org.progund`. But
since there are no directory `org` in your current directory, you need
to help Java a little and give it a hint. So `-cp bin/` means something
like "Hey, before you start complaining about Class not found, go and
look for the `org.progund.Game` class inside the `bin` directory!".

Now, to answer the question, how many files are in the
`bin/org/progund/` directory, you can simply use `ls`.

`bin/org/progund/` now contains one file, `Game.class`. You told `javac`
to put the class file in the `bin` directory structure, using the flag
`-d` which stands for "destination". So this is the one file!

</div>

</div>

## Q8. Did it work?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a proposed solution/answer.

<div class="mw-collapsible-content">

Of course it worked? If not, please consult with your class mates and/or
tutors.

</div>

</div>

# Links

## Further reading

- [Optional exercises on packages
  (Oracle)](https://docs.oracle.com/javase/tutorial/java/package/QandE/packages-questions.html)
- [Oracle's tutorial section on
  Classes](https://docs.oracle.com/javase/tutorial/java/javaOO/classes.html)
- [Wikipedia on Java
  classes](https://en.wikipedia.org/wiki/Java_class_file)
- [Oracle's tutorial section on
  Packages](https://docs.oracle.com/javase/tutorial/java/concepts/package.html)
- [Wikipedia on Java
  packages](https://en.wikipedia.org/wiki/Java_package)

## Where to go next

The next page is: [Classes\_-\_main](Chapter_Classes\_-\_main.md)

[« Previous](Chapter_Classes\_-\_Packages.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_main.md)
