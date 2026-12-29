# MariaDB client

## Preparations

1.  Start a [cygwin](cygwin.md) terminal (running [bash](bash.md)).

Launch the [cygwin](cygwin.md) setup program and install the package
`mysql`.

## Using MariaDB client

<img src="Mysql-mamp.png" title="MariaDB client connecting to MySQL"
width="400" alt="MariaDB client connecting to MySQL" /> To connect to
Mamp's MySQL:

``` bash
mysql -p -u root -h 127.0.0.1
```

If you want the command to be non-interactive you can supply the
password on the command line. It is important to understand that this is
not a secure solution:

``` bash
mysql -p -u root -h 127.0.0.1 --password="password" 
```

*Note: in the command line above we assume your password is "password"*

If you want to take this one step further you can write a bash function:

``` bash
mysqlc() { echo "$*" | mysql -p -u root -h 127.0.0.1 --password="password" ; }
```

With the function above you can execute SQL commands like this:

``` bash
mysqlc "SELECT * FROM members"
```

# MariaDB Server

## Preparations

1.  Start a [cygwin](cygwin.md) terminal (running [bash](bash.md)).

## Procedure

Launch the [cygwin](cygwin.md) setup program and install the package
`mysqld`. Now we need to install the MariaDB software with the following
command.

``` bash
mysql_install_db
```

*Note: This command may take some minutes to complete.*

Now, we start the MariaDB server.

``` bash
mysqld_safe &
```

*Note: You might get a firewall notice if the firewall is up and
running!*

To finish things off we secure the installation:

``` bash
mysql_secure_installation
```

When this script is executing you will get a couple of questions.

``` text
aslklasdj
```
