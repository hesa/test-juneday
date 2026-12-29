# Exercises on variables and types

## Variables

### Q1

We have a variable `nrOfGirls` that has the value 14. We also have a
variable called `nrOfBoys` with the value 13. If you were asked to add
the values of the two variables together, what would be the result?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

The result would be a value of 27. The nrOfGirls has the value 14 and
nrOfBoys has the value 13. Adding the values would be adding 13 and 14,
which is 27.

Note about the variable names. The names are typical for Java variables.
They would probably be called `nr_of_girls` and `nr_of_boys` in the C
programming language but that's not important for these exercises.

</div>

</div>

### Q2

Assume a person knows the address of the memory where `nrOfGirls` is
stored. This person writes the value 123 in that memory. What would be
the sum of `nrOfGirls` and `nrOfBoys` be if you were to add them
together again?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

136\. The nrOfGirls now has the value 123 and nrOfBoys has the value 13
Adding the values would be adding 123 and 13, which is 136.

Please note that in the Java programming language, the programmer never
can access the address of a variable like that, but it actually is quite
possible in languages like C. In Java, the only way to overwrite the
value of a variable is to use the variable itself.

Other programming language allow the manipulation of the value at the
address in the memory itself.

</div>

</div>

## Types

### Q1

If you want to count the number of goals in a game of handball, what
would be a good type for a variable?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Some kind of integer variable. Decimals are not needed - it wouldn't
make sense to keep track of a fraction of a goal - e g 1/3 of a goal.
The authors do not know of any game that has ended 27.25 - 23. So to
keep things simple and to skip the unnecessary, let's use an integer. In
Java you can use `int`.

</div>

</div>

### Q2

If you want to store the name of a person in a variable, what would be a
good type for that name?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

String. `String` is a reference type, and we'll talk a lot about
reference types and classes in later chapters.

**Warning: This is a Java-specific answer. There is no String type in
for instance the C programming language.**

</div>

</div>

### Q3

You want to store the mean value of the results on an exam. Can you
recommend any type?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

It's not unlikely that we'll end up with decimals so a type that
supports that would be good. So let's say a `double`

</div>

</div>

### Q4

Add an integer variable with the current value of 1 with another integer
variable with the value 1. What is the resulting sum?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Adding 1 to 1 is simple. The result is 2.

</div>

</div>

## Declaration

### Q1

Declare an `int` type variable called `nrStudent`.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Java
int nrStudent;
```

The above is a typical naming of a variable in the Java programming
language. If you are more interested in the C programming language, the
variable would more typically have been called:

``` C
int nr_student;
```

</div>

</div>

### Q2

Imagine we have two variables with exactly the same name. What would be
meaning of that? *If you find this question hard to answer you're most
likely thinking correctly. Don't spend too much time on this question.*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

If it would be possible to declare two variables in the same
[scope](scope.md), with the same name, which is not possible in the
languages known by the authors of these lectures and exercises, it would
be hard to come up with a reasonable interpretation of what it would
mean to use one of the two variables. This is the reason why it is not
allowed to use the same variable name twice. At least for now... So the
meaning of this would be ... well, hard to come up with. When you learn
about [scope](scope.md), you will see that there are rules for when
you can use the same name twice, and how to know what name refers to
what variable for instance.

</div>

</div>

## Assignment

### Q1

Declare an integer variable, temperature, and assign it the value 13

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Let's declare an integer variable. The first thing we need to is to
specify the type. In this case we were asked to declare an integer so
let's use the integer called `int`.

The next thing we should specify is the name we want to use, let's go
for temperature. Ok, finally we should assign the variable a value, to
be more specific 13. So let's use the assignment operator. And as
always, Java (in particular the Java compiler) wants you to be explicit
and specify when your statement is finished. We do this with a `;`
(semicolon).

``` Java
  int temperature;
  temperature = 13;
```

</div>

</div>

### Q2

Now, the declaration and assignment should be done on the same line.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Let's do the declaration and assignment in one line:

``` Java
  int temperature = 13;
```

</div>

</div>

### Q3

After the code in the first question, assign the value 31 to the
temperature variable.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

We're asked to assign a new value. Since the variable temperature is
already declared we don't declare it again, and fact is we cannot do
that since it is not allowed, so we're skipping the declaration this
time.

``` Java
  int temperature =  13; // same as before
  temperature = 31;      // re-assign with new value - but no type declaration!
