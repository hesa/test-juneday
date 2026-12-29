# Work in progress

Remove this section when the page is production-ready.

# Exercises for Constraints

## Notes on typography

Commands are written in a `fixed width` font and commands issued in a
terminal in your computer shell are prefixed with a `$`.

Commands issued inside the SQLite3 interactive shell are prefixed with
`sqlite>`

Example: List the files in the current directory using the command `ls`:

``` Bash
$ ls
```

Issue the `.tables` command inside the SQLite3 interactive shell:

``` SQL
sqlite> .tables
```

## Purpose of this exercise

We will learn how to put constraints on columns when creating a table,
in order to make sure that only acceptable values may be inserted (or
updated) for rows in the table. There are not so many different
constraints one may use with SQLite3, so we are going to focus on a few
useful ones.

## Task 1 - FOREIGN KEY constraint

First off, create a directory for this exercise. You may call it Ex09 or
something similar. Use `cd` to enter this new directory and start
working there.

As we learned in the lecture and exercise about JOIN (connecting
tables), we can have columns referencing columns in a different table.
As an example we had a books table which referenced the PublisherID of a
publishers table. But what if we insert a book with a PublisherID that
doesn’t exist in the publishers table? We would end up having
inconsistent data.

The solution to this problem is to add a "foreign key" which limits the
valid values for the PublisherID columns to only such values that are
also values already in the publisher table for the related column there.
Or put differently, the books table would now only accept valid IDs for
the PublisherID column - such values which are PublisherID values in the
publisher table.

Let’s start with the publishers table. Open an interactive session with
SQLite3 for a new database called my_books. Create the publishers table
with the following columns:

- `PublisherID INTEGER PRIMARY KEY`
- `Name text`

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> CREATE TABLE publishers
        (PublisherID INTEGER PRIMARY KEY, Name text);
```

</div>

</div>

Next, create the books table and add a foreign key which references the
`PublisherID` of the `publishers` table. You can find the syntax
[here](https://www.sqlite.org/lang_createtable.html),
[here](https://www.sqlite.org/syntax/table-constraint.html) and
[here](https://www.sqlite.org/syntax/foreign-key-clause.html). There are
also examples in the video lecture and slides.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> CREATE TABLE books
         (Author TEXT,
         Title TEXT,
         ISBN TEXT PRIMARY KEY,
         PublisherID INTEGER,
         FOREIGN KEY(PublisherID) REFERENCES publishers(PublisherID)
        );
```

</div>

</div>

Let’s add some publishers! Add one publisher called "Bonnier", then one
called "Books R us".

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> INSERT INTO publishers(Name) VALUES('Bonnier');
sqlite> INSERT INTO publishers(Name) VALUES('Books R us');
```

</div>

</div>

Now, before we can use the foreign key constraint support, we need to
enable it for this session with SQLite3, using the
`PRAGMA FOREIGN_KEYS=TRUE;` statement.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> PRAGMA FOREIGN_KEYS=TRUE;
```

You didn't see that one coming, eh?

</div>

</div>

Next, we can try to enter a book with an invalid `PublisherID` (an ID
missing from the `publishers` table). Insert a book with the following
values:

- `Author` should be `'Antonio Venitiana del Rabina'`
- `Title` should be `'Grand Grimoire'`
- `ISBN` should be `'0-0-0-0-0-6'`
- `PublisherID` should be `666` (which is invalid!)

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> INSERT INTO BOOKS (Author, Title, ISBN, PublisherID)
        VALUES('Antonio Venitiana del Rabina',
        'Grand Grimoire','0-0-0-0-0-6',
        666);
```

</div>

</div>

What was the error message you got?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the answer.

<div class="mw-collapsible-content">

``` SQL
Error: foreign key constraint failed
```

</div>

</div>

Let’s add some books with valid publisher ids as well, so that you feel
comfortable working with foreign keys. First check what the valid
PublisherIDs are.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> SELECT * FROM publishers;
1|Bonnier
2|Books R us
```

