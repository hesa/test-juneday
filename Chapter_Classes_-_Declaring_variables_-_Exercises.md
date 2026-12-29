# Exercises on variable declaration

We need to keep track of the members in the organisation, anything from
a sport club to a car pool organisation. To do this we need the class
Member which we're going to use as an abstraction of the actual
(physical) members. Each physical member will have a corresponding
Member instance (an object) in our system. We don't have knowledge yet
on how to store many things of one kind in a good way, but that doesn't
matter since the focus right now is to discuss and develop the Member
class, so let's begin.

## Q1

Create a class, `Member` in the package `net.supermegacorp.orgmanager`.
*Putting your class in a package also means you have to have a
corresponding directory structure. So your file `Member` should be
located in the directory structure like this
`net/supermegacorp/orgmanager`*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Since the class name should be `Member` the following code must be
stored in a file called Member.java. The content can be:

``` Java
package net.supermegacorp.orgmanager;

public class Member {

}
```

</div>

</div>

## Q2

Create a test class `MemberTest`, with a `main method`. You should use
the package name in the package `net.supermegacorp.orgmanager.test`. In
the main method you should create a `Member` instance.

*Hint: you'll need to import `net.supermegacorp.orgmanager.Member` since
Member is in a different package (and directory)*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Since the class name should be `MemberTest` the following code must be
stored in a file called MemberTest.java. The content can be:

``` Java
package net.supermegacorp.orgmanager.test;

import net.supermegacorp.orgmanager.Member;

public class MemberTest {

    public static void main(String[] args) {

        Member m = new Member();
    }

}
```

</div>

</div>

## Q3

Compile and run the `MemberTest` class. Don't expect anything to happen.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

To compile:
`javac net/supermegacorp/orgmanager/Member.java net/supermegacorp/orgmanager/test/MemberTest.java`
To execute: `java net.supermegacorp.orgmanager.test.MemberTest`

If you want to do the above on one line and execute only if compilation
succeeds:
`javac net/supermegacorp/orgmanager/Member.java net/supermegacorp/orgmanager/test/MemberTest.java && java net.supermegacorp.orgmanager.test.MemberTest`

</div>

</div>

## Q4

Output, using `println`, the instance/object in the `MemberTest` class'
main method (after you create the object of course).

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Add a normal println with the object as argument.

``` Java
package net.supermegacorp.orgmanager.test;

import net.supermegacorp.orgmanager.Member;

public class MemberTest {

    public static void main(String[] args) {

        Member m = new Member();
        System.out.println(m);

    }

}
```

</div>

</div>

## Q5

Compile and run the code. You should see a printout that contains your
class name `Member` followed by `@` and some digits. We will look at how
this printout will change through this lecture and in the coming lecture
about inheritance we will reveal how the printout is done. What we can
tell you right now is that there is no magic or philosophy behind this.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The printout looks like this:
`net.supermegacorp.orgmanager.Member@717da562`

</div>

</div>

## Q6

Add, to the `Member` class, a instance variable, `name` with the type
`String`. Make sure to use the `public` keyword. The keyword public
makes it possible for everyone to read/write the variable.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Add the String declaration in the class scope, like this:

``` Java
package net.supermegacorp.orgmanager;

public class Member {

    public String name;

}
```

</div>

</div>

## Q7

Compile and run the test class again. Nothing should have changed from
above.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

To compile:
`javac net/supermegacorp/orgmanager/Member.java net/supermegacorp/orgmanager/test/MemberTest.java`
To execute: `java net.supermegacorp.orgmanager.test.MemberTest` .. and
no changes in the printout.

</div>

</div>

## Q8

In the test class' main method you should output the `name` variable of
the `Member` instance. To access a public member (like the name
variable) of an object, use the reference variable and a dot:
`myMember.name` (if the reference variable is called `myMember`) You can
put that between the parentheses of println (you give it as argument to
println).

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

To access the name variable in an object we use the `.` like this
`m.name`. Printing it out will make the main code look like this:

``` Java
    public static void main(String[] args) {
        // Here, we use the variable name "m" instead of myMember,
        // but the principle is the same!

        // Declare and initialize a referece variable with the name m
        // and initialize it to refer to a brand new Member
        Member m = new Member();
        // Now, we can print the reference m
        System.out.println(m);
        // and we can use m to access the variable name
        System.out.println(m.name);

    }
```

</div>

</div>

## Q9

Compile and run the test class again. What value of name was printed?
the variable `name` seems to have gotten, or actually really gotten, a
value (null) even if we didn't assign it that. See [Default values in
Java](Default_values_in_Java.md) for more information

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

`null` can be seen on the screen. Since we have not assigned a value to
`name` the default value (`null`) is still in use. When printing a
reference with the value `null`, java simply outputs null.

</div>

</div>

## Q10

Set the value of the name variable in the object to "Ada". Do this in
the main method of MemberTest. To access a public member (like the name
variable) of an object, use the reference variable and a dot:
`myMember.name = "Ada";` (*if the reference variable is called
`myMember`*)

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

An example of how this can be done:

``` Java
    public static void main(String[] args) {

        // Here we call the reference "m" and not myMember
        Member m = new Member();
        m.name = "Ada";
        System.out.println(m);
        System.out.println(m.name);

    }
```

</div>

</div>

## Q11

Compile and run the test class again. What value of name was printed?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Not so surprisingly "Ada" was printed.

</div>

</div>

## Q12

Remove the code that outputted the value of name.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

An example of how this can be done is to turn the code into a comment:

``` Java
    public static void main(String[] args) {

        Member m = new Member();
        m.name = "Ada";
        System.out.println(m);
        //System.out.println(m.name);

    }
```

</div>

</div>

## Q13

Now, we will ask you to just do as we tell you - without really fully
understanding what happens. You will get a nice result and in the coming
lecture on Inheritance you will get an explanation on what's going on.
Add the following code to your `Member` class' definition:

``` Java
    @Override
    public String toString() {
       return name;
    }
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The class now looks like this

``` Java
package net.supermegacorp.orgmanager;

public class Member {

    public String name;

    @Override
    public String toString() {
        return name;
    }

}
```

</div>

</div>

## Q14

Compile your code and run the test class again. What happened to the
initial output of the Member object?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The output now looks like this: `Ada` Note that the same output before
was `net.supermegacorp.orgmanager.Member@717da562`

With the method `toString` an object defines its own String
representation.

**Note that `toString` does not print anything. It returns a string.**

</div>

</div>

## Q15

Now add another instance variable, `email`, also of the type `String` to
the `Member` class.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The class now looks like this

``` Java
package net.supermegacorp.orgmanager;

public class Member {

    public String name;
    public String email;

    public String toString() {
        return name;
    }

}
```

</div>

</div>

## Q16

Compile your code and run the test class again. What happened to the
output of the Member object?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The output now looks like this: `Ada`. The value of email is not part of
the String returned by the `toString` method.

</div>

</div>

## Q17

Change the `toString` method in the `Member` class to look something
like:

``` Java
    public String toString() {
       return name + " " + email;
    }
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The Member class now looks like this:

``` Java
package net.supermegacorp.orgmanager;

public class Member {

    public String name;
    public String email;

    public String toString() {
        return name + " " + email;
    }

}
```

</div>

</div>

## Q18

Compile your code and run the test class again. What happened to the
output of the Member object?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The output now looks like this: `Ada null`. Since the variable email has
not been assigned a value, the default value null is still assigned and
thus printed.

</div>

</div>

## Q19

In your main method, change the value of the email address to
"ada@lovelace.net"

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The MemberTest code now looks like:

``` Java
package net.supermegacorp.orgmanager.test;

import net.supermegacorp.orgmanager.Member;

public class MemberTest {

    public static void main(String[] args) {

        Member m = new Member();
        m.name = "Ada";
        m.email = "ada@lovelace.net";
        System.out.println(m);
        //System.out.println(m.name);                                           

    }

}
```

</div>

</div>

## Q20

Compile your code and run the test class again. What happened to the
output of the Member object?

We now have a class Member that can be used in our Member management
system. Objects creating from that class will have two instance
variables, name and email. This means we (potentially) could continue
writing our system. But to write such a system we need more knowledge,
so in this course we will do a thing similar to the Member class, to
continue practicing on the newly learnt concepts.

