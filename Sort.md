## Description

## Example output

### Sort file list

Let's create some files to sort first.

``` bash
$ touch file-{a..c}{0..3}
$ ls
file-a0  file-a2  file-b0  file-b2  file-c0  file-c2
file-a1  file-a3  file-b1  file-b3  file-c1  file-c3
```

And now list them in alphabetical order using `sort`:

``` bash
$ ls | sort
file-a0
file-a1
file-a2
file-a3
file-b0
file-b1
file-b2
file-b3
file-c0
file-c1
file-c2
file-c3
```

<a href="Category:Shell_tools" class="wikilink"
title="Category:Shell tools">Category:Shell tools</a>
