<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Tinyproxy
=========

Das
<a href="http://tinyproxy.sourceforge.net/" class="ext-link"><span class="icon">​</span>tinyproxy</a>
Paket stellt einen kleinen HTTP Proxy mit Filterfunktionen bereit.

Proxy auto-config (pac)
-----------------------

The complete URL for the default settings is:
<a href="http://fritz.box:88/cgi-bin/proxy.cgi" class="ext-link"><span class="icon">​</span>http://fritz.box:88/cgi-bin/proxy.cgi</a>

See also
<a href="http://en.wikipedia.org/wiki/Proxy_auto-config" class="ext-link"><span class="icon">​</span>wikipedia</a>.

URL blocking
------------

[[[![tinyproxy
filtered](/screenshots/217?width=411&format=raw&height=332)](/screenshots/217?format=raw "tinyproxy filtered")[tinyproxy
filtered]]]

-   Clear option *ConnectPort*
-   Check option *FilterURLs*
-   Add URL's to text box *content of filter file*

``` {.wiki}
doubleclick\.net
googleadservices\.com
google-analytics\.com
googlesyndication\.com
facebook\.com\/plugins
```

Setup Firefox:

-   *Edit &gt; Preferences &gt; Advanced &gt; Settings*
-   Check *Manual proxy configuration*
-   *HTTP Proxy:* fritz.box
-   *Port:* 3128 (assuming tinyproxy default)
-   Check *Use this proxy for all protocols*
-   *No proxy for:* localhost, 127.0.0.1, fritz.box, 192.168.178.0/24

Memory usage
------------

After some use:

-   VmSize: 1068 kB
-   VmRSS: 508 kB

Privoxy will use twice as much.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](tinyproxy%3Faction=diff&version=9.html "Version 9 von M66B: typo")
<a href="/timeline?from=2011-05-15T07%3A38%3A01Z&amp;precision=second" class="timeline" title="Siehe Journal am 15.05.2011 07:38:01">vor 7 Jahren</a>]{}
[Zuletzt geändert am 15.05.2011 07:38:01]

</div>

</div>

-   Tags
-   [network](/tags/network)
-   [packages](../packages.html)
-   [proxy](/tags/proxy)
-   [web](/tags/web)

</div>
