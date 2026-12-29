# Control flow

## Meta information about this chapter

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

### Introduction

Control flow is, of course, one of the central concepts in imperative
programming. It is important that the students understand the concepts
of branching and looping.

#### Purpose

The purpose of this chapter is to introduce the most basic control flow
mechanisms in Java, so that the students can write more interesting
programs.

The control flow constructs use blocks to group related code together,
which is why we also introduce blocks in this chapter. Blocks are also
used for defining classes and methods, which is why this will be useful
also later on in the book/course.

#### Goal

The goal of this chapter is that the students can understand, explain
and use:

- the IF statement
- the WHILE statement
- the FOR statement
- the concept of a BLOCK (of code)
  - scoping implications of blocks

It is also good if the student can choose between the FOR loop and the
WHILE loop and motivate the choice.

#### Concepts

- Block
- IF (selection, branching)
- WHILE (iteration, loop)
- FOR (iteration, loop)

### Instructions to the teacher

Our experience tells us that scoping is hard for many students and
should therefore be given some attention when introducing blocks.

Another thing we have learned, is that it seems to work well to
introduce the while loop before the for loop. It seems like the steps of
the while loop:

- declare variables used in test
- while block start with the test
  - change the variables used in the test
- end block

are pretty straight forward to the students. When later on introducing
the for loop, you may present it as a more compact way to express the
same thing: `for (intitialization; test; change;) { block }`.

However, expect the more diligent students to ask, "so how do I choose
between the two?".

Our answer is that, on the one hand, they are indeed equivalent, but on
the other hand, there are some subtle nuances which sets the two apart.

One rule of thumb can be: "If you know how many times you need to
iterate, then use a for loop in order to make your statement clearer. If
you don't know or can predict how many iterations are needed, use a
while loop."

Another rule of thumb can be "If you don't need the loop variable to be
in scope after the loop, you may use the for loop. If you need to use
the loop variable also after the loop (and possibly even before), then
use a while loop."

A related rule could be: "If you don't care about a loop variable, but
rather want to iterate over some collection of objects - like a list or
an array - then you may use a for-each-loop".

