# Exercises

In the exercises below we want you to (evetually) use the following
directory structure:

``` Bash
.
`-- com
    `-- sportmanagers
        `-- sportman
            |-- main
            |   `-- Main.java
            |-- Member.java
            |-- Team.java
            `-- test
                |-- MemberTest.java
                `-- TeamTest.java
```

This means we strongly suggest you enter the directory where the com dir
is located - but do not enter the com directory. This way the relative
paths to the files corresponds directly with the package names and you
will have a much nicer time compiling and running your program.

The task for the exercises below is to start writing parts for a system
to manager sport clubs. We start by writing class to represent a member
and the club itself. To make sure we're writing code for the same kind
of system we will decide the package structure, class names and class
strucure. Feel free to write the classes the way you want it but it may
mean that the suggested solutions will not help you.

A member need to have a name, an email addres and an id.

A team need to have a name and a list (possibly empty) of members
(players)

## Q1

Write a class, `Member` with the following **private** instance
variables:

- name (String)
- email (String)
- id (int)

The class should be located in the package:
`com.sportmanagers.sportman`.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution

``` Java
package com.sportmanagers.sportman;

public class Member {

    private String   name;
    private String   email;
    private int      id;
}
```

</div>

</div>

## Q2

Add public constructor for setting the three instance variables

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution

``` Java
    public Member(String name, String email, int id) {
    this.name  = name;
    this.email = email;
    this.id    = id;
    }
```

</div>

</div>

## Q3

Add public methods for users of your class (or rather instances from
that class) that return the instance variables (in separate methods of
course).

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution

``` Java
    public int id() {
    return id;
    }

    public String name() {
    return name;
    }

    public String email() {
        return email;
    }
```

</div>

</div>

## Q4

Ok, time to test our class. We will not (why should we?) add a main
method to our Member class just as there's no main method in the String
class. So write a test class for Member. Let's call it `MemberTest`.
Write a main method which creates three objects and stores them in an
ArrayList. Use the package name `com.sportmanagers.sportman.test` for
the test class.

