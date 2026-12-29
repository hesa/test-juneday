# Meta information about this chapter

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the full content.

<div class="mw-collapsible-content">

## Introduction

Background about this chapter topics...

### Purpose

Make the student familiar with stuff brought up in this chapter...

### Goal

After this chapter, the student shall understand:

- this
- that
- those
- them
- and the reset

## Instructions to the teacher

### Common problems

TODO!

</div>

</div>

# Full frontal - Code example up front!

Here's a small code example, just to introduce you to some code related
to this topic. You don't have to understand it, it is here just to
expose you to some code. You may ignore it, or just enjoy it.

``` Java
// Classes that implement this interface, must implement the play() method "for real"
// After that, objects of such classes, may be cast to the Playable type!
public interface Playable{
  public void play();
}
```

# Interfaces: Writing your own interfaces

Sometimes we need to write our own interfaces in order to solve some
problem. In this lecture we show you how you can write a simple
interface in order to make an abstraction which creates less
dependencies between different parts of the code in a media player
project.

The idea in this example is that a media player should be able to focus
on objects which can be played. How the actual playing of a media file
is implemented, shouldn't be the problem of the media player part of the
system.

An interface is used to create this abstraction. The interface we create
is called Playable and defines only one abstract method play(). All
classes which implement this interface must then implement the play()
method. In return, objects from classes implementing the Playable
interface can now be viewed as playable objects, since they have an
instance method which knows how to play them.

``` Java
public interface Playable{
  public void play();
}
```

The media player can now accept a reference to some Playable object and
call the play() method on the object. This means that the media player
doesn't have to care about the objects' real classes, but rather focus
on the fact that they have a play() method!

``` Java
static void playFile(Playable p){
  p.play();
}
```

In order to create some drama (just kidding), we have decided to design
our classes for two types of media files, AudioFile and VideoFile using
a common base class File. The File class in this example is pretty
simple and just keeps the name of the file. Now, both AudioFile and
VideoFile extend File. This means that they are first of all
representations of special types of files. But we want them to also be
playable and here comes the interface to the rescue.

The classes AudioFile and VideoFile both extend File but also implement
Playable. Implementing Playable means that they must provide
implementation for the play() method. This means that our design has put
the responsibility of playing in the classes, so that the objects know
how to play themselves, so to speak.

``` Java
public class AudioFile extends File implements Playable{

  public static final int MUSIC = 0;
  public static final int SPEECH= 1;

  public int type;

  public AudioFile(String name, int type){
    super(name);
    this.type=type;
  }

  public int type(){
    return type;
  }

  public void play(){
    System.out.println("Playing the file " + name() +
                       " which is a " + 
                       (type==MUSIC?"music":"speech")+
                       " file");
  }
}
```

The test class we have written creates an array which can hold
references to Playable objects (objects of some class which implement
Playable). We populate the array with references to a mix of objects,
some audio files and some video files. Both AudioFile and VideoFile
implement Playable, so this is legal and fine.

Next, the test class loops through the array and calls the media player
(a simple method which calls play() on the argument which is of type
Playable) which each reference in the array as the argument.

The playFile(Playable) method (which simulates our media player) accepts
a reference to a Playable as the single argument, and calls play() on
the reference. Our hope is that this shows that the media player is very
general and can be called with any type of playable file or object. It
doesn't care about the actual class of the object to be played, it
simply focuses on the fact that a Playable object knows how to play
itself via its play() method.

``` Java
static void playFile(Playable p){
  p.play();
}
```

In fact, the media player is future proof in the sense that if we create
a new class for a new type of playable object, it will still work as
long as that object implements the play() method and is of a class
implementing the Playable interface.