```

</div>

</div>

### Q4

So far we have assigned values to variables. Is that all we can do? No,
of course not. But we haven't learned so much about things like
functions, expressions and so on. Still we will ask you to assign a
calculated value to a variable. Let's first start with agreeing on the
fact that 10 + 3 equals 13. *If you don't agree we ask you to go to your
math teacher and ask for the money back.*.

But let's start with the things we already know. Declare an integer
variable, temperature, and assign it the value 12. Declaration and
assignment should be done on the same line.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

This is something we've done before, so let's simply write.

``` Java
  int temperature =  12;
```

</div>

</div>

### Q5

After the code in the previous exercise, assign the temperature variable
10 + 3

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Ok, time to practice on using the + (which is an
[operator](operator.md), more on this later).

``` Java
  int temperature =  12; // Same as before
  temperature =  10 + 3; // we changed our mind - it is actually a little warmer
```

In the code above, the right hand side (10 + 3) calculated first. After
the calculation the assignment is done. The variable now has the value
13.

</div>

</div>

### Q6

Declare an integer variable, count, on one line and assign it the value
12

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

This should be fairly easy by now:

``` Java
  int count = 12;
```

</div>

</div>

### Q7

After the code in the previous exercise, assign the value 31 to the
count variable.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Ok , let's assign the variable a new value:

``` Java
 count = 31;
```

</div>

</div>

### Q8

Let's use the variable itself on the right side of the assignment
operator (=). Assign the variable count the value of itself (the current
value) + 10,

If we as an example say `x = x + 10;` the system starts by checking the
right side (x + 10) and calculates (or evaluates) that. If we assume
that x had the value 13, then the right side will become 23 since 13 +
10 is 23. After this is done the system will continue by assigning that
value, 23, to the x variable.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Ok, now we're going to have some fun. If someone asked you to add 3 to
the digit written on a post-it note, you would have no problem doing
that. That's what we're doing on the right side of the assignment
operator. And then if someone asked to replace the value on the post it
note with the newly calculated sum you'd probably have no problem doing
that either, assuming you have a pen.

So let's do this in code. Languages such as Java starts of by
calculating the sum on the right side, just as we did in the example
with the post-it note. And then the sum is assigned to the variable
\`temperature\`.

``` Java
  count = count + 10; // current value and then 10 more!
```

</div>

</div>

### Q9

Let's assume we have three variables as below:

``` Java
  int nrGirls =  13;
  int nrBoys  =  15;
  int nrStudents;
```

Assign nrStudents the sum of the nrGirls and nrBoys. You should let the
computer do the calculation using the `+` operator.

*Note: The variables are named as in Java Coding Standards, in C you'll
use different naming convention for the variables.*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Java
  nrStudents = nrGirls + nrBoys;
```

Again, the right hand side of the assignment operator (=) is calculated
before the assignment so the sum of of nrGirls (which has the value 15)
and nrBoys (which has the value 13) is calculated to 28 and then the
nrStudents is assigned that value (28).

</div>

</div>

## Type cast

### Q1

Throughout the exercises below we will use the Java type byte. If you're
using this material learning C we want you to think of char `instead`.

Throughout the following exercises it is assumed that we have the are
familiar with following types:

`      byte -128 through +127`  
`      int  -2 147 483 648 through +2 147 483 647`  
`      char 0 through 65 535`

Will the following code work?

``` Java
  byte nrStudents;
  nrStudents = 123;
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Yes. 123 fits inside the allowed values for a byte.

</div>

</div>

### Q2

Will the following code work?

``` Java
   byte nrStudents;
   nrStudents = 789;
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

No. 789 is a bigger value than a byte can store. The Java compiler would
not allow this. It actually checks the magnitude of literals.

</div>

</div>

### Q3

Will the following code work?

``` Java
   int nrStudents;
   nrStudents = 123;
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Yes. 123 is allowed for an int.

</div>

</div>

### Q4

Will the following code work?

``` Java
   int nrStudents;
   nrStudents = 789;
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Yes. 789 fits inside an int variable.

</div>

</div>

### Q5

Will the following code work?

