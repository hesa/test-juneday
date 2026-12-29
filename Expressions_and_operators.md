<div class="mw-collapsible mw-collapsed">

## Meta information about this chapter

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

### Introduction

Calculating the age of a person would be hard to do without using the -
sign. Programming languages provide us with the most used mathematical
operations, such as plus and minus using a special reserved keyword to
make them easy to use. These are referred to as operators.

Expression is in the simplest form easy to understand. We will start
from some simple examples and continue with a bit more complete
definition of expression. It is not possible to give a complete
definition of expression without knowing what a function/method,
operators etc are so we will settle for a limited definition of
expression and extend the concept as the course progresses.

#### Purpose

There would not be much of a program if we didn’t have operators. The
purpose of this lecture is to introduce the student to operators. The
knowledge gained from this lecture provides a foundation for coming
lectures.

Expression are used all over programs. After a while expression become
natural and not something one need to think about that much, still this
introduction to expression is good for the coming lectures.

### Requirements

#### Goal

The student shall:

- be familiar with the operator concept.
- be able to use operators when writing programs
- be able to use expressions in variable assignment and in other places
  in a program
- understand the role of the type of an expression

#### Concepts

### Instructions to the teacher

#### Common problems

Variables are very important to understand. Without this understanding
we have found it hard for the students to:

- to understand functions and their parameter/argument list
- pointers and reference variables

</div>

</div>

### Videos

All videos in this chapter:

- Expressions and operators Videos
  [(eng)](https://vimeo.com/channels/1086105) [ (swe)]

See below for individual links to the videos.

## Operators

### Description

### Exercises

1.  What is the value after the following operation has been
    evaluated/calculated?
      
    ``` Java
    7 + 9
    ```
2.  What is the value after the following operation has been
    evaluated/calculated?
      
    ``` Java
    7 * 9
    ```
3.  What is the value after the following operation has been
    evaluated/calculated?
      
    ``` Java
    7 - 9
    ```
4.  What is the value after the following operation has been
    evaluated/calculated?
      
    ``` Java
    7 / 3
    ```
5.  What is the value after the following operation has been
    evaluated/calculated?
      
    ``` Java
    8 / 2
    ```
6.  What is the value after the following operation has been
    evaluated/calculated?
      
    ``` Java
    9 / 2
    ```
7.  What is the value after the following operation has been
    evaluated/calculated?
      
    ``` Java
    7 % 3
    ```
8.  What is the value after the following operation has been
    evaluated/calculated?
      
    ``` Java
    8 % 3
    ```
9.  What is the value after the following operation has been
    evaluated/calculated?
      
    ``` Java
    8 * 3 + 2
    ```
10. What is the value after the following operation has been
    evaluated/calculated?
      
    ``` Java
    8 + 3 * 2
    ```
11. What is the value after the following operation has been
    evaluated/calculated?
      
    ``` Java
    (8 * 3) + 2
    ```
12. What is the value after the following operation has been
    evaluated/calculated?
      
    ``` Java
     8 * (3 + 2)
    ```
13. What is the resulting value of the following expression?
      
    ``` Java
    12>12
    ```
14. What is the resulting value of the following expression?
      
    ``` Java
    12 > 90
    ```
15. What is the resulting value of the following expression?
      
    ``` Java
    12>=12
    ```
16. What is the resulting value of the following expression?
      
    ``` Java
    12>=90
    ```
17. What is the resulting value of the following expression?
      
    ``` Java
    12<12
    ```
18. What is the resulting value of the following expression?
      
    ``` Java
    12<=90
    ```
19. What is the resulting value of the following expression?
      
    ``` Java
    12>12
    ```
20. What is the resulting value of the following expression?
      
    ``` Java
    12>90
    ```
21. What is the resulting value of the following expression?
      
    ``` Java
    12>=12
    ```
22. What is the resulting value of the following expression?
      
    ``` Java
    12>=90
    ```

<div class="mw-collapsible mw-collapsed">

### Solutions

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

1.  Answer:
    ``` Java
    16
    ```
2.  Answer:
    ``` Java
    63
    ```
3.  Answer:
    ``` Java
    -2
    ```
4.  Answer:
    ``` Java
    2
    ```

      
    Think of this as splitting 7 oranges between 3 persons and you're
    only allowed to hand out complete or wholy oranges. Each person
    would get two oranges.

    There will however be one orange left over.
5.  Answer:
    ``` Java
    4
    ```
6.  Answer:
    ``` Java
    4
    ```
7.  Answer:
    ``` Java
    1
    ```

      
    This is the remaining orange from exercise (4).
8.  Answer:
    ``` Java
    2
    ```

      
    If each of the three persons get 2 oranges, it means six oranges are
    given away. Following that there are 2 left over.
9.  Answer:
    ``` Java
    26
    ```

      
    Multiplications are calculated before additions, so first 8\*3,

    which is 24, and than add 2, which gives us 26
10. Answer:
    ``` Java
    14
    ```

      
    Multiplications are calculated before additions, so first 3+2, which
    is 6, and than add 8, which gives us#
11. Answer:
    ``` Java
    26
    ```

      
    The operations inside paranthesises are calculated before other

    operations, so first 8\*3, whch is 24, and than add 2, which gives
    us
12. Answer:
    ``` Java
    40
    ```

      
    The operations inside paranthesises are calculated before other
    operations, so first 3+2, which is 5, and than multiply with 8,
    which gives us 40
13. Answer:
    ``` Java
    false
    ```

      
    12 is not bigger than 12, so false.
14. Answer:
    ``` Java
    false
    ```

      
    12 is not bigger than 90, so false.
15. Answer:
    ``` Java
    true
    ```

      
    12 is not bigger than 12 but it equal to 12, so true.
16. Answer:
    ``` Java
    false
    ```

      
    12 is not bigger than 12 or equal to io, so false.
17. Answer:
    ``` Java
    false
    ```

      
    12 is not smaller than 12, so false.
18. Answer:
    ``` Java
    true
    ```

      
    12 is smaller than 12 (although not equal to) 90, so true.
19. Answer:
    ``` Java
    false
    ```

      
    12 is not bigger than 12, so false.
20. Answer:
    ``` Java
    false
    ```

      
    12 is not bigger than 90, so false.
21. Answer:
    ``` Java
    true
    ```

      
    12 is not bigger than 12 but it is equal to 12, so true.
22. Answer:
    ``` Java
    false
    ```

      
    12 is not bigger than 90 so false.

</div>

</div>

### Presentation

Presentation: [(pdf)](\_Media_Operator.pdf.md)

### Videos

Operator [(eng)](https://vimeo.com/170021875) [ (swe)]

### Links

## Expression

### Description

### Exercises

1.  What is the resulting value of the following expression?
      
    ``` Java
     1
    ```
2.  What is the resulting value of the following expression?
      
    ``` Java
     1+2
    ```
3.  What is the resulting value of the following expression?
      
    ``` Java
     1+2+234
    ```

<div class="mw-collapsible mw-collapsed">

### Solutions

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

1.  ``` Java
     1
    ```

      
    Yeah, it is that simple!

2.  ``` Java
     3
    ```

      
    Still easy!

3.  ``` Java
     237
    ```

      
    Harder, but still easy!

</div>

</div>

### Presentation

Presentation: [(pdf)](\_Media_expression.pdf.md)

### Videos

Expressions [(eng)](https://vimeo.com/170021881) [ (swe)]

### Links

<a href="Category:Programming_Introduction" class="wikilink"
title="Category:Programming Introduction">Category:Programming
Introduction</a>