What if we in the future decide, for instance, that it would be cool to
play a stream from a network service? Then we could actually create a
class MediaStream which implements Playable. The play() method in that
class would create a connection to some service on the internet and
stream and play from that connection. Could we send a MediaStream object
to the media player? Yes, of course! Since it knows how to play itself
(and since the media player doesn't really care how this is done) it
will happily accept the MediaStream object and view it as a Playable in
general, and call the play() method on it.

The good thing about that, is that we now have a system which can handle
totally different types of objects (files and network streams) as long
as they share some capabilities. The capability is to have a functional
play() method and to be able to be viewed as being of type Playable. The
interface Playable fixes that for us, so all we have to do is to write
classes which implement that interface and offers a good version of the
play() method.

## Chapters on the topic of Interfaces

You can check your progress on this chapter using this list:

- [Chapter:Interfaces\_-\_Introduction](Chapter_Interfaces\_-\_Introduction.md)
  - [Chapter:Interfaces\_-\_Introduction\_-\_Exercises](Chapter_Interfaces\_-\_Introduction\_-\_Exercises.md)
- [Chapter:Interfaces\_-\_Implementing_an_interface](Chapter_Interfaces\_-\_Implementing_an_interface.md)
  - [Chapter:Interfaces\_-\_Implementing_an_interface\_-\_Exercises](Chapter_Interfaces\_-\_Implementing_an_interface\_-\_Exercises.md)
- **[Chapter:Interfaces\_-\_Writing_an_interface](Chapter_Interfaces\_-\_Writing_an_interface.md)**
  « you are here!
  - [Chapter:Interfaces\_-\_Writing_an_interface\_-\_Exercises](Chapter_Interfaces\_-\_Writing_an_interface\_-\_Exercises.md)
- [Chapter:Interfaces\_-\_Program_against_an_interface](Chapter_Interfaces\_-\_Program_against_an_interface.md)
  - [Chapter:Interfaces\_-\_Program_against_an_interface\_-\_Exercises](Chapter_Interfaces\_-\_Program_against_an_interface\_-\_Exercises.md)
- [Chapter:Interfaces\_-\_Creating_an_anonymous_class](Chapter_Interfaces\_-\_Creating_an_anonymous_class.md)
  - [Chapter:Interfaces\_-\_Creating_an_anonymous_class\_-\_Exercises](Chapter_Interfaces\_-\_Creating_an_anonymous_class\_-\_Exercises.md)
- [Chapter:Interfaces\_-\_Rules_and_syntax](Chapter_Interfaces\_-\_Rules_and_syntax.md)
  - [Chapter:Interfaces\_-\_Rules_and_syntax\_-\_Exercises](Chapter_Interfaces\_-\_Rules_and_syntax\_-\_Exercises.md)

# Videos

Note: This chapter has only one video in English, as well as only one
video in Swedish. More may be added later. Until then, be prepared that
the playlist only has the one and only video.

## English videos

- [Java - Interface - Writing an interface (Full
  playlist)](https://vimeo.com/couchmode/channels/1414901) \| [Java -
  Interface - Write your own interfaces](https://vimeo.com/187180673) \|
  [Presentation (PDF)](\_Media_Interfaces_V-writing_your_own.pdf.md)

## Swedish videos

- [Java - Interface - Skriv ett interface (Full
  playlist)](https://vimeo.com/couchmode/channels/1414898) \| [Java -
  Interface - Skriv dina egna interface](https://vimeo.com/187180674) \|
  [Presentation (PDF)](\_Media_Interfaces_V-writing_your_own.pdf.md)
- Writing your own interface [(eng)](https://vimeo.com/187180673)
  [(sv)](https://vimeo.com/187180674) [(download
  presentation)](\_Media_Interfaces_V-writing_your_own.pdf.md)

# Source code for this chapter

- [source code on
  Github](https://github.com/progund/interfaces/tree/master/presentation-sources/writing-your-own-interfaces)

# Links

## Bonus PDF - An example with FBFile using composition, strategy, decorator, interfaces and more

- [An example with FBFile
  objects](\_Media_Interfaces-VI-Writing_your_own_Alternative_version.pdf.md)
  (18 sidor) (No video yet)
- Source code for the FBFile bonus example slide: [Github
  repository](https://github.com/progund/interfaces/tree/master/interfaces-instead-of-class-explosion)

## Further reading

- [Oracle tutorial - What is an
  interface?](https://docs.oracle.com/javase/tutorial/java/concepts/interface.html)
- [Oracle tutorial - Interfaces in
  Java](https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html)
- [Java online API docs - Comparable
  interface](https://docs.oracle.com/javase/7/docs/api/java/lang/Comparable.html)
- [Java online API docs - Comparator
  interface](https://docs.oracle.com/javase/7/docs/api/java/util/Comparator.html)
- [Oracle tutorial on arrays (bonus
  reading!)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/arrays.html)

## Where to go next

Next page has exercises for this chapter:
[Interfaces\_-\_Writing_an_interface\_-\_Exercises](Chapter_Interfaces\_-\_Writing_an_interface\_-\_Exercises.md)

[«
Previous](Chapter_Interfaces\_-\_Implementing_an_interface\_-\_Exercises.md)
• [Book TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Interfaces\_-\_Writing_an_interface\_-\_Exercises.md)
