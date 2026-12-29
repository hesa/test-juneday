# Introduction

This chapter introduces you to the basics of using creating JSON from
Java. In the short lecture, we show you the code for creating JSON using
first `javax.json`, then using `org.json`.

The code is quite similar, but the APIs differ a little. The class names
differ and the method names differs slightly. Also, javax.json uses a
`JsonWriter`, while `org.json` is based around the principle that JSON
is just text. So for the org.json example, we use a simple `PrintWriter`
to write the JSON object to a file. The JSONObject is converted to text
using an overloaded version of `toString(int indent)`, which takes an
int argument for indentation steps.

This is a short example, for sure, but we wanted to give you a small
introduction to producing JSON from Java and how to do it using two
different APIs. We think you will find it useful to try out both APIs.

After reviewing the slides and watching the video lecture, move on to
the exercises linked below. Also, as usual, make sure to read up on the
external links for further reading.

# Requirements

In order to fully understand this chapter, we assume you have basic
knowledge of JSON and Java. If you feel that you need to freshen up on
SQL, we recommend our book [Programming with
Java](Programming_with_Java.md) and also the chapter on
[Java-Web:Introduction to JSON](Java-Web_Introduction_to_JSON.md).

# Lecture slides and videos

## General - showing both javax.json and org.json for creating a JSON file

- Lecture slides (PDF) [Creating JSON from
  Java](\_Media_Small_json_create_example.pdf.md) (English)

Videos:

- Channel for English version: [Java - Create
  JSON](https://vimeo.com/channels/1347147)
  ([PDF](\_Media_Small_json_create_example.pdf.md))
  - [Create Json using Java - 01](https://vimeo.com/255357279)
  - [Create Json using Java - 01](https://vimeo.com/255357292)
- Channel for Swedish version: [Java - Generera
  JSON](https://vimeo.com/channels/1190797) (Swedish - one lecture
  divided into two videos)
  - [Java - Generera JSON -
    1/2](https://vimeo.com/channels/1190797/200358960)
  - [Java - Generera JSON -
    2/2](https://vimeo.com/channels/1190797/200358946)
- Source code for the lecture example:
  [github.com/progund/java-web/tree/master/java-json/presentation-sources](https://github.com/progund/java-web/tree/master/java-json/presentation-sources)

## Creating JSON (a JSON String) using org.json

- Lecture slides (PDF): [Creating JSON using org.json
  (pdf)](\_Media_Org.json\_-\_creating.pdf.md)
  - Source code for the lecture:
    [github.com/progund/java-web/tree/master/java-json/org.json/creating](https://github.com/progund/java-web/tree/master/java-json/org.json/creating)
- Channel: [Java - Creating with
  org.json](https://vimeo.com/channels/1333868) (Eng)
  - [Java - Creating with org.json 1](https://vimeo.com/250121787)
  - [Java - Creating with org.json 2](https://vimeo.com/250121804)
  - [Java - Creating with org.json 3](https://vimeo.com/250121794)
  - [Java - Creating with org.json 4](https://vimeo.com/250121771)

# Links

## External links

- [Oracle JavaEE tutorial -
  JSON](https://docs.oracle.com/javaee/7/tutorial/jsonp002.htm)
- [Java2s.com Tutorial Java -
  JSON](http://www.java2s.com/Tutorials/Java/JSON/0100__JSON_Java.htm)

# Navigation

Up next: Exercises!
