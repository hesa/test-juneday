This book contains topics related to web programming in Java, such as:

- Servlets
- JSON
- XML
- Web services
- HTTP related Java stuff

Before you read this book, make sure you have some basic understanding
about web and web concepts. We have an introductory book for that:
[Introduction to web](Introduction_to_web.md).

## Trouble shooting

If you run into trouble while running the various scripts in this book,
you can look at our [FAQ](FAQ.md) for some common problems and their
solutions.

# Chapters

- [Java-Web:Workshop-Introduction_to_Servlets](Java-Web_Workshop-Introduction_to_Servlets.md)
  - Workshop: Introduction to Servlets: [Introduction to Servlets
    (PDF)](\_Media_Introduction_to_Servlets.pdf.md)
  - [github.com/progund/web-misc/tree/master/servlets](https://github.com/progund/web-misc/tree/master/servlets)
    source code for the workshop
  - Video: [Java Servlet Introduction
    Workshop](https://vimeo.com/channels/1329170)
- [Java-Web:Introduction_to_Winstone](Java-Web_Introduction_to_Winstone.md)
- [Java-Web:Exercise\_-\_Introduction_to_Winstone](Java-Web_Exercise\_-\_Introduction_to_Winstone.md)
- [Java-Web:Servlet\_-\_HTTP_response_codes](Java-Web_Servlet\_-\_HTTP_response_codes.md)
- [Java-Web:Exercises\_-\_Servlet\_-\_HTTP_response_codes](Java-Web_Exercises\_-\_Servlet\_-\_HTTP_response_codes.md)
- [Java-Web:RequestDispatch](Java-Web_RequestDispatch.md)
- [Java-Web:Exercises\_-\_RequestDispatch](Java-Web_Exercises\_-\_RequestDispatch.md)
- [Java-Web:Introduction_to_XML](Java-Web_Introduction_to_XML.md)
- [Java-Web:Exercises\_-\_Introduction_to_XML](Java-Web_Exercises\_-\_Introduction_to_XML.md)
- [Java-Web:Creating_XML_from_Java](Java-Web_Creating_XML_from_Java.md)
- [Java-Web:Exercises\_-\_Creating_XML_from_Java](Java-Web_Exercises\_-\_Creating_XML_from_Java.md)
- [Java-Web:Introduction_to_JSON](Java-Web_Introduction_to_JSON.md)
- [Java-Web:Exercises\_-\_Introduction_to_JSON](Java-Web_Exercises\_-\_Introduction_to_JSON.md)
- [Java-Web:Creating_JSON_from_Java](Java-Web_Creating_JSON_from_Java.md)
  (including a dedicated lecture on doing so with org.json)
- [Java-Web:Exercise\_-\_Creating_JSON_from_Java](Java-Web_Exercise\_-\_Creating_JSON_from_Java.md)
- [Java-Web:Using_a_factory_for_creating_XML_or_JSON](Java-Web_Using_a_factory_for_creating_XML_or_JSON.md)
- [Java-Web:Exercises\_-\_Using_a_factory_for_creating_XML_or_JSON](Java-Web_Exercises\_-\_Using_a_factory_for_creating_XML_or_JSON.md)
- [Java-Web:Servlet_serving_XML_or_JSON](Java-Web_Servlet_serving_XML_or_JSON.md)
- [Java-Web:Exercises\_-\_Servlet_serving_XML_or_JSON](Java-Web_Exercises\_-\_Servlet_serving_XML_or_JSON.md)
- [Web-Frontend:SubstituteTeacherScheduler](Web-Frontend_SubstituteTeacherScheduler.md)
  (front-end with JavaScript and HTML for the Substitute Scheduler
  assignment)
- [Web-Frontend:Systembolaget](Web-Frontend_Systembolaget.md)
  (front-end with JavaScript and HTML for the [Exposing data over HTTP
  assignments](Assignment_Exposing_data_over_http.md))
- [Servlet as back-end - HTML and AJAX as
  front-end](Java-Web_Servlet_as_back-end\_-\_HTML_and_AJAX_as_front-end.md)
- [A Search Servlet](Java-Web_Search_Servlet.md)

# Assignments

- [Assignment:Exposing data over
  http](Assignment_Exposing_data_over_http.md)
  - [Exposing data over http lab1 Web
    API](Assignment_Exposing_data_over_http_lab1_Web_API.md)
    - [Workshop-Introduction to
      Servlets](Java-Web_Workshop-Introduction_to_Servlets.md) -
      introduces the concept of Servlets
    - [Workshop Getting started with Lab 1 (only
      PDF)](Media_Workshop_Getting_started_with_Lab_1.pdf.md) -
      introduces this lab and gets you started
    - [Workshop Lab 1 - Going public -
      Online](Workshop_Lab_1\_-\_Going_public\_-\_Online.md)
  - [Exposing data over http lab2 GUI
    Client](Assignment_Exposing_data_over_http_lab2_GUI_Client.md)
    - [Workshop Lab2 - The Swing GUI
      client](Workshop_Lab2\_-\_The_Swing_GUI_client.md)
    - [Workshop Lab2 - Writing a GUI from
      scratch](Workshop_Lab2\_-\_Writing_a_GUI_from_scratch.md)
  - [Exposing data over http lab3 integrate the
    subsystems](Assignment_Exposing_data_over_http_lab3_integrate_the_subsystems.md)
    - [Workshop_Lab3\_-\_Tying_it_together](Workshop_Lab3\_-\_Tying_it_together.md) -
      introduction to lab3
    - [Workshop_Lab3\_-\_Fetching_JSON_and_Parsing_JSON](Workshop_Lab3\_-\_Fetching_JSON_and_Parsing_JSON.md) -
      Using Punk API from Java
    - [Workshop_Lab3\_-\_Servlet_with_JDBC](Workshop_Lab3\_-\_Servlet_with_JDBC.md) -
      Small example of a Servlet using SQLite3
  - [Exposing data over http FAQ](Exposing_data_over_http_FAQ.md)
- [Assignment:SubstituteTeacherScheduler](Assignment_SubstituteTeacherScheduler.md)
  (work in progress but works)
  - [Walk-through - Schedule system for substitute
    teachers.pdf](\_Media_Walk-through\_-\_Schedule_system_for_substitute_teachers.pdf.md)
  - [Web-Frontend:SubstituteTeacherScheduler](Web-Frontend_SubstituteTeacherScheduler.md)
    (front-end with JavaScript and HTML for the Substitute Scheduler
    assignment)
- [Assignment in Swedish for Klientprogrammering (yrgo)
  2017](Klientprogrammering_Laboration.md)

# Other material related to Java web programming

## Some old lectures and guest lectures

### JSON-XML client

- [Calling a service from a Java
  client](\_Media_UX_Guest_Lecture_extra_json-xml-client.pdf.md) Slides
  for a lecture on how to call a Servlet from a command line Java
  application, get either XML or JSON from the Servlet, and use a
  factory to get a parser for either XML or JSON, which creates a
  List<User> from the data. The main method gets the list, loops over it
  and prints each User to the standard out. 13 pages. (PDF, English) -
  Given as a Guest lecture in the course TIG164 at Gothenburg University

### Front-end/Back-end

Huge lecture (83 pages) on Front-ends and back-ends in a web
application. Front-ends are HTML and AJAX-based. For back-ends, Servlets
are used. The protocols used are HTTP with JSON and AJAX sent from the
back-end. The lecture also includes an example with sending data from an
HTML form to a servlet to be saved in a database. Creating JSON and XML
from the Java back-end is also described in the lecture. 83 pages. Some
parts of the lecture is specific to a guest lecture on the SysVP course
on UX on Göteborg University. Technologies/key words: AJAX, XML,
JavaScript, HTML, Web, Java, Servlet, JDBC, Dynamic content etc - Given
as a Guest lecture in the course TIG164 at Gothenburg University

- Presentation: [Front-end -
  Back-end](\_Media_Front-end\_-\_Back-end.pdf.md) (PDF, English)
- Source code:
  <https://github.com/progund/java-web/tree/master/extra-lectures/form-and-ajax>
- Video channel (Swe): [Servlet som back-end - HTML och ajax som
  front-end](https://vimeo.com/channels/1320953)
  - [Servlet som back-end - HTML och ajax som front-end 1 av
    5](https://vimeo.com/244622184) (Swe)
  - [Servlet som back-end - HTML och ajax som front-end 2 av
    5](https://vimeo.com/244622163) (Swe)
  - [Servlet som back-end - HTML och ajax som front-end 3 av
    5](https://vimeo.com/244622152) (Swe)
  - [Servlet som back-end - HTML och ajax som front-end 4 av
    5](https://vimeo.com/244622129) (Swe)
  - [Servlet som back-end - HTML och ajax som front-end 5 av
    5](https://vimeo.com/244622092) (Swe)

### Server backends in Java

Lecture about Server Back-ends in Java. This lecture addresses: HTML
form used to query a servlet, CSV as a data type, Java client code
accessing a web server (URLConnection etc), JAX-WS/SOAP. 32 pages. Needs
source code and a test-run. - Given as a Guest lecture in the course
TIG164 at Gothenburg University

- Lecture presentation: [ServerBackends in
  Java](\_Media_ServerBackends_in_Java.pdf.md)(PDF, English)
- Videos: TODO

## Ajax

- Lecture: Minimal introduction to AJAX (12 pages)
  [MinimalIntroductionToAjax.pdf](\_Media_MinimalIntroductionToAjax.pdf.md)
  (PDF, English)
- Lecture: Ajax with XML for dynamically building an HTML table with
  student data. 10 pages. [Ajax and XML](\_Media_Ajax_and_XML.pdf.md)
  (PDF, English)
- Source code for the AJAX-examples can be found
  [here](https://github.com/progund/java-web/tree/master/extra-lectures/form-and-ajax)
  in our github repository
  [java-web](https://github.com/progund/java-web/).
  - AJAX example source code - Using AJAX to access Systembolaget's
    sortiment.xml file:
    <https://github.com/progund/java-web/tree/master/java-xml/ajax-bolaget>

# Navigation
