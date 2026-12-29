# Exercises on declaring constructors

As usual, start by creating a directory for these exercises, so that you
keep your home directory organized. Use `cd` to enter that directory.

## Q1

Let's look a bit again at the Greeter class we've used before. Now it is
you who should write it. Create the following directory structure:

``` bash
.
`-- org
    `-- progund
        |-- greet
        `-- main
```

You can create the whole structure using only two commands:

``` bash
$ mkdir -p org/progund/greet/
$ mkdir -p org/progund/main/
```

In the "org/progund/greet/" directory, create a Java source code file
with the declaration of the Greeter class. It should have a package
declaration as the first line in the code declaring that the class
belongs to the package "org.progund.greet". The class should be public
and have the name Greeter. This means, as usual, that the source code
file must be called "Greeter.java". Write an instance variable
declaration for a reference to a String containing a greeting text. You
may use the same name for the variable as in the example.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

For instance, your class could look like this:

``` Java
package org.progund.greet;

public class Greeter {

  //Instance variable to hold the greeting text:
  private String greeting;


  }
}
```

Note that this stupid class can't do anything with the greeting text,
because we have't written any methods yet!

</div>

</div>

## Q2

Now we're leaving the Greeter class and will move on to another task.
Write a Member class like the one below. Note that we haven't added a
constructor, yet, event though that's the topic of this chapter. The
plot thickens!

Compile the class from the exercise directory (meaning that you need to
give the compiler the relative path to the source code file). Make sure
it compiles.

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

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The Member class should look a bit like this:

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

And you compile it like this:

``` Bash
$ javac net/supermegacorp/orgmanager/Member.java
```

</div>

</div>

## 3

Let's go back to your test class again. Now we're going to rewrite it -
it's going to become smaller. Write your main method like this:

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

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The MemberTest class should now look like below, and the highlighted
line is the call of the constructor in class Member. But wait! There was
no constructor declared in the Member class? Do you remember that a
class without any explicit constructor declaration gets one inserted
into the class file by the compiler? That's why the class below works
anyway!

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

## Q4

Compile the Member and MemberTest classes and run the MemberTest program
again.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

No solution suggested needed. To compile and execute the MemberTest
class you type the following:

``` bash
javac net/supermegacorp/orgmanager/test/MemberTest.java net/supermegacorp/orgmanager/Member.java && java net.supermegacorp.orgmanager.test.MemberTest
null null
```

</div>

</div>

## Q5

Write a public constructor with no arguments to your Member class. The
instance variables should also be made private.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

It is hard to find something meaningful in doing the below:

``` Java

  public Member() {
  }
```

But we will use the results to "prove" a point.

</div>

</div>

## Q6

Compile the Member and MemberTest classes and run the MemberTest program
again. Did you see a change in the printout? Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The printouts are the same. We wanted to show you that if you do not
write any constructor, Java creates a default constructor for you - a
constructor with no arguments. Just like the parameter-less constructor
you wrote above, with a seemingly empty body.

</div>

</div>

## Q7

Fixing the constructor in Member to actually do some work...

In order to set the instance variables we need to pass information to
the constructor. Add two parameters (`String newName` and
`String newEmail`) to your member constructor. Use these parameters to
set the corresponding instance variables.

Try to recompile your classes and run the MemberTest program again. Why
does the compilation of the MemberTest class fail?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Your Member class should now look something like the following:

``` Java
package net.supermegacorp.orgmanager;

public class Member {

  private String name;
  private String email;

  public Member(String newName, String newEmail) {
    name = newName;
    email = newEmail;
  }

  public String toString() {
    return name + " " + email;
  }

}
```

The compilation fails since we're calling a constructor with no
arguments and we have no such constructor. But before we added any
constructor, in the earlier section about declaring variables, we could
call such a constructor. Java is kind enough to add a constructor with
no parameters for us if (and only if) we haven't written any
constructors. This automatically added constructor is called *default
constructor*. You will see in some literature and examples that you
"must" write such a constructor yourself but don't be fooled by this.
People claiming this do not know the rules of Inheritance well enough to
teach it. But don't worry - WE DO ;) So how do we solve the failing
compilation? Let's look at the next exercise.

</div>

</div>

## Q8

Add the arguments "Ada" "ada@lovelace.edu" in your MemberTest code,
where your're creating the Member instance. Recompile your classes and
run the memberTest program again

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The MemberTest class should look something like this:

``` Java
package net.supermegacorp.orgmanager.test;

