# Meta

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see the meta section with instructor's
notes.

<div class="mw-collapsible-content">

## Description

This topic is slightly off-topic to the database material in that it
shows techniques in Bash for scraping data off the web for storage in a
database. You may skip this lecture if your core focus of your course is
SQL and database technology.

We think, however, that this chapter works well for showing those
interested some ways to gather large quantities of data off of some web
page. If you find data which you need for some application on a web
page, the problem is that it is encoded in HTML. So you need a way to
get the data down from the web page and translated into a format
suitable for storage in a database. Knowing a little about this prepares
the student for doing some actual work and the techniques taught in this
lecture are applicable to many situations outside the scope of databases
and web.

Mangling text using bash is a skill we consider useful for any student
who wants to pursue a career working as a database technician,
programmer of systems administrator. And it’s fun and useful knowledge
for everyone else as well!

The idea behind this lecture is to inspire the students to experiment on
their own, starting with some data they need on the web, getting that
web page down to their computer, parsing out the interesting data from
the web page and creating a script (or command line) which creates
INSERT statements so that they can get the data into tables in their
database. When the data is in a database, they can do statistical
analysis of it using SQL.

We’ve found that many database courses have more or less interesting
datasets in the examples. However, not many courses shows a strategy for
how to actually get the data into the database from scratch. Web
scraping is one way, and we show that here.

## Prepare

This is long lecture - the Swedish video lecture using these slides are
divided into 4 parts. Expect it to take between 30 and 45 minutes. As
usual, we recommend seeing the lecture and reviewing the exercises.
Since the exercises are about scraping data off a web site, make sure
that the examples still work (the web page tv.nu may of course have
changed, breaking the scripts and command lines used in the exercise).

If your students aren’t comfortable with using bash and the command
line, you can do the exercises live on the projector and solve it
together with the class. We think it might be interesting for students
to at least have seen what can be done in bash, even if they won’t learn
it in the course you are giving.

## Heads-up

Think about:

- Scraping data involves a set of tools like curl or wget etc, but also
  a working internet connection in the classroom. Also, parsing out data
  from the HTML on the web page can be tricky - and remember that web
  pages tend to change over time - What worked yesterday may not work
  today if the page has been re-designed!
- The focus and idea about this lecture isn’t all the bash one-liners or
  the bash tools used, but rather to show the students that they can
  work with “real data” which they might scrape off the web. Knowing
  some tricks on the command line is, however, very useful, also when
  you work with databases.
- The bash used in the exercises requires a basic understanding of the
  standard streams, redirection and pipes.
- Tools/commands and techniques used include:
  - `wget`
  - `egrep and grep`
  - `cut`
  - `cat`
  - `echo`
  - `chmod`
  - `date`
  - `read`
  - `while do done`
  - `if then elif then fi`
  - redirection using \< \> and also pipes
  - bash variables
  - shell expansion using \$(some commands)
  - shell expansion using \$((some expression))
  - the % (remainder/modulo) operator

</div>

</div>

# Introduction

This chapter is slightly off-topic to the database book in that it shows
techniques in Bash for scraping data off the web for storage in a
database. You may skip this chapter if your core interest is in SQL and
database technology.

We think, however, that this chapter works well for showing those
interested some ways to gather large quantities of data off of some web
page. If you find data which you need for some application on a web
page, the problem is that it is encoded in HTML. So you need a way to
get the data down from the web page and translated into a format
suitable for storage in a database.

This chapter (the PDF - we aim to record a video lecture for it too in
the future!) and the companion exercise chapter shows you a couple of
techniques for doing just that.

The chapter requires some patience on your behalf, and a good knowledge
of Bash. If you don't have a good knowledge of Bash, you will learn a
lot from following the instructions in the lecture and the exercise in
the next chapter. Enjoy!

# Videos

- [Databaser - utvinna data från webben (Vimeo-kanal, 4
  delar)](https://vimeo.com/channels/1188415) (Swe)
  - [Databaser - utvinna data från webbsida - del
    1/4](https://vimeo.com/199649921)
  - [Databaser - utvinna data från webbsida - del
    2/4](https://vimeo.com/199649903)
  - [Databaser - utvinna data från webbsida - del
    3/4](https://vimeo.com/199649887)
  - [Databaser - utvinna data från webbsida - del
    4/4](https://vimeo.com/199649856)
- Slides for the above lecture: \[Scraping data - an example with
  municipalities\](\_Media_L09_Municipal_example.pdf.md) (PDF, English)

# Links

## Where to go next