</div>

</div>

So, we have 1 for Bonnier, and, 2 for Books R us. Let’s add some books!

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> INSERT INTO BOOKS (Author, Title, ISBN, PublisherID) VALUES('Astral Dingren', 'Peppe Longsocks', '0-0-0-0-0-1', 1);
sqlite> INSERT INTO BOOKS (Author, Title, ISBN, PublisherID) VALUES('Hesa and Razor', 'Databases are fun', '0-0-0-0-0-2', 2);
sqlite> INSERT INTO BOOKS (Author, Title, ISBN, PublisherID) VALUES('Lennart Alanson', 'What the heck are constraints?', '0-0-0-0-0-3', 2);
```

</div>

</div>

We can confirm that the two tables are related, using a joining select
statement, asking for all books with the publisher name looked up from
the publishers table. You should try this, in order to practice SELECT
with JOIN statements.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> .headers on        -- include the column names in the result
sqlite> .mode columns      -- align columns
sqlite> .width 15 30 13 10 -- column widths
sqlite> SELECT Author, Title, ISBN, Name AS 'Publisher'
        FROM books NATURAL JOIN publishers;
Author           Title                           ISBN           Publisher 
---------------  ------------------------------  -------------  ----------
Astral Dingren   Peppe Longsocks                 0-0-0-0-0-1    Bonnier   
Hesa and Razor   Databases are fun               0-0-0-0-0-2    Books R us
Lennart Alanson  What the heck are constraints?  0-0-0-0-0-3    Books R us
```

Or using the alternative syntax for joins:

``` SQL
sqlite> SELECT b.Author, b.Title, b.ISBN, p.Name AS 'Publisher'
        FROM books b, publishers p
        WHERE b.PublisherID=p.PublisherID;
Author           Title                           ISBN           Publisher 
---------------  ------------------------------  -------------  ----------
Astral Dingren   Peppe Longsocks                 0-0-0-0-0-1    Bonnier   
Hesa and Razor   Databases are fun               0-0-0-0-0-2    Books R us
Lennart Alanson  What the heck are constraints?  0-0-0-0-0-3    Books R us
```

</div>

</div>

## Task 2 - Valid and consistent dates

Choosing `TEXT` as the type for dates is not a good idea. The `TEXT`
data type will accept all kinds of strings representing a date or
something completely different. Therefore, for dates, it would be great
if we used a constraint that would accept only dates in a format
provided by us.

For checking dates, we can use the `check` function as a constraint, and
check that the input value for a date, when passed to some date
functions, fulfills the format of our choice.

Let’s start by looking at some date formats:

``` SQL
sqlite> .headers on
sqlite> .mode column
sqlite> SELECT DATETIME('2016-01-05');
DATETIME('2016-01-05')        
------------------------------
2016-01-05 00:00:00
sqlite> SELECT DATETIME('Måndag 3e december 2017');
DATETIME('Måndag 3e december 2017')
------------------------------
```

The first string, ‘2016-01-05’, is accepted by the datetime function,
which returns a slightly longer representation of that same date. The
second one, however, is not accepted and nothing is returned.

Can we format the longer date string to a date string of format
YYYY-MM-DD? Yes, we can, using the strftime function:

``` SQL
sqlite> SELECT STRFTIME('%Y-%m-%d', '2016-01-05 00:00:00');
STRFTIME('%Y-%m-%d', '2016-01--05 00:00:00')
------------------------------
2016-01-05 
```

OK, good. What if we combine the two functions?

``` SQL
sqlite> select strftime('%Y-%m-%d',datetime('2016-01-05'));
strftime('%Y-%m-%d',datetime('2016-01-05'))
------------------------------
2016-01-05
```

That’s good! We get the same string back, which we can use in a check
constraint. We want to check that any given string, when passed first to
the datetime function, and then to the strftime function with the format
'%Y-%m-%d' results in the same string. This way we can create a check
constraint that checks if an input string conforms with a date of that
format (YYYY-MM-DD is produced by the formatting string %Y-%m-%d).

