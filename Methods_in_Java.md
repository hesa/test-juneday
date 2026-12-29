# Functions

<div class="mw-collapsible mw-collapsed">

## Meta information about this chapter

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

### Introduction

Without functions it would be hard to write programs of today. Methods
and variables are also crucial in Object Oriented (OO) languages so
understanding methods is important to understand OO and Java.

#### Purpose

Knowing how to write methods in is important to learn OO.

#### Goal

The student shall:

- be able to write method using Java syntax
- understand and use parameters
- understand and use return values

#### Concepts

### Instructions to the teacher

#### Common problems

</div>

</div>

### Videos

All videos in this chapter:

- [Computer introduction videos (eng)](https://vimeo.com/album/3964533)

See below for individual links to the videos.

## Methods in Java

### Description

### Exercises

1.  Write a method stupid that does nothing and returns nothing.
2.  Write a method that prints "Hello Cleveland" on the screen (hint:
    System.out.println).
3.  Write a method that prints "Hello Cleveland" on the screen two
    times.
4.  Write a method that prints "Hello Cleveland" on the screen 100
    times.
5.  Write a method that prints "Hello Cleveland" on the screen as many
    times as you supply with an argument.
6.  Write a method that prints a string on the screen as many times as
7.  you supply with an argument. The string should also be supplied as
    an argument.
      
    Typically the method should start look something like this:

    ``` Java
     public void printStringNTimes(String text, int times) {
    ```

    ``` Java
     }
    ```
8.  Write a method that returns 2 (int). Yup, it's kind of a stupid
    method.
9.  Write a method that returns true (boolean). Yup, it's kind of a
    stupid method.
10. Write a method, mult, that takes two integers as parameters. The
    method should multiply the parameters and return the product.
11. Spend around 30 seconds on the following code and try to find out
    what it does?
      
    ``` Java
     public void washingMachineTransparency(int text, String nrTimes) {
    ```

    ``` Java
            String xyz = nrTimes;
    ```

    ``` Java
    int temperature = text;
    ```

    ``` Java
            for(int i=0; i<temperature; i++) {
    ```

    ``` Java
         System.out.println(xyz);}
    ```

    Do you think that the code below is easier to understand?

    ``` Java
    public void printStringNTimes(String text, int nrTimes) {
    ```

    ``` Java
      for(int i=0; i<nrTimes; i++) {
    ```

    ``` Java
        System.out.println(text);
    ```

    ``` Java
      }
    ```

    ``` Java
    }
    ```
12. Write a Java method, closeApp, that calls the methods cleanCache and
    shutdown. The methods do not have any parameters. We can pretend, to
    get some background, that the method cleanCache is cleaning some
    cache somewhere. Such a method is often found in mobile phones. The
    shutdown method we pretend to, as you may guess, be shutting down
    the device.
13. Look at the method below.
      
    ``` Java
    int add(int a, int b) {
    ```

    ``` Java
        return a+b;
    ```

    ``` Java
    }
    ```

    a\) What does the method do?

    b\) What is the value of the variable sum after the lines of code
    below?

    ``` Java
    int sum = add(2,3);
    ```

    c\) What is the value of the variable sum after the lines of code
    below?

    ``` Java
    int sum = add(2,3) + add(4,5);
    ```

    d\) What is the value of the variable sum after the lines of code
    below?

    ``` Java
    int sum = add(2,add(4,5));
    ```

    e\) What is the value of the variable sum after the lines of code
    below?

    ``` Java
    int sum = add(add(2,3), add(4,5));
    ```

<div class="mw-collapsible mw-collapsed">

### Solutions

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

1.    
    ``` Java
    void stupid() {
    ```

    ``` Java
    ```

    ``` Java
    }
    ```

    What does it all mean?

    void - return nothing

    stupid - name of the function. Parentesises since Java demands it.

    { - start of the method's code block

    } - end of the method's code block

2.    
    ``` Java
     public void cleveland() {
    ```

    ``` Java
         System.out.println("Hello Cleveland");
    ```

    ``` Java
     }
    ```

3.    
    ``` Java
     public void clevelandTwoTimes() {
    ```

    ``` Java
         System.out.println("Hello Cleveland");
    ```

    ``` Java
         System.out.println("Hello Cleveland");
    ```

    ``` Java
     }
    ```

4.    
    ``` Java
     public void clevelandHundredTimes() {
    ```

    ``` Java
         for(int i=0; i<100; i++) {
    ```

    ``` Java
             System.out.println("Hello Cleveland");
    ```

    ``` Java
         }
    ```

    ``` Java
     }
    ```

5.    
    ``` Java
     public void clevelandNTimes(int nrTimes) {
    ```

    ``` Java
         for(int i=0; i<nrTimes; i++) {
    ```

    ``` Java
             System.out.println("Hello Cleveland");
    ```

    ``` Java
         }
    ```

    ``` Java
     }
    ```

6.    
    ``` Java
     public void printStringNTimes(String text, int nrTimes) {
    ```

    ``` Java
         for(int i=0; i<nrTimes; i++) {
    ```

    ``` Java
             System.out.println(text);
    ```

    ``` Java
         }
    ```

    ``` Java
     }
    ```

7.    
    ``` Java
     public int stupidity() {
    ```

    ``` Java
         return 2;
    ```

    ``` Java
     }
    ```

8.    
    ``` Java
     public boolean stupidityReborn() {
    ```

    ``` Java
         return true;
    ```

    ``` Java
     }
    ```

9.  We can write this method in several different ways. Here are two
    examples:
      
    ``` Java
     public int mult(int a, int b) {
    ```

    ``` Java
         int result = a##b;
    ```

    ``` Java
         return result;
    ```

    ``` Java
     }
    ```

    ``` Java
    ```

    ``` Java
    ```

    ``` Java
     public int mult(int a, int b) {
    ```

    ``` Java
         return a##b;
    ```

    ``` Java
     }
    ```

    ``` Java
    ```

10. The meaning of the question is to illustrate the importance of using
    good names for methods and variables as well as structuring your
    code.

11.   
    ``` Java
    void closeApp() {
    ```

    ``` Java
      cleanCache();
    ```

    ``` Java
      shutdown();
    ```

    ``` Java
    }
    ```

    Let's analyse this:

    void - this is the return type. Since we're not instructed to return
    something - what would we retrn? - we might as well do so, so let's
    use void

    closeApp() - well, the nae should be closeApp and the paraenthesises
    are there since Java demands it.

    { - this is the start of the block so when someone calls this method
    execution starts here

    cleanCache() - a simple call to the method cleanCache. This method
    is now called and when finished execution continues on the next
    line...

    shutdown() - after that cleanCache call we're now continuing with
    the shutdown call.

    } - this is the end of the block so when someone calls this method
    execution stops here

</div>

</div>

### Presentation

### Videos

### Links

<a href="Category:Object_Orientation" class="wikilink"
title="Category:Object Orientation">Category:Object Orientation</a>
<a href="Category:Computer_Introduction" class="wikilink"
title="Category:Computer Introduction">Category:Computer
Introduction</a>
