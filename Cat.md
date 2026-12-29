## Description

"cat is a standard Unix utility that reads files sequentially, writing
them to standard output. The name is derived from its function to
concatenate files. " [cat](https://en.wikipedia.org/wiki/Cat_(Unix))

## Example output

### Output a file's content

``` bash
$ cat file.txt
Hi there folks

This is a simple text file

.... and here it ends
```

### Read from stdin

``` bash
$ cat
By typing this text and pressing enter cat will read this line
By typing this text and pressing enter cat will read this line
and output it....
and output it....
Pressing control-d makes bash close the stream (stdin)
Pressing control-d makes bash close the stream (stdin) 
```

### Read from stdin and redirect to file

``` bash
$ cat > file.txt
Hi there

This is just some text 
 
/John Doe
```

.. don't forget to press control-d

<a href="Category:Shell_tools" class="wikilink"
title="Category:Shell tools">Category:Shell tools</a>
