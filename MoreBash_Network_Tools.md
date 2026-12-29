# Work in progress

This chapter is a work in progress. Remove this section when the page is
production-ready.

# Introduction

This chapter introduces some network tools and network commands in Bash.

After reading, move on to the exercises (link at the bottom).

## Some examples

### `ss` - netstat replacement

Checks the network traffic:

``` Bash
$ ss -nat
State       Recv-Q Send-Q  Local Address:Port                 Peer Address:Port              
LISTEN      0      5           127.0.0.1:631                             *:*                  
CLOSE-WAIT  1      0        192.168.0.13:45818                129.16.69.98:80                 
CLOSE-WAIT  1      0        192.168.0.13:56936              104.236.216.52:80                 
CLOSE-WAIT  1      0        192.168.0.13:52910                52.216.32.80:443                
CLOSE-WAIT  1      0        192.168.0.13:53934                52.85.246.64:80                 
CLOSE-WAIT  417    0        192.168.0.13:50888                 31.13.72.12:443                
CLOSE-WAIT  433    0        192.168.0.13:50894                 31.13.72.12:443                
CLOSE-WAIT  1      0        192.168.0.13:52912                52.216.32.80:443                
ESTAB       0      0        192.168.0.13:51414              192.30.253.124:443                
CLOSE-WAIT  1      0        192.168.0.13:45816                129.16.69.98:80                 
ESTAB       0      0      192.168.43.105:53952              207.171.162.180:80                 
LISTEN      0      5                 ::1:631                            :::*
```

The flags `-nat` stands for nUmeric aLL tCP (write addresses numerically
rather than using domain names, list all connections, show only TCP
connections).

### `ip` - ifconfig replacement

Shows and manipulates routing, devices, tunnels etc. Example:

``` Bash
$ ip -s -h address
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
    RX: bytes  packets  errors  dropped overrun mcast   
    3.91M      44.6k    0       0       0       0       
    TX: bytes  packets  errors  dropped carrier collsns 
    3.91M      44.6k    0       0       0       0       
25: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether e4:b3:18:0d:70:91 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.13/24 brd 192.168.0.255 scope global dynamic wlan0
       valid_lft 2744sec preferred_lft 2744sec
    inet6 fe80::e6b3:18ff:fe0d:7091/64 scope link 
       valid_lft forever preferred_lft forever
    RX: bytes  packets  errors  dropped overrun mcast   
    14.7M      19.5k    0       0       0       0       
    TX: bytes  packets  errors  dropped carrier collsns 
    3.18M      17.1k    0       0       0       0
```

Flags `-s -h` stands for "statistics" and "human readable units".

To list all interfaces with their IPv4 adressses:

``` Bash
$ ip -4 a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
25: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    inet 192.168.0.13/24 brd 192.168.0.255 scope global dynamic wlan0
       valid_lft 2111sec preferred_lft 2111sec
```

Show a named interface (like `wlan0` if that is the device name for your
wlan card):

``` Bash
$ ip -4 a show wlan0
25: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    inet 192.168.0.13/24 brd 192.168.0.255 scope global dynamic wlan0
       valid_lft 2004sec preferred_lft 2004sec
```

### `mtr` - combines ping and traceroute

Example run - check route to ftp.sunet.se and network quality
statistics:

``` Bash
$ mtr -i 1 -r ftp.sunet.se
Start: Sat Feb  4 16:12:44 2017
HOST: dellasoul                   Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 192.168.0.1                0.0%    10    0.7   2.2   0.7  10.4   2.9
  2.|-- ???                       100.0    10    0.0   0.0   0.0   0.0   0.0
  3.|-- fa-bbr-1-be10-10.net.comh  0.0%    10    7.5  10.8   7.5  24.9   5.0
  4.|-- vrr-core-1-be104.net.comh  0.0%    10   15.6  15.9  13.8  17.9   1.1
  5.|-- mtc-core-1-be2.net.comhem  0.0%    10   16.3  21.5  14.1  72.8  18.1
  6.|-- 213.200.162.32             0.0%    10   15.6  20.8  13.0  53.8  12.2
  7.|-- netnod-ix-ge-a-sth-4470.s  0.0%    10   14.7  17.2  12.4  33.9   5.9
  8.|-- stockholm-fre-r1.sunet.se  0.0%    10   14.0  15.7  11.7  21.0   2.4
  9.|-- uppsala-upa-r1.sunet.se    0.0%    10   16.3  16.9  14.2  20.1   1.6
 10.|-- gavle-sbo-r1.sunet.se      0.0%    10   17.6  17.8  15.9  23.0   1.9
 11.|-- sundsvall-sva-r1.sunet.se  0.0%    10   24.8  20.9  19.1  24.8   1.7
 12.|-- umu2.sunet.se              0.0%    10   22.2  24.8  20.7  32.3   4.2
 13.|-- 130.239.0.29               0.0%    10   21.6  33.7  19.7 126.4  32.9
 14.|-- 130.239.0.86               0.0%    10   23.1  28.6  22.3  68.8  14.3
 15.|-- hammurabi.acc.umu.se       0.0%    10   23.4  24.1  21.4  30.4   2.6
```

Flags used: `-i 1 -r` i stands for interval - how many seconds between
probes and r stands for "report" mode - run tests and print the report.
Otherwise the program runs interactively.

### `tracepath` - similar to traceroute

Prints the route (path) to a host. Example run:

``` Bash
$ tracepath ftp.sunet.se
 1?: [LOCALHOST]                                         pmtu 1500
 1:  192.168.0.1                                           3.862ms 
 1:  192.168.0.1                                           1.153ms 
 2:  no reply
 3:  fa-bbr-1-be10-10.net.comhem.se                       12.223ms 
 4:  vrr-core-1-be104.net.comhem.se                       16.208ms asymm  8 
 5:  nap-core-1-be1.net.comhem.se                         15.040ms asymm  7 
 6:  213.200.162.34                                       17.904ms 
 7:  netnod-ix-ge-b-sth-4470.sunet.se                     18.819ms 
 8:  uppsala-upa-r1.sunet.se                              22.934ms 
 9:  gavle-sbo-r1.sunet.se                                21.504ms 
10:  sundsvall-sva-r1.sunet.se                            21.673ms 
11:  umu2.sunet.se                                        22.872ms 
12:  130.239.0.29                                         24.426ms asymm 13 
13:  130.239.0.86                                         25.424ms asymm 14 
14:  hammurabi.acc.umu.se                                 30.087ms reached
     Resume: pmtu 1500 hops 14 back 15
```

Compare to `traceroute`:

