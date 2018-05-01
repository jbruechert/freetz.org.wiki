<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

ziproxy
=======

"*Ziproxy is a forwarding (non-caching) compressing HTTP proxy server.
Basically, it squeezes images by converting them to lower quality JPEGs
or JPEG 2000 and compresses (gzip) HTML and other text-like data. It
also provides other features such as: HTML/JS/CSS optimization,
preemptive hostname resolution, transparent proxying, IP ToS marking
(QoS), Ad-Blocker, detailed logging and more.*"

Useful when bandwidth is limited, for example on slow GPRS connections
or on slow or heavily shared internet connections in developing
countries (typical in internet cafes).

It is possible to use ziproxy as normal proxy by disabling the options
*GZip compression* and *Compress images*.

Ziproxy supports inet.

CPU usage
---------

Relatively heavy.

It may be necessary to disable the watchdog by adding this line to for
example *rc.custom*:

``` {.wiki}
echo "disable">/dev/watchdog
```

Memory usage
------------

After a fresh start:

*VmSize*: \~1800 kB\
*VmRSS*: \~375 kB

URL no processing list
----------------------

You want probably at least:

``` {.wiki}
http://mt*.google.com/*
http://khm*.google.com/*
http://maps.gstatic.com/*
```

URL deny list
-------------

[[[![](/screenshots/218?width=380&format=raw&height=333)](/screenshots/218?format=raw)[]]]

Something like:

``` {.wiki}
http://*.doubleclick.net/*
http://*.googleadservices.com/*
http://*.google-analytics.com/*
http://*.googlesyndication.com/*
http://adserver.*/*
http://ads.*/*
http://ad.*/*
http://*.facebook.com/plugins*
http://*.facebook.com/widgets*
http://*.fbcdn.net/ads*/*
```

and maybe:

``` {.wiki}
http://*/*.swf
```

Links
-----

-   <a href="http://ziproxy.sourceforge.net/" class="ext-link"><span class="icon">​</span>Homepage</a>
-   <a href="http://ziproxy.cvs.sourceforge.net/viewvc/ziproxy/ziproxy-default/README?view=markup" class="ext-link"><span class="icon">​</span>Readme</a>
-   [Ticket with patch](/ticket/1356)
-   <a href="http://blog.mudy.info/2010/06/using-ziproxy/" class="ext-link"><span class="icon">​</span>Using ziproxy</a>
    (includes statistics)
-   <a href="https://www.kb.cert.org/vuls/id/MAPG-7N9GN8" class="ext-link"><span class="icon">​</span>Security note</a>
-   <a href="http://www.linux.com/archive/feature/148438" class="ext-link"><span class="icon">​</span>Linux.com</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](ziproxy%3Faction=diff&version=10.html "Version 10 von M66B: Note about inet, few URL fixes")
<a href="/timeline?from=2011-06-08T12%3A19%3A19Z&amp;precision=second" class="timeline" title="Siehe Journal am 08.06.2011 12:19:19">vor 7 Jahren</a>]{}
[Zuletzt geändert am 08.06.2011 12:19:19]

</div>

</div>

</div>
