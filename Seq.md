## Description

## Example output

### Print the first 5 numbers

``` bash
$ seq 1 5
1
2
3
4
5
```

### Loop five times

Let's use `seq` to execute `date` five times and sleep 1 second in
between

``` bash
$ for nr in $(seq 1 5); do date; sleep 1 ; done
Tue Jan 24 10:48:47 CET 2017
Tue Jan 24 10:48:48 CET 2017
Tue Jan 24 10:48:49 CET 2017
Tue Jan 24 10:48:50 CET 2017
Tue Jan 24 10:48:51 CET 2017
```

### Calculate the product of the 5 first numbers

``` bash
$ PROD=1; for nr in $(seq 1 5); do PROD=$(( $PROD * $nr )); done; echo "Product: $PROD"
```

<a href="Category:Shell_tools" class="wikilink"
title="Category:Shell tools">Category:Shell tools</a>
