<div id="wikipage" class="trac-content">

dnsd
====

Schlanker DNS-Server für statische Namensauflösung (BusyBox Applet)

Links
-----

-   <a href="http://www.busybox.net/downloads/BusyBox#dnsd" class="ext-link"><span class="icon">​</span>Man page</a>

Beispielkonfiguration
---------------------

Port 53 mit
<a href="avm-firewall.html" class="wiki">AVM firewall CGI</a> nach 10053
mappen wo <a href="iodine.html" class="wiki">iodine</a> läuft. Dieses
leitet Anfragen unbekannter Domains auf Port 5353 weiter wo *dnsd*
läuft. *dnsd* beantwortet für ein paar Subdomains diese Anfragen.

</div>
