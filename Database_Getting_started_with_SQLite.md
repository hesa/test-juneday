# Meta

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to the meta section with instructor's
notes.

<div class="mw-collapsible-content">

## Description

This chapter gets the student started with using the SQLite DBMS. We
recommend that you, the teacher, watch the videos and review the
exercises. This chapter (and all following chapters) assumes that the
student has a working environment with a bash shell and SQLite3
installed.

The lecture shows how you can access the SQLite interactive shell from
the command line, as well as gives some short examples on how to also
run SQL statements from the command line, e.g. using echo and pipes.
Another topic of the lecture, is to show some SQLite specific
instructions (those starting with a dot, like .schema, .tables etc) for
investigating tables or opening a database from within the SQLite shell
(.open).

The online exercises train the student in using the SQLite software both
from the command line and interactively, dumping tables as a backup,
restoring from backup, etc. They touch upon a simple CREATE TABLE
statement, and discuss the difference between a text file with SQL
statements and the binary file with a complete database.

## Topics addressed in the online exercises

There are 15 tasks with instructions and suggested solutions for this
topic. If you would print out the exercises on paper, that would be 10
A4 pages, to give you an idea of the multitude of the exercises. The
things trained (and explained when needed) in the exercises include:

- How to create a database, giving the name as an argument to sqlite3
- How to create a simple table inside a database
- How to log out of the interactive sqlite3 shell
  - Using Ctrl-D
  - Using .exit
- How to enter the interactive shell
  - Without argument to sqlite3 - will not select any database as the
    main database
  - Choosing a named database as the main database using .open
  - With an argument of the name of the database - will select it as the
    main database right away
- How to investigate what database is selected as the main database
  using .databases
- How to investigate what tables exist in the currently selected
  database using .tables
- How to investigate how a table was created using .schema
- How to create a text file with SQL commands to optionally create a
  table and insert a lot of rows into it
- How to run sqlite3 from the command line and have it read all the SQL
  statements from such a file, using redirection of standard in
- How to select all rows and columns from a table using SELECT
- How to list the SQLite3 specific commands using .help
- How to redirect output from the interactive session
  - Using .output
  - Using .once
- How to create a backup (as a text file with create table and all
  necessary insert statements) using .dump (in combination with
  redirecting the output to a file)
- That SQL statements like SELECT end with a semicolon
- That SQLite3-specific commands start with a dot

## Prepare

Expect this lecture to take around 25 minutes. As usual, we recommend
watching the video lecture and looking at the online exercises (and
their suggested solutions).

Topics in this lecture are:

- Reminding students to install SQLite3 (and possibly also bash)
- Starting SQLite3 from the shell with an argument of the name of a new
  database to be created
- Simple example of a CREATE TABLE statement
- In the interactive SQLite shell, with no database active, you can open
  an existing database using the .open command
- You can execute SQL from the shell using redirection or a pipe
- `.schema .tables .open` commands (SQLite3 specific, not part of SQL)

After the lecture, you may encourage the students to do the exercises
online from the SQL SELECT chapter again, this time using the SQLite
database and getting their hands dirty. After that, there are exercises
also for this particular topic (see above).

## Heads-up

Think about:

- Most examples in lectures and in particular in exercises in this
  course material assume that the student is using the command line and
  the bash shell
- Point out that SQL is a standard (albeit with small dialectic
  differences between DBMSes) but the commands starting with a dot
  (.open, .schema etc) are not part of SQL but rather comes with SQLite
  and only works there

</div>

</div>

# Introduction

This chapter gets you started with using the SQLite DBMS. See the videos
and presentation, read the pages linked to below (under External links)
and move on to the exercises in the next chapter.

# Videos

Note that the videos are in Swedish but the presentation is in English
for now. We aim to add English videos in the future ™

- Kom igång med SQLite3 [(Swe)](https://vimeo.com/194837742)
- Kom igång med SQLite3 Live-kodning
  [(Swe)](https://vimeo.com/194837717) Download [my_books.sql used in
  the live
  video](https://raw.githubusercontent.com/progund/databases-introduction/master/introduction-to-sqlite3/my_books.sql)
- Presentation (PDF) \[Getting started with SQLite3
  (Eng)\](\_Media_L03_Getting_started_with_sqlite3.pdf.md)

# Links

## Files

- No files for this chapter

## Further reading

We expect you to read the following pages:

- [sqlite.org - Command Line Shell For
  SQLite](https://www.sqlite.org/cli.html)
- [Zetcode - SQLite
  introduction](http://zetcode.com/db/sqlite/introduction/)
- [Zetcode - The sqlite3 command line
  tool](http://zetcode.com/db/sqlite/tool/)

## Where to go next
