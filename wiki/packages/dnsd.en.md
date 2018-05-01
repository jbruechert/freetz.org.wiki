<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

dnsd
====

Small static DNS server daemon (BusyBox applet)

Links
-----

-   <a href="http://www.busybox.net/downloads/BusyBox.html#dnsd" class="ext-link"><span class="icon">​</span>Man page</a>
-   <a href="http://en.wikipedia.org/wiki/Domain_Name_System" class="ext-link"><span class="icon">​</span>DNS</a>
    (wikipedia)

Example use case
----------------

I forward port 53 from outside to 10053, using
<a href="avm-firewall.html" class="wiki">AVM firewall CGI</a>, where
<a href="iodine.html" class="wiki">iodine</a> runs. *iodine* forwards
requests for unknown domains to port 5353 where *dnsd* runs. *dnsd*
answers requests for just a few sub-domains I want to use too.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](dnsd.en%3Faction=diff&version=2.html "Version 2 von M66B: Example use case")
<a href="/timeline?from=2011-04-01T18%3A42%3A47Z&amp;precision=second" class="timeline" title="Siehe Journal am 01.04.2011 18:42:47">vor 7 Jahren</a>]{}
[Zuletzt geändert am 01.04.2011 18:42:47]

</div>

</div>

-   Tags
-   [network](/tags/network)
-   [packages](../packages.html)

</div>
