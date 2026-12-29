# C

## Print to stdout

In **C**, printing to stdout can be done using a so called printf
statement,

``` C
  printf("count=%d\n", count);
```

or

``` C
  fprintf(stdout, "count=%d\n", count);
```

If you want to print the address of the count variable you use `%p` and
`&`.

``` C
  fprintf(stdout, "count=%p\n", &count);
```

If you don't want to print only integer variables (using `%d`), here's a
short list which of how to print other variables you might find enough:

- `%c` to print a character
- `%d` to print an integer
- `%ud` to print an unsigned integer
- `%p` to print a pointer
- `%s` to print a string

# Print to stderr

In **C**, printing to stderr can be done using a so called printf
statement,

``` C
  fprintf(stderr, "count=%d\n", count);
```

# Java

## Print to stdout

In **Java**, printing to stdout can be done using a so called println
statement,

``` Java
  System.out.println("count=" + count);
```

# Print to stderr

In **Java**, printing to stderr can be done using a so called println
statement,

``` Java
  System.err.println("count=" + count);
```
