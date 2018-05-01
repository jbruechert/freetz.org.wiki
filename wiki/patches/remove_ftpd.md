<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Remove FTP deamon (ftpd)
========================

Mit diesem Patch wird AVMs FTP Daemon entfernt. Auch wenn die regulären
Optionen für diesen im AVM WebIF nach wie vor verfügbar bleiben, ist
nach dem Entfernen des FTP Daemons kein Zugriff auf angeschlossene
Laufwerke per FTP mehr möglich! Dieser kann jedoch auch per
<a href="../packages/bftpd.html" class="wiki">bftpd</a> bzw.
<a href="../packages/vsftpd.html" class="wiki">vsftpd</a> konfiguriert
werden - vorausgesetzt natürlich, diese Pakete wurden auch installiert.

![/!\\](../../chrome/wikiextras-icons-16/exclamation.png) Der Patch ist
nur auswählbar, wenn vorher die Option *Show Advanced Options*
ausgewählt wurde.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](remove_ftpd%3Faction=diff&version=2.html "Version 2 von oliver: Add hint to advanced options")
<a href="/timeline?from=2011-02-28T10%3A32%3A48Z&amp;precision=second" class="timeline" title="Siehe Journal am 28.02.2011 10:32:48">vor 7 Jahren</a>]{}
[Zuletzt geändert am 28.02.2011 10:32:48]

</div>

</div>

-   Tags
-   [patches](../patches.html)

</div>
