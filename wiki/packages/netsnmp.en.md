<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Net-SNMP
--------

Net-SNMP (**S**imple **N**etwork **M**anagement **P**rotocol) includes
an open source SNMPd agent to monitor and administer SNMP capable
network devices like routers and switches.\
You can poll the snmpd agent on the router to obtain e.g. interface or
CPU statistics information and display this in a nice graph with the
help of a program like
<a href="http://oss.oetiker.ch/mrtg/" class="ext-link"><span class="icon">​</span>MRTG</a>\
More info about Net-SNMP can be found via:
<a href="http://www.net-snmp.org/" class="ext-link"><span class="icon">​</span>http://www.net-snmp.org/</a>\

### Creating a Feetz Image with Net-SNMP

Follow the directions from the [Wiki](../WikiStart.en.html#)\
After the following step you can configure the packages you want to have
included in your image.

``` {.wiki}
make menuconfig
```

Make sure the following is selected (so I have 1 out of 3 selected):

``` {.wiki}
Package selection  ---> Standard packages  ---> [*] Net-SNMP 5.4.2.1 snmpd
Package selection  ---> Standard packages  ---> [ ]   With openssl encryption (NEW)
Package selection  ---> Standard packages  ---> [ ]   With zlib compression (NEW)
```

### Setup in Freetz web-interface

#### conf

First you should create a snmpd.conf file. This file contains all
configuration options for Net-SNMP, including a community string, which
you can regard as a password for access control. \[\[br\] A full
description of all possible parameters can be found in the online manual
page:
<a href="http://www.net-snmp.org/docs/man/snmpd.conf.html" class="ext-link"><span class="icon">​</span>http://www.net-snmp.org/docs/man/snmpd.conf.html</a>\
You can edit the snmpd.conf file via the Freetz web-interface via
Net-SNMP &gt; snmpd.conf\

If you would like to have a minimal config you can use the following:

``` {.wiki}
rocommunity public
rwcommunity private
```

This way access contol is only based on the communiy string.\

I found an example config with more accss contol options in one of the
attachments in this thread:
<a href="http://www.ip-phone-forum.de/showthread.php?t=122073" class="ext-link"><span class="icon">​</span>http://www.ip-phone-forum.de/showthread.php?t=122073</a>\
This shows how to control access based on source IP address range with
additional options to restrict access.\

``` {.wiki}
##      sec.name  source          community
##      ========  ======          =========
com2sec readonly  127.0.0.0/8     <community string>
com2sec readonly  192.168.0.0/16  <community string>
#com2sec paranoid  default         <community string>
com2sec paranoid  172.16.0.0/16   <community string>

##      Access.group.name  sec.model  sec.name
##      =================  =========  ========
group   MyROSystem         v1         paranoid
group   MyROSystem         v2c        paranoid
group   MyROSystem         usm        paranoid
group   MyROGroup          v1         readonly
group   MyROGroup          v2c        readonly
group   MyROGroup          usm        readonly

##      MIB.view.name     incl/excl  MIB.subtree    mask
##      ==============    =========  ===========    ====
view    all               included   .1             80
view    system            included   .1.3.6.1.2.1.1

##      MIB                
##      group.name   context sec.model sec.level prefix read     write  notif
##      ==========   ======= ========= ========= ====== ====     =====  =====
access  MyROSystem   ""      any       noauth    exact  system   none   none
access  MyROGroup    ""      any       noauth    exact  all      none   none
```

If you only allow access from inside your trusted network you can use
the default community string, which is for readonly **public** and for
readwrite **private**.\
More information on the View-Based Access Control Model (VACM) can be
found on the
<a href="http://www.net-snmp.org/wiki/index.php/Vacm" class="ext-link"><span class="icon">​</span>Net-SNMP Wiki</a>

[[[![Net-SNMP
snmpd.conf](/screenshots/247?width=866&format=raw&height=468)](/screenshots/247?format=raw "Net-SNMP snmpd.conf")[Net-SNMP
snmpd.conf]]]

#### setup

After saving a snmpd.conf file using the Net-SNMP &gt; snmpd.conf setup
page you can enable Net-SNMP to start automatically at bootup.\

[[[![Net-SNMP
Setup](/screenshots/246?width=866&format=raw&height=385)](/screenshots/246?format=raw "Net-SNMP Setup")[Net-SNMP
Setup]]]

#### verify

With many Linux distributions you als have snmp tools included like
snmpget, snmpset, snmpwalk, …\
A quick guide how to use these tools can be found
<a href="http://www.net-snmp.org/wiki/index.php/Tutorials" class="ext-link"><span class="icon">​</span>on the net-snmp.org site</a>.\

Some commands: To get a list of interface descriptions (ifDesc):

> snmpwalk -v 2c -c &lt;community string&gt; 192.168.178.1
> .1.3.6.1.2.1.2.2.1.2

> snmpwalk -v 2c -c &lt;community string&gt; -O a 192.168.178.1
> .1.3.6.1.2.1.2.2.1.2

To get a list of all available objects:

> snmpwalk -v 2c -c &lt;community string&gt; 192.168.178.1 .1

MRTG
----

The Multi Router Traffic Grapher will allow you to generate nice graphs
of the data available via SNMP.\
This can be system information like uptime, interface information and
statistics, and more.\
The graphs can help a lot with trouble clearing issues, both with the
FritsBox (e.g. CPU memory), and in the network.\
For more info see the
<a href="http://oss.oetiker.ch/mrtg/" class="ext-link"><span class="icon">​</span>MRTG site</a>.\
\

Here an example on the graph you can generate:\
[[[![MRTG lan interface daily
graph](/screenshots/248?width=501&format=raw&height=136)](/screenshots/248?format=raw "MRTG lan interface daily graph")[MRTG
lan interface daily graph]]]

The following wiki page will provide more detailed information to
installation and configuration:

-   <a href="netsnmp/mrtg.en.html" class="wiki">More detailed information and installation instructions</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](netsnmp.en%3Faction=diff&version=8.html "Version 8 von RomMon")
<a href="/timeline?from=2014-01-22T21%3A35%3A31Z&amp;precision=second" class="timeline" title="Siehe Journal am 22.01.2014 21:35:31">vor 4 Jahren</a>]{}
[Zuletzt geändert am 22.01.2014 21:35:31]

</div>

</div>

</div>
