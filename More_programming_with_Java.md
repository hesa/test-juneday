# This book is a work in progress

This book is being written and is not yet completed. Feel free to dive
in and start reading anyway. Of course all feedback is welcome by the
[Authors](Authors.md).

# Introduction

This book is a follow-up to our first book on Java, [Programming with
Java](Programming_with_Java.md). It can be used for self-studies, or as
course literature for a second Java course (a course which would follow
an introductory Java course).

Regards from the authors: [Rikard
Fröberg](Authors.md#Rikard_Fr.C3.B6berg) and [Henrik
Sandklef](Authors.md#Henrik_Sandklef)

# Before reading this book

## Intended audience

Any one with basic knowledge of Java and programming, who wants to learn
a little more about Java and some slightly more advanced topics.

## Requirements

This book assumes you have knowledge of the Java programming language
and some experience from writing programs using Java. If you feel that
you need to freshen up your Java knowledge before starting with this
book, we recommend our first Java book, [Programming with
Java](Programming_with_Java.md). The chapters related to JDBC (database
connectivity) require basic knowledge about SQL and SQLite. You can
freshen up your SQL skills by reading our book [Introduction to
Databases](Introduction_to_Databases.md).

# Chapters

## Java standard API

- [Java:API:Strings and IO](Java_API_Strings_and_IO.md) (java.io
  package classes)
- [Java:API:Time](Java_API_Time.md) (Java 8 Time API)

## Java Language

- [Java:Language - Arrays](Java_Language\_-\_Arrays.md)
- [Java:Language\_-\_Classloading_and_Object_intialization](Java_Language\_-\_Classloading_and_Object_intialization.md)
- [Java:Language\_-\_Enums](Java_Language\_-\_Enums.md)
- [Java:Language\_-\_Collections](Java_Language\_-\_Collections.md)
- [Java:Language - Streams and
  Lambdas](Java_Language\_-\_Streams_and_Lambdas.md)
- [Java:Language - Ternary
  operator](Java_Language\_-\_Ternary_operator.md)
- [Java_assert](Java_assert.md) - Using `assert` ("assertions")

## Design patterns in Java

- [Design patterns -
  introduction](Design_patterns\_-\_introduction.md)
- [Object oriented principles](Object_oriented_principles.md)
- [Design patterns - Builder](Design_patterns\_-\_Builder.md)
- [Design patterns - Singleton](Design_patterns\_-\_Singleton.md)
- [Design patterns - Exceptions
  patterns](Design_patterns\_-\_Exceptions_patterns.md)
- [Design patterns - Factory](Design_patterns\_-\_Factory.md)
- [Design patterns - Decorator](Design_patterns\_-\_Decorator.md)
- [Design patterns - Strategy](Design_patterns\_-\_Strategy.md)
- [Design patterns - Observer](Design_patterns\_-\_Observer.md)
- [Design patterns - Dependency Inversion
  Principle](Design_patterns\_-\_Dependency_Inversion_Principle.md)

## Database and JDBC related

- [Introduction to JDBC](JavaDB_Introduction_to_JDBC.md)
- [Exercise - Introduction to
  JDBC](JavaDB_Exercise\_-\_Introduction_to_JDBC.md)
- [JDBC-INSERT-UPDATE-SQLInjection](JavaDB_JDBC-INSERT-UPDATE-SQLInjection.md)
- [Exercise -
  JDBC-INSERT-UPDATE-SQLInjection](JavaDB_Exercise\_-\_JDBC-INSERT-UPDATE-SQLInjection.md)
- [PreparedStatement](JavaDB_PreparedStatement.md)
- [Exercise -
  PreparedStatement](JavaDB_Exercise\_-\_PreparedStatement.md)
- [Commit - Rollback](JavaDB_Commit\_-\_Rollback.md)
- [Exercise - Commit -
  Rollback](JavaDB_Exercise\_-\_Commit\_-\_Rollback.md)
- [Assignment - SQL injection](JavaDB_Assignment\_-\_SQL_injection.md)
- [Introduction to layered
  architectures](JavaDB_Introduction_to_layered_architectures.md)
- [Exercises - Introduction to layered
  architectures](JavaDB_Exercises\_-\_Introduction_to_layered_architectures.md)

### Extra lectures

- [JDBC - Column names](https://vimeo.com/channels/1358755)
  ([pdf](\_Media_Column_names_and_JDBC.pdf.md)) - what to do when two
  columns share the same name?
- Videos:
  - [JDBC - Column names - 01](https://vimeo.com/260759600)
  - [JDBC - Column names - 02](https://vimeo.com/260759575)

## GUI programming in Java

### JavaFX

We'll add pages about JavaFX as soon as we have learned and used it
enough ;-)

### Swing

Statistics:

- Current size: 15 pages when printed
- 7 chapters
- 5 lecture slides
  - 102 pages presentations (7+15+22+21+37)
- 1376 lines of code in examples
- 22 videos in 2 channels (so far)

Chapters:

- [Java-Swing:Introduction to
  Swing](Java-Swing_Introduction_to_Swing.md)
- [Java-Swing:Introduction to Swing - Introduction to
  JFrame](Java-Swing_Introduction_to_Swing\_-\_Introduction_to_JFrame.md)
- [Java-Swing:Introduction to Swing - Introduction to
  JButton](Java-Swing_Introduction_to_Swing\_-\_Introduction_to_JButton.md)
- [Java-Swing:Introduction to Swing - Introduction to
  JTextField](Java-Swing_Introduction_to_Swing\_-\_Introduction_to_JTextField.md)
- [Java-Swing:Introduction to Swing - Introduction to
  JLabel](Java-Swing_Introduction_to_Swing\_-\_Introduction_to_JLabel.md)
- [Java-Swing:Introduction to Swing - Introduction to Layout
  Managers](Java-Swing_Introduction_to_Swing\_-\_Introduction_to_Layout_Managers.md)
- [Java-Swing:Introduction to Swing - A GUI for the Address book
  assignment](Java-Swing_Introduction_to_Swing\_-\_A_GUI_for_the_Address_book_assignment.md)

Bonus/extra materials on Swing:

- [Validating input from the user](\_Media_InputValidation.pdf.md)
- Video: TODO

## Miscellaneous

### Comparable vs Comparator

- Video: [Java Extra - Explaining comparator and
  comparable](https://vimeo.com/214012360)

Note: Other extra videos can be found in the channel: [Java
Extra](https://vimeo.com/channels/1234094)

- TODO: Slides, wiki page

### Development tips

- [SRC directory - Separation of source code and class
  files](\_Media_SRC-directory.pdf.md) (PDF, English)
- TODO: Video and wiki page

### Equals vs `==`

- Video: [Explaining equals and `==`](https://vimeo.com/214012332)
- Other extra videos can be found in the channel: [Java
  Extra](https://vimeo.com/channels/1234094)
- Wiki page: TODO

### Logging (custom logger)

- [Logging - Conditional
  printing](Logging\_-\_Conditional_printing.md) (Write your own
  logger)

### New stuff added to Java 7

Addresses Try-with-resources, multiple catch, Autoclosable, Paths,
Files, etc.

- [Useful Stuff Java 7](\_Media_Useful_Stuff_Java_7.pdf.md)
- Videos
  - [Java - New stuff added to Java 7 - 1 of
    3](https://vimeo.com/258939414)
  - [Java - New stuff added to Java 7 - 2 of
    3](https://vimeo.com/258939408)
  - [Java - New stuff added to Java 7 - 3 of
    3](https://vimeo.com/258939430)

### Network programming

- [A Java Chat Server And
  Client](\_Media_Chat_Server_And_Client.pdf.md) 5 pages
  - TODO: find the chat server and client source code - you'll need it
    to give this lecture
  - TODO: Videos
- [Calling a service from a Java
  client](\_Media_UX_Guest_Lecture_extra_json-xml-client.pdf.md)
  - Description: Slides for a lecture on how to call a Servlet from a
    command line Java application, get either XML or JSON from the
    Servlet, and use a factory to get a parser for either XML or JSON,
    which creates a `List`<User> from the data. The main method gets the
    list, loops over it and prints each User to the standard out. 13
    pages. (PDF, English)
  - TODO: Video
  - TODO: Wiki page (possibly add to existing wiki page)

### Puzzles

- [Warm-up with some Java
  surprises](Warm-up_with_some_Java_surprises.md)

### Threads

- Short introduction (a few pages) to Threads [Java Threads - Short
  introduction](\_Media_Java_Threads\_-\_Short_introduction.pdf.md)
  (PDF, English)
  - TODO: Video

## Java tools etc

Chapters about the tools which come with your JDK installation (java,
javac, jar, etc) and related Java tech stuff.

- [Java:Tools:Java](Java_Tools_Java.md)
- [Java:Tools:Javac](Java_Tools_Javac.md)
- [Java:Tools:Javadoc](Java_Tools_Javadoc.md)
- [Java:Tools:Javah](Java_Tools_Javah.md)
- [Java:Tools:Jdb](Java_Tools_Jdb.md)
- [Java:Tools:Javap](Java_Tools_Javap.md)
- [Java:Tools:Jar](Java_Tools_Jar.md)

## Book companion - TBD

We might add some extra reading material here.