*Hint: in the chapters about Objects and Classes you created ArrayLists
in some of the exercises
([Chapter:Objects\_-\_Using\_-\_Exercises#Exercise_4.\_Using_ArrayList
here for
instance](Chapter_Objects\_-\_Using\_-\_Exercises.md#Exercise_4.\_Using_ArrayList-here-for-instance)).
Go back and check there, and possibly redo the exercise, if you don't
know how to create ArrayLists*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution

``` Java
package com.sportmanagers.sportman.test;

import java.util.ArrayList;
import com.sportmanagers.sportman.Member;

public class MemberTest {

    public static void main(String[] args) {

        ArrayList<Member> register = new ArrayList<>();

    register.add(new Member("Ada", "ada@lovelace.org", 1));
    register.add(new Member("Bart", "bart@simpson.net", 2));
        register.add(new Member("Marge", "marge@simpson.net", 3));

        // The above is a shorter way of writing the code below
        //
        // We create the Members and store the references to them
        // directly without using a variable name.
        //
        // It is a reference (or references) to instance(s) we store
        // in an variable(s), array or ArrayList, never the actual
        // object.
        //
        /*
        Member m1 = new Member("Ada", "ada@lovelace.org", 1);
        Member m2 =new Member("Bart", "bart@simpson.net", 2);
        Member m3 =new Member("Marge", "marge@simpson.net", 3);
        register.add(m1);
        register.add(m2);
        register.add(m3);
        */
        // or another example:
        /*
        Member m1 = new Member("Ada", "ada@lovelace.org", 1);
        register.add(m1);

        m1 =new Member("Bart", "bart@simpson.net", 2);
        register.add(m1);

        m1 =new Member("Marge", "marge@simpson.net", 3);
        register.add(m1);
        */


    }


}
```

</div>

</div>

## Q5

Compile and run test test class

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

To compile:

``` Bash
javac com/sportmanagers/sportman/test/MemberTest.java
```

To execute:

``` Bash
java com.sportmanagers.sportman.test.MemberTest
```

... and if you, as we would like to suggest, compile and execute (only
if compilation succeeds) at the same time:

``` Bash
javac com/sportmanagers/sportman/test/MemberTest.java  && java com.sportmanagers.sportman.test.MemberTest 
```

</div>

</div>

## Q6

Nothing is printed. Have the objects been created if we don't "see"
them?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

The objects have been created. Both the Member instances as well as the
ArrayList instance. Outputing text to a stream does not do anything
magic. Fact is that most of the things a program do, whether it is
creating objects, calculating or what have you is done without printing
anything).

</div>

</div>

## Q7

Add a printout to check the "content" of the objects. Do this by looping
(e.g. use the for each-loop) through the object references in the
ArrayList and call System.out.println and pass the object reference as
argument to println.

*Hint: We've printed the user arguments (String instances in an array)
in earlier exercises.*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution

``` Java
        for (Member m : register) {
            System.out.println(m);
        }
```

</div>

</div>

## Q8

Why is the output looking like it does?

*The output is not very impressing. But this is enough for now. We will
continue with this Member class in the next section.*

So we can consider our Member class to be ready to be used. So let's
continue with the Team class.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

What happens when we invoke println and pass an object reference, is
that the method `toString()` (eventually) is called on that reference,
to get a String representation of that Member object.

We inherit this version of the method `toString()` from Object. In one
implementation of Java we can find the following source code in
Object.java:

``` Java
    public String toString() {
        return getClass().getName() + "@" + Integer.toHexString(hashCode());
    }
```

So when we print an object, by passing a reference to
`System.out.println()`, we eventually end up invoking the method above.
This explains the look of the printout. The printout is neither magic
nor a string representation of a reference.

</div>

</div>

## Q9

Write a new class, `Team` with the following private instance variables:

- name (String)
- members (ArrayList)

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution

``` Java
package com.sportmanagers.sportman;

import java.util.ArrayList;

public class Team {

    private String    name;
    private ArrayList<Member> members;

}
```

</div>

</div>

## Q10

Write a constructor for Team that can be used to set the name

*Note: the constructor should create an internal empty ArrayList. This
is needed if adding members later on.*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution

``` Java
    public Team(String name) {
    this.name = name;
        this.members = new ArrayList<>();
    }
```

</div>

</div>

## Q11

Write a constructor for Team that can be used to set the name and the
list of members. This is convenient if someone has already a list of
Member references, and wishes to create a team. This person can then use
this constructor and provide both a name for the team as well as a list
of the team's members.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution

``` Java
    public Team(String name, ArrayList<Member> members) {
    this.name   = name;
    this.members = members;
    }
```

</div>

</div>

## Q12

<figure>
<img src="Team-Member-Association.png"
title="Class diagram showing the association between a Team and Member objects"
width="400" />
<figcaption>Class diagram showing the association between a Team and
Member objects</figcaption>
</figure>

Write two public methods that can return the name and the list of
members. BTW, Does the Team class need a main method?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

``` Java
    public String name() {
        return name;
    }

    public ArrayList<Member> members() {
        return members;
    }
```

No, we don't need to add a main method. Just as String does not need a
main method. Team is not a program - it is soon to be part of a program.

</div>

</div>

## Q13

Let's start writing tests to make sure our Team class works.

- Let's call the class `TeamTest`. Write a main method which:
- Use the package name `com.sportmanagers.sportman.test` for the test
  class.
- Creates a Team instance by invoking the second constructor by passing;
  - a name, e g "My Team", and
  - an ArrayList with three Members
- Verify that the number of members in the team is correct.

*Hint: ask the Team instance for the list of members and count the
members (or is there a method in the ArrayList that already does this?)*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution

``` Java
package com.sportmanagers.sportman.test;

import java.util.ArrayList;

import com.sportmanagers.sportman.Member;
import com.sportmanagers.sportman.Team;

public class TeamTest {

    public static void main(String[] args) {

        // Create an ArrayList with three members (to pass to the constructor)
        ArrayList<Member> threeMembers = new ArrayList<>();
        threeMembers.add(new Member("Ada", "ada@lovelace.org", 1));
        threeMembers.add(new Member("Bart", "bart@simpson.net", 2));
        threeMembers.add(new Member("Marge", "marge@simpson.net", 3));

        // Crete a team, pass a name and the list of three members
        Team myTeam = new Team("One Team", threeMembers);

        // Verify size (three members - so the size should be three)
        System.out.print("Checking size of myTeam:       ");
        assert (myTeam.members().size()==3);
        System.out.println("ok");
    }
}
```

</div>

</div>

## Q14

Create one more team in the TeamTest class' main method. When creating
this Team you should use the constructor with only one parameter. Verify
the amount of members.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution

``` Java
        // Crete another team, pass a name ... no list
        Team myOtherTeam = new Team("One More Time");

        // Verify size (no members - so the size should be 0)
        System.out.print("Checking size of myOtherTeam:  ");
        assert (myOtherTeam.members().size()==0);
        System.out.println("ok");
```

</div>

</div>

## Q15

How do we add members? Add a method, `public void addMember(Member m)`
to the `Team` class.

*Hint: Something like this:*

``` Java
public void addMember(Member m) { 
  // fill in your code here 
}
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

``` Java
    public void addMember(Member m) {
        members.add(m);
    }
```

</div>

</div>

## Q16

Add three `Member` instances to the second `Team` instance you created.
Verify that the amount of members is correct in that team.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

``` Java
        // Add the members to the second team
        myOtherTeam.addMember(new Member("Lisa", "lisa@simpson.net", 4));
        myOtherTeam.addMember(new Member("Maggie", "maggie@simpson.net", 5));
        myOtherTeam.addMember(new Member("Ned", "ned@flanders.org", 6));

        // Verify size (we just added three members - so the size should be 3)
        System.out.print("Checking size of myOtherTeam:  ");
        assert (myOtherTeam.members().size() == 3) : "Wrong size: " + myOtherTeam.members().size() + " expected 3";
        System.out.println("ok");
```

</div>

</div>

## Q17

Output the first team, using `System.out.println()`.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
        System.out.println("myTeam: " + myTeam);
```

</div>

</div>

## Q18

Output the first team like above but do an explicit call to
`toString()`.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
        System.out.println("myTeam: " + myTeam.toString());
```

</div>

</div>

## Q19

Since you have not added (or at least was not instructed to) a
`toString()` method you need to think about how that method can exist in
the Team instance.

*Hint: `System.out.println(myTeam.toString());`*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

It is inherited from Object. Each and every object inherits from
Object - either directly or indirectly - so each and every object has a
`toString()` method.

</div>

</div>

## Q20

You now have two Team objects. We are going to compare them, but first
let's check one thing:

- Have you written a method in your Team class called `equals`?

*Note: If you have written such a method we kindly ask you to "comment
it out" - that is wrap the method in comments to make the compiler
ignore it*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

No, you have not written any method yourself in your class. Yes, as some
of you may remember your class is inheriting Object and therefore
inherits that method - but the question was if you had written on such
method yourself so the answer is no.

</div>

</div>

## Q21

Write code to compare the two Team objects, using your reference
variables. You compare the objects, actually check if they are "equal",
by using the method `equals`. Can you compile the code - please note
that you do not have a method called `equals`?

*Hint: Invoke equals on one object and pass the other object as
parameter. A simple and stupid example of comparing two String objects
below:*

``` Java
        String oneString     = "Blah blah blah";
        String anotherString = "New values";

        System.out.print("\"" +
                         oneString +
                         "\" and \"" +
                         anotherString +
                         "\" are ");
        if (!oneString.equals(anotherString)) {
            System.out.print("not ");
        }
        System.out.println("equal.");
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
        System.out.print("Comparing my teams.. they are");
        if ( ! myTeam.equals(myOtherTeam)) {
            System.out.print(" not");
        }
        System.out.println(" the same");
```

</div>

</div>

## Q22

If you change the name of the method you invoke from `equals` to
`checkIfEquals` (note that you have not written a method in your class
with that name), will the code compile? Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

It will not compile since there's no such method. Example printout from
the compiler below:

``` Bash
com/sportmanagers/sportman/test/TeamTest.java:49: error: cannot find symbol
        if ( ! myTeam.checkIfEquals(myOtherTeam)) {
                     ^
  symbol:   method checkIfEquals(Team)
  location: variable myTeam of type Team
1 error
```

</div>

</div>

## Q23

Change the code so that is uses the `equals` method again. Is the
comparison done by the `equals` method as inherited from Object
satisfying?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

It is not satisfying, since we'd expect an equals method to check if two
objects should be considered equal (in terms of their state - that is,
in terms of what their variables hold).

</div>

</div>

## Q24

Create two Team instances with the same name using the first constructor
(with one parameter). Compare these objects the same way as you did with
the other Team objects. If we go back to the real world and think about
how you interpret the clubs "AS Roma" and "AS Roma" mentioned twice in
an article. We consider this to be the same club. So our Team object
should do the same. The teams objects both referr to the same team -
since the teams have the same name - so they should be "equal". Are
they? Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution/answer.

<div class="mw-collapsible-content">

Suggested solution:

``` Java
        Team teamWithName     = new Team("AS Roma");
        Team teamWithSameName = new Team("AS Roma");
        System.out.print("Comparing two teams objects with the same name.. they are");
        if ( ! teamWithName.equals(teamWithSameName)) {
            System.out.print(" not");
        }
        System.out.println(" the same");
```

We get this result since we're inheriting a very basic `equals` from
Object. We need to write our own equals method, which by pure
conincidence is something we're going to do in the next chapter.

For the keen student: the equals() method inherited from Object, only
compares the references - if you pass in two references referring to the
same object, then they are considered "equal" by the equals method
defined in Object.

Therefore, we usually define our own equals method which does some
more - like comparing all the variables in order to figure out if two
objects should be considered equal. This is, like we said, stuff for the
next chapter!

</div>

</div>

# Links

## Further reading

- [Oracle tutorial - Object as a
  Superclass](https://docs.oracle.com/javase/tutorial/java/IandI/objectclass.html)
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

## Solutions - Source code

## Where to go next

Next page is:
[Inheritance\_-\_Overriding_methods_in_Object](Chapter_Inheritance\_-\_Overriding_methods_in_Object.md)

[« Previous](Chapter_Inheritance\_-\_Every_class_extends_Object.md) •
[Book TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Inheritance\_-\_Overriding_methods_in_Object.md)
