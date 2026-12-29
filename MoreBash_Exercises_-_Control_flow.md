# if statement

## Check if it is the first day of the month

Sometimes, e g when writing a backup script, you want to take some
action one day ad some oter the other days. We're going to do that now.

Write a script that prints the current date (using the `date` command).
If the number of the day (in the month) is the first the script shall
also output "full backup needed" otherwise the script shall output
"incremental backup only"

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Store the current day in month in a variable like this:

``` bash
DAY_IN_MONTH=$(date +"%d")
```

</div>

</div>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `backup-simple.sh` with the
following content.

``` bash
#!/bin/bash

DAY_IN_MONTH=$(date +"%d")
date +"%Y-%m-%d %H:%m:%S"

if [ "$DAY_IN_MONTH" = "01" ]
then
    echo "full backup needed"
else
    echo "incremental backup only"
fi
```

</div>

</div>

## Check if it is the first or fifteenth day of the month

Extend the script above to out "full backup needed" also on the
fifteenth day of the month.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

You can do this either by using `||` in the original if statement or you
can write an `elif`statement.

</div>

</div>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `backup-fifteen.sh` with the
following content.

``` bash
#!/bin/bash

DAY_IN_MONTH=$(date +"%d")
date +"%Y-%m-%d %H:%m:%S"

# Suggested solution number 01                                                                                                                       
if [ "$DAY_IN_MONTH" = "01" ] || [ "$DAY_IN_MONTH" = "15" ]
then
    echo "full backup needed"
else
    echo "incremental backup only"
fi

# Suggested solution number 02                                                                                                                       
if [ "$DAY_IN_MONTH" = "01" ]
then
    echo "full backup needed"
elif [ "$DAY_IN_MONTH" = "15" ]
then
    echo "full backup needed"
else
    echo "incremental backup only"
fi
```

</div>

</div>

## More flexible day checking

Extend the script above to use two vairables `FULL_BACKUP_DAY1` and
`FULL_BACKUP_DAY2`. The value of these variables shall be used instead
of the hardcoded "01" and "15".

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` bash
FULL_BACKUP_DAY1="01"
.....
elif [ "$DAY_IN_MONTH" = "$FULL_BACKUP_DAY1" ]
```

</div>

</div>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `backup-flexible.sh` with the
following content.

``` bash
#!/bin/bash                                                                                                                                          

FULL_BACKUP_DAY1="01"
FULL_BACKUP_DAY2="15"

DAY_IN_MONTH=$(date +"%d")
date +"%Y-%m-%d %H:%m:%S"

# Suggested solution number 01                                                                                                                       
if [ "$DAY_IN_MONTH" = "$FULL_BACKUP_DAY1" ] || [ "$DAY_IN_MONTH" = "$FULL_BACKUP_DAY2" ]
then
    echo "full backup needed"
else
    echo "incremental backup only"
fi
```

</div>

</div>

# Checking command line options

## Date and Time script with option

Write a script that prints the current date and time (using the `date`
command) in the defualt format. If the user invokes the script with the
option `--swedish` the following format "yyyy-mm-hh hh:mm:ss" shall be
used to format the output.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

The command line option passed by the user can be found in the variable
`$1`. Check `if` that variable has the value `--swedish`.

</div>

</div>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `date-time-option.sh` with the
following content.

``` bash
#!/bin/bash                                                                                                                                          

if [ "$1" = "--swedish" ]
then
    date +"%Y-%m-%d %H:%m:%S"
else
    date
fi
```

</div>

</div>

# while

## Date and Time script with options using a while loop

Extend the previous script to handle the following options:

`--time` - with this option only the time (not date) shall be printed

`--date` - with this option only the date (not time) shall be printed

`--swedish` - with this option the date shall use swedish format

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `date-time-options.sh` with the
following content.

``` bash
#!/bin/bash

if [ "$1" = "--date" ]
then
    date +"%Y-%m-%d"
elif [ "$1" = "--time" ]
then
    date +"%H:%m:%S"
elif [ "$1" = "--swedish" ]
then
    date +"%Y-%m-%d %H:%m:%S"
else
    date
fi
```

</div>

</div>

## Date and Time script with options using a loop

We should now change the previous script a bit. We shall now loop
through the arguments to find out what the user wants (that is we shall
parse the user options) and then, when done parsing, we shall take
action based on that.

`--time` - print date

`--date` - print time

`--swedish` - with this option the date shall use swedish format

The script shall print (in swedish or normal format):

- only time if only `--time` was used
- only date if only `--date` was used
- both date and time if both `--date` and `--time` was used.
- both date and time if neither of `--date` and `--time` was used.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `date-time-options-while.sh` with
the following content.

