# stdout

## Output extended information about files

Write a script that loops through the shell scripts (.sh) in the current
directory and:

- prints the file name
- list long information (`ls -al`)
- list the attributes of the file (`lsattr`)
- outputs a blank line

Example output:

``` bash
list-sh.sh
-rwxrwxr-x. 1 hesa hesa 349 Jan 15 14:41 list-sh.sh
--------------e---- list-sh.sh

script-info.sh
-rwxrwxr-x. 1 hesa hesa 104 Jan 15 19:48 script-info.sh
--------------e---- script-info.sh
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `script-info.sh` with the
following content.

``` bash
#!/bin/bash

for file in $(ls *.sh)
do
    echo "$file"
    ls -al $file
    lsattr $file
    echo
done
```

</div>

</div>

# Return values

## Output if a file is readable or not

Write a script that loops through the shell files and directories in the
current directory and:

- output "Can read: " followed by the filename if the file is readable
  by the user
- output "Can't read: " followed by the filename if the file is readable
  by the user

Example output:

``` text
Can't read: example-file-2.txt
Can't read: example-file-3.txt
Can't read: example-file-4.txt
Can't read: example-file-5.txt
Can read:   example-file-6.txt
Can read:   example-file-7.txt
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

You can check if you can read a file in several ways. One rather
cumbersome way would be to check the output of `ls -al`. Instead we will
recommend to use the program/tool `test`. You can use it likes this:

``` bash
test -r example-file-10.txt
```

and then check the return value. We can do this in the following way:

``` bash
    test -r $file
    if [ $? -eq 0 ]
    .... etc etc etc
```

But bash comes with a nice way to do this a bit cleaner:

``` bash
    if [ -r $file ]
```

`[` actually invokes the tool `test` :)

</div>

</div>

To have some files to play around with we recommend you enter the
directory `bash-output-and-return/example-files` that comes with the
Juneday Education material for this book. In this directory you will
find a script `create-files.sh` which you can excute to create some
files that are readable and some that are not. Execute your script in
this directory to checkc if it is working.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `readable.sh` with the following
content.

``` bash
#!/bin/sh                                                                       

for file in $(ls)
do
    # One way of doing the test                                                 
    #    test -r $file                                                          
    #    if [ $? -eq 0 ]                                                        
    # ... and a nicer one                                                       
    if [ -r $file ]
    then
        echo "Can read:   $file"
    else
        echo "Can't read: $file"
    fi
done
```

</div>

</div>

## Check for shell script

Write a script that checks if there is at least one shell script (.sh)
in the current directory. The script shall return:

- `0` - if there is at least one shell script in the current directory
- `1` - if there is no shell script in the current directory

*Note: this is a rather useless script.*

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `atleastone.sh` with the
following content.

``` bash
#!/bin/bash

file_count=$(ls *.sh|wc -l)

if [ $file_count -eq 0 ]
then
    exit 1
fi
exit 0
```

</div>

</div>

## Check server

Write a script that

- checks if a server is up
- the script shall be given as argument to the script
- output servername followed by "is up" if the server is up
- output servername followed by "is down" if the server is down (or does
  not exist)

The server shall return:

- `0` - if the server is up
- `1` - if the server is down
- `2` - if the user did not provide a server name

To check if a server is up you can use the following command:

``` bash
ping -W 1 -c 1 192.168.1.114 
```

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `serverup.sh` with the following
content.

``` bash
#!/bin/bash

if [ "$1" = "" ]
then
    echo "Missing server name"
    exit 2
fi
SERVER=$1

ping -W 1 -c 1 $SERVER
PING_RET=$?

if [ $PING_RET -ne 0 ]
then
    echo "$SERVER is down"
    exit 1
fi
echo "$SERVER is up"
exit 0
```

</div>

</div>

## Check server silently

Make the diagnostic output from ping disappear.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

You can do redirect stderr and stodut to /dev/null like this:

``` bash
ping server 2>/dev/null  >/dev/null
```

</div>

</div>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `serverupsilent.sh` with the
following content.

``` bash
#!/bin/bash

if [ "$1" = "" ]
then
    echo "Missing server name"
    exit 2
fi
SERVER=$1

ping -W 1 -c 1 $SERVER  2>/dev/null  >/dev/null
PING_RET=$?

if [ $PING_RET -ne 0 ]
then
    echo "$SERVER is down"
    exit 1
fi
echo "$SERVER is up"
exit 0
```

</div>

</div>

## Get data from server

Write a script that fetches a web page from a server. You shall use the
script above to check if the server is up before you request the web
page.

You can fecth a web page using several tools. We suggest you use `curl`.
To get the page [`http://xkcd.com/`](http://xkcd.com/) you simply type:

``` bash
curl http://xkcd.com/
```

The script shall return the following exit codes:

- `0` - if the server is up
- `1` - if the server is down
- `2` - if the user did not provide a server name
- `3` - if curl failed

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `getserverpage.sh` with the
following content.

``` bash
#!/bin/bash

./serverupsilent.sh $1
SERVER_UP=$?

if [ $SERVER_UP -ne 0 ]
then
    # same return values as the script above, so let's reuse them
    exit $SERVER_UP
fi

curl $1
CURL_RET=$?
if [ $CURL_RET -ne 0 ]
then
    exit 3
fi
```

</div>

</div>

# Links

## Source code

- source code link TODO

## Chapter links

[previous](MoreBash_Output_and_return.md) \| [next (Control
flow)](MoreBash_Control_flow.md)

<a href="Category:Bash" class="wikilink"
title="Category:Bash">Category:Bash</a>
