<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Net-SNMP
========

**SNMP** ist das **S**imple **N**etwork **M**anagement **P**rotocol
(einfaches Netzwerk-Verwaltungs Protokoll). Dieses Protokoll wird
genutzt, um die Geräte in großen Netzwerken verwalten zu können. Fast
jeder bessere Switch spricht SNMP. Man kann dann z.B. remote einzelne
Ports ein- bzw. ausschalten oder den aktuellen Traffic einsehen und
vieles mehr.

Dazu werden sogenannte Agenten eingesetzt, hier das Programm **snmpd**
(SNMP-Daemon), das direkt auf dem zu überwachenden Gerät (FRITZBox)
läuft. Diese Agenten sind in der Lage, den Zustand des Gerätes zu
erfassen und auch selbst Einstellungen vorzunehmen oder Aktionen
auszulösen.

Da hier im Wiki noch keine weitere Beschreibung vorhanden ist, zur
Information vorläufig das Folgende:

-   <a href="http://www.ip-phone-forum.de/showthread.php?t=122073" class="ext-link"><span class="icon">​</span>snmpd auf der FB</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=142295" class="ext-link"><span class="icon">​</span>snmpd.conf anpassen</a>
-   <a href="http://www.fz-juelich.de/zam/docs/tki/tki_html/t0320/t0320.html" class="ext-link"><span class="icon">​</span>Einrichtung von SNMP-Agenten im Forschungszentrum Jülich</a>

Im Webinterface von Freetz gibt es - sofern der snmpd im Image eingebaut
ist - unter *Einstellungen* den Punkt *snmpd.conf*. Dort kann man die
Datei `snmpd.conf` direkt editieren.

Weiterführende Links
--------------------

-   <a href="http://www.net-snmp.org/" class="ext-link"><span class="icon">​</span>Net-SNMP Homepage</a>
    (hier finden sich auch englisch-sprachige Tutorials)
-   <a href="http://en.wikipedia.org/wiki/Net-SNMP" class="ext-link"><span class="icon">​</span>Wikipedia Article on Net-SNMP (English)</a>
-   <a href="http://de.wikipedia.org/wiki/Simple_Network_Management_Protocol" class="ext-link"><span class="icon">​</span>Wikipedia: SNMP</a>
-   <a href="http://www.snmplink.org/" class="ext-link"><span class="icon">​</span>SNMPLink.ORG</a>
    (EN) gibt zahlreiche Referenzen zum Thema SNMP

------------------------------------------------------------------------

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](netsnmp%3Faction=diff&version=4.html "Version 4 von oliver: Name changed from packages/net-snmp to packages/snmpd")
<a href="/timeline?from=2010-11-04T19%3A57%3A21Z&amp;precision=second" class="timeline" title="Siehe Journal am 04.11.2010 19:57:21">vor 7 Jahren</a>]{}
[Zuletzt geändert am 04.11.2010 19:57:21]

</div>

</div>

-   Tags
-   [network](/tags/network)
-   [packages](../packages.html)

</div>
