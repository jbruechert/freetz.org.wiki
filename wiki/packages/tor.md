<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Tor als Proxy benutzen](tor.html#ToralsProxybenutzen)
2.  [Tor und Privoxy](tor.html#TorundPrivoxy)
3.  [Installation](tor.html#Installation)
4.  [Geschwindigkeit optimieren](tor.html#Geschwindigkeitoptimieren)
5.  [Tor als Server einrichten](tor.html#ToralsServereinrichten)
6.  [Remote Control](tor.html#RemoteControl)
7.  [obfsproxy](tor.html#obfsproxy)
8.  [Memory Usage](tor.html#MemoryUsage)
9.  [Abhängigkeiten](tor.html#Abhängigkeiten)
10. [Diskussion](tor.html#Diskussion)

</div>

Tor Proxy
=========

Tor ist ein **anonymes Kommunikationssystem** für das Internet, mit dem
man **verschlüsselt** und **sicher surfen** kann. Die Installation eines
Tor Proxy auf der Fritzbox ermöglicht den Schutz der eigenen
Privatsphäre. Auf der Tor Webseite bekommt man einen guten
<a href="http://tor.eff.org/overview.html.de" class="ext-link"><span class="icon">​</span>Überblick über die Funktionsweise von Tor</a>.

Das Tor Proxy Paket enthält neben einem vorkompilierten Tor Proxy
außerdem eine einfache Clientkonfiguration sowie ein kleines Webfrontend
zur Konfiguration der wichtigsten Parameter und zur Einrichtung eines
Tor-Servers.

[[[![Tor:
Einstellungen](/screenshots/59?width=779&format=raw&height=1037)](/screenshots/59?format=raw "Tor: Einstellungen")[Tor:
Einstellungen]]]

Tor als Proxy benutzen
----------------------

Tor ist ein
<a href="http://de.wikipedia.org/wiki/SOCKS" class="ext-link"><span class="icon">​</span>SOCKS Proxy</a>.
Jede Anwendung, die das SOCKS Protokoll beherrscht, kann so konfiguriert
werden, dass die Internetverbindungen über Tor aufgebaut werden. Die Tor
Dokumentation gibt zahlreiche Beispiele, wie man
<a href="https://trac.torproject.org/projects/tor/wiki/doc/TorifyHOWTO" class="ext-link"><span class="icon">​</span>Anwendungen torifiziert</a>.

Für Anwender von Firefox stehen nützlichen Add-Ons wie
<a href="https://addons.mozilla.org/firefox/2275/" class="ext-link"><span class="icon">​</span>Torbutton</a>
und
<a href="http://foxyproxy.mozdev.org" class="ext-link"><span class="icon">​</span>FoxyProxy</a>
zur Auswahl, mit denen man die Verbindung über den Tor Proxy mit wenigen
Klicks konfigurieren kann.

Zum Surfen mit einem Web Browser kann man auch Tor zusammen mit
<a href="privoxy.html" class="wiki">Privoxy</a> zu betreiben, damit eine
vollständige Anonymität beim Surfen gewährleistet ist. Privoxy ist
ebenfalls als Freetz Paket verfügbar. Alternativ zu Privoxy kann man
auch
<a href="http://tor.eff.org/docs/tor-switchproxy.html" class="ext-link"><span class="icon">​</span>Switchproxy</a>
für Windows und Mac OS verwenden.

Ob die Verbindung tatsächlich über das Tor Netzwerk läuft, kann man am
einfachsten mit dem
<a href="http://torcheck.xenobite.eu/" class="ext-link"><span class="icon">​</span>Tor Detector</a>
überprüfen.

Tor und Privoxy
---------------

Für die Verwendung mit Privoxy muss sicher gestellt sein, dass der Tor
Proxy entweder auf der lokalen Adresse (Einstellung *127.0.0.1*) oder
auf allen Adressen (Einstellung *0.0.0.0*) gebunden ist. Außerdem muss
der Zugriff von der lokalen Adresse *127.0.0.1* auf jeden Fall erlaubt
sein.

Installation
------------

Einfach beim Erstellen in
<a href="../help/howtos/common/install/menuconfig.html" class="wiki">menuconfig</a>
Tor mit auswählen.

Geschwindigkeit optimieren
--------------------------

Ab der Version 0.5 ist die "Optimierung der Tor-Geschwindigkeit"
möglich, so wie es ursprünglich
<a href="http://web.archive.org/web/20070427080156/http://www.barbarakaemper.de/krypto/anonym-surfen_onion_router_tor3.htm" class="ext-link"><span class="icon">​</span>hier</a>
beschrieben wurde. Wer sich die Server lieber selbst aussuchen möchte,
findet außerdem
<a href="http://torstatus.kgprog.com/" class="ext-link"><span class="icon">​</span>hier</a>
oder
<a href="https://torstat.xenobite.eu/" class="ext-link"><span class="icon">​</span>hier</a>
Listen mit aktiven Tor Servern und deren Standorten.

[[[![Tor:
Server](/screenshots/60?width=534&format=raw&height=377)](/screenshots/60?format=raw "Tor: Server")[Tor:
Server]]]

Die Entry- und Exit-Nodes müssen hierbei mit deren TOR-Alias angegeben
werden also z.B. "blutmagie" und "chaoscomputerclub23". Andere Versuche
wie IP oder DNS-Namen fruchten hier nicht.

Tor als Server einrichten
-------------------------

Wenn Tor als Server betrieben wird, beteiligt sich die FritzBox am
Routing des Datenverkehrs im Tor-Netzwerk und trägt dazu bei, dass das
Netzwerk leistungsfähiger wird. Über die Grundlagen kann und sollte man
sich auf der
<a href="http://www.torproject.org/docs/tor-doc-relay.html.de" class="ext-link"><span class="icon">​</span>Dokumentationsseite</a>
des Tor-Projekts informieren. Da über das Web-Interface derzeit die
Parameter für die Begrenzung der täglichen, wöchentlichen oder
monatlichen Gesamtdatenmenge (noch) nicht konfigurierbar sind, sollten
nur Flatrate-Nutzer einen Tor-Server einrichten.

Damit der Tor-Server stabil läuft, muss für die FritzBox ein
Swap-Speicher eingerichtet werden (siehe
<a href="../help/howtos/common/create_swap.html" class="wiki">Howto Swap-File einrichten</a>).
Die wichtigsten Optionen für den Server-Betrieb sind über das
Web-Interface konfigurierbar:

[[[![](/screenshots/3?width=945&format=raw&height=534)](/screenshots/3?format=raw)[]]]

Die Optionen entsprechen denjenigen in der Konfigurationsdatei torrc.
Der Nickname des eigenen Servers ist frei wählbar. Wenn keine IP oder
FQDN angegeben wird, versucht Tor, die eigene IP-Adresse selbst
herauszufinden. Zuverlässiger ist aber die Angabe eines FQDN der
FritzBox, der z.B. über DynDNS eingerichtet und per
<a href="inadyn-mt.html" class="wiki">inadyn</a> automatisch
aktualisiert werden kann.

Wichtig für den Betrieb des Tor-Servers sind die Optionen BandwidthRate
und BandwidthBurst, über man die Bandbreite einstellt, die dem
Tor-Netzwerk zur Verfügung gestellt wird. Da Tor im Server-Betrieb
relativ ressourcenhungrig ist, sollte hier nicht übertrieben werden,
selbst wenn mehr Bandbreite vorhanden ist (entscheidend ist der Upload).
Gleiches gilt für die Option MaxOnionsPending. Wird hier ein zu hoher
Wert eingestellt, kann es zu Reboots der FritzBox kommen. Ein Wert unter
10 hat sich auf einer FritzBox 7170 bewährt.

Der ORPort ist der Port, über den der Tor-Server von außen erreichbar
sein muss. Daher muss für den ORPort eine lokale Portfreigabe auf
0.0.0.0 eingerichtet werden. Das geht am einfachsten über das
Freetz-Paket <a href="avm-firewall.html" class="wiki">avm-firewall</a>.
Ein DirPort muss nicht angegeben werden (dann wird kein DirectoryService
bereitgestellt, was für den Betrieb des Tor-Servers auch nicht
erforderlich ist und Ressourcen spart).

**Achtung:** In der Standard-Konfiguration läuft Tor nur als Entry- oder
MiddleNode, aber [nicht] als ExitNode. Dies bedeutet, dass kein anderer
Tor-Nutzer mit der externen IP-Adresse der FritzBox im Internet surft
und daher die eigene IP-Adresse auch nicht in irgendwelchen Server-Logs
auftaucht. Wer das ändern möchte und genau weiß, was er macht, kann die
ExitPolicy ändern.

Der Secret ID-Key des Tor-Servers muss normalerweise nicht bearbeitet
werden. Der Secret ID-Key wird beim ersten Start des Tor-Servers
automatisch generiert und beim Beenden im Flash-Speicher der Box
abgespeichert. Über die Optionen "DataDirectory" / persistent kann das
Verzeichnis angegeben werden, in dem Tor die zum Server-Betrieb
erforderlichen Daten speichert. Auch die Daten, die für den Client-Modus
benötigt werden (insbes. das aktuelle Verzeichnis der erreichbaren
Tor-Knoten), werden hier abgespeichert. Man kann z.B. ein Verzeichnis
auf einem USB-Speicher angegeben (sofern das Verzeichnis nicht vorhanden
ist, wird es erstellt).

Remote Control
--------------

For remote controlling Tor you can use
<a href="http://www.torproject.org/projects/vidalia.html.en" class="ext-link"><span class="icon">​</span>Vidalia</a>.

Configuration for the Tor server on your box:

-   Control Port: 9051 (the default port, you can use any port you like)
-   Control Interface: 192.168.178.1
-   Control Password Hash:
    -   generate on your box with *tor —hash-password your\_password*
    -   copy the whole last line

Vidalia configuration:

-   Address/ Port of Tor Instance: 192.168.178.1/9051 (should match that
    of the server)
-   Tor Password: plain, un-hashed password

obfsproxy
---------

-   <a href="https://www.torproject.org/projects/obfsproxy" class="ext-link"><span class="icon">​</span>Information</a>
-   Patch in ticket
    <a href="/ticket/1712" class="new ticket" title="addition: support for TOR + obfsproxy (new)">#1712</a>

Memory Usage
------------

Huge.

After ten minutes:

  ---------- ---------
  VmSize     VmRSS
  17284 kB   8660 kB
  ---------- ---------

Abhängigkeiten
--------------

Tor benötigt die Bibliotheken zlib, openssl und libevent. Diese sind
ebenfalls in den aktuellen Freetz-Versionen enthalten und werden
automatisch mit installiert, sobald man im menuconfig das TOR Package
auswählt.

Diskussion
----------

Fragen und Anmerkungen zu diesem Package werden vorzugsweise in diesem
<a href="http://www.ip-phone-forum.de/showthread.php?p=693909#post693909" class="ext-link"><span class="icon">​</span>Thread</a>
diskutiert.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](tor%3Faction=diff&version=10.html "Version 10 von mandy28: link korrigiert")
<a href="/timeline?from=2013-09-24T19%3A26%3A26Z&amp;precision=second" class="timeline" title="Siehe Journal am 24.09.2013 19:26:26">vor 4 Jahren</a>]{}
[Zuletzt geändert am 24.09.2013 19:26:26]

</div>

</div>

-   Tags
-   [network](/tags/network)
-   [packages](../packages.html)
-   [privacy](/tags/privacy)
-   [proxy](/tags/proxy)
-   [routing](/tags/routing)

</div>
