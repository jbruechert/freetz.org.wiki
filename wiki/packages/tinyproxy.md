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
