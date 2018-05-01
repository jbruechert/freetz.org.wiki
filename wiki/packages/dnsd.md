<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

dnsd
====

Schlanker DNS-Server für statische Namensauflösung (BusyBox Applet)

Links
-----

-   <a href="http://www.busybox.net/downloads/BusyBox.html#dnsd" class="ext-link"><span class="icon">​</span>Man page</a>

Beispielkonfiguration
---------------------

Port 53 mit
<a href="avm-firewall.html" class="wiki">AVM firewall CGI</a> nach 10053
mappen wo <a href="iodine.html" class="wiki">iodine</a> läuft. Dieses
leitet Anfragen unbekannter Domains auf Port 5353 weiter wo *dnsd*
läuft. *dnsd* beantwortet für ein paar Subdomains diese Anfragen.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](dnsd%3Faction=diff&version=3.html "Version 3 von cuma")
<a href="/timeline?from=2011-04-01T19%3A26%3A59Z&amp;precision=second" class="timeline" title="Siehe Journal am 01.04.2011 19:26:59">vor 7 Jahren</a>]{}
[Zuletzt geändert am 01.04.2011 19:26:59]

</div>

</div>

-   Tags
-   [network](/tags/network)
-   [packages](../packages.html)

</div>
