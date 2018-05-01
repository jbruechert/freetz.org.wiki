<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Syslog
------

The syslog package enables to log messages local to memory, to a local
disk (e.g. USB), or remote to another server.\
For the local memory a FIFO buffer is used, with a default size of
200KB.

### Setup in Freetz web-interface

[[[![Howto Syslog
Setup](/screenshots/239?width=828&format=raw&height=804)](/screenshots/239?format=raw "Howto Syslog Setup")[Howto
Syslog Setup]]]

### Usage of syslog

The syslog messages can be displayed via the web-interface via:

``` {.wiki}
Status > Syslog
```

You can filter on some items depending on your configuration and used
packages (e.g. hostapd, login, INADYN).

Another option is to view the messages via a telnet or ssh connection
using the following commands:

``` {.wiki}
logread
```

You can monitor the syslog messages where all new messages are displayed
using the command:

``` {.wiki}
logread -f
```

(With CTRL-C you can stop the monitoring.)

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](syslogd.en%3Faction=diff&version=2.html "Version 2 von RomMon")
<a href="/timeline?from=2013-09-05T21%3A43%3A20Z&amp;precision=second" class="timeline" title="Siehe Journal am 05.09.2013 21:43:20">vor 4 Jahren</a>]{}
[Zuletzt geändert am 05.09.2013 21:43:20]

</div>

</div>

</div>
