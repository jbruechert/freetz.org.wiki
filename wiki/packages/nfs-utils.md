<div id="wikipage" class="trac-content">

NFS-Utils / NFS-Server
======================

Die NFS-Utils erweitern Freetz um einen NFS Server inklusive
Administrationswebinterface (siehe
<a href="nfsd.html" class="wiki">nfsd-cgi</a>) für die Konfigdateien
`Exports`, `allow_hosts` und `deny_hosts`.

Hinweise
--------

-   Exports funktionieren nur richtig mit ext2, ext3 oder ReiserFS
    Dateisystemen.
-   Squashfs und tmpfs/ramfs (/var) können nicht über NFS exportiert
    werden
-   Wenn keine Verbindung zustande kommt kann das an einer falschen NFS
    Version des Clients liegen. Beheben kann man das mit dem
    zusätzlichen mount Parameter `-o nfsvers=3`.

Referenzen
----------

-   <a href="http://www.ip-phone-forum.de/showthread.php?p=1609992" class="ext-link"><span class="icon">​</span>http://www.ip-phone-forum.de/showthread.php?p=1609992</a>
-   <a href="http://de.wikipedia.org/wiki/Network_File_System" class="ext-link"><span class="icon">​</span>http://de.wikipedia.org/wiki/Network_File_System</a>

</div>
