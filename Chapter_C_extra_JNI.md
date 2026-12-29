# Introduction

This chapter shows you a small example on how to use C code from Java
using JNI (Java Native Interface) and vice versa.

## Using C from Java

We willl write code that:

- java code invoking a method (defined in c code)
- c code that returns a new string (including the one passed to it) to
  java
- java code to print the string returned from c

This involves a couple of techniques/tools:

- [library](Chapter_C_libraries.md)
- [javah](Java.md#javah)

### Java code

Let's begin with the Java part. We have two files `JNIDemo.java` and
`FromCWithLove.java`. Let's begin looking at the first file.

#### JNIDemo.java

``` java
package se.juneday;

public class JNIDemo {

  public static void main(String[] args){

    FromCWithLove c = new FromCWithLove();

    String msg = c.getSome("Krega");

    System.out.println("In Java again: " + msg);    
  }  
}
```

Explanations to the important parts of the soruce code:

9.  Create a FromCWithove object
10. Store the string returned from C code, after having passed "Krega".
    to the C code
11. Print the string out

Source code of the file cand be found over at GitHub:
[JNIDemo.java](https://github.com/progund/programming-with-c/blob/master/jni/se/juneday/JNIDemo.java)

#### FromCWithLove.java

``` java
package se.juneday;

public class FromCWithLove {

  static {
    System.loadLibrary("love");
  }
  
  public native String getSome(String msg);
  
}
```

Explanations to the important parts of the soruce code:

9.  declares a static initializer
10. load native library love (on UNIX based systems `liblove.so`)
11. end of static initializer
12. declares a native (i e not defined in Java) method

Source code of the file cand be found over at GitHub:
[FromCWithLove.java](https://github.com/progund/programming-with-c/blob/master/jni/se/juneday/FromCWithLove.java)

#### Build and run

To build the Java files above you type:

``` bash
$ javac se/juneday/FromCWithLove.java
$ javac se/juneday/JNIDemo.java
```

and to run the Java program (JNIDemo) you type:

``` bash
$ java  se.juneday.JNIDemo
Exception in thread "main" java.lang.UnsatisfiedLinkError: no love in java.library.path
    at java.lang.ClassLoader.loadLibrary(ClassLoader.java:1867)
    at java.lang.Runtime.loadLibrary0(Runtime.java:870)
    at java.lang.System.loadLibrary(System.java:1122)
    at se.juneday.FromCWithLove.<clinit>(FromCWithLove.java:6)
    at se.juneday.JNIDemo.main(JNIDemo.java:7)
```

Uh oh. What's wrong? It's not that strange if we think about it. We used
the statuc initializer to load the library `love`. Java can't find that
library and throws an Exception. What if we skip the loading of the
library, typically like this:

``` java
  static {
  //  System.loadLibrary("love");
  }
}
```

Let's compile and run again:

``` java
$ javac se/juneday/FromCWithLove.java
$ javac se/juneday/JNIDemo.java
$ java  se.juneday.JNIDemo
Exception in thread "main" java.lang.UnsatisfiedLinkError: se.juneday.FromCWithLove.getSome(Ljava/lang/String;)Ljava/lang/String;
    at se.juneday.FromCWithLove.getSome(Native Method)
    at se.juneday.JNIDemo.main(JNIDemo.java:9)
```

Uh oh one more time. What's wrong now? Java can't link (think of it as
Java can't find) the method `getSome`. This is not so strange since we
have not written any code for this method. We've only said that there is
a method. So let's bring back the code that loads the library again:

``` java
  static {
    System.loadLibrary("love");
  }
}
```

and write some C code.

### C code

Ok, so in Java we used the keyword `native` to say that we wanted the
implementation of a method to be defined outside of Java. How should the
coresponding C code look like? Fact is, there are a lot of details to
deal with here. But one Java tool is here to help us. Enter `javah`.
With javah we get a header file created for us. This header files
contains the prototypeof the function we should implement in a separate
C file. Let's to all these things, one by one.

In the example below we use the environment variable `JNI_INC` to keep
the c compiler directives needed to find the JNI files. On one of this
book's author's computer Java is located in
`/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.151-1.b12.fc27.x86_64/`. To this
path we need to add `include` and `include/linux` where the latter
refers to the same authors operating system. The `JNI_INC` variable will
be set likes this:

``` bash
$ export JNI_INC="-I/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.151-1.b12.fc27.x86_64/include -I/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.151-1.b12.fc27.x86_64/include/linux"
```

You will need to find the path to your Java (actually jdk) installation
and the include directories there. From that information you build up
the correct value for the variable `JNI_INC`.

#### Generate header file

Just as we start the java by passing the name of the classs (with a a
main method) we want java to start javah wants a class name.

``` bash
$ javah se.juneday.FromCWithLove
```

This genrates a header files. But to keep a good order we want the
header file to be placed in a directory for all our c files. Let's call
this directory `c/`. Then we invoke javah like this:

``` bash
$ javah -d c/ se.juneday.FromCWithLove
```

What was created? Can we see it? Of course we can.

``` bash
$ ls -al c/se_juneday_FromCWithLove.h 
-rw-rw-r--. 1 hesa hesa 498  4 dec 20.07 c/se_juneday_FromCWithLove.h
```

Note that the file `se_juneday_FromCWithLove.h` is named using the
complete class name `se_juneday_FromCWithLove` followed by `.h`. Let's
look at the content:

``` c
/* DO NOT EDIT THIS FILE - it is machine generated */
#include <jni.h>
/* Header for class se_juneday_FromCWithLove */

#ifndef _Included_se_juneday_FromCWithLove
#define _Included_se_juneday_FromCWithLove
#ifdef __cplusplus
extern "C" {
#endif
/*
 * Class:     se_juneday_FromCWithLove
 * Method:    getSome
 * Signature: (Ljava/lang/String;)Ljava/lang/String;
 */
JNIEXPORT jstring JNICALL Java_se_juneday_FromCWithLove_getSome
  (JNIEnv *, jobject, jstring);

#ifdef __cplusplus
}
#endif
#endif
```

We should focus on the following prototype:

``` c
JNIEXPORT jstring JNICALL Java_se_juneday_FromCWithLove_getSome
  (JNIEnv *, jobject, jstring);
```

This is the function we should implement in C. So let's proceed with
this.

#### Implementing the C code

Let's not do anything too fancy now. Let's just write a simple C
function that can not (famous last words) crash. we will write the
implementation in three steps, since there are three major things we
should do:

- make sure we can invoke the function
- make sure we get data (string) from Java
- make sure we can pass data back to Java

##### Dummy implementation

So open up an editor and write a C files like this:

``` c
#include "se_juneday_FromCWithLove.h"
#include <stdio.h>
#include <string.h>

#define LOG(a) fprintf(stderr, "[%s:%d] %s\n", __FILE__, __LINE__, a);

JNIEXPORT jstring JNICALL Java_se_juneday_FromCWithLove_getSome
  (JNIEnv *env, jobject obj, jstring msg)
{
  LOG("C code running");
  return NULL;    
}
```

We call this file `lovin_c.c` since we simply adore and love programming
in C and we thought about the band [Lovin'
spoonful](https://en.wikipedia.org/wiki/The_Lovin%27_Spoonful) while
writing ths page.

Let's compile and build all this:

``` bash
$ javac se/juneday/FromCWithLove.java
$ javac se/juneday/JNIDemo.java
$ javah -d c/ se.juneday.FromCWithLove
$ gcc -shared -fPIC $JNI_INC c/lovin_c.c -o c/liblove.so
$ java -Djava.library.path=c se.juneday.JNIDemo
[c/lovin_c.c:10] C code running
In Java again: null
```

##### Gluing Java and C

First of all we need to create a shared library from the C file:

``` bash
$ g++ -shared -fPIC -I/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.151-1.b12.fc27.x86_64/include -I/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.151-1.b12.fc27.x86_64/include/linux c/lovin_c.c -o c/liblove.so
```

This compiles the C files `c/lovin.c` and creates a shared library
`c/liblove.so`. This shared library can hopefully be used Java now.

For more details about the above, we ask you to read
[Chapter:C_libraries](http://wiki.juneday.se/mediawiki/index.php/Chapter:C_libraries)(http\_\_\_wiki.juneday.se_mediawiki_index.php_Chapter_C_libraries_Chapter_C_libraries.md).

Let's now try to invoke the Java class:

``` bash
$ java se.juneday.JNIDemo
Exception in thread "main" java.lang.UnsatisfiedLinkError: no love in java.library.path
    at java.lang.ClassLoader.loadLibrary(ClassLoader.java:1867)
    at java.lang.Runtime.loadLibrary0(Runtime.java:870)
    at java.lang.System.loadLibrary(System.java:1122)
    at se.juneday.FromCWithLove.<clinit>(FromCWithLove.java:6)
    at se.juneday.JNIDemo.main(JNIDemo.java:7)
```

Shit!! It did not work. Java telss us `No love in java.library.path`. So
there's no love in the air at the moment. Java can't find the library.
Let's give Java some places to look for libraries in. We do this by
using `java.library.path`:

``` bash
$ java -Djava.library.path=c se.juneday.JNIDemo
[c/lovin_c.c:10] C code running
In Java again: null
```

YES!!!! We can see that our code has been executed
(`[c/lovin_c.c:10] C code running`) and that the Java code is executing
after the C code (`In Java again: null`).

Let's proceed by writing C code to use the string passed to c from Java.

#### Passing data from Java

The C function receives data (a string) from Java. If we look at the
prototype of the function

``` c
JNIEXPORT jstring JNICALL Java_se_juneday_FromCWithLove_getSome
  (JNIEnv *env, jobject obj, jstring msg)
```

it probably comes as no surprise that the string can be found in the
last argument, `msg`. Let's start with just printing (in C code) the
string from Java.

``` c
JNIEXPORT jstring JNICALL Java_se_juneday_FromCWithLove_getSome
  (JNIEnv *env, jobject obj, jstring msg)
{
  const char *from_java =
    (*env)->GetStringUTFChars(env, msg, NULL);
  if (from_java==NULL)
    {
      return NULL;
    }
  LOG(from_java);
  return NULL;
}
```

The first two highlighted lines of code stores a pointer to a byte array
representing `msg` encoed in UTF8. The pointer is stored in `from_java`.
This is done using the JNI function `GetStringUTFChars`: The manual
says: *Returns a pointer to an array of bytes representing the string in
modified UTF-8 encoding. This array is valid until it is released by
ReleaseStringUTFChars().*

The third highlighted line simply outputs the string to stdout.

Let's compile and build all this:

``` bash
$ javac se/juneday/FromCWithLove.java
$ javac se/juneday/JNIDemo.java
$ javah -d c/ se.juneday.FromCWithLove
$ gcc -shared -fPIC $JNI_INC c/lovin_c.c -o c/liblove.so
$ java -Djava.library.path=c se.juneday.JNIDemo
[c/lovin_c.c:16] Krega
In Java again: null
```

#### Passing data to Java

We've now added some more code to copy some characters back to Java.
Let's look at the code and discuss it.

``` C
JNIEXPORT jstring JNICALL Java_se_juneday_FromCWithLove_getSome
  (JNIEnv *env, jobject obj, jstring msg)
{
#define BUF_SIZE 100
  char buf[BUF_SIZE];
  char *res;
  int len;
  jstring result;

  const char *from_java =
    (*env)->GetStringUTFChars(env, msg, NULL);
  if (from_java==NULL)
    {
      return NULL;
    }
  LOG(from_java);

  res=strcpy(buf, "I can C for miles: ");
  LOG(buf);

  res=strncat(buf, from_java, BUF_SIZE-strlen(buf)-1);
  if (res==NULL)
    {
      return NULL;
    }
  LOG(buf);

  (*env)->ReleaseStringUTFChars(env, msg, from_java);

  result = (*env)->NewStringUTF(env, buf);

  return result;
}
```

Most of the code in the function is building up an array to return to
Java. This is done i C which is not the subject here so let's look at
the JNI relating code, which is the highlighted code.

`ReleaseStringUTFChars` tells the JVM that our C code (native code) is
not in need of <msg> anymore. Manual
([<https://docs.oracle.com/javase/7/docs/technotes/guides/jni/spec/functions.html>
JNI Functions) says: *Informs the VM that the native code no longer
needs access to utf. The utf argument is a pointer derived from string
using GetStringUTFChars().*

`NewStringUTF` creates a Java`String` (`java.lang.String`) from the
array (native code).
([<https://docs.oracle.com/javase/7/docs/technotes/guides/jni/spec/functions.html>
JNI Functions) says: *Constructs a new java.lang.String object from an
array of characters in modified UTF-8 encoding.*

Ok, we're done. Let's try it all...

### Compiling and running it all

``` bash
$ javac se/juneday/FromCWithLove.java
$ javac se/juneday/JNIDemo.java
$ javah -d c/ se.juneday.FromCWithLove
$ gcc -shared -fPIC $JNI_INC c/lovin_c.c -o c/liblove.so
$ java -Djava.library.path=c se.juneday.JNIDemo
[c/lovin_c.c:22] Krega
[c/lovin_c.c:25] I can C for miles: 
[c/lovin_c.c:32] I can C for miles: Krega
In Java again: I can C for miles: Krega
```

## Using C from Java

### Java code

Let's begin with the Java part. We have one file
`se/juneday/Stupid.java`

``` java
package se.juneday;

public class Stupid {

  public static String gimmeString() {
    return "Hi there, I am a stupid class!";
  }

  public static int gimmeSum(int a, int b) {
    return a+b;
  }

  public static void main(String[] args) {
    System.out.println(gimmeSum(1234,5678));
    System.out.println(gimmeString());
  }
  
}
```

This class has two static methods:

- `gimmeString()` - always returns the string Hi there, I am a stupid
  class!"
- `gimmeSum(int a, int b)` - returns the sum of the two int parameters
- `main(String[] args)` - a main method used to verify things work

These are the methods we will call from C code (which we will write
soon).

#### Build and run

To build the Java file above you type:

``` bash
$ javac javac se/juneday/Stupid.java
```

and to run the Java program (Stupid) you type:

``` bash
$ java se.juneday.Stupid 
6912
Hi there, I am a stupid class!
```

Ok, so the Java code seems to work. Let's continue with writing C code
invoking the methods in the Java class.

### C code

This is a bit cumbersome, but let's try to give a short introduction to
a small example. We will assume you're familiar with pointers (otherwise
check out: [C pointers](Chapter_C_Pointers.md)).

When using Java from C you need to create a [Java
VM](Java.md#Java_Virtual_Machine) in your C code so Here's a function
to create and setup a JVM:

``` C
static long
setup_jvm(JavaVMOption *options, JavaVM **jvm, JNIEnv **env)
{
  JavaVMInitArgs vm_args;
  long vm_status;

  options[0].optionString = (char*) "-Djava.class.path=." ;
  memset(&vm_args, 0, sizeof(vm_args));
  vm_args.version = JNI_VERSION_1_2;
  vm_args.nOptions = 1;
  vm_args.options = options;
  vm_status = JNI_CreateJavaVM(jvm, (void**)env, &vm_args);

  return vm_status;
}
```

This function sets up the [CLASSPATH](Term_Classpath.md) while
creating the JVM using the function `JNI_CreateJavaVM`.

***Note:** we use static to make the function not usable outside this
file. We do this since the function is kind of specific to our program.
Some will complain and say this is unnecessary since this file contains
a main function and as such is more or less useless .... anyhow, we use
static since the function is used in this file alone.*

We call this function from the main function like this:

``` C
int main()
{
  JavaVMOption options[1];
  JNIEnv *env;
  JavaVM *jvm;

  jclass class;
  jmethodID method;
  jstring message;
  jint sum;
  long vm_status;

  /**                                                                                                                     
   *                                                                                                                      
   * Check jvm                                                                                                            
   *                                                                                                                      
   */
  CHECK_START("jvm status:");
  vm_status = setup_jvm(options, &jvm, &env);
  if (vm_status == JNI_ERR)
    {
      fprintf(stderr, " fail\n");
      exit (1);
    }
  fprintf(stderr, " ok\n");
```

We cowardly bail out (actually, there's no other thing to do) if we
can't create and set up a JVM. If we reach the printout (to stderr) "
ok\n" we have a JVM. We now have an environment and a jvm.

***Note:** the macro `CHECK_START` is used to make debug printouts look
the same and still be easily changed.*

Ok, we have a JVM. What's next
(<a href="https://en.wikipedia.org/wiki/Powerage">to the moon</a>)? Next
thing to do is to locate the class. We do this using the method
`FindClass`

``` C
:
  /**                                                                                                                     
   *                                                                                                                      
   * Find class                                                                                                           
   *                                                                                                                      
   */
  CHECK_START("find class: ");
  class = (*env)->FindClass(env, "se/juneday/Stupid");
  if(class ==0)
    {
      fprintf(stderr, " fail\n");
      exit (2);
    }
  fprintf(stderr, " ok\n");
```

We invoke the function with the environment (`env`) with the class name
(</code>se/juneday/Stupid</code>) and get a reference to a class back
(as a `jclass`). If we don't get a reference to the class we bail out.

***Note:** it may look like a type but you should write the class name
using `/` (e g `se/juneday/Stupid`)instead of using `.` (e g
`se.juneday.Stupid`.*

So, we have a reference to the class. What do we need to make a call to
a method? Well, we need the method. So let's find the method `gimmeSum`
using the function `GetStaticMethodID` which can be found using the
environment (`env`). To make things more fun we will also invoke the
method (if found) using `CallStaticIntMethod`:

``` C
:
  /**                                                                                                                     
   *                                                                                                                      
   * Find and use gimmeSum                                                                                                
   *                                                                                                                      
   */
  CHECK_START("find gimmeSum: ");
  method = (*env)->GetStaticMethodID(env, class, "gimmeSum", "(II)I");
  if(method==0)
    {
      fprintf(stderr, " fail\n");
      exit (3);
    }
  fprintf(stderr, " ok\n");

  sum = (*env)->CallStaticIntMethod(env, class, method, 12, 13);
  printf(" ** Result of int method: %d\n", sum);
```

We try to find the method using the environment and by passing the
environment, the class reference, the name og the method in the Java
class (i e `gimmesum`) and the parameter types (int and int becomes `II`
and return type (`I`). If we can't find the method (you can try this by
misspelling the method name) we bail out. If we found the method, we
invoke the method using `CallStaticIntMethod`. There are numerous
functions in the JNI API for C. For now we will tell you, and you will
probably think it is ok since the name of the function kind of relates
to what we want to do, to use the method `CallStaticIntMethod`.

Let's invoke the method (in the Java class) called `gimmeString` which
is slightly more complicated since it returns String. An int in Java is
a primitive type as in C so that was probably ok to understand. How
about the class `java.lang.String` in Java. It is not primitive. So we
need to use the JNI notation for a Java String (`Ljava/lang/String`).
This notation is used to find the method - and the method will be
invoked if found.

``` C
  /**                                                                                                                     
   *                                                                                                                      
   * Find and use gimmeString                                                                                             
   *                                                                                                                      
   */
  CHECK_START("find gimmeString: ");
  method = (*env)->GetStaticMethodID(env, class, "gimmeString", "()Ljava/lang/String;");
  if(method==0)
    {
      fprintf(stderr, " fail\n");
      exit (4);
    }
  fprintf(stderr, " ok\n");
  message = (jstring) (*env)->CallStaticObjectMethod(env, class, method);
  const char *from_java =
    (*env)->GetStringUTFChars(env, message, NULL);
  printf(" ** Result of String method: %s\n", from_java);
```

Fidning it is similar to finding the previous method, apart from the
`Ljava/lang/String`. Since this method takes no parameters we simply
skip passing such. The returned String from the Java code need to be
converted into a C string (`char*`) using the function
`GetStringUTFChars`. After this conversion is done we print the string
from Java to stdout.

Ok, we're done aren't we? Well, almost. We need to close the JVM using
the function `DestroyJavaVM` like this:

``` java
  (*jvm)->DestroyJavaVM(jvm);
</code>

Let's look at the entire code:
<source lang="C">
#include <jni.h>
#include <string.h>
#include <stdlib.h>


static long
setup_jvm(JavaVMOption *options, JavaVM **jvm, JNIEnv **env)
{
  JavaVMInitArgs vm_args;
  long vm_status;

  options[0].optionString = (char*) "-Djava.class.path=." ;
  memset(&vm_args, 0, sizeof(vm_args));
  vm_args.version = JNI_VERSION_1_2;
  vm_args.nOptions = 1;
  vm_args.options = options;
  vm_status = JNI_CreateJavaVM(jvm, (void**)env, &vm_args);

  return vm_status;
}

#define CHECK_START(s) fprintf(stderr, "%-20s", s)

int main()
{
  JavaVMOption options[1];
  JNIEnv *env;
  JavaVM *jvm;

  jclass class;
  jmethodID method;
  jstring message;
  jint sum;
  long vm_status;

  /**
   *
   * Check jvm
   *
   */
  CHECK_START("jvm status:");
  vm_status = setup_jvm(options, &jvm, &env);
  if (vm_status == JNI_ERR)
    {
      fprintf(stderr, " fail\n");
      exit (1);
    }
  fprintf(stderr, " ok\n");




  /**
   *
   * Find class
   *
   */
  CHECK_START("find class: ");
  class = (*env)->FindClass(env, "se/juneday/Stupid");
  if(class ==0)
    {
      fprintf(stderr, " fail\n");
      exit (2);
    }
  fprintf(stderr, " ok\n");
  
  /**
   *
   * Find and use gimmeSum
   *
   */
  CHECK_START("find gimmeSum: ");
  method = (*env)->GetStaticMethodID(env, class, "gimmeSum", "(II)I");
  if(method==0)
    {
      fprintf(stderr, " fail\n");
      exit (3);
    }
  fprintf(stderr, " ok\n");
  
  sum = (*env)->CallStaticIntMethod(env, class, method, 12, 13);
  printf(" ** Result of int method: %d\n", sum);
  
          
  /**
   *
   * Find and use gimmeString
   *
   */
  CHECK_START("find gimmeString: ");
  method = (*env)->GetStaticMethodID(env, class, "gimmeString", "()Ljava/lang/String;");
  if(method==0)
    {
      fprintf(stderr, " fail\n");
      exit (4);
    }
  fprintf(stderr, " ok\n");
  message = (jstring) (*env)->CallStaticObjectMethod(env, class, method);
  const char *from_java =
    (*env)->GetStringUTFChars(env, message, NULL);
  printf(" ** Result of String method: %s\n", from_java);

  (*jvm)->DestroyJavaVM(jvm);
  return 0;
}
```

#### Build and run

To buld this program (on GNU/Linux fedora):

``` bash
gcc -c -I/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.181-7.b13.fc27.x86_64/include -I/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.181-7.b13.fc27.x86_64/include/linux main.c -o main.o
Link main.o
gcc -L/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.181-7.b13.fc27.x86_64/jre/lib/amd64/server/ -ljvm main.o -o main
```

You will need to adjust these paths to fit your system.

and to run the program

``` bash
LD_LIBRARY_PATH=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.181-7.b13.fc27.x86_64/jre/lib/amd64/server/ ./main 
jvm status:          ok
find class:          ok
find gimmeSum:       ok
 ** Result of int method: 25
find gimmeString:    ok
 ** Result of String method: Hi there, I am a stupid class!
```

... et voila, we're done.

# Links

- [Java Native
  Interface](https://en.wikipedia.org/wiki/Java_Native_Interface)
  (wikipedia)
- [JNI
  FAQ](http://www.oracle.com/technetwork/java/jni-j2sdk-faq-141732.html)
- [Java programming with JNI -
  IBM](https://www.ibm.com/developerworks/java/tutorials/j-jni/j-jni.html)
- [JNI
  functions](https://docs.oracle.com/javase/7/docs/technotes/guides/jni/spec/functions.html)
