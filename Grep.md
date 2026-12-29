## Description

> `grep` is a command-line utility for searching plain-text data sets
> for lines that match a regular expression. Its name comes from the ed
> command g/re/p (globally search a regular expression and print), which
> has the same effect: doing a global search with the regular expression
> and printing all matching lines.

(Source: [1](https://en.wikipedia.org/wiki/Grep) - [Creative Commons
Attribution-ShareAlike
License](https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License))

## Example output

### Search for lines containing a regular expression

``` bash
$ grep just one-file.txt
This is just some text
```

Compare this to a printout of the entire content of the file:

``` bash
$ cat one-file.txt
Hi there

This is just some text 
 
/John Doe
```

<a href="Category:Shell_tools" class="wikilink"
title="Category:Shell tools">Category:Shell tools</a>