Let’s run some tests interactively, before we start!

``` SQL
sqlite> SELECT ('2016-01-05'
 IS
 strftime('%Y-%m-%d',datetime('2016-01-05')));
('2016-01-05' IS strftime('%Y-%m-%d',datetime('2016-01-05')))
---------------------------------------------------------------
1
sqlite> 
```

The interactive shell answers with 1 (which means true!).

We can also try it with the `.mode line` directive:

``` SQL
sqlite> .mode line   -- turn off column mode
sqlite> SELECT ('2016-01-05'
         IS
         strftime('%Y-%m-%d',datetime('2016-01-05')));
('2016-01-05'
 IS
 strftime('%Y-%m-%d',datetime('2016-01-05'))) = 1
```

The interactive shell again answers with 1 (which means true!).

``` SQL
sqlite> SELECT ('1/5/2016' IS strftime('%Y-%m-%d', datetime('2016-01-05')));
('1/5/2016' IS strftime('%Y-%m-%d',datetime('2016-01-05'))) = 0
```

Now the shell answers with 0 (false). Which is what we wanted, since
'1/5/2016' is not formatted as we specified `'%Y-%m-%d'`!

Now it’s time to create a table with a date column that checks that all
input strings for the date column conform to our format. Use the
`check`constraint which is described
[here](https://www.sqlite.org/syntax/table-constraint.html) together
with the syntax above.

The aim is for you to create a table with a DATETIME column with a
`check` constraint which uses the syntax above. We'll give you the
syntax once, since this is rather complicated to write the first time:

``` SQL
sqlite> CREATE TABLE authors(
        AuthorID INTEGER PRIMARY KEY,
        Name TEXT,
        Born DATETIME
         check(
           Born IS strftime( '%Y-%m-%d', datetime(Born) )
         )
        );
```

Does it work? There’s only one way to know, testing it yourself! Insert
three authors with different formats for the `Born` date:

``` SQL
sqlite> INSERT INTO authors(Name,Born) VALUES('Oscar Wilde', '1854-10-16');
sqlite> INSERT INTO authors(Name,Born) VALUES('Sture Dahlström', '1922-12-28');
sqlite> INSERT INTO authors(Name,Born) VALUES('Arne Anka', '1922/12/28');
```

One of the INSERT statements will fail with an error message. What is
the error message?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the answer.

<div class="mw-collapsible-content">

``` SQL
Error: CHECK constraint failed: authors
```

</div>

</div>

What INSERT statement failed and why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the answer.

<div class="mw-collapsible-content">

The INSERT with a date of '1922/12/28' failed, because its date format
does not conform with our mandated date format.

</div>

</div>

Practice writing check constraints for different date formats. You will
need to know how to do this for one of the assignments.

## Task 3 - Enumerations (kind of)

SQLite3 does not have an Enumeration type, where you may list enumerated
values. To enforce a constraint to allow only one of an enumerated list
of values, you can use two methods. The first method is to use a second
table for the enumerated values, and use a foreign key to restrict
values to be one of the values in that table. Let’s try that for an
enumeration of price types.

Create a table `price_types` with only one column named `PriceType` of
type `TEXT` and modifier `PRIMARY KEY`. Insert four rows with the values

- 'Low price'
- 'Nice price'
- 'Mid price'
- 'High price'

Note the the column referred to by a foreign key must be UNIQ (for
instance primary key). For this reason, the `PriceType` column of the
`price_types` table should be declared as the primary key for the table.

Also select all rows from that table to confirm it worked.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> CREATE TABLE price_types(PriceType Text PRIMARY KEY);
sqlite> INSERT INTO price_types VALUES('Low price'), ('Nice price'), ('Mid price'), ('High price');
sqlite> select * from price_types;
Low price
Nice price
Mid price
High price
```

(Note that inserting many rows like in the insert statement above,
requries SQLite3 of version 3.7.11 or later - if you have an older
version, break it up to four distinct insert statements)

</div>

</div>

Now, we can create a books2 table, that has a column PriceType with a
constraint to only allow values that come from the price_types table.
For simplicity, the books2 table only has the Title (TEXT) and PriceType
(TEXT) columns, so that we may focus on the PriceType constraint. The
constraint for the PriceType column should be a foreign key referencing
the price_types table. Review task 1 if you don't remember the syntax
for foreign keys.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> CREATE TABLE books2(Title TEXT, PriceType TEXT, FOREIGN KEY(PriceType) REFERENCES price_types(PriceType));
```

</div>

</div>

Next insert one book with the values
`'The C Programming Language', 'Nice price'`, which should work fine,
and one book with the values
`'Programming Language Technology', 'Outrageous price'`, which should
fail because of the illegal PriceType.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> PRAGMA FOREIGN_KEYS=TRUE;
sqlite> INSERT INTO books2
 VALUES('The C Programming Language', 'Nice price');
sqlite> INSERT INTO books2
 VALUES('Programming Language Technology', 'Outrageous price');
Error: FOREIGN KEY constraint failed
sqlite> 
```

</div>

</div>

The advantage of this method of using a second table for enumerations,
is that you may add new values dynamically later on, and the constraint
will still work as expected. Add a row to the price_types table with the
value `'Outrageous price'`. Then try to insert the book that earlier
failed from the test above.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> INSERT INTO price_types VALUES('Outrageous price');
sqlite> INSERT INTO books2
 VALUES('Programming Language Technology', 'Outrageous price');
sqlite> 
```

</div>

</div>

The second method we may use as an alternative to Enumerations, is to
create a check constraint, that checks that a value is in a named list
of permitted values. The drawback is that it makes it harder to add new
permitted values later on. The syntax is using the `IN` conditional
operator. Here's the syntax but you should do this in order to try it
out.

``` SQL
sqlite> CREATE TABLE books3(Title TEXT, PriceType TEXT check(PriceType IN ('Low price','Nice price','Mid price','High price')));
```

Try inserting the same two books from above into books3.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> INSERT INTO books3
 VALUES('The C Programming Language', 'Nice price');
sqlite> INSERT INTO books3
 VALUES('Programming Language Technology', 'Outrageous price');
Error: CHECK constraint failed: books3
```

</div>

</div>

**Hint: see \[Simulating enum types in SQLite as a form of
constraint\](\_Media_DB_SQLite-Simulating_enums.pdf.md) slides for some
examples.**

## Task 4 - NOT NULL constraint

Sometimes it is handy not to allow NULL values in a table, such as when
a row makes no sense if a column value is missing. An obvious example
would be primary keys. To set a constraint for a column in order to
disallow NULL values (values left out) you use the NOT NULL constraint.
Just add `NOT NULL` after the column name and type in the `CREATE TABLE`
statement.

Create a table `highscores` with the following columns:

- `Player TEXT NOT NULL`
- `Score INTEGER NOT NULL`

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> CREATE TABLE highscores
   (Player TEXT NOT NULL, Score INTEGER NOT NULL);
```

</div>

</div>

Try to insert a row into higscores with the values `NULL` and `88`. Did
it work? And then try with the values `'Adam'` and `NULL`. Did that
work?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> INSERT INTO highscores VALUES(NULL,88);
Error: NOT NULL constraint failed: highscores.Player
sqlite> INSERT INTO highscores VALUES('Adam',NULL);
Error: NOT NULL constraint failed: highscores.Score
```

</div>

</div>

## Task 5 - UNIQUE constraint

Often, one wants some column to only contain unique values, such as for
the primary key. There is a way to create a constraint for only allowing
unique values, also for non-primary key columns. Just add the constraint
`UNIQUE` to the column in the `CREATE TABLE` statement.

Create a table `persons` with the following columns:

- `Name TEXT NOT NULL`
- `PersonalIdentityNumber TEXT UNIQUE NOT NULL`

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> CREATE TABLE persons
(Name TEXT NOT NULL,
 PersonalIdentityNumber TEXT UNIQUE NOT NULL);
```

</div>

</div>

Try to insert two persons into `persons` with different name but the
same `PersonalIdentityNumber`. Did it work?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

For instance this won't work:

``` SQL
sqlite> INSERT INTO persons VALUES('Kalle Anka', '340611-0010');
sqlite> INSERT INTO persons VALUES('Farmor Anka', '340611-0010');
Error: UNIQUE constraint failed: persons.PersonalIdentityNumber
```

</div>

</div>

## Task 6 - Text matching using glob()

If we look at the personal identity number above, apart from all numbers
being unique, we’d also want to limit numbers to be of the form
NNNNNN-NNNN. We could actually accomplish that using a text matching
function called glob().

Hint: This exercise is useful for solving handin 02 ;-)