``` Bash
$ traceroute ftp.sunet.se
traceroute to ftp.sunet.se (130.239.18.165), 30 hops max, 60 byte packets
 1  192.168.0.1 (192.168.0.1)  2.656 ms  3.077 ms  13.482 ms
 2  * * *
 3  fa-bbr-1-be10-10.net.comhem.se (213.200.164.85)  28.906 ms  28.921 ms  28.913 ms
 4  vrr-core-1-be104.net.comhem.se (213.200.163.217)  35.208 ms  35.219 ms  38.866 ms
 5  mtc-core-1-be2.net.comhem.se (213.200.162.10)  38.886 ms  38.879 ms nap-core-1-be1.net.comhem.se (213.200.162.2)  38.869 ms
 6  213.200.162.34 (213.200.162.34)  38.857 ms 213.200.162.30 (213.200.162.30)  19.846 ms 213.200.162.32 (213.200.162.32)  16.446 ms
 7  netnod-ix-ge-b-sth-4470.sunet.se (195.69.119.19)  16.442 ms  19.647 ms netnod-ix-ge-a-sth-4470.sunet.se (195.245.240.19)  21.605 ms
 8  uppsala-upa-r1.sunet.se (130.242.4.25)  22.670 ms stockholm-fre-r1.sunet.se (130.242.4.94)  22.868 ms uppsala-upa-r1.sunet.se (130.242.4.25)  27.058 ms
 9  uppsala-upa-r1.sunet.se (130.242.4.27)  23.870 ms  26.171 ms  28.471 ms
10  gavle-sbo-r1.sunet.se (130.242.4.18)  30.035 ms  28.747 ms  19.219 ms
11  umu2.sunet.se (130.242.6.147)  26.835 ms  25.329 ms sundsvall-sva-r1.sunet.se (130.242.4.17)  25.165 ms
12  umu2.sunet.se (130.242.6.147)  25.657 ms  24.739 ms 130.239.0.29 (130.239.0.29)  27.136 ms
13  130.239.0.29 (130.239.0.29)  24.999 ms 130.239.0.90 (130.239.0.90)  70.756 ms 130.239.0.29 (130.239.0.29)  25.751 ms
14  130.239.0.86 (130.239.0.86)  65.610 ms 130.239.0.90 (130.239.0.90)  65.834 ms hammurabi.acc.umu.se (130.239.18.165)  24.865 ms
```

### `wget`

### `curl`

### `nc`

### Printing some information about a host

Here's an inspirational one-liner in bash to get some information about
a host. You can look at the command line and figure out how to make a
script out of it, so that you can provide the host address as an
argument instead.

``` Bash
$ echo 'IP(s)' of ftp.sunet.se: $(host ftp.sunet.se|tr ' ' '\n'|egrep '^[0-9]+'|tr '\n' ' ');echo From this computer, there are $(traceroute ftp.sunet.se|tail -1 | awk '{print $1;}') hops to ftp.sunet.se.;echo The domain sunet.se $(whois sunet.se|grep expires|sed -e 's/\( *\)\([0-9].*\)/ \2/')
IP(s) of ftp.sunet.se: 130.239.18.173 130.239.18.165 2001:6b0:e:2018::173 2001:6b0:e:2018::165 0
From this computer, there are 14 hops to ftp.sunet.se.
The domain sunet.se expires: 2017-12-31
```

The line
`IP(s) of ftp.sunet.se: 130.239.18.173 130.239.18.165 2001:6b0:e:2018::173 2001:6b0:e:2018::165 0`
comes from the following command:

``` Bash
$ echo 'IP(s)' of ftp.sunet.se: $(host ftp.sunet.se|tr ' ' '\n'|egrep '^[0-9]+'|tr '\n' ' ')
```

Run `host ftp.sunet.se` and replace all spaces with newlines. Then grep
for lines starting with numbers and replace the newlines with spaces
again.

The line `From this computer, there are 14 hops to ftp.sunet.se.` comes
from the following command:

``` Bash
$ echo From this computer, there are $(traceroute ftp.sunet.se|tail -1 | awk '{print $1;}') hops to ftp.sunet.se.
```

Run `traceroute` and keep only the last line, which you send to `awk`
which prints only the first token.

The line `The domain sunet.se expires: 2017-12-31` comes from the
following command:

``` Bash
$ echo The domain sunet.se $(whois sunet.se|grep expires|sed -e 's/\( *\)\([0-9].*\)/ \2/')
```

Run `whois sunet.se` and grep for the line with "expires". Send the line
to sed, which replaces all the spaces with only one space.

### How many videos have Henrik and Rikard published on Vimeo?

``` Bash
$ w3m -dump 'https://vimeo.com/user52531669/collections'|grep -i videos|egrep '^ *[0-9]+ Videos';LC_TIME=en_US date
    547 Videos
Thu Feb 15 11:13:05 CET 2018
```

### How many github repositories with different programming languages exist for progund?

