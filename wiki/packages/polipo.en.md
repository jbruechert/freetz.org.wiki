<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Using with Tor
--------------

1.  Add *socksParentProxy=localhost:9050* to *Additional options*
2.  Point your browser http proxy to 192.168.178.1:8123
3.  Set *No proxy for* to *localhost, 127.0.0.1, 192.168.178.0/24*

(assuming default configuration)

If you use Firefox, use
<a href="https://addons.mozilla.org/nl/firefox/addon/2275/" class="ext-link"><span class="icon">​</span>Tor Button</a>
to prevent DNS leakage (and other privacy problems with cookies,
plugins, etc).

Using at your office
--------------------

Maybe your internet access at your office (school, internet café, etc)
is restricted, filtered and/or monitored and you don't want that. In my
case Trend Micro OfficeScan blocks a lot of web-sites as false positives
(including
<a href="http://www.ip-phone-forum.de/" class="ext-link"><span class="icon">​</span>www.ip-phone-forum.de</a>).
A solution is this:

1.  Install Polipo and <a href="dropbear.html" class="wiki">dropbear</a>
    (or another tunnel package)
2.  Forward port 22 (and/or 80 if port 22 is blocked) to localhost:22
    using <a href="avm-firewall.html" class="wiki">AVM-firewall</a>
3.  Create an
    <a href="http://oldsite.precedence.co.uk/nc/putty.html" class="ext-link"><span class="icon">​</span>SSH tunnel</a>
    from your office to your FritzBox, for example using
    <a href="http://www.chiark.greenend.org.uk/~sgtatham/putty/" class="ext-link"><span class="icon">​</span>putty</a>
4.  Configure your browser at your office to use the http proxy
    localhost:8123 (assuming default Polipo configuration)

It is not an bad idea to restrict the memory Polipo will use with the
following additional option:

``` {.wiki}
chunkHighMark=1048576
```

Security
--------

Unless you restrict the IP addresses that can access dropbear, my advice
is to disable password login and to use
<a href="dropbear.html#ZugangmitPutty1" class="wiki">host-based authentication</a>.

It is also possible to encapsulate SSH traffic using
<a href="stunnel.html" class="wiki">STunnel</a>, for cases where only
http/https traffic is allowed.

Beware that DNS requests could still be monitored, see the section about
Tor about how to prevent this. (it is possible to use Tor Button without
Tor)

It is possible to tighten security by using these options:

``` {.wiki}
tunnelAllowedPorts=443;allowedPorts=80,443
```

This prevent tunneling through the proxy and access to the freetz web
interface.

Blocking domains
----------------

Using the extra options it is possible to specify a file with forbidden
domains, like this:

``` {.wiki}
forbiddenFile=/var/media/ftp/uFlash/polipo/forbidden
```

Add the domains you want to block on separate lines, like this:

``` {.wiki}
doubleclick.net
googleadservices.com
google-analytics.com
googlesyndication.com
facebook.com/plugins
```

Issues
------

-   Download of large files is broken and wont be fixed:
    <a href="https://trac.torproject.org/projects/tor/ticket/1149" class="ext-link"><span class="icon">​</span>ticket</a>

Links
-----

-   <a href="http://www.pps.jussieu.fr/~jch/software/polipo/" class="ext-link"><span class="icon">​</span>Polipo home</a>
-   <a href="http://192.168.178.1:8123/polipo/status?" class="ext-link"><span class="icon">​</span>Polipo status</a>
-   <a href="http://192.168.178.1:8123/polipo/config?" class="ext-link"><span class="icon">​</span>Polipo configuration</a>
-   <a href="tor.html" class="wiki">Package Tor</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](polipo.en%3Faction=diff&version=14.html "Version 14 von M66B")
<a href="/timeline?from=2011-05-14T19%3A49%3A05Z&amp;precision=second" class="timeline" title="Siehe Journal am 14.05.2011 19:49:05">vor 7 Jahren</a>]{}
[Zuletzt geändert am 14.05.2011 19:49:05]

</div>

</div>

-   Tags
-   [network](/tags/network)
-   [packages](../packages.html)
-   [proxy](/tags/proxy)

</div>