The function glob takes a pattern and a string and returns 0 if the
string doesn’t match the pattern and 1 if it does. A `*` works like a
wildcard character and means "anything". A few examples:

``` SQL
sqlite> SELECT glob('a*', 'abc');
1
sqlite> SELECT glob('a*', 'bc');
0
sqlite> SELECT glob('a*', 'a');
1
```

You can list a set of characters using brackets, where for instance
`[0-9]` means "one of the characters 0 1 2 3 4 5 6 7 8 9" and `[a-z]`
means "any of the characters between 'a' and 'z' (in the ascii table)".
A few examples:

``` SQL
sqlite> select glob('[a-z]', 'a123');
0
sqlite> select glob('[a-z]', 'a');
1
sqlite> select glob('[a-z]*', 'a123');
1
sqlite> select glob('[abc]*', 'a123');
1
sqlite> select glob('[abc]*', 'b123');
1
sqlite> select glob('[abc]*', 'c123');
1
sqlite> select glob('[abc]*', 'd123');
0
```

So, if we want to check that a personal identification number is
correct, we could use this knowledge forming a pattern matching our
NNNNNN-NNNN pattern. Here's an example:

``` SQL
sqlite> SELECT
 glob('[0-9][0-9][0-9][0-9][0-9][0-9]-[0-9][0-9][0-9][0-9]', 
      '711124-0000');
1
```

