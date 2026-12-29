# Exercises on declaring methods

Let's go back to our Member class.

## Q1

Imagine you would like to get hold of the name of a certain member
object (an object of class Member which represents a real-life member in
some club or organization). Or the email. How do we do that now? We need
to add methods (public methods so everyone can use them).

- Write a method `public String name()` which returns the name
- Write a method `public String email()` which returns the email address

In some books and traditions it seems as if the name for such methods
must be `getName()` and `getEmail()` and often with corresponding set
methods `setName(String name)` and `setEmail(String email)`. We have
never been able to justify this so we're simply avoiding this. See
[Getters and Setters](Getters_and_Setters.md) for more information.

Let's look at the description of the two methods above:

`public String name()` - access modifier `public`, return type `String`

We want the method to give the caller information back. The caller has a
reference to some Member, but wants to get hold of the name (as a
`String`) of that particular Member. So the method is definitely a so
called "instance method" - you need a reference to a particular Member
instance in order to call it. And the sole purpose of the method is to
return to the caller the name of the Member in question. So the method
cannot be declared `void`, since it has to return a value of type
"reference to String". This, in turn, means that the method needs to
declare a return type `String` and also have a return statement which
actually returns a String reference (preferably a reference to the
Member in question's name variable).

The same goes for:

`public String email()` - access modifier `public`, return type `String`

The sole purpose for that method, is to allow callers that have a
reference to some Member object to query that object for its email
address (as a String). It too, needs to declare a return type `String`
and have a return statement which returns the reference for the object
in question's email variable. It cannot be declare void, because if it
did, it wouldn't return a value and the caller wouldn't get a String
back (referring to the Member in question's email address String).

Now, copy your Member class from previous chapter exercises and add the
two methods above.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
  public String name() {
    return name;
  }

  public String email() {
    return email;
  }
```

</div>

</div>

## Q2

Write some simple tests of these methods in your MemberTest class. You
can copy the MemberTest.java file from the previous chapter exercises,
and continue with it here.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

And some tests:

``` Java
      System.out.println("Ada's name:     " + ada.name());
      System.out.println("Ada's email:    " + ada.email());
      System.out.println("Charles' name:  " + charles.name());
      System.out.println("Charles' email: " + charles.email());
```

If you still have the code where your created two instances referred to
by the variables `ada` and `charles` and passed in their names and
addresses to the constructor of Member, you should be able to verify
that the tests show that the methods do their jobs.

</div>

</div>

## Q3

It would be nice to be able to update a Member's email address. We don't
think it is necessary to change the name since that really doesn't
happen that often so when it does we can create a new object instead and
"throw away the old one". So add a method to the Member class,
`setEmail(string email)` to set an object's email address. Make sure
that the email address is valid.

This method should *just do something*, not *calculate something*. For
such methods, we usually use the `void` keyword where we usually put the
return-type.

Oh, really, `void`, you say? Please explain!

Well, the purpose of this method is to allow anyone with a reference to
some Member instance, to change that Member's email address. The caller
shouldn't expect a value back, since the caller is merely asking the
Member instance to change its email address. Calling the method has a
side-effect of the Member instance's email address being changed, but
that's a task that really doesn't have any value which can be returned
to the caller. The caller of the method expects the email address for
this member to be changed to whatever the caller gave as an argument to
the method, but that's merely a side-effect.

What could the method return, if we decided to make the method non-void
and return a value of some type? It's hard to tell. The name says
`setEmail`, which is the message we (or the caller of the method) send
to the Member instance, and the caller passes along with this message
the new email address. As the name of the message hints, we ask the
Member to change its email address, but we don't expect any value back.

These kinds of methods which mutate (change) the state of an object are
typically called "mutator methods" - methods which change the state of
the instance. They are methods which *simply does something* and *don't
give any value back*. This it the hallmark of methods declared `void` -
methods which don't calculate or fetches any value for us, they simply
*do something*.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
  public void setEmail(String email) {
    if (email.contains("@")) {
      this.email = email;
    }
  }
```

Or possibly, using a more defensive style:

``` Java
  public void setEmail(String email) {
    if (email != null && email.contains("@")) {
      this.email = email;
    }
  }
```

</div>

</div>

## Q4

The code to check the validity of the email address in the setEmail
method and in the constructor are similar. Let's reuse the code. Make a
call in the constructor to the method. This way you will have only one
place with code to check the email validity. This is of course better
than having two places (or more), if we later decide to change the way
we validate email addresses.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Here's the constructor:

``` Java
  public Member(String name, String email) {
    this(name);
    setEmail(email);
  }
```

Alternatively, you could write a private boolean method,

``` Java
private boolean isValidEmail(String email)
```

and call that one from the `setEmail(String email)` method:

``` Java
  private boolean isValidEmail(String email) {
    return email != null && email.contains("@");
  }
  
  public void setEmail(String email) {
    if (isValidEmail(email)) {
      this.email = email;
    }
  }
```

One nice feature about boolean methods, is that they fit well into IF
statements, if you give them a reasonable name like `isValidEmail`.
Reading the code with the IF statement out loud sounds almost
understandable:

"if is valid email". Using a name like "isValidEmail" also signals what
the method does and when it returns true and when it returns false. If
it "is valid email" then that's true. If it NOT is valid email, then the
claim "isValidEmail" of course is a false claim, and we intuitively
understand that the method would return false.

</div>

</div>

## Q5

Let's say that we don't like the look of the String returned by the
`toString()` method. For some reason we would like the values (of name
and email) to be separated by ";" instead. Change the toString method to
do this.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Here's a suggested solution:

``` Java
    /*
     * Returns a String representation of this Member on the format:
     * <name>;<email>
     * where
     *  <name>  is this Member's name and
     *  <email> is this Member's email
     *
     * Example:
     * Peter Fonda;easyrider@hollywood.com
     */
    public String toString() {
        return name + ";" + email;
     }  
```

Other ways to format a String using variables, without using the `+`
operator include:

``` Java
String.format("%s;%s", name, email);
```

and

``` Java
new StringBuilder(name)
     .append(";")
     .append(email)
     .toString();
```

</div>

</div>

## Q6

The change was relatively easy in the previous exercise, wasn't it?
Let's say we had three, four, five or even more instance variables
(variables specific to a specific instance). It means that we need to
change the " " (space) to ";" (semi colon) in quite a few places. How
about keeping this separator in a variable instead... and that is your
next task. Create a String variable called `separator` that has the
value ";".

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Here's a suggested solution:

``` Java
package net.supermegacorp.orgmanager;

public class Member {

    private String name;
    private String email;
    private String separator = ";";

.....

  public String toString() {
    return name + separator + email;
  }
.....
}
```

</div>

</div>

## Q7

In the previous exercise each object has its own variable separator with
the value ";". This is not optimal if we consider memory space. One
could also discuss if this really is a variable that belongs to an
object. Perhaps the class should be responsible for storing this. Can a
class store a variable? We'll continue this discussion under static
variables and methods.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

No solution needed.

</div>

</div>

## Q8

In a previous chapter exercise you wrote a Passport class and a class to
test it. We now want you to add public methods to retrieve the birth and
name variables to the Passport class.

Do it! You may copy the source codes and directories from the previous
passport exercise and continue working on the copied files.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Here's a suggested solution:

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

    public String name() {
    return name;
    }

    public String birth() {
    return birth;
    }

}
```

</div>

</div>

# Links

## Solutions (source code

## Further reading

- [Oracle tutorial - Defining
  methods](https://docs.oracle.com/javase/tutorial/java/javaOO/methods.html)
- [Oracle tutorial - Passing Information to a Method or a
  Constructor](https://docs.oracle.com/javase/tutorial/java/javaOO/arguments.html)
- [Oracle tutorial - Returning a Value from a
  Method](https://docs.oracle.com/javase/tutorial/java/javaOO/returnvalue.html)

Bonus: Some links on using Strings and StringBuilder for the exercises
above:

- [Oracle tutorial -
  Strings](https://docs.oracle.com/javase/tutorial/java/data/strings.html)
- [Oracle tutorial - The StringBuilder
  Class](https://docs.oracle.com/javase/tutorial/java/data/buffers.html)
- [Oracle technetwork - Java SE 8: Getting Started with String
  Processing](http://www.oracle.com/webfolder/technetwork/tutorials/obe/java/String/String.html)

## Where to go next

Next page is:
[Classes\_-\_Static_members](Chapter_Classes\_-\_Static_members.md)

[« Previous](Chapter_Classes\_-\_Defining_methods.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Classes\_-\_Static_members.md)