import net.supermegacorp.orgmanager.Member;

public class MemberTest {

    public static void main(String[] args) {

        Member m = new Member("Ada", "ada@lovelace.edu");
        System.out.println(m);
    }

}
```

</div>

</div>

## Q9

Make sure that the parameters to the Member constructor are called the
exact same thing as the instance variables. That is the code should look
something like this:

``` Java
  public Member(String name, String email) {
    name  = name;
    email = email;
  }
```

Compile and execute the code again. Did it work?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

It will compile but not function the way we want since we're setting the
value of the instance variables to the values of the instance variables.
Setting the value of a variable x to the value of just x will not change
a thing Same here. Java uses the last "known" or "seen" declaration of a
variable - and between the instance variable and the parameter the
latter is the last one seen, so the parameter is used.

So, we need a way to distinguish the parameters from the instance
variables, since they have the same names. Do you remember how to do
that? Hint: check previous chapter text and the further reading links.

</div>

</div>

## Q10

Now change to the following in your constructor:

``` Java
  public Member(String name, String email) {
    this.name  = name;
    this.email = email;
  }
```

Do you see the word `this`? This word `this` is used to say to the
compiler that we, the developers, mean the instance variable `name` and
not something else. Do you think that the code will work now?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

It will work now, since we're setting *the instance variable `name`* to
the value of *the parameter `name`*.

Without the `this` keyword, Java (and the compiler) would think that we
wanted to reset *the parameter named `name`* to its own value. Now we
can distinguish between the instance variable `this.name` and the
parameter `name`. Isn't that just great?

``` Java
  public Member(String name, String email) {
    this.name  = name;
    this.email = email;
  }
```

</div>

</div>

## Q11

Ok, but what about email. If a Member has no email address, what do we
do then? We suggest (for now) to add a constructor with only one
parameter (the new name).

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The new, extra, Member constructor should look something like:

``` Java
  public Member(String name) {
    this.name = name;
  }
```

Note that this constructor only sets a value to name and leaves email
unset. What happens with our nice toString method? The method will print
`null` since this is the value of the `email` variable. We could solve
this in several ways., e g in the `toString` method we could print the
email address only if we have a valid value (using an if statement or
the ternary operator) or we could set the email to `""` (the empty
string).

Did you know that when you have more than one constructor (differing in
arguments), it is called "overloading"? We have now two, overloaded
constructors in Member. The clients (users) of this class, can now
choose which overloaded constructor they want to use.

</div>

</div>

## Q12

Nice. But some code is duplicated, see below:

``` Java
  public Member(String name, String email) {
    this.name  = name;
    this.email = email;
  }

  public Member(String name) {
    this.name = name;
  }
```

Is there a way for us to reuse the code of one constructor in another?
Yes, there is. We will show you how to do it and we ask you to think
about it and in coming Passport exercise implement it yourself.

``` Java
  public Member(String name, String email) {
    this(name);
    this.email = email;
  }

  public Member(String name) {
    this.name = name;
  }
```

On line 2 we call the other constructor with the name argument. What
about the keyword `this` - wasn't it used to instruct Java that we (the
developer) want to refer to an instance variable? Well, it is but think
of `this` as something referring to the current object - in the case of
a constructor it is the object being created and in the case of a method
it is the object on which the method was invoked).

But if we use different name (e g newName and name) we will not need to
use `this`? Well, you're right but we (the authors) believe it is good
to use this to make it easy for someone reading our code that we for
example mean to use the instance variable).

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Nothing to do in this exercise.

</div>

</div>

## Q13

Email address - do we know something about email addresses? It always
contain the `@` sign. So an email address without @ is not an email
address. Should we allow someone to set an invalid email address? No, we
should not so let's add code to check if there is an @ present in the
email address given as argument to the constructor (see below):

``` Java
  public Member(String name, String email) {
    this(name);
    // Check for valid email 
    this.email = email;
  }
```

Compile and execute the code again to make sure it works.

*HINT: The String class has an instance method called `contains(String)`
which checks if this String contains the String given as argument. So,
`"Liverpool".contains("p")` returns (is evaluated to) `true`*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
  public Member(String name, String email) {
    this(name);
    if (email.contains("@")) {
      this.email = email;
    }
  }
```

Lets anaylse the following a bit further:

``` Java
    if (email.contains("@")) {
      this.email = email;
    }
```