``` Java
   int maleStudents = 12;
   int femaleStudents = 12;
   int nrStudents;
   byte allStudents;

   nrStudents = maleStudents + femaleStudents;
   allStudents = nrStudents;
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

No. You are not allowed to assign a `byte` type variable the value of an
`int` type variable, even if you know the value at compile-time. This is
a hard rule enforced by the javac compiler.

</div>

</div>

### Q6

Make an explicit type cast to tell the compiler you're ok with the
conversion in the previous question.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Java
  allStudents = (byte) nrStudents
```

</div>

</div>

### Q7

Will the following code work? The answer of course depends upon how we
interpret the question.

``` Java
   int maleStudents = 12;
   int femaleStudents = 12;
   int nrStudents;

   nrStudents = maleStudents + femaleStudents;
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

It will work. The compiler allows it. When the program executes the sum
will be calculated to 24, which is possible to store in an int, so lucky
for us, it will also work when we run the program.

However, just because the compiler allows for storing an int value in an
int, it is not certain that the calculation will be correct. Any
arithmetic might underflow or overflow. If maleStudents (or
femaleStudents or both) were a really large int, the addition would
overflow and we'd end up with a negative number.

</div>

</div>

### Q8

Will the following code work? This is a question which actually requires
a bit of thinking :)

``` Java
   int maleStudents = 2147483647;
   int femaleStudents = 2147483647;
   int nrStudents;

   nrStudents = maleStudents + femaleStudents;
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

It will NOT work. When the program executes the sum will be calculated
to a value bigger than the max value of an int. The compiler would allow
it but the result would be disastrous (or at least not what we wanted it
to be).

</div>

</div>

### Q9

Will the following code work? This is a question which actually requires
a bit of thinking

``` Java
   int maleStudents = 2147483647;
   int femaleStudents = 2147483647;
   int nrStudents;

   nrStudents = (int)(maleStudents + femaleStudents);
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

It will NOT work. When the program executes the sum will be calculated
to a value bigger than the max value of an int. The type cast is ok and
the compiler would allow it but the result would be disastrous (or at
least not what we wanted it to be). The moral here is that the type cast
does nothing to prevent overflow (when values are too big). In this
case, the type cast is also totally pointless, since we are allowed to
do the assignment even without it.

</div>

</div>

### Q10

Will the following code work? This is a question which actually requires
a bit of thinking

``` Java
   int maleStudents   = 123;
   int femaleStudents = 123;
   char nrStudents;

   nrStudents = (maleStudents + femaleStudents);
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

It will NOT work. The compiler will give an error since you can't store
the sum of two `int`s in a `char`. In Java, a `char` can store values
between 0 and 65535 inclusive. The sum of two `int`s has the type `int`,
and it is not allowed to assign a value of type `int` to a `char`
variable.

</div>

</div>

### Q11

Will the following code work? This is a question which actually requires
a bit of thinking

``` Java
   int maleStudents   = 123;
   int femaleStudents = 123;
   char nrStudents;

   nrStudents = (char)(maleStudents + femaleStudents);
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

It will work. The compiler is ok with the code, since you do an explicit
type cast, and when executing the sum is less the max value of a char
(246 is less than 65535). Again, remember that the purpose of the cast
is to say to the compiler: "I take full responsibility of this foolish
action and I am aware of the consequences if it fails miserably". You
can silence the compiler using a cast, but you cannot change the fact
that if your assumptions are wrong, you will end up with an overflow
situation.

Note, however, that it is not common or even very useful to use the Java
`char` type for storing numbers. Use one of the dedicated numeric types
instead (`byte`, `short`, `int` or `long` for whole numbers, and one of
`float` and `double` for real numbers (floating point numbers).

If you want to experiment with printing a `char` value to see what
character is represented by a number in the unicode table, you can do
something like this:

``` Java
System.out.println( (char)80 );   // will print a 'P' since 'P' has number 80 in the (ascii and) unicode table. 
System.out.println( (char)9762 ); // Will print a radioactivity warning symbol (works on some terminals supporting unicode)
```

</div>

</div>

# Links

## Further reading

- [Optional extra exercises
  (Oracle)](https://docs.oracle.com/javase/tutorial/java/data/QandE/numbers-questions.html)

## Where to go next

Next page is: [Expressions and
operators](Chapter_Expressions_and_operators.md)
