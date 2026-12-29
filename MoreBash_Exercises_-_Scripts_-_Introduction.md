# Getting started

## Our first script

Create a new file, `getting-started.sh` and add the following content:

``` bash
#!/bin/bash

echo "Hi there!"
```

Try to execute it, by typing:

``` bash
getting-started.sh
```

You'll most likely see something like:

``` bash
$ getting-started.sh
bash: getting-started.sh: command not found...
```

This means that the shell (in the terminal) we're running can not find
the script `getting-started.sh`. We need to specify where the script is
located:

``` bash
$ ./getting-started.sh
```

Now you'll probably see something like:

``` bash
$ ./getting-started.sh
bash: ./getting-started.sh: Permission denied
```

Arghh, still not working. We don't have permissions to execute
thescript. Let's add permissions:

``` bash
$ chmod a+x getting-started.sh
```

And now, let's try [one more
time](https://en.wikipedia.org/wiki/Street_Survivors#Side_one) to
execute the script:

``` bash
$ ./getting-started.sh
Hi there!
```

Yes, finally.

# Simple scripts

## Date script

Write a script that prints the current date (using the `date` command).

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint/solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `date.sh` with the following
content.

``` bash
#!/bin/bash

date
```

Since this file now contains commands that bash can interpret we this a
script. Don't forget to make the script executable:

``` bash
chmod a+x date.sh
```

</div>

</div>

## Time script

Write a script that prints the current time (using the `date` command).

*Note: the current date shall not be printed*.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint/solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `time.sh` with the following
content.

``` bash
#!/bin/bash

date '+%T'
```

</div>

</div>

## Date and Time script

Write a script that prints the current date and time (using the `date`
command) in the default format.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint/solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `date-time.sh` with the following
content.

``` bash
#!/bin/bash

date +"%Y-%m-%d"
```

</div>

</div>

## Date and Time script formated

Write a script that prints the current date and time (using the `date`
command) in the following format "yyyy-mm-hh hh:mm:ss".

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Check the manual .

- [date manual for
  MacOS](https://developer.apple.com/legacy/library//documentation/Darwin/Reference/ManPages/man1/date.1.html)
- [date manual for GNU(/Linux and
  cygwin](https://www.gnu.org/software/coreutils/manual/html_node/date-invocation.html#date-invocation)

GNU/Linux and MacOS users can also type `man date`.

</div>

</div>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `date-time-format.sh` with the
following content.

``` bash
#!/bin/bash

date +"%Y-%m-%d %H:%m:%S"
```

</div>

</div>

# Trouble-shooting

If you get this error from running a script:

``` Bash
syntax error near unexpected token `$'{\r''
```

...then you probably have modified the script in a Windows editor so
that it got CRLF line endings (the Windows style line endings).

You can convert the file (any text file, actually) from windows format
to Unix format using `dos2unix` (install it in Cygwin if you are running
Cygwin). If you are using a text editor, you can always change the line
endings in the file:

Atom: Look for the letters CRLF at the bottom of the editor, click on it
and change it to LF only.

Notepad++: Edit -\> EOL Conversion -\> Unix Format

# Links

## Chapter links

[previous (Scripts -
Introduction)](MoreBash_Scripts\_-\_Introduction.md) \| [next
(Declare - Typing variables)](MoreBash_Declare\_-\_Typing_variables.md)

<a href="Category:Bash" class="wikilink"
title="Category:Bash">Category:Bash</a>
