# Exercises on control flow

## IF

***Note:** this is so called **pseudo code**. It can't be compiled. The
idea is that you shall focus on studying the if statement. No
compilation is needed or possible.*

### Q-if-1

We have the following code:

``` Java
if (nrOfStudents > 90) {
    bookBigRoom;
} else {
    bookMediumRoom;
}
```

a\) let’s pretend that the number of students, reflected in the variable
nrOfStudents, are 123. What [statement] is reached?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

bookBigRoom

</div>

</div>

b\) let’s pretend that the number of students, reflected in the variable
nrOfStudents, are 90. What statement is reached?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

bookMediumRoom

</div>

</div>

c\) let’s pretend that the number of students, reflected in the variable
nrOfStudents, are 89. What statement is reached?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

bookMediumRoom

</div>

</div>

### Q-if-2

We have the following code.

``` Java
if (nrOfStudents > 90) {
    bookBigRoom;
} else if (nrOfStudents > 20) {
    bookMediumRoom;
} else {
    bookSmallRoom;
}
```

a\) let’s pretend that the number of students, reflected in the variable
nrOfStudents, are 123. What statement is reached?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

bookBigRoom, since 123 is greater than 90

</div>

</div>

b\) let’s pretend that the number of students are 90. What statement is
reached?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

bookMediumRoom, since 90 is not greater than 90 but greater than 20

</div>

</div>

c\) let’s pretend that the number of students are 89. What statement is
reached?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

bookMediumRoom, since 89 is not greater than 90 but greater than 20

</div>

</div>

d\) let’s pretend that the number of students are 21. What statement is
reached?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

bookMediumRoom, since 21 is not greater than 90 but greater than 20

</div>

</div>

e\) let’s pretend that the number of students are 20. What statement is
reached?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

bookSmallRoom, since 20 is not greater than 90 nor greater than 20

</div>

</div>

f\) let’s pretend that the number of students are 5. What statement is
reached?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

bookSmallRoom, since 5 is not greater than 90 nor greater than 20

</div>

</div>

g\) let’s pretend that the number of students are 0. What statement is
reached?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

bookSmallRoom, since 0 is not greater than 90 nor greater than 20

</div>

</div>

### Q-if-3

We have the following code.

``` Java
if (nrOfStudents > 90) {
    bookBigRoom;
} else if (nrOfStudents > 20) {
    bookMediumRoom;
} else if (nrOfStudents > 0) {
    bookSmallRoom;
}
```

a\) let’s pretend that the number of students are 5. What statement is
reached?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

bookSmallRoom

</div>

</div>

b\) let’s pretend that the number of students are 0. What statement is
reached?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

no statement inside the IF-statement is reached - execution will
continue after the whole IF-statement

Verify yourself by using the file:
[Main.java](https://raw.githubusercontent.com/progund/control-flow/master/if/4/Main.java)

Verify yourself by using the file:
[Main.java](https://raw.githubusercontent.com/progund/control-flow/master/if/5/Main.java)

The last two Main.java files are two distinct files!

</div>

</div>

### Q-if-4

Look at the source code below:

``` Java
int age = 18;
if (age > 100) {
  System.out.println("Wow, you're over hundred years old!");
} else {
  System.out.println("You're still young");
}
```

a\) What do you think will be printed out?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

You're still young

</div>

</div>

c\) Change the value of age to 100. What will happen?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Nothing, it will still print You're still young (since 100 is not
greater than 100).

</div>

</div>

d\) Change the value of age to 101. What will happen?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

"Wow, you're over hundred years old!" will be printed (because 101 is
indeed greater than 100).

</div>

</div>

### Q-if-5

Look at the source code below:

``` Java
int age = 18;
if (age > 100) {
  System.out.println("Wow, you're over hundred years old!");
} else if (age > 80) {
  System.out.println("Wow, you're kind of old!");
} else {
  System.out.println("You're still young");
}
```

a\) What do you think will be printed out?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

"You're still young" because 18 is not greater than 100 and it is not
greater than 80.

</div>

</div>

b\) Compile the file and execute it to see what is actually printed.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Did you do it? Did it work? You need to put the code in a class and
inside the main method.

``` Java
public class TestMyAge {

  public static void main(String[] args) {

    int age = 18;
    if (age > 100) {
      System.out.println("Wow, you're over hundred years old!");
    } else if (age > 80) {
      System.out.println("Wow, you're kind of old!");
    } else {
      System.out.println("You're still young");
    }

  }
}
```

Save in a file called TestMyAge.java and compile and run with:
`javac TestMyAge.java && java TestMyAge`

</div>

</div>

c\) Change the value of age to 80. What will happen?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Try it yourself and save, recompile and run.

</div>

</div>

d\) Change the value of age to 90. What will happen?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Try it yourself and save, recompile and run.

</div>

</div>

e\) Change the value of age to 100. What will happen?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Try it yourself and save, recompile and run.

</div>

</div>

f\) Change the value of age to 101. What will happen?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Try it yourself and save, recompile and run.

</div>

</div>

## WHILE

***Note:** this is so called **pseudo code**. It can't be compiled. The
idea is that you shall focus on studying the while statement. No
compilation is needed or possible.*

