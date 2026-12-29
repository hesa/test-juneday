# Exercises

## 01

a\) How many combinations of 0s and 1s can you get from 9 bits?

b\) How many positive numbers can you represent (including 0) and which
numbers are that?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution.

<div class="mw-collapsible-content">

a\) The number of combinations of 0s and 1s for nine bits, is equal 2 to
the power of 9.

2<sup>9</sup> = 512.

Answer: 512 combinations.

b\) If we start at 0, then the positive numbers we can represent are 0
through 511.

</div>

</div>

## 02

What decimal numbers are the following binary numbers?

***Hint:** The rightmost bit is worth 2<sup>0</sup> (1<sub>10</sub>) if
it is set (is a one). The next (going left) bit is worth 2<sup>1</sup>
(2<sub>10</sub>) if it is set. The next (still going left) is worth
2<sup>2</sup> (4<sub>10</sub>). The next is worth 2<sup>3</sup>
(8<sub>10</sub>) and the next is worth 2<sup>4</sup> (16<sub>10</sub>)
etc.*

1.  1001
2.  101
3.  11
4.  10
5.  1111

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution.

<div class="mw-collapsible-content">

Answers:

1.  1\*1 + 0\*2 + 0\*4 + 1\*8 = 9<sub>10</sub>
2.  1\*1 + 0\*2 + 1\*4 = 5
3.  1\*1 + 1\*2 = 3
4.  0\*1 + 1\*2 = 2
5.  1\*1 + 1\*2 + 1\*4 + 1\*8 = 15

</div>

</div>

## 03

Write the following binary numbers in decimal and hexadecimal:

1.  1001<sub>2</sub>
2.  101<sub>2</sub>
3.  11<sub>2</sub>
4.  10<sub>2</sub>
5.  1111<sub>2</sub>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution.

<div class="mw-collapsible-content">

Answers:

1.  1001<sub>2</sub>: 9<sub>10</sub>, 9<sub>16</sub>
2.  101<sub>2</sub>: 5<sub>10</sub>, 5<sub>16</sub>
3.  11<sub>2</sub>: 3<sub>10</sub>, 3<sub>16</sub>
4.  10<sub>2</sub>: 2<sub>10</sub>, 2<sub>16</sub>
5.  1111<sub>2</sub>: 15<sub>10</sub>, F<sub>16</sub>

</div>

</div>

## 04

Write the following hexadecimal values in binary and decimal:

1.  B1
2.  A
3.  F
4.  12
5.  1A
6.  20

***Hint:** Going from the rightmost and moving left, the first bit is
worth 16<sup>0</sup> (1<sub>10</sub>), the next is worth 16<sup>1</sup>
(16<sub>10</sub>), the next is worth 16<sup>2</sup> (256<sub>10</sub>)
etc. Also, remember that A<sub>16</sub> is 10, B<sub>16</sub> is 11 ...
and F<sub>16</sub> is 15. So a single C<sub>16</sub> is
(12\*1)<sub>10</sub>, and C1<sub>16</sub> is (12\*16 + 1 =
193)<sub>10</sub>.*

'**'Hint:** You can translate each digit of the hexadecimal number into
four bits. B<sub>16</sub> is 11<sub>10</sub>. 11<sub>10</sub> is
1011<sub>2</sub>. BB<sub>16</sub> is 1011 1011<sub>2</sub>.
3B<sub>16</sub> is 0011 1011<sub>2</sub> (first 3, then B).

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution.

<div class="mw-collapsible-content">

Answers (calculation shows hex to decimal):

1.  B1: (1011 0001)<sub>2</sub>, (1 \* 1 + 11 \* 16 = 177)<sub>10</sub>
2.  A: (1010)<sub>2</sub>, (10\*1)<sub>10</sub>
3.  F: (1111)<sub>2</sub>, (15\*1)<sub>10</sub>
4.  12: (0001 0010)<sub>2</sub>, (2\*1 + 1\*16 = 18)<sub>10</sub>
5.  1A: (0001 1010)<sub>2</sub>, (10\*1 + 1\*16 = 26)<sub>10</sub>
6.  20: (0010 0000)<sub>2</sub>, (0\*1 + 2\*16 = 32)<sub>10</sub>

</div>

</div>

## 05

When converting a negative decimal number to binary using two's
complement, you first make the leftmost bit into a one (signifying the
minus sign), then you represent the number in binary, flip all bits and
finally add one. In eight bits, the number -3 becomes:

    a) represent the number in binary with the leftmost sign bit set to one:
    1000 0011
    b) flip the bits of the seven value bits:
    1111 1100
    c) add one:

     1111 1100
    +0000 0001
    ----------
     1111 1101

    Answer: -3 is in two's complement, eight bits, 1111 1101

Write the following negative decimal numbers in eight bit binary using
two's complement:

1.  -1
2.  -2
3.  -3
4.  -4
5.  -65
6.  -127

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution.

<div class="mw-collapsible-content">

Suggested solutions:

Write the following negative decimal numbers in eight bit binary using
two's complement:

1.  -1<sub>10</sub> is (1111 1111)<sub>2</sub>
2.  -2<sub>10</sub> is (1111 1110)<sub>2</sub>
3.  -3<sub>10</sub> is (1111 1101)<sub>2</sub>
4.  -4<sub>10</sub> is (1111 1100)<sub>2</sub>
5.  -65<sub>10</sub> is (1011 1111)<sub>2</sub>
6.  -127<sub>10</sub> is (1000 0001)<sub>2</sub>

To calculate -65, we represent it in binary but with the sign bit set to
one:

    1100 0001   (1*2<sup>0</sup> + 1*2<sup>6</sup>)<sub>10</sub>