The code `email.contains("@")` invokes the `contains` method with `"@"`
as argument. Doing this means we state that the email object contains
"@". If the String email contains "@" the statement is `true` and if "@"
was not present the statement is `false`.

So when we write

``` Java
    if (email.contains("@")) {
```

We only reach inside the block if the email address really contains "@"
(i e the statement is true), so we can now to the instance variable
email assign the value of the argument, which is done here:

``` Java
      this.email = email;
```

and of course we need to "close" the block:

``` Java
    }
```

</div>

</div>

## Q14

In your TestMember class we want you to create one more Member with the
name "Charles" and the (invalid) email address "charles \_AT\_
babbage.net". This code will check if your email checking code works - i
e the new Member should not have an email address "stored" since the one
above is invalid.

Ok, good we now have made sure that the emails address must be correct.
But for a developer using our Member class it might be useful, or even
crucial, to be notified if a method invocation (calling a method) went
wrong. How do we do this? Some authors have a tendency to use return
values for this but we will use the preferred way in Java, which is
using something called Exceptions which is dealt with in coming
chapters. And besides, you cannot return anything from a constructor -
so exceptions is the only way to send instant feedback to the caller of
the constructor.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

This is what the creation of the second Member instance looks like in
MemberTest:

``` Java
      Member charles = new Member("Charles", "charles __AT__ babbage.net");
      System.out.println(charles);
```

</div>

</div>

## Q15

Try adding a new member (in your Membertest class, like this:

``` Java
      Member noone = new Member("Dummy", null);
      System.out.println(noone);
```

Will it work? Why?

We will deal with writing robust code in future chapters. With robust
code we mean code that will "always" work.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

It will not work since the line

``` Java
    if (email.contains("@")) {
```

will be executed. Since email is null we get a runtime error (actually a
so called exception). More on this in coming chapters. We just wanted to
give you a heads-up.

A defensive way to program and be safe from harm in this case would be
to write the code like this instead:

``` Java
    if (email != null && email.contains("@")) {
```

</div>

</div>

## Q16

In some previous exercise (from the chapter on variables) you wrote a
Passport class and a class to test it. We now want you to add the
following to the Passport class:

- make the variables (name and birth) private
- a constructor with name and and birth as parameters, which saves the
  parameters in the corresponding instance variables

Compile the Passport class to make sure it is (syntactically) ok.

If you can't find the previous exercise code, you may sneak-peek below.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
package org.police.passportsystem;

public class Passport {

  private String  name;
  private String  birth;

  public Passport(String name, String birth) {
    this.name  = name;
    this.birth = birth;
  }
}
```

</div>

</div>

## Q17

Try to compile the "old" PassportTest class. Do you think it will work?
Check and see.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The PassportTest class calls a parameter-less constructor (remember that
a constructor with no arguments automatically created by the Java
compiler if (and only if) there are no constructors defined by the
developers in the class source code).

Since there no longer is such a constructor - we have defined a
constructor by our own and didn't get that free service from the
compiler - the compilation will fail.

Make a mental (or better still, on paper) note about the compiler error
message. Try to understand it. You will probably run in to similar
compiler messages in your career as a Java programmer. It is good to get
to know the compiler and everything it complains about. Knowing your
error messages will save you a lot of time.

</div>

</div>

## Q18

Change the TestpassportTest class so that it creates a Passport using
the new constructor.

Output the Passport object using `System.out.println`.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
package org.police.passportsystem.test;

import org.police.passportsystem.Passport;

public class PassportTest {

    public static void main(String [] args) {

      Passport p = new Passport("Adam", "1994-01-01");
      System.out.println(p);

    }

}
```

</div>

</div>

## Q19

Add a method (`public String toString()`) like you did in Member.
Compile both classes and make sure it compiles and executes properly.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution:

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
}
```

</div>

</div>

# Links

## Solutions (source code)

## Further reading

- [Oracle tutorial - Providing Constructors for Your
  Classes](https://docs.oracle.com/javase/tutorial/java/javaOO/constructors.html)
- [Oracle tutorial - Using the this
  keyword](https://docs.oracle.com/javase/tutorial/java/javaOO/thiskey.html)
- [Oracle tutorial - Creating
  Objects](https://docs.oracle.com/javase/tutorial/java/javaOO/objectcreation.html)

## Where to go next

Next page is:
[Classes\_-\_Defining_methods](Chapter_Classes\_-\_Defining_methods.md)

[« Previous](Chapter_Classes\_-\_Defining_constructors.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_Defining_methods.md)
