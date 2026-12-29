# Description

This chapter aims to make you think about conditional printing - turning
log printing on and off, and using different log levels. It is not a
tutorial of Java's Logging technology, but rather shows you step by step
how to create your own loggin framework, starting with a simple print
method which checks a global boolean in order to decide whether to print
or not. Step by step we add the following features:

- Simple boolean check whether to print
- The check depends on user-supplied flag using `java -DDO_DEBUG` as the
  flag
- Letting the debug/log method create the tag (what class, what method
  and on what line was the call to log()?)
- Introducing log levels - the log level decides if certain log methods
  should print or not
- Making the logger into an object rather than a static method
- Using an `enum` for the Log Levels
- Equipping the enum with a parse() factory method
- Using user-supplied flag for the LOG_LEVEL and pass it to the enum's
  parse() method
- Equipping the Logger class with a constructor for both Level and
  PrintStream to use
- A discussion on what else could be done, and what could be done
  differently
- Some pointers to existing logging frameworks

## Chapter links

### Vimeo channel

- Logging TODO: [(TODO:Eng)](https://vimeo.com/TODO)
  [(TODO:Swe)](https://vimeo.com/TODO)
- Slides PDF Logging and debug printing:
  [PDF](\_Media_Logging_and_debug_printing.pdf.md)

### Source code

- Github example source code
  [repository](https://github.com/progund/logging-and-conditional-printing)

### Books this chapter is a part of

- [More programming with Java](More_programming_with_Java.md)

### Further reading

- [Wikipedia - Java Loggin
  Framework](https://en.wikipedia.org/wiki/Java_logging_framework)
- [Oracle logging Java
  8](http://docs.oracle.com/javase/8/docs/technotes/guides/logging/)
- [Oracle logging Java
  7](http://docs.oracle.com/javase/7/docs/technotes/guides/logging/)

[Book TOC](More_programming_with_Java.md#Chapters) \| [previous
chapter](Design_patterns\_-\_Dependency_Inversion_Principle.md) \|
[Todo:next chapter](TODO.md)
