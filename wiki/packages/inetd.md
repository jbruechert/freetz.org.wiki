<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

inetd
=====

[[[![Inetd
Webinterface](/screenshots/206?width=360&format=raw&height=281)](/screenshots/206?format=raw "Inetd Webinterface")[[Inetd
Webinterface](/screenshots/206 "Inetd Webinterface")]]] Hier handelt es
sich nur um ein [virtuelles] **inetd** Paket, welches das benötigte
Konfigurations-Framework bereitstellt. Ein kompatibles `inetd` Binary
wird zusätzlich benötigt - wobei derzeit nur der Busybox-*inetd*
unterstützt wird (der aktuelle Stand kann in der Hilfe zu diesem Paket
in
<a href="../help/howtos/common/install/menuconfig.html" class="wiki">menuconfig</a>
eingesehen werden).

Aus dem Hilfetext des Paketes (siehe "make menuconfig"):

> *This feature is required by the Inetd Freetz package, otherwise you\
> may deactivate it. ATTENTION, this feature is NOT deactivated\
> automatically if the Inetd Freetz package is unselected.*

Es ist zu beachten, dass BusyBox-*inetd* eine bestimmte Box als
Standardbox mit *inetd* im Image hat (z.B. 7270). Wenn man die
voreingestellte Box auf eine andere umändert, bei welcher kein inetd
verwendet wird/verwendet werden kann (z.B. 3170), dann bleibt *inetd*
trotzdem ausgewählt. Man kann es manuell abwählen (Advanced options ⇒
BusyBox options ⇒ inetd) oder nach dem Beenden von "make menuconfig" und
Speichern der Einstellungen mittels "make config-clean-deps" (Details
<a href="../help/fritz_faq.html" class="wiki">hier</a>) abwählen. Dabei
werden aber alle Sachen deaktiviert, zu denen es keine abhängigen,
angewählten Patches, Pakete etc. gibt. Danach müsste man ggf. also noch
einmal "make menuconfig" aufrufen, und das noch einmal überprüfen.

[]

Benutzerdefiniert
-----------------

Es können eigene Daemons eingetragen werden die inetd anbieten soll.
Auch können auch in inetd integrierte Services angegeben werden.\
Beispiele:

``` {.wiki}
  
31337          stream  tcp     nowait  root    /var/media/ftp/uStor01/binary    binary -i

echo           stream  tcp     nowait  root    internal
echo           dgram   udp     wait    root    internal

discard        stream  tcp     nowait  root    internal
discard        dgram   udp     wait    root    internal

daytime        stream  tcp     nowait  root    internal
daytime        dgram   udp     wait    root    internal

chargen        stream  tcp     nowait  root    internal
chargen        dgram   udp     wait    root    internal

time           stream  tcp     nowait  root    internal
time           dgram   udp     wait    root    internal
```

Hinweis: Es können nur Servicenamen benutzt werden die in /etc/services
hinterlegt sind

[]

Konfiguration
-------------

Hier wird der Inhalt der /etc/inetd.conf angezeigt wie sie von Freetz
generiert wurde. Sie kann hier nicht geändert werden.

### Weiterführende Links

-   <a href="http://de.wikipedia.org/wiki/Inetd" class="ext-link"><span class="icon">​</span>Wikipedia Artikel zu ''inetd''</a>
-   <a href="http://de.linwiki.org/index.php/Linuxfibel_-_Netzwerk_Grundlagen_-_Internet_Service_D%C3%A4mon" class="ext-link"><span class="icon">​</span>Linuxfibel: ''inetd'' Grundlagen</a>

### Für Entwickler

-   Ein einfaches Webinterface mit inetd-Unterstützung
    <a href="/browser/trunk/make/oidentd/files" class="source">oidentd</a>
-   Erweiterung eines Paketes mit 2 Diensten, wobei der Webserver
    inetd-fähig wird (vnstat-cgi):
    <a href="/changeset/4926" class="changeset" title="vnstat-cgi: add inetd support for webserver">r4926</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](inetd%3Faction=diff&version=6.html "Version 6 von oliver: 7170 has inetd")
<a href="/timeline?from=2012-12-16T18%3A29%3A39Z&amp;precision=second" class="timeline" title="Siehe Journal am 16.12.2012 18:29:39">vor 5 Jahren</a>]{}
[Zuletzt geändert am 16.12.2012 18:29:39]

</div>

</div>

-   Tags
-   [daemons](/tags/daemons)
-   [packages](../packages.html)
-   [tools](/tags/tools)

</div>
