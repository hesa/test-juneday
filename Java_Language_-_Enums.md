# Introduction

This chapter introduces Java Enum and how it can be used. An enum is an
"enumerated type", which resembles a class very much.

The purpose of enums is to provide a type with a predefined set of
allowed values. A typical example is a type for compass directions:

- NORTH
- EAST
- WEST
- SOUTH

If those four values are the only valid values for a direction, you can
(and should) use an enum type to guarantee type safety (make sure only
valid values are passed around).

If we have the direction enum:

``` Java
public enum Direction {
  NORTH,
  EAST,
  WEST,
  SOUTH
}
```

Then a method which accepts a `Direction` argument, cannot be passed an
invalid direction:

``` Java
public void turn(Direction dir) {
  // Do something with dir...
}
```

It will only be possible to call that method with one of the four
possible directions:

``` Java
// Some client code, calling the turn method
car.turn(Direction.NORTH);
```

There are quite a few enums in the Standard Java API:

- java.lang.annotation.ElementType
- java.lang.annotation.RetentionPolicy
- java.lang.management.MemoryType
- java.lang.reflect.Type
- java.math.RoundingMode
- java.net.StandardProtocolFamily
- java.nio.file.AccessMode
- java.nio.file.attribute.AclEntryFlag
- java.nio.file.attribute.AclEntryPermission
- java.nio.file.attribute.AclEntryType
- java.nio.file.attribute.PosixFilePermission
- java.nio.file.FileVisitOption
- java.nio.file.FileVisitResult
- java.nio.file.LinkOption
- java.nio.file.StandardCopyOption
- java.nio.file.StandardOpenOption
- java.security.cert.CRLReason
- java.security.cert.PKIXReason
- java.security.CryptoPrimitive
- java.sql.ClientInfoStatus
- java.sql.JDBCType
- java.sql.PseudoColumnUsage
- java.sql.RowIdLifetime
- java.time.chrono.HijrahEra
- java.time.chrono.IsoEra
- java.time.chrono.MinguoEra
- java.time.chrono.ThaiBuddhistEra
- java.time.DayOfWeek
- java.time.format.FormatStyle
- java.time.format.ResolverStyle
- java.time.format.SignStyle
- java.time.format.TextStyle
- java.time.Month
- java.time.temporal.ChronoField
- java.time.temporal.ChronoUnit
- java.util.concurrent.TimeUnit

The above list proves the point that enums are quite common and popular.

See the lecture video for more on enums. We will add an exercise chapter
as well, when we have the time to do so!

# Slides and videos

- Presentation: [Java Enums - an
  introduction](\_Media_Java_Enums.pdf.md) 14 pages
- Presentation source code: [source
  code](https://github.com/progund/java-extra-lectures/tree/master/enums)
- Video channel: [Java Enums](https://vimeo.com/channels/1321013)
  - [Java Enums](https://vimeo.com/244652823)

# Links

## Further reading

- <https://docs.oracle.com/javase/tutorial/java/javaOO/enum.html>
- <https://docs.oracle.com/javase/8/docs/technotes/guides/language/enums.html>
- <https://docs.oracle.com/javase/tutorial/java/javaOO/QandE/enum-answers.html>

## Where to go next

TODO