We have a section below about the for-each-loop (also known as "the
enhanced for loop").

Lastly, we strongly suggest that you follow our style (also supported by
many coding style guides) to always use curly braces around the body of
IF, FOR, and, WHILE statements, even if they only have one single
statement in their body. The only reason to leave out the curlies, in
our opinion, is to show off that you know that you can leave them out.
In our experience, it is begging for future problems (when more
statements are added) and adds unnecessary complexity for the students.
Heck, we think it is fine to tell them that they **should** always use
curly braces (not exactly the same as the not so true claim that they
**must** do so), in connection to IF, WHILE and FOR.

About leaving out curlies for control statements that have only one
statement in their body, that is a rule which the students really don't
need to learn at a beginners level. There's nothing wrong with showing
them that it works, but if you do so, please tell them it is considered
bad style. The rule might be confusing to students, because it only
applies to certain constructs. You cannot, for instance, have a method
without curlies, just because the method only has one single statement.
Likewise, you cannot declare a class without curlies, just because it
only has one statement.

#### Common problems

We'll get back to this point, at a later time. Promise!

</div>

</div>

## Chapter videos

All videos in this chapter:

- English: [Control statements/control flow (Full
  playlist)](https://vimeo.com/couchmode/channels/1086119) \| [Code
  block](https://vimeo.com/170150317) \| [Control flow statements -
  introduction and IF](https://vimeo.com/170021872) \| [Control flow -
  the while statement](https://vimeo.com/170021869) \| [Control flow -
  the for statement](https://vimeo.com/170021867) \| [Control flow -
  miscellaneous constructs](https://vimeo.com/170021866) \| [Java
  Extra - for each](https://vimeo.com/249802603)
- Swedish: [Flödeskontroll (Full
  playlist)](https://vimeo.com/couchmode/channels/1086100) \|
  [Kodblock](https://vimeo.com/170021873) \| [Flödeskontroll -
  introduktion och IF-satsen](https://vimeo.com/170150605) \|
  [Flödeskontroll - while-satsen](https://vimeo.com/170150567) \|
  [Flödeskontroll - for-satsen](https://vimeo.com/170150521) \|
  [Flödeskontroll - diverse andra konstruktioner för
  flödeskontroll](https://vimeo.com/170021877)

<!-- -->

- **For-each** videos: [Java Extra - for
  each](https://vimeo.com/249802603) \| [The for-each-loop
  (pdf)](\_Media_The_for-each-loop.pdf.md)

See below for individual links (also slides) to the videos.

## Block

### Description

When we want to group together code, most often because it belongs
together in some way, we use block (or code block). You Start a block
with **{** and end it with **}**. All code in between is said to be the
*code block*. The block could actually be empty but most often it
contains one or more statements/instructions.

Note that variables declared inside a block of code are only visible
(can only be used) inside the same block (or inside blocks declared
inside the same block).

### Videos and slides

- [Block (eng)](https://vimeo.com/170150317) \| [Block
  (sv)](https://vimeo.com/170021873) \| [Block
  (pdf)](\_Media_Block.pdf.md)

{{#ev:vimeo\|170150317}}

## Control flow introduction and `if` statement

### Description

Let's start by a human example. *If my shoelaces are not tied properly,
I will tie them.* This means I will only tie my shoelaces if they're not
tied. With this simple example we want to show that we use if statements
in our daily life all the time.

The IF-statement is a control flow construct that we can use if we want
to execute a block of code only if a boolean expression is true. In its
simplest form we write code with an `if` statement like this:

``` Java
if (temperature>40) {
  System.out.println("Please, turn on the fan");
}
```

In this example we print "Please, turn on the fan" if the temperature
(the value of the variable temperature) is higher than 40. If the
temperature is less than (or equal) to 40 we do nothing.

A slightly more complex if statement:

``` Java
if (temperature>40) {
  System.out.println("Please, turn on the fan");
} else {
  System.out.println("You do not need to turn on the fan");
}
```

We added code that is executed if the temperature is NOT higher than 40.
We did this by adding `else` in the if statement.

Our final example will be:

``` Java
if (temperature>40) {
  System.out.println("Please, turn the fan to MAX.");
} else if (temperature>30){
  System.out.println("Please, turn on the fan modestly");
} else {
  System.out.println("You do not need to turn on the air condition");
}
```

In this last example, we first check if the temperate is higher than 40.
If it is, we output "Please, turn the fan to MAX." None of the other
clauses of the if statement would execute. But if the temperature is NOT
higher than 40 we continue and check if the temperature is higher then
30. If it is we output "Please, turn on the fan modestly" (and nothing
else). If the temperature is not higher than 30 (or 40 for that matter)
we output "You do not need to turn on the air condition".

### Videos and slides

- [If (eng)](https://vimeo.com/170021872) \| [If
  (sv)](https://vimeo.com/170150605) \| [Control-statements
  (pdf)](\_Media_Control-statements.pdf.md)

{{#ev:vimeo\|170021872}}

## `while`

### Description

A while loop is a construct in a programming language that allows code
to be repeated as long as a boolean expression is true.

An example:

``` Java
int counter = 3;
while (counter > 0 ) {
  System.out.println("Hi there!");
  counter--; // decrease the value of counter so that we eventually will exit the loop
}
```

Let's go through the example:

1.  we declare and initialise (the first assignment) an integer
    variable, `counter`
2.  we start a while loop. This line means that we will keep
    looping/repeating as long as `counter > 0`. With the `{` we mark the
    beginning of the block to be executed for every loop.
3.  We simply output the text "Hi there!"
4.  The last thing we do in the block is the decrementing of `counter`
    so that the test will yeald false eventually
5.  End of the block of code to be executed in every loop

In the example above "Hi there!" will be printed 3 times. That is
because we start with a value of 3 for `counter` and decrement it by one
each iteration. The value will be, in order:

1.  3 --- 3 \> 0 is true
2.  2 --- 2 \> 0 is true
3.  1 --- 1 \> 0 is true
4.  0 --- 0 \> 0 is false - we won't enter the block here

Note that `counter` will finish at 0 and have the value 0 after the
loop.

### Videos and slides

- [while (eng)](https://vimeo.com/170021869) \| [while
  (sv)](https://vimeo.com/170150567) \| [Control-statements (pdf) -
  same as above](\_Media_Control-statements.pdf.md)

{{#ev:vimeo\|170021869}}

## `for`

### Description

As with the `while` loop the `for` statement is used to loop (repeat) a
block of code. The following code:

``` Java
for (int i=0; i<3; i++) {
  System.out.println("Hi there!");
}
```

outputs "Hi there!" three times. How? Let's go through the code:

1.  we start be declaring a `for` loop
      
    `int i=0` means we declare a variable. This is done before we start
    looping

    `i<3` means we will loop as long as `i<3`

    `i++` means that for every loop we do `i++` (as the last thing in
    the block)

    `{` defines the start of the block to be executed in each loop
2.  `System.out.println("Hi there!");` outputs "Hi there!"
3.  `}` closes the block to be executed in each loop.

Slightly more formally we can say that a for statement looks like this:

``` Java
for (INITIALIZATION; CONDITION; CHANGE) {
    /* the code to execute for each loop */
}
```

- INITIALIZATION declares a (local to the for block) variable and
  initializes it to some start value. This is executed only once.
- CONDITION is the check of a boolean expression - typically a
  conditional expression involving the variable
- CHANGE is what should happen with the variable every iteration - the
  change ensures that the condition will be false at some point so that
  the looping stops

### Videos and slides

- [for (eng)](https://vimeo.com/170021867) [for
  (sv)](https://vimeo.com/170150521) [Control-statements
  (pdf)](\_Media_Control-statements.pdf.md)

{{#ev:vimeo\|170021867}}

## for-each-loop

Since Java version 1.5 you can also, apart from the for loop, use the so
called for-each-loop in references to Iterable objects (typically
collections such as ArrayList):

``` Java
for (Type item : iterableReferenceVariable) {
    // Do something to item
}
```

Let's look at the following example of a classic for loop:

``` Java
List<String> someList = someMethodReturningAListOfStrings();
for (int item=0; item<someList.size(); i++) {
    String s = someList.get(item);
    System.out.println(s.toLowerCase());
}
```

The code above would print each String in the list with all letters in
lower case. Now we should do a similar thing using the for each-loop.
Before you look at the code below we would like you to take special
notice of the following parts of the for loop above: `String s`,
`someList` and `System.out.println(s.toLowerCase())`.

An example using a list of String references could look like this:

``` Java
List<String> someList = someMethodReturningAListOfStrings();
for (String item : someList) {
    System.out.println(item.toLowerCase());
}
```

The code above would also print each String in the list with all letters
in lower case. You can hopefully see some similarities in the for loop
above (`String s`, `someList` and
`System.out.println(s.toLowerCase())`).

### Videos and slides

- [Java Extra - for each](https://vimeo.com/249802603) \| [The
  for-each-loop (pdf)](\_Media_The_for-each-loop.pdf.md)

{{#ev:vimeo\|249802603}}

## Misc

There are actually some more control flow constructs in Java:

- do-while (iterate at least one time, do test at the end of the block)
- try-catch-finally and throw (material for later lectures - not a
  control flow per se, but affects the control flow)
- `break` and `continue` (adds special behavior to loops)
- switch-case (a streamlined kind of multiple choice as alternative to
  long IF statements)

## Summary

In this book, we use the Java programming language and the only
available control flow statements in Java are:

Choice/decision making:

- `if-then`
- `if-then-else`
- `switch`

Looping/iteration:

- `for`
- `while`
- `do-while`
- for-each-loop (a.k.a. enhanced for-loop)

Branching statements:

- `break`
- `continue`
- `return`

Throwing an exception (see later chapter) could be considered a form of
branching, but shouldn't be used as a form of flow control. Exceptions
have another use, related to error handling.

This chapter focuses only on the following: `if-then`, `if-then-else`,
`for`, `while`.

## Questions and Answers

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

Q: “The for loop and the while loop seem to do the same thing. When
should we use the one and when should we use the other?”  
A: You may use the one you feel most comfortable with. If you want a
hint of when to use for and when to use while, there is a recommendation
that in situation when you know beforehand how many iterations you want,
you should use the for loop. It could make the program easier to read
and understand. When you don’t know how many iterations you want (for
instance if your program is reading lines of text from a file and you
don’t know how many lines there are in the file), it is probably more
clear to use the while loop. When you read the code out loud, it could
better match the way we think and speak. An example of reading out loud
the line counting loop, could be “While we haven’t reached the
end-of-file, read one more line and increase numberOfLines with one”. If
we want to print ten copies of a document, we could use for and such a
piece of programming could be read out loud like this, perhaps: “For
every number between 0 and 9, print a copy and move the counter to the
next number”.

As you see, reading out the for statement doesn’t really match the way
we think or speak, but there is an alternative syntax for the for loop
that we use when we have some kind of list. We’ll revisit the for loop
when we have learned about lists, but as a teaser, we can say already
that reading out the for loop when iterating over a list reads something
like this: “For each element in theList, do something with that element
and move on to the next element”.

Q: “Are there any other control flow mechanisms that you haven’t told us
about?”  
A: Actually, yes. There is a version of the while loop, called “do
while”. It works almost like the while loop, but it always execute the
statements in the block at least once, because it has the test of the
condition at the end of the block.

``` Java
 do{
 swingAxeAgainstTree();
}while( tree.isStillStanding() );
```

The example above could be a simulation of cutting down a tree using an
axe. We know that we must swing the axe against the tree at least once.
And then we check to see if the tree is still standing. If it is, we
repeat until the test fails (and and the tree is down).

To be honest, the do while construct is not very common, since in most
situation (like when cutting down trees) there is no harm in doing the
test first. That would be like first checking that the tree is standing
before starting to swing the axe against it.

Another construct is the Switch statement. It is useful as an
alternative to if-else-if statements when we know that there are many
possible cases to test. It is quite common but not very hard to learn.
We will not require that you know the switch statement but we encourage
you to learn it anyway, as an exercise. You can read about it here:
<https://docs.oracle.com/javase/tutorial/java/nutsandbolts/switch.html>

Q: “Where in a Java program do we use the control flow things?”  
A: Almost exclusively in methods and constructors. There are some
exceptions to that rule (there are two special kinds of nameless blocks
inside classes, but they are outside the scope of this course!) but if
you want a rule it would be: Always inside a block, but never directly
inside the block of a class (or inside the block of the friends of
classes called interfaces and enums).

So you will never see an if statement, for instance, directly in the
body of the class block. It is always inside a block that is inside the
class block. Remember, the class block is one of the few blocks that can
be the outermost blocks in a compilation unit (in a Java source code
file).

</div>

</div>

# Links

## Further reading

- [Wikipedia has an article on control
  flow](https://en.wikipedia.org/wiki/Control_flow)
- [Oracle has a tutorial on Java control
  flow](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/flow.html)
  (Java)
- [Wikibook on Program
  control](https://en.wikibooks.org/wiki/C_Programming/Control) (C)

## Where to go next

Next page has the exercises for this chapter:
[Control_flow\_-\_Exercises](Chapter_Control_flow\_-\_Exercises.md)

<a href="Category:Computer_Introduction" class="wikilink"
title="Category:Computer Introduction">Category:Computer
Introduction</a>