``` bash
#!/bin/bash

#
# This is a suggested solution to an exercise in one of Juneday Education's bash books
#
# The solution is using only the techniques and tools known by the
# students. We (the authors) know that there are better ways of
# solving this problem. We're writing a solution that we believe the
# students will understand :)
#
#

while [ "$1" != "" ]
do
    
    if [ "$1" = "--date" ]
    then
        DATE=true
    elif [ "$1" = "--time" ]
    then
        TIME=true
    elif [ "$1" = "--swedish" ]
    then
        FORMAT=swedish
    fi
    shift
done          



if [ "$DATE" = "true" ] && [ "$TIME" = "true" ] 
then
    BOTH=true
fi

if [ "$DATE" = "" ] && [ "$TIME" = "" ] 
then
    BOTH=true
fi


if [ "$BOTH" = "true" ]
then
    if [ "$FORMAT" = "swedish" ]
    then
        date +"%Y-%m-%d %H:%m:%S"
    else
        date
    fi
elif [ "$DATE" = "true" ] 
then
    date +"%Y-%m-%d"
elif [ "$TIME" = "true" ]
then
    date +"%H:%m:%S"
else
    echo "Uh oh...."
    exit 1
fi

exit 0
```

</div>

</div>

# for

## Loop through a simple string

Write a script that defines a variable like this:

``` bash
WORDS="This is a small sentence with some words"
```

Loop through the words in the variable using a for loop. The words shall
be printed on separate lines.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `simple-for.sh` with the
following content.

``` bash
#!/bin/bash

WORDS="This is a small sentence with some words"

for word in $WORDS
do
    echo "$word"
done
```

</div>

</div>

## Parse with a for loop

Rewrite the script `date-time-options-while.sh` to use `for` statement
instead of `while` in the parser part.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `date-time-options-for.sh` with
the following content.

``` bash
#!/bin/bash

#
# This is a suggested solution to an exercise in one of Juneday Education's bash books
#
# The solution is using only the techniques and tools known by the
# students. We (the authors) know that there are better ways of
# solving this problem. We're writing a solution that we believe the
# students will understand :)
#
#

for option in $*
do
    if [ "$option" = "--date" ]
    then
        DATE=true
    elif [ "$option" = "--time" ]
    then
        TIME=true
    elif [ "$option" = "--swedish" ]
    then
        FORMAT=swedish
    fi
    shift
done          



if [ "$DATE" = "true" ] && [ "$TIME" = "true" ] 
then
    BOTH=true
fi

if [ "$DATE" = "" ] && [ "$TIME" = "" ] 
then
    BOTH=true
fi


if [ "$BOTH" = "true" ]
then
    if [ "$FORMAT" = "swedish" ]
    then
        date +"%Y-%m-%d %H:%m:%S"
    else
        date
    fi
elif [ "$DATE" = "true" ] 
then
    date +"%Y-%m-%d"
elif [ "$TIME" = "true" ]
then
    date +"%H:%m:%S"
else
    echo "Uh oh...."
    exit 1
fi

exit 0
```

</div>

</div>

# case

## Parse with case

Rewrite the script `date-time-options-while.sh` to use `case` statement
instead of `if` in the parsers part.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `date-time-options-case.sh` with
the following content.

``` bash
#!/bin/bash

#
# This is a suggested solution to an exercise in one of Juneday Education's bash books
#
# The solution is using only the techniques and tools known by the
# students. We (the authors) know that there are better ways of
# solving this problem. We're writing a solution that we believe the
# students will understand :)
#
#

while [ "$1" != "" ]
do
    case "$1" in
        "--date")
            DATE=true
            ;;
        "--time" )
            TIME=true
            ;;
        "--swedish" )
            FORMAT=swedish
            ;;
    esac
    shift
done          



if [ "$DATE" = "true" ] && [ "$TIME" = "true" ] 
then
    BOTH=true
fi

if [ "$DATE" = "" ] && [ "$TIME" = "" ] 
then
    BOTH=true
fi


if [ "$BOTH" = "true" ]
then
    if [ "$FORMAT" = "swedish" ]
    then
        date +"%Y-%m-%d %H:%m:%S"
    else
        date
    fi
elif [ "$DATE" = "true" ] 
then
    date +"%Y-%m-%d"
elif [ "$TIME" = "true" ]
then
    date +"%H:%m:%S"
else
    echo "Uh oh...."
    exit 1
fi

exit 0
```

</div>

</div>

# Challenge exercises

## Countdown