We will continue practicing by developing a class for a system for the
police to keep track of the passport of a country's citizens.

An interesting difference between a Member and a passport is that in the
former case, the Member, it feels natural to be able to update variables
in an object. If, for example, a Member change email address it is still
the same member so it feels natural that the system shall allow that as
well. If we, on the other hand, want to update a passport, let's say we
need to change the social security number of a person (to which the
passport belongs) we'll need to create a new physical passport (not an
updated). Should this be reflected in the code of the class? This is a
question we (the authors) would love to spend more time on but right now
we don't have the tools so we (the authors) will skip it.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The output now looks like this: `Ada ada@lovelace.net`. Since the
variable email has been assigned the value "ada@lovelace.net" which is
printed alongside the value of name.

</div>

</div>

## Q21

Create a class, `Passport` in a package called
`org.police.passportsystem` The class should have a public `String`
variable, `name`, to represent the person's (to which the passport
belongs) name and a `String` variable, `birth`, which represents the
birth date of the person.

*Note: it is a good practice to use specialised classes to store dates,
such as the Calendar class. We don't do this at the moment since we want
you to be able to feel familiar. We also want you to see later on that
the choice of String is not the best approach. Some authors and
developers use Strings even when storing dates in a database. This is
wrong for may reasons, the most obvious being that we can't trust the
data in our database doing so. We aim at making you aware of the danger
of doing so and give you an alternative solution.*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The passport class will look something like this:

``` Java
package org.police.passportsystem;

public class Passport {

    public String name;
    public String birth;

}
```

</div>

</div>

## Q22

Write a test class, `PassportTest` in the package
`org.police.passportsystem.test`, that creates a Passport instance and
sets the name of the Passport to "Adam" and the birth date to
"1994-01-01".

Now, compile both classes.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The PassportTest class will look something like

``` Java
package org.police.passportsystem.test;

import org.police.passportsystem.Passport;

public class PassportTest {

    public static void main(String [] args) {

        Passport p = new Passport();

    p.name  = "Adam";
    p.birth = "1994-01-01";

    }

}
```

Compile and execute like this:
`javac org/police/passportsystem/Passport.java org/police/passportsystem/test/PassportTest.java && java org.police.passportsystem.test.PassportTest`

</div>

</div>

## 23

It is "rather" unlikely, actually it would not make sense at all, that
we need to change the birth date of a person, so we suggest that you
change this variable to be private instead. And while we're at it,
change the name variable to be private as well. Compile the class
Passport (only that class).

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The Passport class will now look something like

``` Java
package org.police.passportsystem;

public class Passport {

    private String  name;
    private String  birth;

}
```

Compilation of the Passport class
(`javac org/police/passportsystem/Passport.java`) succeeds.

</div>

</div>

## 24

Now, compile the PassportTest class as well. Will it work?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Compilation of the PassportTest class
(`javac org/police/passportsystem/test/PassportTest.java`) fails with
the following message:

``` Bash
org/police/passportsystem/test/PassportTest.java:12: error: name has private access in Passport
        p.name  = "Adam";
         ^
org/police/passportsystem/test/PassportTest.java:13: error: birth has private access in Passport
        p.birth = "1994-01-01";
         ^
2 errors
```

We are not allowed to change the values of private variables.

*Note that the error message may differ between different compilers and
versions*

</div>

</div>

## Concluding remarks

Not being able to assign or read values from an object makes the keyword
private useless, doesn't it? On the contrary. We recommend setting as
many variables as possible as private. How to set them then? One way
would be a method many authors and teachers like called [Getters and
Setters](Getters_and_Setters.md). We do not recommend this at all - at
least not in the way it is most commonly taught. Instead we recommend
setting the values in a constructor, which is, by pure coincident, the
subject of the next chapter.

# Links

## Solutions (source code)

## Where to go next

Next page is:
[Classes\_-\_Defining_constructors](Chapter_Classes\_-\_Defining_constructors.md)

[« Previous](Chapter_Classes\_-\_Declaring_variables.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_Defining_constructors.md)
