# Exercises

Exercises for "what is an interface" - with a focus on the basics like
"what interfaces exist in the API?", "what classes in the API implements
some interfaces?" Etc.

## Q1

What class does `String` extend?

*Hint: Look at the API specification for
[String](http://docs.oracle.com/javase/8/docs/api/java/lang/String.html).*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The String class in Java extends Object.

</div>

</div>

## Q2

What interfaces does `String` implement?

*Hint: Look at the API specification for
[String](http://docs.oracle.com/javase/8/docs/api/java/lang/String.html).*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The String class in Java implements the following interfaces:

- Serializable
- CharSequence
- Comparable<String>

</div>

</div>

## Q3

What interfaces does `File` implement?

*Hint: Look at the API specification for
[File](http://docs.oracle.com/javase/8/docs/api/java/io/File.html).*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The File class in Java implements the following interfaces:

- Serializable
- Comparable<File>

</div>

</div>

## Q4

What methods does the `AudioClip` specify?

*Hint: Look at the API specification for
[AudioClip](http://docs.oracle.com/javase/6/docs/api/java/applet/AudioClip.html).*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a suggested answer/solution.

<div class="mw-collapsible-content">

The AudioClip class in Java specifies the following methods:

- void loop() - Starts playing this audio clip in a loop.
- void play() - Starts playing this audio clip.
- void stop() - Stops playing this audio clip.

</div>

</div>

# Links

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

Next page is:
[Interfaces\_-\_Implementing_an_interface](Chapter_Interfaces\_-\_Implementing_an_interface.md)

[« Previous](Chapter_Interfaces\_-\_Introduction.md) • [Book
TOC](Programming_with_Java.md#Chapters) • [Next
»](Chapter_Interfaces\_-\_Implementing_an_interface.md)