Write a script that counts down from 10 to 0 and sleeps 1 second
(`sleep 1`) and outputs the remaining seconds in between. The use shall
be able to set the the start value to a value.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `count-down.sh` with the
following content.

``` bash
#!/bin/sh

SECS=$1
if [ "$SECS" = "" ]
then
    SECS=10
fi

while [ 1 -le $SECS ]
do
    echo "$SECS remaining"
    SECS=$(( $SECS - 1 ))
    sleep 1
done
echo awake
```

</div>

</div>

## Countdown with better format

The text about the remaning seconds shall be printed on one line and
when done the entire output from the program shall be "erased".

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Chek out: `printf "\r"`

</div>

</div>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `count-down-clear.sh` with the
following content.

``` bash
#!/bin/sh

SECS=$1
if [ "$SECS" = "" ]
then
    SECS=10
fi

while [ 1 -le $SECS ]
do
    printf "\r%.3d seconds remaining" $SECS
    SECS=$(( $SECS - 1 ))
    sleep 1
done
printf "\r"
```

</div>

</div>

## Upper/lower case script

Write a script that outputs the text in a file.

If the user supplies `--upper-case` the text shall be converted to all
upper case letters.

If the user supplies `--lower-case` the text shall be converted to all
lower case letters.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

The command `tr` can be used to achieve this. Try the following in a
terminal:

``` bash
$ echo "Hi there" | tr [a-z] [A-Z]
$ echo "Hi there" | tr [A-Z] [a-z]
```

... and instead of echo:ing text you can simply `cat` the file.

</div>

</div>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `fileprint.sh` with the following
content.

``` bash
#!/bin/bash

while [ "$1" != "" ]
do
    if [ "$1" = "--upper-case" ]
    then
        UC=true
        LC=falce
    elif [ "$1" = "--lower-case" ]
    then
        UC=false
        LC=true
    else
        FILE=$1
    fi
    shift
done

if [ "$FILE" = "" ] || [ ! -f $FILE ]
then
    echo "File \"$FILE\" does not exist"
    exit 1
fi

if [ "$UC" = "true" ]
then
    cat $FILE | tr [a-z] [A-Z]
elif [ "$LC" = "true" ]
then
    cat $FILE | tr [A-Z] [a-z]
else
    cat $FILE
fi
```

</div>

</div>

## Find all bash shell scripts

Write a script that recursively

- finds all shell scripts (suffix .sh) in a directory
- directory shall default to pwd, otherwise a user specified

Write a script that recursively

- finds (using `find` all shell scripts (suffix .sh) in a directory
- directory shall default to pwd, otherwise a user specified

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Check out the following command:

``` bash
$ find . -type f -name "*.sh"
```

</div>

</div>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `find-sh.sh` with the following
content.

``` bash
#!/bin/bash

DIR=$(pwd)
if [ "$1" != "" ]
then
    DIR=$1
fi

find . -name "*.sh"
```

</div>

</div>

## Find all source code files

Extend the script above to use a user supplied suffix.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `find-src.sh`, with the following
content.

``` bash
#!/bin/bash

SUFFIX=""
DIR=$(pwd)
for option in $*
do
    if [ -d $option ]
    then
        DIR=$option
    else
        SUFFIX=$option
    fi
    shift
done

if [ "$SUFFIX" = "" ]
then
    echo "Missing suffix"
    exit 1
fi
find $DIR -name "*.$SUFFIX"
```

</div>

</div>

## Find all source code files - multiple languages

Extend the script above to use multiple user supplied suffices.

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

Build up a string with arguments to find and use `eval` to "evaluate"
the command. Like this:

``` bash
eval find $DIR -type f $SUFFIX
```

</div>

</div>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a solution.

<div class="mw-collapsible-content">

Create a (text) file, typically called `find-src-mult.sh`, with the
following content.

``` bash
#!/bin/bash

SUFFIX=""
DIR=.
for option in $*
do
    if [ -d $option ]
    then
        DIR=$option
    else
        if [ "$SUFFIX" != "" ]
        then
            SUFFIX="$SUFFIX -o "
        fi
        SUFFIX="$SUFFIX -name \"*.$option\""
    fi
    shift
done

if [ "$SUFFIX" = "" ]
then
    echo "Missing suffix"
    exit 1
else
    SUFFIX="$SUFFIX"
fi
eval find $DIR -type f $SUFFIX
```

</div>

</div>

# Links

## Chapter links

[previous (Control flow)](MoreBash_Control_flow.md) \| [next
(Scripts - Introduction)](MoreBash_Scripts\_-\_Introduction.md)

<a href="Category:Bash" class="wikilink"
title="Category:Bash">Category:Bash</a>
