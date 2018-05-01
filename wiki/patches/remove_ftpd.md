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
