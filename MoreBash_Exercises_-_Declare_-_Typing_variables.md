# Work in progress

This chapter is a work in progress. Remove this section when the page is
production-ready.

**TODO: Write exercises!**

# Prerequisite knowledge

These exercises assume that you have basic knowledge of Bash, computers
and networks. We have books covering some of these basics, if you need
to refresh them.

- [Bash introduction](Bash-introduction.md) - an introductory Java
  book

# Introduction

The purpose of these exercises is to get you familiar with the `declare`
builtin in bash. See the previous chapter PDF (and if available lecture
video) for an introduction to `declare`. Be sure to read also the
external links for further reading of the previous chapter.

# Exercises

## Task 1 - Array of hosts

Create a script which declares an array variable `hosts` with a few host
names, and tries to ping each one of them.

If a host cannot be pinged, the script should output something like:

    Couldn't ping www.apaisnotpingable.com

The script should also write statistics of the number of failed pings.

As a challenge, handle plural in the case of more than one fail so that
the script can write either

    ...
    1 host failed

or

    2 hosts failed

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

An array can be declared and initialized like this:

``` Bash
declare -a hosts='(
   [0]=www.chalmers.se
   [1]=www.sunet.se
   [2]=wrongname2.se
   [3]=wrongname3
)'
```

Or, less verbose:

``` Bash
declare -a hosts=(
 www.chalmers.se
 www.sunet.se
 wrongname2.se
 wrongname3
)
```

You can write the whole array like this:

``` Bash
echo Checking ping to ${hosts[@]}
```

You can limit ping to one ping using:

``` Bash
ping -c 1 somehost.somedomain
```

You can send both stdout and stderr to /dev/null if you don't want to
see the output of the ping command:

``` Bash
ping -c 1 somehost.somedomain &> /dev/null
```

You can use the `||` to handle the case of a ping error

``` Bash
ping -c 1 somehost.somedomain || echo some error message
```

You can group things after the `||` with `{ command1; command2; }`

``` Bash
ping -c 1 somehost.somedomain || { dosometing;dosometingelse; }
```

You can use a nifty check to handle the plural "s"

``` Bash
((someVariable > 1)) && someString="s"
```

</div>

</div>

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a possible solution.

<div class="mw-collapsible-content">

``` Bash
#!/bin/bash

declare -i num_fail=0
declare -a hosts='(
   [0]=www.chalmers.se
   [1]=www.sunet.se
   [2]=wrongname2.se
   [3]=wrongname3
)'
echo Checking ping to ${hosts[@]}
for host in ${hosts[@]}
do
    ping -c 1 $host &>/dev/null || {
        echo "No ping to $host"; ((num_fail++));
    } 
done
suffix=""
((num_fail>1)) && suffix="s"
echo $num_fail failure$suffix
```

</div>

</div>

## Task 2 - next task...

Next task...

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
```

</div>

</div>

## Task 3 -

Next task...

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
```

</div>

</div>

## Task 4 -

Next task...

<div class="mw-collapsible mw-collapsed">

Expand using link to the right to see a hint.

<div class="mw-collapsible-content">

``` Bash
```

</div>

</div>

# Links

## Chapter links

[previous (Declare - Typing
variables)](MoreBash_Declare\_-\_Typing_variables.md) \|
[next(Functions -
Introduction)](MoreBash_Functions\_-\_Introduction.md)

<a href="Category:Bash" class="wikilink"
title="Category:Bash">Category:Bash</a>
