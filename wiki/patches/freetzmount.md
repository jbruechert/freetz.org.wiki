<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

FREETZMOUNT
===========

**FREETZMOUNT** ist der Nachfolger-Patch vom ehemaligen
USB-Storage-Patch. Neben den Funktionen vom USB-Storage-Patch beinhaltet
er auch die autorun/autoend-Funktionalität (konfigurierbar via
Webinterface).\
FREETZMOUNT greift tiefer als die beiden Vorgänger-Patches in die
AVM-Mount-Struktur ein und lagert Teile der Mountskripte von
/etc/hotplug/storage und /etc/hotplug/run\_mount in die FREETZ-eigene
Bibliothek /usr/lib/libmodmount.sh aus. Dadurch wird der Wartungsaufwand
für diese Patches reduziert, das Mount-Verhalten wird für alle
Box-/Firmware-Versionen vereinheitlicht.\
FREETZMOUNT ermöglicht das Mounten der Medien nach einem sogenannten
LABEL, einer einheitlicher Bezeichnung für die Medien. Dadurch wird
gewährleistet, dass das Medium (Partition) immer unter dem selben
Mount-Punkt zu finden sein wird (Bekämpfen vom uStor11-Problem).

**Anmerkungen:**

1.  Bei der Auswahl des "mount-by-label"-Features wird fstyp nicht mehr
    benötigt und kann abgewählt werden: Package-Selection → Testing →
    fstyp.
2.  Obwohl es eigentlich offensichtlich sein sollte, hier noch einmal
    zur Verdeutlichung:\

Ein Programm, welches für's Mounten in irgendeiner Art und Weise
zuständig ist, darf nicht auf einem zu mountenden Medium externalisiert
sein.\
Dazu gehören zum Beispiel e2fsck,ntfs-3g und blkid.

Weiterführende Infos gibt es z.B. in folgenden Threads des
IP-Phone-Forums:

-   <a href="http://www.ip-phone-forum.de/showthread.php?t=200293" class="ext-link"><span class="icon">​</span>FREETZMOUNT: Mounten ohne 1000 und ein Mal zu patchen</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=200293" class="ext-link"><span class="icon">​</span>/etc/hotplug/run_mount modifizieren</a>
-   <a href="http://www.ip-phone-forum.de/showthread.php?t=181859" class="ext-link"><span class="icon">​</span>Skript für immer gleiche Mountpoints (auch nach Verlust des Mounts)</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](freetzmount%3Faction=diff&version=11.html "Version 11 von oliver: Update")
<a href="/timeline?from=2011-01-21T12%3A35%3A45Z&amp;precision=second" class="timeline" title="Siehe Journal am 21.01.2011 12:35:45">vor 7 Jahren</a>]{}
[Zuletzt geändert am 21.01.2011 12:35:45]

</div>

</div>

-   Tags
-   [hotplug](/tags/hotplug)

</div>
