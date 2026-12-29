# Work in progress

This chapter is a work in progress. Remove this section when the chapter
is production-ready.

# Introduction

This is a short warm-up chapter, introducing the concept of files and
directories in bash. It will show you the basics of the file system, and
how to create directories and files, as well as how to navigate the file
system.

# Videos

Here are the lecture slides and the videos for this chapter

- Föreläsningsvideo: [Bash - filer och
  kataloger](https://vimeo.com/199628779) (Swe) - Lecture slides:
  \[Files and folders (pdf, Eng)\](\_Media_Bash-files-folders.pdf.md)
- English video: TODO

# Exercises

## Listing files

- List the files in your current directory

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ ls
```

</div>

</div>

- List the files in the current directory in long format. Which files
  are directories?

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ ls -l
```

The directories are the files whose permissions start with a `d`, for
instance a permission list like this: `drwxr-xr-x`.

</div>

</div>

- List the files in the directory one level up from the current
  directory

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ ls ..
```

The symbols `..` represents "the parent directory".

</div>

</div>

- List the files in the `/etc/` directory

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ ls /etc
```

The leading character `/` represents the root directory at the top of
the directory tree in your computer.

</div>

</div>

## Making a directories

- Make a directory in your home directory called `bash-exercises`

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ cd
$ mkdir bash-exercises
```

</div>

</div>

- Make a whole tree `bash-exercises/files-and-folders/text-files`

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ cd
$ mkdir -p bash-exercises/files-and-folders/text-files
```

The `-p` is a "flag" or "option" which allows for creating a tree at
once.

If you like typing, you can do it in steps:

``` Bash
$ cd
$ mkdir bash-exercises/files-and-folders
$ mkdir bash-exercises/files-and-folders/text-files
```

</div>

</div>

## Moving around

- Enter the directory `bash-exercises/files-and-folders/text-files`

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ cd bash-exercises/files-and-folders/text-files
```

</div>

</div>

- List the contents of that directory

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ ls 
```

</div>

</div>

- List the contents of the current directory relative to your home (`~`)

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ ls ~/bash-exercises/files-and-folders/text-files
```

</div>

</div>

- Move to the directory above current

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ cd ..
```

</div>

</div>

## Creating files

- Create an empty file (using `touch`) called empty in `text-files` from
  current directory (you are still in ~/bash-exercise/files-and-folders
  )

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ touch text-files/empty
```

</div>

</div>

- Open the file with an editor, e.g. Atom

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ atom.cmd text-files/empty
```

In Cygwin, you'll use atom.cmd when opening files from bash. On Mac OS
you'll need to create an alias called atom. On GNU/Linux you simply type
atom followed by the path to the file.

</div>

</div>

- Enter your name in the file on one line and save the file
- Change the name of the file to name.txt using `mv`

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ mv text-files/empty text-files/name.txt
```

</div>

</div>

- Type the contents of the file to the standard out in your terminal
  using `cat`

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ cat text-files/name.txt
```

</div>

</div>

Now, use only the terminal and `cat` with redirection to create simple
text file. You don't need to know what redirection is yet, just
experiment by following our instructions.

Type exactly this to the terminal:

``` Bash
$ cat > text-files/email.txt
```

Note that you now are in interactive mode with the `cat` command. It is
waiting for input. Type your email address, and enter. Type Ctrl-D. You
are now back in bash. This is what your session would look like (but
with your email instead):

``` Bash
$ cat > text-files/email.txt
donald@ducktown.net
$
```

The `>` means that any output from the cat command will go to a file
instead of the terminal (as it usually does). Now confirm that you have
a new file and that it contains your email address. Use `cat` again for
that, but without the `>` character (the so called redirection).

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ cat text-files/email.txt
donald@ducktown.net
$
```

</div>

</div>

Another way to create a text file without opening an editor is to use
the `echo` command, followed by the `>` for redirection and a file name
again. Type in exactly this command (but use your own phone number
instead):

``` Bash
$ echo '001-555-123-456' > text-files/phone.txt
$
```

Confirm using `cat` that you have a new text file and that it contains
your phone number.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
$ cat text-files/phone.txt
001-555-123-456
$
```

</div>

</div>

Finally, use the `tree` command to see the complete directory structure.
You may need to install `tree` at this point. Use a search engine or
consult with a class mate or a teacher for how to install `tree` on your
platform.

After installing (or if you already had installed it), simply type
`tree` in your terminal and view the directory tree.

If you felt that the redirection with the `>` thing was esoteric and
weird, don't worry. We have a whole chapter dedicated to
\[redirection\](Bash_Bash-Redirection.md) and one chapter for the
\[standard streams\](Bash_Bash-Standard_streams.md). Why don't you check
them out, when you have the time?

# Links

<a href="Category:Bash" class="wikilink"
title="Category:Bash">Category:Bash</a>
