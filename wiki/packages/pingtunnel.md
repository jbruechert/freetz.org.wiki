<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

pingtunnel
==========

**PTunnel** erlaubt das verlässliche Tunneln von TCP Verbindungen über
<a href="http://de.wikipedia.org/wiki/Internet_Control_Message_Protocol" class="ext-link"><span class="icon">​</span>ICMP</a>
Echo-Requests, was auch als
<a href="http://en.wikipedia.org/wiki/Pingtunnel" class="ext-link"><span class="icon">​</span>ICMP Tunnel</a>
bekannt ist. Das mag zwar auf den ersten Blick recht nutzlos aussehen -
dafür erweist es sich in manchen Situationen als recht hilfreich. Wenn
nämlich nichts anderes weiterhilft, weil eine restriktive Firewall im
Wege steht…

Setup
-----

Folgendes bei `forwardrules` der ar7.cfg eintragen um Pings aus dem
Internet zuzulassen:

``` {.wiki}
"icmp 0.0.0.0 0.0.0.0 0 # PTunnel"
```

Or use <a href="avm-firewall.html" class="wiki">AVM-Firewall</a> from
revision 6794 to do the same from a web interface.

Capturing packets
(<a href="http://www.tcpdump.org/pcap3_man.html" class="ext-link"><span class="icon">​</span>libpcap</a>)
from interface *dsl* doesn't work (packets are fragmented), but from
interface *lan* does:

``` {.wiki}
ptunnel -c lan
```

(Error message if using dsl: "*Received fragmented packet - unable to
reconstruct! This error usually occurs because pcap is used on devices
that are not wlan or ethernet.*")

The web interface of pingtunnel (from revision 6792) uses the following
options if you don't specify extra options:

``` {.wiki}
-c lan -syslog -x <password>
```

For maximum flexibility `-c lan -syslog` is omitted if you specify extra
options.

Be sure to specify enough tunnels when tunneling `http` traffic with the
`-m` option.

Security
--------

Pingtunnel is not very secure, because it possible to choose random
tunnel endpoints from the client. The best thing that can be done, is
using a strong password.

Be sure to use client version 0.71 or higher and the patched 0.71 server
version when using passwords!

Also realize that ICMP traffic makes it to the internal net of the box
if you configure ICMP forwarding.

It is easily overlooked, but you can tighten security with these option:

``` {.wiki}
    -da: Set remote proxy destination address if client
         Restrict to only this destination address if server
    -dp: Set remote proxy destionation port if client
         Restrict to only this destination port if server
```

You can restrict access to for example [Polipo?] like this:

``` {.wiki}
-da localhost -dp 8123
```

Weiterführende Links
--------------------

-   <a href="http://www.cs.uit.no/~daniels/PingTunnel/" class="ext-link"><span class="icon">​</span>Homepage</a>
    (Englisch)
-   <a href="http://freshmeat.net/projects/ptunnel/" class="ext-link"><span class="icon">​</span>Freshmeat Projektseite</a>
-   <a href="http://psung.blogspot.com/2008/05/breaking-through-firewalls-with-ping.html" class="ext-link"><span class="icon">​</span>Breaking through firewalls with a ping tunnel</a>
    (Blog Artikel)

------------------------------------------------------------------------

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](pingtunnel%3Faction=diff&version=12.html "Version 12 von M66B: Remark about max. tunnels")
<a href="/timeline?from=2011-04-13T15%3A58%3A38Z&amp;precision=second" class="timeline" title="Siehe Journal am 13.04.2011 15:58:38">vor 7 Jahren</a>]{}
[Zuletzt geändert am 13.04.2011 15:58:38]

</div>

</div>

-   Tags
-   [network](/tags/network)
-   [packages](../packages.html)
-   [tunnel](/tags/tunnel)

</div>
