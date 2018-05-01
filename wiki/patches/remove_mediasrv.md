<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Remove MediaServer daemon (mediasrv)
====================================

Hiermit, oh Wunder, entfernt man den von AVM bereitgestellten
MediaServer - so man ihn denn nicht benötigt. Für das lokale Netzwerk
ist das ohnehin bei den meisten Boxen eine fragwürdige Angelegenheit -
verfügen diese doch nur über USB 1.1 zur Anbindung von Speichermedien,
was den Zugriff entsprechend langsam gestaltet. Liegen die Medien in
besserer Qualität vor, ist "Ruckeln" sicher bereits vorprogrammiert.
Nicht umsonst hat AVM seinen Stand-Alone MediaServer (siehe Link) mit
USB 2.0 ausgestattet.

~~Wie auch bereits bei vielen anderen Patches, werden auch hier
lediglich die Dateien entfernt - das WebIF bleibt unangetastet.~~ Seit
<a href="/changeset/3353" class="changeset" title="netsnmp: use modlib functions for init script">r3353</a>
(trunk) wird auch das Webinterface entfernt.

#### Weiterführende Links

-   <a href="http://www.avm.de/de/News/artikel/portal-artikel/tipp_der_woche/79_musikbox.html" class="ext-link"><span class="icon">​</span>AVM zu seinem MediaServer</a>
-   <a href="http://www.avm.de/de/Produkte/FRITZ_Media/FRITZ_Media/index.php" class="ext-link"><span class="icon">​</span>AVM: Fritz!Media</a>
-   <a href="http://www.tomshardware.com/de/Fritz-3270-WLAN-Repeater-N-G-AVM-Mediaserver,news-240627.html" class="ext-link"><span class="icon">​</span>Toms Hardware: Fritz!Box mit MediaServer</a>
-   <a href="http://en.wikipedia.org/wiki/UPnP_AV_MediaServers" class="ext-link"><span class="icon">​</span>Wikipedia (EN): MediaServers</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](remove_mediasrv%3Faction=diff&version=4.html "Version 4 von oliver: Patch was updated")
<a href="/timeline?from=2009-08-12T15%3A59%3A44Z&amp;precision=second" class="timeline" title="Siehe Journal am 12.08.2009 15:59:44">vor 9 Jahren</a>]{}
[Zuletzt geändert am 12.08.2009 15:59:44]

</div>

</div>

-   Tags
-   [patches](../patches.html)

</div>