``` Bash
$ echo "There are $(w3m -dump 'https://github.com/progund?language=java'|grep "Overview Repositories"|sed -e 's/Overview Repositories //') repositories with Java";LC_TIME=en_US date
There are 75 repositories with Java
Thu Feb 15 11:16:25 CET 2018
$ echo "There are $(w3m -dump 'https://github.com/progund?language=shell'|grep "Overview Repositories"|sed -e 's/Overview Repositories //') repositories with Shell scripts";LC_TIME=en_US date
There are 75 repositories with Shell scripts
Thu Feb 15 11:17:34 CET 2018
```

### How many Java files etc exist in some github repo?

*Doesn't work anymore, since github layout changed - fix this as an
exercise! Search github and figure out how to create the url etc.*

Below isn't correct. Please, students, fix this! ;-)

Let's see Progund's java-web repository:

``` Bash
$ w3m -dump 'https://github.com/progund/java-web/search?l=XML&q=.java&utf8=%E2%9C%93'|awk '/Languages/,/Search.all.of/'|grep Java|sed -e 's/\(.* \)\([0-9].*\)/\2/'
75 Java
```

# Slides and videos

- Slides for the lecture [Network tools (Eng.
  PDF)](\_Media_Network_tools.pdf.md)
- Videos: [Bash nätverk (Swe) - Vimeo channel (One lecture in 3
  videos)](https://vimeo.com/channels/1197423)

# Links

[Bash - tools](MoreBash_Scripts\_-\_Tools.md)

## External links

- [Advanced Bash-Scripting Guide - Chapter 30. Network
  Programming](http://www.tldp.org/LDP/abs/html/networkprogramming.html)
- [Advanced Bash-Scripting Guide - Chapter 17. System and Administrative
  Commands#Network](http://www.tldp.org/LDP/abs/html/system.html#NETWORKSYS1)
- [Advanced Bash-Scripting Guide - 16.6. Communications
  Commands](http://www.tldp.org/LDP/abs/html/communications.html)
- [tecmint.com 13 Linux Network Configuration and Troubleshooting
  Commands](http://www.tecmint.com/linux-network-configuration-and-troubleshooting-commands/)
- [itsfoss.com BASIC LINUX NETWORKING COMMANDS YOU SHOULD
  KNOW](https://itsfoss.com/basic-linux-networking-commands/)
- [Computerworld - 8 Unix networking commands and what they tell
  you](http://www.computerworld.com/article/2697039/unix-top-networking-commands-and-what-they-tell-you.html)
- [LDP networking, other
  hosts](http://www.tldp.org/LDP/intro-linux/html/sect_10_02.html#sect_10_02_06)
- [LDP The SSH
  suite](http://www.tldp.org/LDP/intro-linux/html/sect_10_05.html#sect_10_05_04)
- [Penguin tutor - Basic TCP/IP networking reference
  guide](http://www.penguintutor.com/linux/basic-network-reference)
- [LHN - Quick HOWTO : Ch02 : Introduction to
  Networking](http://www.linuxhomenetworking.com/wiki/index.php/Quick_HOWTO_:_Ch02_:_Introduction_to_Networking#.WJXnGdwrKok)
- [LHN - Quick HOWTO : Ch17 : Secure Remote Logins and File
  Copying](http://www.linuxhomenetworking.com/wiki/index.php/Quick_HOWTO_:_Ch17_:_Secure_Remote_Logins_and_File_Copying#.WJXnS9wrKok)
- [JavaTPoint - Linux Networking
  Commands](http://www.javatpoint.com/linux-networking-commands)

## Source code

- [Github link for example (network)
  scripts](https://github.com/progund/bash-examples)

## Chapter links

[previous (Exercises - Tools)](MoreBash_Exercises\_-\_Tools.md) \|
[Next
(exercises)](MoreBash_Exercises\_-\_Scripts\_-\_Network_Tools.md)

<a href="Category:Bash" class="wikilink"
title="Category:Bash">Category:Bash</a>
