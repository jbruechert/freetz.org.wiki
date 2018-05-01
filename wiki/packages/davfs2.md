<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<div class="wiki-toc">

#### Inhaltsverzeichnis

1.  [Einführung](davfs2.html#Einführung)
    1.  [Was ist WebDAV?](davfs2.html#WasistWebDAV)
    2.  [Was ist davfs2?](davfs2.html#Wasistdavfs2)
    3.  [Anwendungen](davfs2.html#Anwendungen)
2.  [Paket in die Firmware
    einbauen](davfs2.html#PaketindieFirmwareeinbauen)
    1.  [Verschlüsselung mit
        Zertifikaten](davfs2.html#VerschlüsselungmitZertifikaten)
    2.  [Einstellungen/ Optionen](davfs2.html#EinstellungenOptionen)
3.  [Weiterführende Threads im
    IPPF](davfs2.html#WeiterführendeThreadsimIPPF)

</div>

[[[![WebDAV:
Konfiguration](/screenshots/62?width=537&format=raw&height=456)](/screenshots/62?format=raw "WebDAV: Konfiguration")[WebDAV:
Konfiguration]]]

WebDAV mit davfs2
=================

Paket aus dem Thread:
<a href="http://www.ip-phone-forum.de/showthread.php?t=115302" class="ext-link"><span class="icon">​</span>WebDAV-zu-Mountpoint für die Fritz!Box</a>

Einführung
----------

### Was ist WebDAV?

WebDAV ist ein offener Standard, der auf dem
<a href="http://de.wikipedia.org/wiki/Hypertext_Transfer_Protocol" class="ext-link"><span class="icon">​</span>HTTP</a>/1.1
Protokoll aufsetzt und dieses so erweitert, dass Dateien nicht nur
abgerufen sondern auch erstellt und ersetzt werden können. Dabei können
Benutzer auf ihre Daten wie auf eine Online-Festplatte zugreifen.
Bekannte Beispiele sind Apples iDisk und die MediaCenter von GMX
(1GB-Speicher gibt's gratis bei Anmeldung zum FreeMail-Dienst) und 1&1.
Das WebDAV Paket bietet eine grafische Oberfläche, worüber die
Einstellungen vorgenommen werden können.

### Was ist davfs2?

Das WebDAV-Paket in Freetz verwendet davfs2, ein
Linux-Dateisystem-Treiber, der es erlaubt, einen WebDAV-Share als
lokalen Datenträger zu mounten.\
(Quelle und weitere Infos:
<a href="http://dav.sourceforge.net/" class="ext-link"><span class="icon">​</span>http://dav.sourceforge.net/</a>).

### Anwendungen

-   Direktes Starten von Software vom WebDAV-Server aus ohne aufwendiges
    Nachladen per wget
-   Bereitstellung des WebDAV-Speicherplatzes im LAN mit Hilfe von
    <a href="samba.html" class="wiki">Samba</a>

Paket in die Firmware einbauen
------------------------------

Das davfs2 Paket unter *menuconfig* auswählen:

``` {.wiki}
make menuconfig
Package selection -> Testing -> davfs auswählen
make
```

### Verschlüsselung mit Zertifikaten

Etliche WebDAV-Seiten (z.B. 1&1, Alice, GMX) arbeiten mit
Verschlüsselung (https) mit Zertifikaten.\
Um diese Zertifikate im WebDAV Freetz-GUI einzutragen, geht man so vor
(Bsp. GMX Mediacenter mit dem Firefox 3.x):

-   Aufrufen von
    <a href="https://webdav.mc.gmx.net" class="ext-link"><span class="icon">​</span>https://webdav.mc.gmx.net</a>
-   Es kommt ggf. eine Fehlermeldung ("Not found"), die man aber
    ignoriert
-   Im Firefox ruft man unter Extras die Seiteninformation auf.
-   Im neuen Fenster der Seiteninformation klickt man unter "Sicherheit"
    auf "Zertifikat anzeigen", dann auf "Details".
-   Unter Zertifikatshierarchie stehen 2 Einträge:
    -   Thawte Premium Server CA
    -   mediacenter.gmx.net
-   Es wird nur das CA Zertifikat (d.h. Thawte Premium Server CA)
    gebraucht. Man exportiert dieses und fügt es (copy & paste, Achtung
    bei Zeilenumbrüchen) im WebDAV Freetz-GUI ein. Auch für 1&1 sowie
    für Alice ist nur das Thawte CA notwendig.

Alternativ kann man es auch bei Thawte
<a href="https://www.thawte.com/roots/thawte_Premium_Server_CA.pem" class="ext-link"><span class="icon">​</span>herunterladen</a>.

Seit dem 28.05.2012 gibt es Fehlermeldungen beim Zugriff auf GMX.
Aktualisieren des Zertifikates schafft Abhilft.

Man kann auch die Datei mit dem Zertifikat
`/tmp/flash/davfs2/servercrtX.pem` auf
`/etc/default.Fritz_Box_7390/avm/root_ca.pem` linken, dort hält AVM
einige Zertifikate vor.

Man kann das Zertifikat auch über folgenden Aufruf auf dem PC ausgeben
lassen (Die Adresse in der ersten Zeile ist anzupassen):

``` {.wiki}
TARGET=www.box.net:https
openssl s_client -showcerts -connect $TARGET < /dev/null 2> /dev/null | sed -n '/^-----BEGIN CERTIFICATE-----$/,/^-----END CERTIFICATE-----$/{/BEGIN /h;/BEGIN /!H};${g;p}'
```

### Einstellungen/ Optionen

Hier kann man noch Optionen (de)aktivieren:

-   Deaktiviere use-locks\
    Wenn die Option use-locks aktiviert ist, werden Dateien auf dem
    Server gesperrt, wenn sie zum Schreiben geöffnet werden (Standard).
    Man kann dieses Verhalten auch deaktivieren, d.h. dazu ist im
    Freetz-GUI vor "Deaktiviere use-locks" ein Häkchen zu setzen.
-   Aktiviere if\_match\_bug-Option\
    Die Option "if\_match\_bug" muss z.B. für GMX und 1und1 aktiviert
    sein, sonst kann man keine Dateien hochladen. Manche Server
    verarbeiten If-Match- und If-None-Match-Header nicht richtig. Die
    aktivierte Option veranlasst mount.davfs, stattdessen HEAD zu
    benutzen.

Weiterführende Threads im IPPF
------------------------------

<a href="http://www.ip-phone-forum.de/showthread.php?t=225316" class="ext-link"><span class="icon">​</span>Zweiten OnlineSpeicher einbinden Webdav davfs2.conf, davfs2.secrets und mtab</a><a href="http://www.ip-phone-forum.de/showthread.php?t=179968" class="ext-link"><span class="icon">​</span>WebDav und SSL</a>\
<a href="http://www.ip-phone-forum.de/showthread.php?t=217572" class="ext-link"><span class="icon">​</span>WebDAV und http://mediacenter.gmx.net</a>\
<a href="http://www.ip-phone-forum.de/showthread.php?t=191646" class="ext-link"><span class="icon">​</span>[erledigt] freetz-dev-3306: davfs2_1.conf statt davfs2.conf + ...secrets failed</a>\
<a href="http://www.ip-phone-forum.de/showthread.php?t=186260" class="ext-link"><span class="icon">​</span>[gelöst] WebDAV: davfs2_1.conf &lt;&gt; davfs2.conf</a>\
<a href="http://www.ip-phone-forum.de/showthread.php?t=115302" class="ext-link"><span class="icon">​</span>[gelöst] WebDAV-zu-Mountpoint für die Fritz!Box</a>\
<a href="http://www.ip-phone-forum.de/showthread.php?t=114558" class="ext-link"><span class="icon">​</span>[gelöst] WebDAV-zu-Netzwerklaufwerk-Umsetzung auf der Fritzbox</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](davfs2%3Faction=diff&version=15.html "Version 15 von oliver: Alternativer Weg zum Zertifikat (http://www.ip-phone-forum.de/showthread.php?t=242655&p=1878159)")
<a href="/timeline?from=2012-12-16T10%3A16%3A44Z&amp;precision=second" class="timeline" title="Siehe Journal am 16.12.2012 10:16:44">vor 5 Jahren</a>]{}
[Zuletzt geändert am 16.12.2012 10:16:44]

</div>

</div>

-   Tags
-   [filesystem](/tags/filesystem)
-   [packages](../packages.html)

</div>
