<noinclude>==Description==</noinclude> Description: ncat - Concatenate
and redirect sockets. Sometimes `nc`, `netc`, `netcat`.

> Netcat (often abbreviated to nc) is a computer networking utility for
> reading from and writing to network connections using TCP or UDP.
> Netcat is designed to be a dependable back-end that can be used
> directly or easily driven by other programs and scripts. At the same
> time, it is a feature-rich network debugging and investigation tool,
> since it can produce almost any kind of connection its user could need
> and has a number of built-in capabilities.

\- [Wikipedia on netcat](https://en.wikipedia.org/wiki/Netcat)

<noinclude>==Example usage==</noinclude> Example on how to use:

Connect to www.apache.org web server and get the top html page.

``` Bash
$ nc www.apache.org 80
GET / HTTP 1.1                 

HTTP/1.1 200 OK
Date: Tue, 07 Feb 2017 08:34:34 GMT
Server: Apache/2.4.7 (Ubuntu)
Last-Modified: Tue, 07 Feb 2017 08:10:32 GMT
ETag: "d716-547ec482a0c1c"
Accept-Ranges: bytes
Content-Length: 55062
Vary: Accept-Encoding
Cache-Control: max-age=3600
Expires: Tue, 07 Feb 2017 09:34:34 GMT
Connection: close
Content-Type: text/html

<!DOCTYPE html>
<html lang="en">
<head>
......
```

Start up a listening server on port 9090.

``` Bash
$ nc -l -p 9090
```

... and connect to that server using netcat (in another terminal)

``` Bash
$ nc localhost 9090
```

You can now transfer text between the two.

<a href="Category:Network_tools" class="wikilink"
title="Category:Network tools">Category:Network tools</a>
