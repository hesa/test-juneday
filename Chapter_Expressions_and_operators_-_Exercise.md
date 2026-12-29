# Exercises on operators and expressions

## Operators

### Q-Op-1

What is the value after the following operation has been
evaluated/calculated?

``` Java
7 + 9
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
16
```

</div>

</div>

### Q-Op-2

What is the value after the following operation has been
evaluated/calculated?

``` Java
7 * 9
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
63
```

</div>

</div>

### Q-Op-3

What is the value after the following operation has been
evaluated/calculated?

``` Java
7 - 9
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
-2
```

</div>

</div>

### Q-Op-4

What is the value after the following operation has been
evaluated/calculated?

``` Java
7 / 3
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
2
```

Think of this as splitting 7 oranges between 3 persons and you're only
allowed to hand out complete or whole oranges. Each person would get two
oranges. There will however be one orange left over. In Java, when using
division with integers (whole numbers), the result is a whole number.
Any decimals are "truncated away".

</div>

</div>

### Q-Op-5

What is the value after the following operation has been
evaluated/calculated?

``` Java
8 / 2
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
4
```

</div>

</div>

### Q-Op-6

What is the value after the following operation has been
evaluated/calculated?

``` Java
9 / 2
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
4
```

</div>

</div>

### Q-Op-7

What is the value after the following operation has been
evaluated/calculated?

``` Java
7 % 3
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
1
```

This is the remaining orange from exercise (Q-Op-4 above).

</div>

</div>

### Q-Op-8

What is the value after the following operation has been
evaluated/calculated?

``` Java
8 % 3
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
2
```

If each of the three persons get 2 oranges, it means six oranges are
given away. Following that there are 2 left over.

</div>

</div>

### Q-Op-9

What is the value after the following operation has been
evaluated/calculated?

``` Java
8 * 3 + 2
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
26
```

Multiplications are calculated before additions, so first 8\*3, which is
24, and than add 2, which gives us 26

</div>

</div>

### Q-Op-10

What is the value after the following operation has been
evaluated/calculated?

``` Java
8 + 3 * 2
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
14
```

Multiplications are calculated before additions, so first 3\*2, which is
6, and than add 8, which gives us 14.

</div>

</div>

### Q-Op-11

What is the value after the following operation has been
evaluated/calculated?

``` Java
(8 * 3) + 2
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
26
```

The operations inside parentheses are calculated before other
operations, so first 8\*3, whch is 24, and than add 2, which gives us
26. Note that the parentheses are not necessary here, since
multiplication would be done first even without them.

</div>

</div>

### Q-Op-12

What is the value after the following operation has been
evaluated/calculated?

``` Java
 8 * (3 + 2)
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
40
```

The operations inside parentheses are calculated before other
operations, so first 3+2, which is 5, and than multiply with 8, which
gives us 40. Without the parentheses, the result would be different. Can
you figure out what it would be?

</div>

</div>

### Q-Op-13

What is the resulting value of the following comparison expression?

``` Java
12 > 12
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
false
```

12 is not bigger than 12, so false. Think of the expression as a claim
that 12 is greater than 12. This claim is not true, so it is false.

</div>

</div>

### Q-Op-14

What is the resulting value of the following expression?

``` Java
12 > 90
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
false
```

12 is not bigger than 90, so false.

</div>

</div>

### Q-Op-15

What is the resulting value of the following expression?

``` Java
12 >= 12
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
true
```

12 is not bigger than 12 but it is equal to 12, so true. In other words:
It is true that 12 is greater than OR equal to 12.

</div>

</div>

### Q-Op-16

What is the resulting value of the following expression?

``` Java
12 >= 90
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
false
```

12 is not greater than 90 or equal to 90, so false.

</div>

</div>

### Q-Op-17

What is the resulting value of the following expression?

``` Java
12 < 12
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
false
```

12 is not less than 12, so false.

</div>

</div>

### Q-Op-18

What is the resulting value of the following expression?

``` Java
12 <= 90
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
true
```

12 is less than 90 (although not equal to 90), so true. In other words
it is true that 12 is less than or equal to 90.

</div>

</div>

### Q-Op-19

What is the resulting value of the following expression?

``` Java
12 > 12
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
false
```

12 is not greater than 12, so false.

</div>

</div>

### Q-Op-20

What is the resulting value of the following expression?

``` Java
12 > 90
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

1.  Answer:
    ``` Java
    false
    ```

12 is not greater than 90, so false.

</div>

</div>

### Q-Op-21

What is the resulting value of the following expression?

``` Java
12 >= 12
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
true
```

12 is not greater than 12 but it is equal to 12, so true. In other
words: It is true that 12 is greater than OR equal to 12.

</div>

</div>

### Q-Op-22

What is the resulting value of the following expression?

``` Java
12 >= 90
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Answer:

``` Java
false
```

12 is not greater than or equal to 90 so false.

</div>

</div>

## Expressions

### Q-Expr-1

What is the resulting value of the following expression?

``` Java
 1
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Java
 1
```

Yeah, it is that simple!

</div>

</div>

### Q-Expr-2

What is the resulting value of the following expression?

``` Java
1 + 2
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Java
 3
```

Still easy!

</div>

</div>

### Q-Expr-3

What is the resulting value of the following expression?

``` Java
1 + 2 + 234
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Java
 237
```

Harder, but still easy!

</div>

</div>

### Q-Expr-4

What is the resulting value of the following expression?

``` Java
1 + 2 * 3
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Java
7
```

Harder, but still easy! 2 \* 3 is evaluated before the addition.

</div>

</div>

### Q-Expr-5

What is the resulting value of the following expression?

``` Java
(1 + 2) * 3
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Java
9
```

Harder, but still easy! Parentheses are always evaluated before anything
else.

</div>

</div>

# Links

## Further reading

- [Optional extra exercises on expressions
  (Oracle)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/QandE/questions_expressions.html)
- [Optional extra exercises on operators
  (Oracle)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/QandE/questions_operators.html)

## Where to go next

Next chapter is: [Control flow](Chapter_Control_flow.md)
