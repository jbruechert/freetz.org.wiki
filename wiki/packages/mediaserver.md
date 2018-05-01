<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Funktionsweise](mediaserver.html#Funktionsweise)
2.  [Dateien](mediaserver.html#Dateien)
3.  [Kompatible Clients
    (Auswahl)](mediaserver.html#KompatibleClientsAuswahl)
    1.  [Software](mediaserver.html#Software)
    2.  [Hardware](mediaserver.html#Hardware)
4.  [Firmware-Kompatibilität](mediaserver.html#Firmware-Kompatibilität)

</div>

**This package was removed in
<a href="/changeset/1823" class="changeset" title=" * igdd can be removed without removing UPnP libs
 * UPnP libs are removed ...">r1823</a> !**

Mediaserver
===========

Der Mediaserver kann mittels Freetz aus der Labor-Version von AVM
extrahiert und in andere Firmwares integriert werden. AVM beschreibt den
Server als
<a href="http://www.avm.de/de/Service/Service-Portale/Service-Portal/Labor/labor_download_usb_host/labor_download_usb_host.php" class="ext-link"><span class="icon">​</span>FRITZ!Musikbox</a>
- im Grunde ist es aber "nur" ein UPnP-Mediaserver, welcher Mediendaten
(in diesem Fall MP3s) an kompatible Hard- und Software streamt.

Wer den *Mediaserver* in der Firmware seiner FritzBox hat, ihn aber gar
nicht benötigt, kann ihn auch mit einem
<a href="../patches/remove_mediasrv.html" class="wiki">Patch</a> aus
selbiger entfernen lassen. Er macht ja z.B. keinerlei Sinn, wenn auf der
Box gar keine Media-Dateien (MP3 etc.) vorhanden sind, und mangels
angeschlossenem Storage auch gar kein Platz für selbige vorhanden wäre.

Funktionsweise
--------------

Sobald ein USB-Massenspeicher mit FAT32-Dateisystem von der FritzBox
erkannt wird, wird über die storage-Konfig des Hotplug-Daemons der
Mediaserver gestartet. Der FTP-Server läuft weiterhin, der Mediaserver
verlinkt sogar auf das Verzeichnis des FTP-Servers.

In der Ereignisanzeige sollte folgende Meldung erscheinen:

``` {.wiki}
Mediaserver mit xx Mediendateien gestartet. Alle Mediendateien stehen zur Verfügung.
```

Mit den entsprechenden UPnP-Clients kann dann auf die MP3s zugegriffen
werden.

Dateien
-------

Folgende Dateien gehören zum Mediaserver-Paket:

  ----------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------
  |Datei                                                                              |Zweck
  `/sbin/start_mediasrv`                                                              Prüft verschiedene Ordner, setzt einen Link von /var/media/ftp auf /var/media/mediapath, startet den Mediaserver.
  `/sbin/stop_mediasrv`                                                               Stoppt den Mediaserver.
  `/sbin/mediasrv`                                                                    Das eigentliche Server-Binary.
  `/usr/lib/mediasrv/ConnectionManager.xml`                                           
  `/usr/lib/mediasrv/MediaServerDevDesc-template.xml`                                 
  `/usr/lib/mediasrv/mediapath`                                                       
  `/usr/lib/mediasrv/MediaServerDevDesc.xml`                                          
  `/usr/lib/mediasrv/ContentDirectory.xml`                                            
  `/etc/default.Fritz_Box_7170/{avm,1und1,freenet}/ConnectionManager.xml`             
  `/etc/default.Fritz_Box_7170/{avm,1und1,freenet}/MediaServerDevDesc-template.xml`   
  `/etc/default.Fritz_Box_7170/{avm,1und1,freenet}/mediapath`                         
  `/etc/default.Fritz_Box_7170/{avm,1und1,freenet}/MediaServerDevDesc.xml`            
  `/etc/default.Fritz_Box_7170/{avm,1und1,freenet}/ContentDirectory.xml`              
  ----------------------------------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------

Außerdem werden verschiedene Bibliotheken benutzt, die auch in normalen
Firmware enthalten sind (z.B. für UPnP oder HTTP), und verschiedene
Skripte prüfen, ob ein Mediaserver in der Firmware enthalten ist und
reagieren entsprechend.

Kompatible Clients (Auswahl)
----------------------------

### Software

-   Itunes
-   Windows Mediaplayer 11

### Hardware

-   Roku Soundbridge
-   Terractec Noxon
-   Pinnacle Systems Soundbridge

Firmware-Kompatibilität
-----------------------

Ein extrahierter Mediaserver lässt sich nicht wahllos mit jeder anderen
Firmware kombinieren, zum einen müssen verschiedene Scripte für das
Starten des Mediaservers schon vorbereitet sein, zum anderen müssen die
Bibliotheken der beiden Firmwares kompatibel sein, da verschiedene
Querabhängigkeiten existieren.

Der Mediaserver aus der Laborversion 29.04.95-7553 funktioniert z.B. mit
den stabilen Firmwares 29.04.37 und 40.04.37.

Der Mediaserver aus 29.04.95-8221 geht mit den beiden obigen Firmwares
nicht, dafür aber mit der 29.04.39.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](mediaserver%3Faction=diff&version=3.html "Version 3 von Izzy")
<a href="/timeline?from=2011-04-11T20%3A02%3A05Z&amp;precision=second" class="timeline" title="Siehe Journal am 11.04.2011 20:02:05">vor 7 Jahren</a>]{}
[Zuletzt geändert am 11.04.2011 20:02:05]

</div>

</div>

-   Tags
-   [audio](/tags/audio)
-   [network](/tags/network)
-   [packages](../packages.html)

</div>
