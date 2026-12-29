# Short introduction with example

This is just a short introduction with code examples for how to use enum
types in MariaDB/MySQL.

## Creating the table

We'll dig right into it! To create a table with a column which has an
enum type, use the following syntax:

``` SQL
CREATE TABLE `fruits` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `fruit` enum('Apple','Orange','Banana') NOT NULL,
  UNIQUE KEY `id` (`id`)
);
```

## Verifying if it works

In order to verify it, let's first try to insert an illegal fruit value
with the default settings:

``` SQL
MariaDB [cars]> insert into fruits(fruit) values('Pineapple');
Query OK, 1 row affected, 1 warning (0.01 sec)

MariaDB [cars]> show warnings;
+---------+------+--------------------------------------------+
| Level   | Code | Message                                    |
+---------+------+--------------------------------------------+
| Warning | 1265 | Data truncated for column 'fruit' at row 1 |
+---------+------+--------------------------------------------+
1 row in set (0.00 sec)

MariaDB [cars]> select * from fruits;
+----+-------+
| id | fruit |
+----+-------+
|  1 | Apple |
|  2 |       |
+----+-------+
2 rows in set (0.00 sec)

MariaDB [cars]> select * from fruits;
+----+-------+
| id | fruit |
+----+-------+
|  1 | Apple |
+----+-------+
1 row in set (0.00 sec)

MariaDB [cars]> 
```

Hmm, the row was inserted but with a blank value for the pineapple
fruit.

Let's instead try to set the `sql_mode` variable to `STRICT_ALL_TABLES`
and try again with the bad fruit:

``` SQL
MariaDB [cars]> delete from fruits where id=2;
Query OK, 1 row affected (0.01 sec)

MariaDB [cars]> SET sql_mode='STRICT_ALL_TABLES';
Query OK, 0 rows affected (0.00 sec)

MariaDB [cars]> insert into fruits(fruit) values('Pineapple');
ERROR 1265 (01000): Data truncated for column 'fruit' at row 1
MariaDB [cars]> select * from fruits;
+----+-------+
| id | fruit |
+----+-------+
|  1 | Apple |
+----+-------+
1 row in set (0.00 sec)

MariaDB [cars]>
```

That's more like it. Read more about
[ENUM](https://mariadb.com/kb/en/mariadb/enum/) and
[sql_mode](https://mariadb.com/kb/en/mariadb/sql-mode/).

We hope you had use for this short introduction to the enum type!