Next, we flip the bits of the seven value bits:

    1011 1110

And then we add one:

     1011 1110
    +0000 0001
    ----------
     1011 1111

Answer: (-65)<sub>10</sub> is (1011 1111)<sub>2</sub> in eight bit
binary, using two's complement.

To calcualte -127, we get the following steps:

    In decimal, 127 is 64 + 32 + 16 + 8 + 4 + 2 + 1, so the bits to set are:
    1111 1111
    |||| ||| `----2^0, which is 1
    |||| |||
    |||| || `-----2^1, which is 2
    |||| ||
    |||| | `------2^2, which is 4
    |||| |
    ||||  `-------2^3, which is 8
    ||||
    ||| `---------2^4, which is 16
    |||
    || `----------2^5, which is 32
    ||
    | `-----------2^6, which is 64
    |
     `------------signbit

Then we flip the bits:

    1000 0000

And then we add one:

     1000 0000
    +0000 0001
    ----------
     1000 0001

Answer: -127<sub>10</sub> is in eight bit binary, using 2's complement:
(1000 0001)<sub>2</sub>

</div>

</div>

## 06

Convert the following text to eight bit binary, using the [ASCII
table](Term_ascii_table.md).

***Hint:**Newline is 10, space is 32*

    Hello World!
    In binary.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution.

<div class="mw-collapsible-content">

Suggested solution. Let's write the text, one character per line, with
its's ascii value after it:

    character   ascii number

    H           0100 1000
    e           0110 0101
    l           0110 1100
    l           0110 1100
    o           0110 1111
    SPACE       0010 0000
    W           0101 0111
    o           0110 1111
    r           0111 0010
    l           0110 1100
    d           0110 0100
    !           0010 0001
    NEWLINE     0000 1010
    I           0100 1001
    n           0110 1110
    SPACE       0010 0000
    b           0110 0010
    i           0110 1001
    n           0110 1110
    a           0110 0001
    r           0111 0010
    y           0111 1001
    .           0010 1110

Answer:

    Hello World!
    In binary.

is in eight bit binary (using ASCII):

<div style="overflow: auto;">

    0100 1000 0110 0101 0110 1100 0110 1100 0110 1111 0010 0000 0101 0111 0110 1111 0111 0010 0110 1100 0110 0100 0010 0001 0000 1010 0100 1001 0110 1110 0010 0000 0110 0010 0110 1001 0110 1110 0110 0001 0111 0010 0111 1001 0010 1110

</div>

</div>

</div>

## 06

Binary numbers use 2 as the base, decimal numbers 10 and hexadecimal
numbers 16.

Octal numbers use 8.

Evaluate the following octal numbers to decimal and hexadecimal:

1.  40<sub>8</sub>
2.  50<sub>8</sub>
3.  101<sub>8</sub>
4.  172<sub>8</sub>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution.

<div class="mw-collapsible-content">

Evaluate the following octal numbers to decimal and hexadecimal:

1.  40<sub>8</sub> - 32<sub>10</sub> - 20<sub>16</sub>
2.  50<sub>8</sub> - 40<sub>10</sub> - 28<sub>16</sub>
3.  101<sub>8</sub> - 65<sub>10</sub> - 41<sub>16</sub>
4.  172<sub>8</sub> - 122<sub>10</sub> - 7A<sub>16</sub>

Explanations (for a few of the above answers):

40<sub>8</sub> means, in decimal, (working from right to left)
0\*8<sup>0</sup> + 4\*8<sup>1</sup> = 32<sub>10</sub>.

We can recognize that (16 \* 2 = 32)<sub>10</sub>, so we get
20<sub>16</sub> which is: 0\*16<sup>0</sup> + 2\*16<sup>1</sup>.

Answer: 40<sub>8</sub> is 32<sub>10</sub> and 20<sub>16</sub>.

172<sub>8</sub> means 2\*8<sup>0</sup> + 7\*8<sup>1</sup> +
1\*8<sup>2</sup> = 2 + 56 + 64. That is, 122<sub>10</sub>.

7 \* 16 + 10 = 122. So in hex, we get 7A. Remember, 7A means
10\*16<sup>0</sup> + 7\*16<sup>1</sup>.

Answer: 172<sub>8</sub> is 122<sub>10</sub> and 7A<sub>16</sub>.

</div>

</div>

## 07

Converting a decimal number to octal can be done by taking the binary
representation of the number and dividing it into groups of three.

Example:

33<sub>10</sub> = 100001<sub>2</sub>

Dividing it to groups of three (padding with zeros) 100 001 gives us the
decimal numbers 4 and 1. That is also the octal representation of
33<sub>10</sub>.

Answer: 33<sub>10</sub> is 41<sub>8</sub>.

Another example:

127<sub>10</sub> = 1111111<sub>2</sub>

Dividing into groups of three gives us 001 111 111, so the octal number
is 177.

Answer: 127<sub>10</sub> is 177<sub>8</sub>.

Translate the following decimal numbers to octal:

1.  16
2.  32
3.  64
4.  65

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested solution.

<div class="mw-collapsible-content">

Translate the following decimal numbers to octal:

1.  16
2.  32
3.  64
4.  65

Answers:

16 is in binary 10000. Grouped in threes: 010 000 which then becomes
20<sub>8</sub>.

32 becomes 100 000, which becomes 40<sub>8</sub>.

64 becomes 001 000 000, which becomes 100<sub>8</sub>.

65 becomes 001 000 001, which becomes 101<sub>8</sub>.

</div>

</div>

# Links

## Navigation
