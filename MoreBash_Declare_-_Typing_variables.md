# Work in progress

This chapter is a work in progress. Remove this section when the page is
production-ready.

# Introduction

This chapter introduces the `declare` directive in bash for creating
variables with some level of typing. Bash isn't strongly typed, but
`declare` provides some level of type safety and convenience when
writing scripts.

# Examples

## declare -a - Array declaration

Here's an example of declaring an array and looping through it:

``` Bash
#!/bin/bash

declare -a DIRS=(
    se/itu/game/main/
    se/itu/game/gui/
    se/itu/game/cave/
    se/itu/game/cave/init/
    se/itu/game/test/
)

for DIR in ${DIRS[@]}
do
    javac ${DIR}*.java
done
```

# Videos

- [Bash - Declaring variables](https://vimeo.com/216172460)
  [PDF](\_Media_Bash-declare.pdf.md)

All videos in this chapter: [Bash - Declaring
variables](https://vimeo.com/channels/1240572)

# Links

## External links

- [Advanced Bash-Scripting Guide: Typing variables: declare or
  typeset](http://www.tldp.org/LDP/abs/html/declareref.html)
- [LDP Bash beginners guide - Array
  variables](http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_10_02.html)
- [Bash hackers wiki - The declare builtin
  command](http://wiki.bash-hackers.org/commands/builtin/declare)
- [SS64 - declare](http://ss64.com/bash/declare.html)

## Chapter links

[previous (Exercises -
Scripts)](MoreBash_Exercises\_-\_Scripts\_-\_Introduction.md) \| [next
(exercises)](MoreBash_Exercises\_-\_Declare\_-\_Typing_variables.md)