### Q-W-1

Look at the code below.

``` Java
    while (true) {
      setColor(RED);
    }
```

How long does it execute?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

For ever. The while loop continues until the expression is false. Since
the expression is always true the loop will continue for ever.

</div>

</div>

### Q-W-2

Look at the code below.

``` Java
    while (false) {
      setColor(RED);
    }
```

How many loops will be executed?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

None. The while loop starts if and continues until the expression is
false. Since the expression is always false the loop will never be
entered.

</div>

</div>

### Q-W-3

Look at the code below.

``` Java
    int counter=0;
    while (counter<3) {
      setColor(RED);
      counter++;
    }
```

How many loops will be executed?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Let's calculate this ourselves.

- We start with counter having the value 0, which is less than 3 so
  we're entering the loop. In that loop we increase, using ++, counter
  with 1.
- counter is now 1, which is still less than 3, so let's loop one more
  time and increase counter.
- counter is now 2, which is still less than 3, so let's loop one more
  time and increase counter.
- counter is now 3, which is NOT less than 3 so let's NOT loop anymore.

</div>

</div>

### Q-W-4

Look at the code below.

``` Java
    int counter=0;
    while (counter<3) {
      setColor(RED);
    }
```

How many loops will be executed?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

For ever. The [expression](expression.md) checks if counter is less
than 3. Since counter is 0 it is also less than 3. In the loop no
changes are made to the counter variable so the loop continues for ever.

</div>

</div>

### Q-W-5

Let's assume that the method getTemperature is connected to a
thermometer and that the method returns an integer value which gives us
the temperature in Celsius.

``` Java
    while (getTemperature() < 20) {
          heatUp();
    }
```

*Btw, heatUp is a so called method connected to a radiator which will
heat up the room.*

Try to explain how the code works.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Until the temperature is 20 degress or higher (which is to say, while
temperature is lower than 20) we're calling heatUp method. When the room
is 20 we continue with some other thing.... (the code below if there is
more code there...).

</div>

</div>

### Q-W-6

Look at the following code in

``` Java
  System.out.println("Hi there..");
  System.out.println("Hi there..");
  System.out.println("Hi there..");
  System.out.println("Hi there..");
```

Replace the four [print](output_text_in_java.md) statements with a
while loop and one print statement.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Java
  int i=0;
  while (i<4) {
    System.out.println("Hi there..");
    i++;
  }
```

You can also download source code here:
[While.java](https://raw.githubusercontent.com/progund/control-flow/master/while/6/While.java).

</div>

</div>

## FOR

### Q-FOR-1

Look at the code below

``` Java
for (int i=0; i<3; i++) {
  setColor(RED);
}
```

How many loops will be executed?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

Let's calculate.

- The loops starts with i=0, which is less than 3. One loop so far.
  After that loop, i is incremented (i++).
- Next loop i=1. Still less than 3. One more loop, so 2 loops in total.
  After that loop, i is incremented (i++).
- Next loop i=2. Still less than 3. One more loop, so 3 loops in total.
  After that loop, i is incremented (i++).
- Next loop i=3, which is NOT less than 3, so we're exiting the loop.

Answer: 3 loops in total.

</div>

</div>

### Q-FOR-2

***Note:** this is so called **pseudo code**. It can't be compiled. The
idea is that you shall focus on studying the for statement. No
compilation is needed or possible.* Look at the code below

``` Java
for (int i=0; i<1; i++) {
  setColor(RED);
}
```

How many loops will be executed?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

1 loop.

</div>

</div>

### Q-FOR-3

Look at the code below

``` Java
for (int i=0; i<0; i++) {
  setColor(RED);
}
```

How many loops will be executed?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

0 loops

</div>

</div>

### Q-FOR-4

Look at the code below

``` Java
for (int i=3; i>0; i--) {
  setColor(RED);
}
```

How many loops will be executed?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

3 loops.

- First loop i=3, which is greater than 0. Decrease i. One loop so far
- Next loop i=2, which is still greater than 0. Decrease i. Two loops so
  far.
- Next loop i=1, which is still greater than 0. Decrease i. Three loops
  so far.
- Next loop i=0, which is NOT greater than 0. .... loop is not entered
  again.

</div>

</div>

### Q-FOR-5

Look at the code below

``` Java
int counter=0;
while (counter < 3) {
  System.out.println("Hello");
  counter++;
}
```

Rewrite the code above to a for-loop.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

``` Java
for (int counter=0; counter < 3; counter++) {
  System.out.println("Hello");
}
```

You can also download source code with a suggested solution:
[For.java](https://raw.githubusercontent.com/progund/control-flow/master/for/5/For.java)

</div>

</div>

### Q-FOR-6

Optional - rewrite all the loops from `for` to `while` and vice versa.
We won't give you a solution but you can write the code, compile and
run, to see if you succeeded.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

Try it out. You will never learn Java without practice!

</div>

</div>

# Links

## Further reading

- [Optional extra exercises
  (Oracle)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/QandE/questions_flow.html)

## Where to go next

Next chapter is:
[Objects\_-\_Introduction](Chapter_Objects\_-\_Introduction.md)