The answer `1` means TRUE as before.

Note that we could theoretically add even more logic to the check, to
see that it is a valid date etc, but this is something that becomes a
little extreme and quite complex. So we skip that part and leave it as a
challenge for the reader.

If we are satisfied with our simpler check, we can proceed to create a
constraint for a personal identification column in a table. Drop the old
persons table and create a new one with the same fields as before (Name
and PersonalIdentificationNumber), but this time, add a check constraint
with a glob expression which ensures a valid
PersonalIdentificationNumber using the pattern above.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> DROP TABLE IF EXISTS persons;
sqlite> CREATE TABLE persons(
   Name TEXT,
   PersonalIdentificationNumber TEXT PRIMARY KEY NOT NULL
    check (
     glob('[0-9][0-9][0-9][0-9][0-9][0-9]-[0-9][0-9][0-9][0-9]', 
     PersonalIdentificationNumber)
    )
);
```

</div>

</div>

Now, try to insert a few names (of your free choice) but use the
following values for PersonalIdentificationNumber:

- `'111111-0000'`
- `'111111-00a0'`
- `'1234567-0000'`
- `'123456-12345'`
- `'A23456-1234'`

Which ones fail and why? Does any of the values work? Which? Why?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the syntax.

<div class="mw-collapsible-content">

``` SQL
sqlite> INSERT INTO persons(Name,PersonalIdentificationNumber) VALUES('Kalle Anka', '111111-0000');
sqlite> INSERT INTO persons(Name,PersonalIdentificationNumber) VALUES('Kalle Anka', '111111-00a0');
Error: CHECK constraint failed: persons
sqlite> INSERT INTO persons(Name,PersonalIdentificationNumber) VALUES('Kalle Anka', '1234567-0000');
Error: CHECK constraint failed: persons
sqlite> INSERT INTO persons(Name,PersonalIdentificationNumber) VALUES('Kalle Anka', '123456-12345');
Error: CHECK constraint failed: persons
sqlite> INSERT INTO persons(Name,PersonalIdentificationNumber) VALUES('Kalle Anka', 'A23456-1234');
Error: CHECK constraint failed: persons
```

Only the first one works, because it is the only one matching the
pattern of the glob expression
`'[0-9][0-9][0-9][0-9][0-9][0-9]-[0-9][0-9][0-9][0-9]'`.

</div>

</div>

# Check your progress

If you want to check your progress, here's a challenge for you. You'll
find the answer on a different page (link below) in order to keep you
from peeking at the suggested solution.

## Check 1

Create a table `user` with the following columns:

- `user_id` (INTEGER and PRIMARY KEY)
- `email` (TEXT and a GLOB constraint for a plausible email address, and
  also only unique values)
- `user_name` (should be unique and not null)

The email GLOB constraint should check that the emails inserted

- starts with a lower case letter or a number before the `@`
- has at least one `@` (if we could check that it only had exactly one
  `@` that'd be great but we can't using globbing with one single
  expression)
- starts with a lower case letter or a number after the `@`
- has at least one `.` after the `@`
- doesn't end with a `.`

The following inserts should fail:

``` SQL
sqlite> insert into users(email, user_name) values('rikard@gu.se.', 'xrazor'); -- ends with a dot
Error: CHECK constraint failed: valid_email
sqlite> insert into users(email, user_name) values('rikardgu.se.', 'xrazor');  -- ends with a dot and no @
Error: CHECK constraint failed: valid_email
sqlite> insert into users(email, user_name) values('rikardgu.se', 'xrazor');   -- no @
Error: CHECK constraint failed: valid_email
sqlite> insert into users(email, user_name) values('-rikard@gu.se', 'xrazor'); -- doesn't start with a number or letter
Error: CHECK constraint failed: valid_email
sqlite> insert into users(email, user_name) values('rikard@guse', 'xrazor');   -- no dot after the @
Error: CHECK constraint failed: valid_email
```

But the following should be accepted:

``` SQL
sqlite> insert into users(email, user_name) values('rikard@gu.se', 'xrazor');
sqlite> insert into users(email, user_name) values('1rikard@gu.se', '1razor');
sqlite> insert into users(email, user_name) values('1rikard@127.0.0.1', '2razor');
sqlite> insert into users(email, user_name) values('rikard1@gu.se', 'xrazor1');
```

## Check 2 **challenge**

Drop the table from Check 1 and create a new table which uses two GLOB
expressions in the constraint (joined with e.g. AND) in order to prevent
emails with more than one `@`. You can use the expression from the
previous question and add an add an additional check (using AND between
the two) for the rule of no more than one `@`.

Hint: How would you check that there *are indeed* at least two `@`? Use
that and twist it around.

## Suggested solutions to check-your-progress questions

\[SQL_constraints_Check_Answers\](SQL_constraints_Check_Answers.md)

# Links

## MariaDB/MySQL syntax

For those readers/students who wishes to learn a little about how
MariaDB/MySQL handles constraints (optional reading!), here's a few
hints:

- \[MariaDB version (optional
  reading)\](Database_MariaDB_constraints_triggers.md)
- \[MariaDB/MySQL syntax for enum types (optional
  reading)\](Database_MariaDB_Enum.md)

## Source code etc

- TODO

## Further reading

- [zetcode sqlite
  constraints](http://zetcode.com/db/sqlite/constraints/)
- [sqlite.org - create table -
  constraints](https://www.sqlite.org/lang_createtable.html#constraints)
- [sqlite.org -date
  functions](https://www.sqlite.org/lang_datefunc.html)
- [sqlite.org
  PRAGMA](https://www.sqlite.org/pragma.html#pragma_foreign_keys)

## Where to go next
