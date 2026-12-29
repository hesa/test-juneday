# Meta

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to the meta section with instructor's
notes.

<div class="mw-collapsible-content">

## Multitude

This chapter has three slides, one of which is the main one,
01_Retrieving_data.pdf, about the SQL select statement. The other two
slides are optional extra lectures with some more detailed and in-depth
contexts: 02_SQL\_-\_WHERE_clause.pdf and
03_Extra-lecture-Create-table.pdf .

## Description

This chapter deals with the SQL SELECT statement for retrieving rows of
data from a table. Since the students haven’t gotten familiar with the
SQLite3 DBMS yet, the questions/exercises don’t require having installed
the database and engine yet. After the next chapter, where we introduce
the SQLite DBMS, the exercises in this chapter can be revisited and done
using the software and database.

## Prepare

Expect this lecture to take at least 30 minutes for the main lecture,
and if you opt for the two extra lectures, an additional 30 minutes
should suffice. We recommend you to review the exercises/questions
(including the suggested solutions) and to watch the video. If you are
unsure about the timing, write some additional exercises/questions, just
in case you have time over after the lecture is finished.

The main terms and concepts covered in this lecture are:

- How is data organised in a database?
- What is a table?
- What are types?
- SELECT statement (SQL)
- WHERE clause - specifying criteria
- ORDER BY
- (wildcard for “all columns”) - stress that the \* really means “all
  columns” and nothing else
- Boolean expressions with AND, OR, comparisons
- The LIKE operator (might be good to mention that it is case
  insensitive in SQLite except for Swedish and other foreign characters
  like åäö vs ÅÄÖ - which you could argue almost is a bug)

## Heads-up

- The simple example table is not an example of a well-designed table,
  but it is an example of a simple table suitable for an introduction
- Mention that databases usually have many more than one table, but we
  focus on one table at the time in the beginning, to keep things simple
- The type system of SQLite is a little special - read up on it (and
  refer interested students to) the type system on the SQLite
  documentation site
- PRIMARY KEY isn’t actually a constraint, but a modifier - however, it
  “comes with” an implicit UNIQUE constraint
- NULL is mentioned briefly as “A field can have either a value of a
  type or the special value NULL” - refer to a coming lecture with more
  about NULL (The authors have seen that NULL is something that the
  students don’t get intuitively)
- We use a BNF-like meta syntax like:  
  `SELECT column[,column]* FROM table [WHERE criteria];`
  - Explain that this is a formal syntax about the SQL syntax and that
    \[ \] means “optionally followed by” and \* means “zero or more
    times” etc. If the students don’t like or understand this meta
    syntax, show or refer them to the graphical syntax on the SQLite
    online documentation - which we usually describe as a “car race
    track” where you can follow a “track” with arrows to see what parts
    a syntax has and in what order.
  - Main point here is that the `*` in the meta syntax is not a verbatim
    \* like the one in SQL meaning “every column”.
- A think some students struggle to understand is using a complex WHERE
  condition on the same column, like e.g. \[...\] WHERE name = "William"
  OR name = "Bill"
  - The surprising thing for some students is that you can’t say (like
    in natural languages) \[...\] WHERE name = "William" OR "Bill" since
    in formal languages such as SQL, the operands of the OR operator
    need to be both of type boolean (true/false).

Close this chapter/lecture by telling the students to install SQLite3
(and preferably also bash if they don’t have it yet - e.g. Cygwin for
Windows users, unless they use Bash for windows or similar) - From now
on, the course material asumes that they have installed the environment
for doing the exercises etc

</div>

</div>

# Introduction

This chapter deals with the SQL SELECT statement for retrieving rows of
data from a table. See the videos and presentation, read the pages
linked to below (under External links) and move on to the exercises in
the next chapter.

# Videos

Note: So far, the video is mostly in Swedish but the slides are in
English

- SQL SELECT - Hämta rader med data [(Swe)](https://vimeo.com/194837668)
- SQL SELECT - Presentation \[Retrieving data PDF
  (Eng)\](\_Media_L02_Retrieving_data.pdf.md)

Extra lectures (if there's time);

- [Databases - WHERE clause (Full
  playlist)](https://vimeo.com/couchmode/channels/1369913) \|
  [Databases - where 1/2](https://vimeo.com/266664127) \|
  [2/2](https://vimeo.com/266664136) \| \[SQL WHERE clause
  (PDF)\](\_Media_Database_SQL\_-\_WHERE_clause.pdf.md)
- [Databases - create statement (eng.
  video)](https://vimeo.com/253775086) \| \[CREATE TABLE syntax
  (PDF)\](\_Media_Extra-lecture-Create-table.pdf.md)

# Links

## Files

- No files for this chapter

## Further reading

We expect you to read the following pages:

- [SQLite.org Datatypes In SQLite Version
  3](https://www.sqlite.org/datatype3.html)
- [W3 schools SELECT](http://www.w3schools.com/sql/sql_select.asp)
- [Zetcode SELECT](http://zetcode.com/db/sqlite/select/)
- [Wikibooks - Structured_Query_Language/Snippets (The basic syntax is
  enough for this
  course)](https://en.wikibooks.org/wiki/Structured_Query_Language/Snippets#Basic_Syntax)
  Note that you have to refer to the SQLite3 manual to see what
  constructs are supported!
- [SQLite3 manual SELECT](https://www.sqlite.org/lang_select.html)( in
  particular, read SELECT_CORE )

## Where to go next
