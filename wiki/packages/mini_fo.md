<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

mini\_fo
========

[[[![Mini\_fo
Webinterface](/screenshots/205?width=365&format=raw&height=278)](/screenshots/205?format=raw "Mini_fo Webinterface")[[Mini\_fo
Webinterface](/screenshots/205 "Mini_fo Webinterface")]]] **mini\_fo**
ist ein Overlay-Dateisystem vergleichbar mit
<a href="http://de.wikipedia.org/wiki/UnionFS" class="ext-link"><span class="icon">​</span>UnionFS</a>,
welches von diversen Live-Distributionen (z.B. Knoppix) bekannt ist.
Vereinfacht ausgedrückt, lässt sich damit ein schreibgeschütztes
Dateisystem beschreibbar machen. Natürlich kann man auf dem
schreibgeschützten Medium nicht wirklich (physisch) schreiben:
Änderungen werden an anderer Stelle gespeichert, was aber für den
Anwender derart transparent geschieht, dass er davon eigentlich nichts
merkt - sondern wirklich den Eindruck eines einzelnen, beschreibbaren
Mediums hat.

Konfiguration (Webinterface)
============================

Das Paket wird über das Webinterface konfiguriert. Hierbei kann der
Speicherort für die Änderungen ausgewählt werden. Entweder RAM
(flüchtig) oder JFFS2 (reboot resistent). Bei Auswahl der Option JFFS2
muss genügend freier Speicherplatz verfügbar sein (die Daten werden gzip
komprimiert abgespeichert):

``` {.wiki}
root@fritz:/var/mod/root# df /dev/mtdblock5
Filesystem           1K-blocks      Used Available Use% Mounted on
/dev/mtdblock5            3200      2612       588  82% /sto
```

Das Paket kann nur durch einen Reboot de-/aktiviert werden.

Konfiguration (per Hand)
========================

**mini\_fo** ist ein Kernel-Modul, das man entweder ohne Argumente mit
insmod lädt…

``` {.wiki}
 insmod mini_fo
```

…oder in der Freetz-Oberfläche in Modules einträgt, damit es beim Start
geladen wird:

``` {.wiki}
 mini_fo
```

Ist es aktiv steht der mount-type 'mini\_fo' zur Verfügung. Um /usr/www
beschreibbar zu machen genügt diese Zeile in rc.custom:

``` {.wiki}
mkdir -p /tmp/usrwww /tmp/usrwww-sto && \
 mount -o bind /usr/www /tmp/usrwww && \
 mount -t mini_fo -o base=/tmp/usrwww,sto=/tmp/usrwww-sto minifo /usr/www
```

Im Pfad /tmp/usrwww-sto befinden sich dann jegliche Änderungen.

Mögliche Nebeneffekte
=====================

Ein Firmware-Update kann evtl. mit geladenem mini\_fo Modul scheitern
(getestet mit 7170 4.8x). Es gibt dann keine Fehlermeldung aber die Box
hängt vor dem Herunterfahren und der Flash-Vorgang kommt nie zustande.
Wenn dies passiert sollte man vor einer Firmware-Aktualisierung ohne
mini\_fo booten. Aktueller Trunk zeigt das Phenomen nicht.

Wird mini\_fo auf einer Box ohne JFFS2-Partition betrieben fängt es auch
Schreibzugriffe auf /data ab, zumindest bis ein USB-Stick gemountet ist.
In /sto/mini\_fo taucht dann data/tam/config und data/tam/rec/ mit dem
Datum 2000 (also vor Zeitsync) auf. Dieser Nebeneffekt ermöglicht es
Anrufbeantworter ohne JFFS2-Partition und ohne USB-Stick zu testen, z.B.
zur Weiterleitung per Email mit anschließender Löschung. Dabei sollte
man die Aufnahmelänge begrenzen damit der RAM-Speicher nicht
versehentlich aufgebraucht werden kann. Speichert mini\_fo im RAM gehen
allerdings bei einem Neustart alle derart definierten Anrufbeantworter
verloren.

Bei Modellen der Generation 7170 zeigten sich Watchdog initiierte
Rebootschleifen (ca. 2-4min) bei aktiviertem WLAN mit Verschlüsselung im
DSL-Modem Modus (also Default nach Werksreset). Rebootgrund in crash.log
ist dann ein dsld Watchdog Timeout. Ohne WPA Verschlüsselung oder im
IP-Client Modus zeigt sich das Phenomen nicht. Offensichtlich werden
Semaphoren die dsld zur Verwaltung von Shared Memory in /var/tmp/csem
ablegt teilweise in /sto abgefragt und der Mechanismus empfindlich
gestört.

Restore original file
=====================

The modified files are stored here (trunk version):

``` {.wiki}
/sto/mini_fo/...
```

So for example a modified */usr/sbin/blkid* is stored as
*/sto/mini\_fo/usr/sbin/blkid*.

If you remove the latter one, the original one will reappear in your
file system.

Siehe auch
==========

-   <a href="http://www.ip-phone-forum.de/showthread.php?t=111226" class="ext-link"><span class="icon">​</span>diesen Thread</a>
    im Forum.
-   <a href="http://www.denx.de/twiki/bin/view/Know/MiniFOHome" class="ext-link"><span class="icon">​</span>mini_fo project page</a>.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](mini_fo%3Faction=diff&version=23.html "Version 23 von hippie2000: Nebeneffekte für dsld")
<a href="/timeline?from=2013-10-13T00%3A40%3A28Z&amp;precision=second" class="timeline" title="Siehe Journal am 13.10.2013 00:40:28">vor 4 Jahren</a>]{}
[Zuletzt geändert am 13.10.2013 00:40:28]

</div>

</div>

-   Tags
-   [filesystem](/tags/filesystem)
-   [packages](../packages.html)
-   [überarbeiten](/tags/%C3%BCberarbeiten)

</div>
