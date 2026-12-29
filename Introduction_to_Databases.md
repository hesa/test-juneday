# This book is a work in progress

This book is being written and is not yet completed. Feel free to dive
in and start reading anyway. Of course all feedback is welcome by the
[Authors](Authors.md).

# Introduction

This book is an introductory book to the concept of databases. It can be
used for self-studies, or as course literature for a basic database
course (a course which serves as an introduction to databases and SQL).
The book , exercises and video lectures use a command line interface
with bash and SQLite3.

Regards from the authors: [Rikard
Fröberg](Authors.md#Rikard_Fr.C3.B6berg) and [Henrik
Sandklef](Authors.md#Henrik_Sandklef)

# Before reading this book

## Intended audience

Any one with basic knowledge of computing and IT, who wants to learn the
basics of using databases.

## Requirements

This book assumes you have knowledge of the working from the command
line with a shell like bash. We also assume that you have a basic
understanding of the standard streams and how they can be redirected or
joined with pipes. If you feel that you need to freshen up your Bash
skills before starting with this book, we recommend our Bash book,
[Bash-introduction](Bash-introduction.md).

## Your environment

Your environment for the Introduction to databases programming book
consists of the following parts:

- Terminal environment with a [Shell](Shell.md) (e.g.
  [Cygwin](Cygwin.md) and [bash](bash.md))
  - [Install bash](Using_bash.md#Install) and
  - [Install a few additional programs (wget, curl,
    unzip)](Using_bash.md#Install_additional_software) so that you can
    run the script below
- Editor - e.g. Atom - a text editor for writing programs and text
  - [Install Atom](Editor.md#Atom_editor)
  - For advanced users with a developing background and experience from
    using the command line in UNIX-like environments, we recommend emacs
    or vim (probably not a good idea for beginners).

<!-- -->

- Additional software (see below)

### Adjusting your software

#### MacOS/ Homebrew

If you're using Homebrew you need to do the following steps to get a
fresh version of SQLite:

``` bash
$ brew link sqlite
Warning: sqlite is keg-only and must be linked with --force
Note that doing so can interfere with building software.

If you need to have this software first in your PATH instead consider running:
  echo 'export PATH="/usr/local/opt/sqlite/bin:$PATH"' >> ~/.bash_profile
```

Copy/paste the last line in a terminal

``` bash
$ echo 'export PATH="/usr/local/opt/sqlite/bin:$PATH"' >> ~/.bash_profile
```

Next time you start bash you should get the version that comes with
Homebrew.

# Chapters

(Rough outline - subject to changes in the future)

- [Database:Introduction to
  Databases](Database_Introduction_to_Databases.md)
- [Database:Exercise - Introduction to
  Databases](Database_Exercise\_-\_Introduction_to_Databases.md)
- [Database:Retrieving rows of data - SQL
  SELECT](Database_Retrieving_rows_of_data\_-\_SQL_SELECT.md)
- [Database:Exercise - Retrieving rows of data - SQL
  SELECT](Database_Exercise\_-\_Retrieving_rows_of_data\_-\_SQL_SELECT.md)
- [Database:Getting started with
  SQLite](Database_Getting_started_with_SQLite.md)
- [Database:Exercise - Getting started with
  SQLite](Database_Exercise\_-\_Getting_started_with_SQLite.md)
  - [SQL_SELECT_Check_Answers](SQL_SELECT_Check_Answers.md) (check
    your progress answers)
  - [Some MariaDB equivalents of .schema .databases .tables
    etc](Database_MariaDB_show_syntax.md)
- [Database:Changing rows of data - SQL
  UPDATE](Database_Changing_rows_of_data\_-\_SQL_UPDATE.md)
- [Database:Exercise - Changing rows of data - SQL
  UPDATE](Database_Exercise\_-\_Changing_rows_of_data\_-\_SQL_UPDATE.md)
  - [SQL_UPDATE_Check_Answers](SQL_UPDATE_Check_Answers.md) (check
    your progress answers)
- [Database:Deleting rows of data -SQL
  DELETE](Database_Deleting_rows_of_data\_-SQL_DELETE.md)
- [Database:Exercise - Deleting rows of data -SQL
  DELETE](Database_Exercise\_-\_Deleting_rows_of_data\_-SQL_DELETE.md)
  - [SQL_DELETE_Check_Answers](SQL_DELETE_Check_Answers.md) (check
    your progress answers)
- [Database:Adding rows with new data - SQL
  INSERT](Database_Adding_rows_with_new_data\_-\_SQL_INSERT.md)
- [Database:Exercise - Adding rows with new data - SQL
  INSERT](Database_Exercise\_-\_Adding_rows_with_new_data\_-\_SQL_INSERT.md)
  - [SQL_INSERT_Check_Answers](SQL_INSERT_Check_Answers.md)
- [Database:Assignment 1 - The
  basics](Database_Assignment_1\_-\_The_basics.md)
- [Database:Combining rows of data from related tables - SQL
  JOIN](Database_Combining_rows_of_data_from_related_tables\_-\_SQL_JOIN.md)
- [Database:Exercise - Combining rows of data from related tables - SQL
  JOIN](Database_Exercise\_-\_Combining_rows_of_data_from_related_tables\_-\_SQL_JOIN.md)
  - [ALTER TABLE MariaDB
    version](Database_MariaDB_ALTER_TABLE_syntax.md)
- [NULL - representing the lack of
  value](Database_NULL-representing_lack_of_value.md)
- [Database:Adding constraints to prevent garbage
  data](Database_Adding_constraints_to_prevent_garbage_data.md)
  - [MariaDB version (optional
    reading)](Database_MariaDB_constraints_triggers.md)
- [Database:Exercise - Adding constraints to prevent garbage
  data](Database_Exercise\_-\_Adding_constraints_to_prevent_garbage_data.md)
  - [SQL_constraints_Check_Answers](SQL_constraints_Check_Answers.md)
  - [Simulating enum types in SQLite as a form of constraint (PDF/extra
    lecture)](\_Media_DB_SQLite-Simulating_enums.pdf.md)
  - [MariaDB/MySQL syntax for enum types (optional
    reading)](Database_MariaDB_Enum.md)
- [Database:Scraping data from the
  web](Database_Scraping_data_from_the_web.md)
- [Database:Exercise - Scraping data from the
  web](Database_Exercise\_-\_Scraping_data_from_the_web.md)
- [Database:Assignment 2 - JOINs and
  Constraints](Database_Assignment_2\_-\_JOINs_and_Constraints.md)

## Book companion/Extra material

- [Getting started with
  MariaDB](\_Media_Getting_started_with_MariaDB.pdf.md) - Extra
  material for students/readers who wish to learn also a little about
  MariaDB/MySQL
- [Some MariaDB equivalents of .schema .databases .tables
  etc](Database_MariaDB_show_syntax.md)
- [Gettring started with
  PostgreSQL](\_Media_Getting_started_with_postgresql.pdf.md) - Extra
  material for students/readers who wish to learn also a little about
  PostgreSQL
- [Short presentation on CREATE TABLE syntax
  (PDF)](\_Media_Extra-lecture-Create-table.pdf.md) [Databases - create
  statement (video)](https://vimeo.com/253775086)
- [ALTER TABLE MariaDB
  version](Database_MariaDB_ALTER_TABLE_syntax.md) - Extra material for
  students/readers who wish to learn also a little about MariaDB/MySQL
- [Extra lecture on JOINs (pdf)](\_Media_ExtraJoins.pdf.md)
  - Extra joins, Video (1/2) [SQL Extra - Extra Joins
    1](https://vimeo.com/249813551)
  - Extra joins, Video (2/2) [SQL Extra - Extra Joins
    2](https://vimeo.com/249813539)

There are "check your progress" questions added to most exercise
chapters. The suggested solutions with explanations can be found here:

- [SQL_SELECT_Check_Answers](SQL_SELECT_Check_Answers.md) (check your
  progress answers)
- [SQL_UPDATE_Check_Answers](SQL_UPDATE_Check_Answers.md) (check your
  progress answers)
- [SQL_DELETE_Check_Answers](SQL_DELETE_Check_Answers.md) (check your
  progress answers)
- [SQL_INSERT_Check_Answers](SQL_INSERT_Check_Answers.md) (check your
  progress answers)
- [SQL_constraints_Check_Answers](SQL_constraints_Check_Answers.md)
  (check your progress answers)

Example exam with questions and answers can be found here:

- [A really, really old exam on databases (and
  JDBC)](\_Media_Tentagenomgång.pdf.md)

### Reading tips

- The [SQLite web site](http://sqlite.org/) is an important resource as
  a companion for this wiki book.
- If you want to move on to MariaDB, you should check out the [official
  web site for MariaDB](https://mariadb.com/).

### Reading tips (Swedish)

- For Swedish readers, we recommend the book [Databasteknik
  (Studentlitteratur)](https://www.studentlitteratur.se/#9789144044491/Databasteknik)
  which is a quite complete book on database technology
- Also for Swedish readers, we recommend the web course related to the
  above book at
  [<http://www.databasteknik.se/webbkursen/>](http://www.databasteknik.se/webbkursen/)
  which covers a subset of the chapters of the related book above

We might add some more extra reading material here in the future.

# What this book doesn't pretend to be

This book doesn't claim to be computer science or theoretical or even
very technical. We strive to give the reader a practical introduction to
what databases are, what database management systems are and how to use
SQL to retrieve and manipulate data. We will not touch upon theoretical
frameworks such as relational theory, relational algebra or set theory.
Heck, we aren't even teaching logic. We believe that the reader is
perfectly capable of getting a grasp of the basics behind databases and
SQL without too much theoretic excursions. We are even inclined to think
that understanding the basics of SQL and relational databases on this
introductory level isn't simplified by introducing mathematics and
computational models.

We focus on the practical and - as usual with our books - base a lot of
the teaching through the use of exercises and assignments.

A warning and disclaimer; Some readers with a theoretical background
might be offended by our avoiding such terminology as "relational
model", "tuples", "Cartesian product", "Relational Calculus",
"Cardinality", or, even "Projection"! This book is not for them. There
are numerous theoretical books for those who have a strong need for more
mathematical or philosophical descriptions of database usage.

# Courses using this book

- [Systemintegration-Yrgo-2018](Systemintegration-Yrgo-2018.md)
- [TIG058](TIG058.md) (Swedish university course, Göteborgs
  universitet) 2018
- [Databaskunskap för
  mjukvarutestare](Databaskunskap_för_mjukvarutestare.md) (Swedish
  course for [ITHS
  Mjukvarutestare](http://iths.se/courses/mjukvarutestare/)) 2016 and
  2017
- Yrgo - Databaser 15p (part of the program Webbutvecklare) (Autumn
  2017)

## Chapter completeness (for teachers)

<table>
<thead>
<tr>
<th style="text-align:left;"><p>Chapter</p></th>
<th style="text-align:left;"><p>Meta section completed</p></th>
<th style="text-align:left;"><p>Text and examples</p></th>
<th style="text-align:left;"><p>Videos (number of)</p></th>
<th style="text-align:left;"><p>Slides</p></th>
<th style="text-align:left;"><p>Exercises or questions</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>[Database:Introduction to
Databases](Database_Introduction_to_Databases.md)</p></td>
<td style="color: green;"><p>Yes</p></td>
<td style="color: green;"><p>Medium</p></td>
<td style="color: orange;"><p>One (Swedish)</p></td>
<td style="color: green;"><p>One slides</p></td>
<td style="color: green;"><p>5 (2 A4 pages)</p></td>
</tr>
<tr>
<td><p>[Database:Retrieving rows of data - SQL
SELECT](Database_Retrieving_rows_of_data_-_SQL_SELECT.md)</p></td>
<td style="color: green;"><p>Yes</p></td>
<td style="color: red;"><p>Hardly any</p></td>
<td style="color: orange;"><p>One (Swedish)<br />
One extra (EN)</p></td>
<td style="color: green;"><p>One slides + one extra</p></td>
<td style="color: green;"><p>12 (5 A4 pages)</p></td>
</tr>
<tr>
<td><p>[Database:Getting started with
SQLite](Database_Getting_started_with_SQLite.md)</p></td>
<td style="color: green;"><p>Yes</p></td>
<td style="color: red;"><p>Hardly any</p></td>
<td style="color: orange;"><p>One (Swe)<br />
One live (Swe)</p></td>
<td style="color: green;"><p>One slides</p></td>
<td style="color: green;"><p>15 (10 A4 pages)</p></td>
</tr>
<tr>
<td><p>[Database:Changing rows of data - SQL
UPDATE](Database_Changing_rows_of_data_-_SQL_UPDATE.md)</p></td>
<td style="color: green;"><p>Yes</p></td>
<td style="color: red;"><p>Hardly any</p></td>
<td style="color: orange;"><p>One (Swe)<br />
One live (Swe)</p></td>
<td style="color: green;"><p>One slides</p></td>
<td style="color: green;"><p>9 (6 A4 pages)</p></td>
</tr>
<tr>
<td><p>[Database:Deleting rows of data -SQL
DELETE](Database_Deleting_rows_of_data_-SQL_DELETE.md)</p></td>
<td style="color: green;"><p>Yes</p></td>
<td style="color: red;"><p>Hardly any</p></td>
<td style="color: orange;"><p>One (Swe)<br />
One live (Swe)</p></td>
<td style="color: green;"><p>One slides</p></td>
<td style="color: green;"><p>10 (5 A4 pages)</p></td>
</tr>
<tr>
<td><p>[Database:Adding rows with new data - SQL
INSERT](Database_Adding_rows_with_new_data_-_SQL_INSERT.md)</p></td>
<td style="color: green;"><p>Yes</p></td>
<td style="color: red;"><p>Hardly any</p></td>
<td style="color: orange;"><p>One (Swe)<br />
One live (Swe)</p></td>
<td style="color: green;"><p>One slides</p></td>
<td style="color: green;"><p>8 (9 A4 pages)</p></td>
</tr>
<tr>
<td><p>[Database:Combining rows of data from related tables - SQL
JOIN](Database_Combining_rows_of_data_from_related_tables_-_SQL_JOIN.md)</p></td>
<td style="color: green;"><p>Yes</p></td>
<td style="color: green;"><p>YES</p></td>
<td style="color: orange;"><p>One (Swe)<br />
One live (Swe)<br />
A few extra on decomposing</p></td>
<td style="color: green;"><p>One slides + One extra</p></td>
<td style="color: green;"><p>12 (9 A4 pages)</p></td>
</tr>
<tr>
<td><p>[NULL - representing the lack of
value](Database_NULL-representing_lack_of_value.md)</p></td>
<td style="color: green;"><p>Yes</p></td>
<td style="color: green;"><p>YES</p></td>
<td style="color: green;"><p>3 videos(English)</p></td>
<td style="color: green;"><p>One slides</p></td>
<td style="color: red;"><p>0</p></td>
</tr>
<tr>
<td><p>[Database:Adding constraints to prevent garbage
data](Database_Adding_constraints_to_prevent_garbage_data.md)</p></td>
<td style="color: green;"><p>Yes</p></td>
<td style="color: green;"><p>YES</p></td>
<td style="color: orange;"><p>Two videos(Swe)<br />
One extra on enum (Eng)</p></td>
<td style="color: green;"><p>One plus one slides</p></td>
<td style="color: green;"><p>8 (10 A4 pages)</p></td>
</tr>
<tr>
<td><p>[Database:Scraping data from the
web](Database_Scraping_data_from_the_web.md)</p></td>
<td style="color: green;"><p>Yes</p></td>
<td style="color: red;"><p>Hardly any</p></td>
<td style="color: orange;"><p>Four videos(Swe)</p></td>
<td style="color: green;"><p>One slides</p></td>
<td style="color: green;"><p>6 (13 A4 pages)</p></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
