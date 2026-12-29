# Meta

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the meta section with instructor's
notes.

<div class="mw-collapsible-content">

## Description

Null values are the way databases represent the lack of a value in a row
for some column. As we'll see, this can be quite useful. It is
important, however, that the student understands that NULL has a special
meaning in databases.

A numeric value can have the value 0 (zero). That is not the same as "no
value at all", 0 is still a number and a value. A string (e.g. type TEXT
or VARCHAR) can be empty. An empty string can be expressed in SQL for
SQLite3 as two single quotes with nothing in between them. Now, this is
still considered to be a value, the "empty string" value.

NULL is what we use when there is no value at all. This has a special
meaning in SQL and has actually many implications as well as
applications. We introduce NULL and give a use case in the lecture for
this chapter. Prepare Expect this lecture to take about 20 minutes. We
recommend that you read the online text and see the lecture before
giving this lecture.

As a motivation or cliff-hanger for this lecture, you can use the
example in the lecture with the following situation:

``` SQL
sqlite> CREATE TABLE book(title TEXT, author TEXT,
...> isbn TEXT PRIMARY KEY NOT NULL, publisher_id INTEGER);
sqlite> CREATE TABLE
...> publisher(publisher_id INTEGER PRIMARY KEY NOT NULL,
...> name TEXT UNIQUE NOT NULL);
```

Ask the following question at the start of the lecture:

*Every book will have a publisher, described further in the publisher
table. But if we have publishers in the publisher table for which we
have no books in the books table, how can we find and list those
publishers?*

## Heads-up

Think about:

- Students struggle to understand the difference between an empty string
  and NULL
  - Introducing the .nullvalue command at least makes the difference
    visually obvious
- Knowing about NULL is a prerequisite for understanding LEFT OUTER
  JOINs
- In SQLite (and some other databases) NULL comparisons are special. Two
  NULLs aren’t considered equal - this is something that students may
  fail to understand or predict.
- The operator to use for comparing with NULL is the operator IS
- To prevent NULL values, the NOT NULL constraint can be used
  - Constraints are introduced in a later lecture, however
- Inner JOINs filter out rows with no value for a requested column
  - This is best shown and explained using an example such as the one in
    the lecture

</div>

</div>

# Introduction

Null values are the way databases represent the lack of a value in a row
for some column. As we'll see, this can be quite useful. It is
important, however, that you understand that NULL has a special meaning
in databases.

A numeric value can have the value 0 (zero). That is not the same as "no
value at all", 0 is still a number and a value. A string (e.g. type TEXT
or VARCHAR) can be empty. An empty string can be expressed in SQL for
SQLite3 as two single quotes with nothing in between them. Now, this is
still considered to be a value, the "empty string" value.

NULL is what we use when there is no value at all. This has a special
meaning in SQL and has actually many implications as well as
applications. We'll introduce NULL and give a use case in the lecture
for this chapter.

The difference between `0` (zero), `''` (empty string) and `null`:

``` SQL
-- Type is different:
-- 0 has type integer:
sqlite> SELECT typeof(0);
typeof(0) 
----------
integer   

-- empty string has type text:
sqlite> SELECT typeof('');
typeof('')
----------
text      

-- null has type null (!)
sqlite> SELECT typeof(null);
typeof(null)
------------
null

-- Equality checks using the IS operator (0 means false, 1 means true)
sqlite> SELECT 0 IS null;
0 IS null 
----------
0         

sqlite> SELECT '' IS null;
'' IS null
----------
0

-- Only null is null         
sqlite> SELECT null IS null;
null IS null
------------
1
```

How does `null` end up in a row, you might wonder. The way that happens,
is when you do an INSERT to a table and leave out some colum(s):

``` SQL
CREATE TABLE book(title TEXT, author TEXT, isbn TEXT PRIMARY KEY NOT NULL);

-- Insert but leave out the title column and value:
sqlite> INSERT INTO book (author, isbn) VALUES('Henrik and Rikard', '1234568');

-- Now we have NULL as the value for title on that row
-- Make null visible to us as NULL:
.nullvalue NULL

sqlite> SELECT * FROM book WHERE isbn = '1234567';
title       author             isbn      
----------  -----------------  ----------
NULL        Henrik and Rikard  1234567
```

# Lecture slides and videos

- Lecture presentation: \[NULL - representing absence of a value
  (PDF)\](\_Media_Databases\_-\_NULL\_-\_representing_absence_of_a_value.pdf.md)
- [Databases - NULL
  (Playlist)](https://vimeo.com/couchmode/channels/1369587) \|
  [Databases - NULL 1/3](https://vimeo.com/266466722) \|
  [2/3](https://vimeo.com/266466729) \|
  [3/3](https://vimeo.com/266466712)

# Links

## Further reading

- [SQLite manual - NULLs](https://sqlite.org/nulls.html)
- [Databasteknik - null
  (Swedish)](http://www.databasteknik.se/webbkursen/ordlista.html#null)
- [Wikipedia - Null (SQL)](https://en.wikipedia.org/wiki/Null_(SQL))

## Where to go next
