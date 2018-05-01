<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Version](vtund.html#Version)
2.  [Konfigurationsanleitung](vtund.html#Konfigurationsanleitung)
    1.  [Portweiterleitung](vtund.html#Portweiterleitung)

</div>

VTUN freetz Package
===================

<a href="http://vtun.sourceforge.net/" class="ext-link"><span class="icon">​</span>VTUN</a>
ist eine einfache Möglichkeit, einen Tunnel von der oder auf die
Fritzbox aufzubauen. Mit maximal 75k ist es zudem auch nicht allzu
groß.\

Version
-------

[[[![vtun configuration
GUI](/screenshots/125?width=250&format=raw&height=361)](/screenshots/125?format=raw "vtun configuration GUI")[[Eine
simple VTUN Konfiguration](/screenshots/125 "vtun configuration GUI")]]]

Momentan ist die Version 3.0.2 enthalten. Es kann im menuconfig
(momentan im Bereich "Testing") mit folgenden Optionen gebaut werden:

-   Komprimierung per LZO2 oder Deflate (zlib)
-   Verschlüsselung per SSL (Achtung,
    <a href="../FAQ.html#NachdemFlashenistdieBoxnichtmehrerreichbarundoderrebootetständig" class="wiki">Hinweise zur SSL Bibliothek beachten</a>)\
    ^Es\ besteht\ die\ Möglichkeit,\ VTUN\ statisch\ zu\ bauen,\ um\ mögliche\ Probleme\ damit\ zu\ vermeiden^
-   Flusssteuerung ("Traffic-Shaping")

Konfigurationsanleitung
-----------------------

Die GUI für das Programm ist momentan sehr einfach aufgebaut:\

-   In einer Zeile wird der Aufrufstring für das Programm festgelegt
-   In der Feld darunter wird die Konfigurationsdatei eingegeben werden

Auf der Seite von VTUN findet man auch ein paar
<a href="http://vtun.sourceforge.net/setup.html" class="ext-link"><span class="icon">​</span>Konfigurationsbeispiele</a>

### Portweiterleitung

Soll die Box als Server dienen und die Verbindung auf die Box über das
Internet aufgebaut werden, so muss dafür eine "Portweiterleitung"
eingerichet werden. Ausführlich wird das Thema z.B. beim Paket
<a href="openvpn.html#Portweiterleitung" class="wiki">OpenVPN</a>
behandelt, als Freetz Nutzer bietet sich dafür das Paket
<a href="avm-firewall.html" class="wiki">AVM Firewall</a> an

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](vtund%3Faction=diff&version=3.html "Version 3 von oliver: Name changed from packages/vtun to packages/vtund")
<a href="/timeline?from=2010-11-04T19%3A56%3A18Z&amp;precision=second" class="timeline" title="Siehe Journal am 04.11.2010 19:56:18">vor 7 Jahren</a>]{}
[Zuletzt geändert am 04.11.2010 19:56:18]

</div>

</div>

-   Tags
-   [network](/tags/network)
-   [packages](../packages.html)
-   [tunnel](/tags/tunnel)

</div>
